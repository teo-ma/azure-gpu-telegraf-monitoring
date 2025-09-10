# 使用 Telegraf 监控 Azure N 系列（T4 GPU）并在 Azure Monitor 中可视化

> 参考并致谢：本文方案思路参考了 Microsoft Tech Community 文章“Comprehensive NVIDIA GPU Monitoring for Azure N-Series VMs using Telegraf with a …” (https://techcommunity.microsoft.com/blog/azurehighperformancecomputingblog/comprehensive-nvidia-gpu-monitoring-for-azure-n-series-vms-using-telegraf-with-a/4257402)。本文为独立撰写的中文实践指南，未直接翻译或复制原文。
> 适用范围：Global Azure 与 Azure 中国区 (Mooncake, 21V)。若无特别说明，两者步骤一致，差异主要体现在元数据/区域/公共云端点及 Log Analytics / Azure Monitor 域名上。

---
## 1. 为什么需要第三方开源组件监控 Azure GPU？
Azure Monitor / Insights 对 GPU（尤其是利用率、显存占用、Encoder/Decoder、PCIe、显存带宽、温度、功耗、ECC 等）原生暴露有限；某些细粒度指标只在客体 OS 内通过 NVIDIA 驱动 (nvidia-smi / DCGM) 获取。通过引入轻量开源采集代理（如 Telegraf）可以：
- 即插即用：单一二进制 + 插件配置，无需复杂编程。
- 指标颗粒度深：抓取 GPU 核心利用率、显存使用、显存总量、计算模式、功耗、温度、风扇、进程级别显存占用（可选）。
- 格式标准化：统一转成 Influx Line Protocol，再输出到 Azure Monitor（Log Analytics / Metrics / Event Hub / Storage 等）。
- 可扩展：同一个代理同时收集 CPU、内存、磁盘、网络、高级系统指标，降低运维负担。
- 多云/混合场景一致性：跨 Azure Global 与 China、甚至本地或其他云保持统一形态。

对 T4（NVIDIA Turing Tensor Core）型号的典型诉求：
- 推理/训练任务 GPU 利用率波动是否符合期望？
- 显存瓶颈是否出现（显存占用接近 16GB 上限）？
- 热功耗是否接近限制导致降频？
- 多租户/多进程是否发生资源争用？

## 2. 什么是 Telegraf？
Telegraf 是 InfluxData 开源的轻量级、插件驱动（inputs / processors / aggregators / outputs）数据采集代理：
- 单一 Go 编译二进制，跨平台 (Linux x64 ARM)。
- 通过 inputs 收集主机、容器、应用、自定义脚本输出的指标。
- 通过 outputs 发送到多种后端：InfluxDB、Prometheus remote write、Kafka、MQTT、Azure Monitor、Logstash、文件等。
- 消耗低、配置声明式、易于容器化或以 systemd 服务方式运行。

在 GPU 场景下，我们常用：
- `inputs.exec` 或 `inputs.nvidia_smi`（若版本支持） 调用 `nvidia-smi --query-gpu=... --format=csv,noheader,nounits`。
- 可扩展为调用 DCGM exporter（如需要更全指标），再解析其 HTTP / Prometheus endpoint。

## 3. 方案架构概览

### 3.1 架构说明
1. Azure N 系列（含 T4）VM 安装 NVIDIA 驱动（官方驱动 / CUDA Toolkit / DCGM 可选）。
2. 在 VM 上部署 Telegraf：
   - 使用 `inputs.exec` 周期性 (例如 10s) 调用 `nvidia-smi` 输出核心指标。
   - 解析并转换为度量字段（float/int）。
3. Telegraf 将指标写入：
   - Output A：Azure Monitor (通过 Azure Monitor Output 插件或通过 Log Analytics HTTP Data Collector / Azure Monitor Metrics Exporter)。
   - （可选）Output B：InfluxDB / Event Hub / 另一个集中式时序库，用于与 Grafana 打通。
4. Azure Monitor（Log Analytics Workspace）中使用 Kusto 查询（KQL）进行报表、仪表板、告警。
5. 可选：Azure Dashboard 或 Workbook / Grafana（Azure Managed Grafana）展示。

### 3.2 ASCII 架构图
```
+----------------------+          +--------------------------+
|  Azure N-Series VM   |          |   Azure Monitor / LA     |
| (T4 GPU, Linux)      |          |  (Log Analytics Workspace)|
|----------------------|          |--------------------------|
|  nvidia-smi / DCGM   |  metrics |  Ingest via HTTP /       |
|      (GPU stats)     +--------->|  Azure Monitor output    |
|  Telegraf Agent      |          |  Kusto (KQL) queries      |
|   inputs.exec        |          |  Alerts / Workbooks       |
+----------+-----------+          +------------+-------------+
           | (optional)                           ^
           v                                       |
     +-----------+   metrics   +------------------+--------+
     | InfluxDB  |<------------+  Other Outputs (EventHub) |
     +-----------+             +---------------------------+
```

## 4. 配置指南

### 4.1 前置条件
- 已创建 Azure N 系列 GPU VM（含 T4，如 Standard_NC4as_T4_v3 / NC8as_T4_v3 等），操作系统推荐 Ubuntu 20.04/22.04。
- VM 已安装最新 NVIDIA 驱动：
  - 验证：`nvidia-smi` 正常输出且列出 GPU 型号 T4。
- 已有或即将创建 Log Analytics Workspace（Global 与 China 区域在控制台路径相同，域名差异自动处理）。
- 拥有工作区的 Workspace ID 与 Primary / Secondary Key（在 Azure 门户 -> Log Analytics 工作区 -> 代理数据 -> 共享密钥）。
- 网络：VM 能访问 Azure Monitor 数据收集端点：
  - Global: `https://<workspaceId>.ods.opinsights.azure.com` / `https://<workspaceId>.oms.opinsights.azure.com` 等
  - China: `https://<workspaceId>.ods.opinsights.azure.cn` / `...oms.opinsights.azure.cn`

### 4.2 安装 Telegraf
示例（Ubuntu）：
```
wget -qO- https://repos.influxdata.com/influxdata-archive_compat.key | sudo gpg --dearmor -o /usr/share/keyrings/influxdata-archive-keyring.gpg
. /etc/os-release
echo "deb [signed-by=/usr/share/keyrings/influxdata-archive-keyring.gpg] https://repos.influxdata.com/debian stable main" | sudo tee /etc/apt/sources.list.d/influxdata.list
sudo apt-get update && sudo apt-get install -y telegraf
```
安装完成后：
```
which telegraf
telegraf --version
```

### 4.3 采集 GPU 指标方式选择
| 方式 | 适用性 | 优点 | 缺点 |
|------|--------|------|------|
| inputs.exec + nvidia-smi | 快速入门 | 简单、无额外守护进程 | 指标集合有限，不含细分 SM 利用率等高级项 |
| DCGM + exporter + inputs.prometheus | 深度监控 | 指标丰富（SM、Clock、Retired Pages） | 组件多、维护复杂 |
| inputs.nvidia_smi (若版本支持) | 中等 | 内置解析 | 需最新 Telegraf 版本，有字段命名固定 |

本指南采用最通用的 `inputs.exec + nvidia-smi` 模式（兼容性最好）。

### 4.4 构造 nvidia-smi 查询
示例命令（去单位、无表头）：
```
nvidia-smi --query-gpu=index,name,uuid,temperature.gpu,utilization.gpu,utilization.memory,memory.total,memory.used,power.draw,power.limit,clocks.sm,clocks.gr,clocks.mem,clocks.video --format=csv,noheader,nounits
```
输出示例（单 GPU）：
```
0, Tesla T4, GPU-aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee, 55, 72, 40, 15109, 6243, 56.84, 70.00, 1590, 1590, 5001, 1320
```
我们将在 `inputs.exec` 中解析这一行并映射字段。

### 4.5 Telegraf 配置示例
创建独立配置片段 `/etc/telegraf/telegraf.d/gpu_nvidia.conf`：
```
[[inputs.exec]]
  commands = ["/usr/bin/nvidia-smi --query-gpu=index,name,uuid,temperature.gpu,utilization.gpu,utilization.memory,memory.total,memory.used,power.draw,power.limit,clocks.sm,clocks.gr,clocks.mem,clocks.video --format=csv,noheader,nounits"]
  timeout = "5s"
  data_format = "csv"
  csv_column_names = ["index","name","uuid","temp_gpu_c","util_gpu_pct","util_mem_pct","mem_total_mb","mem_used_mb","power_draw_w","power_limit_w","clock_sm_mhz","clock_gr_mhz","clock_mem_mhz","clock_video_mhz"]
  csv_tag_columns = ["index","name","uuid"]
  name_override = "nvidia_gpu"
  interval = "10s"
```

（可选）将显存使用百分比派生：
```
[[processors.converter]]
  [processors.converter.fields]
    float = ["mem_total_mb", "mem_used_mb"]

[[processors.starlark]]
  namepass = ["nvidia_gpu"]
  source = '''
load("@telegraf//starlark", "metric")

def apply(metric):
  try:
    used = float(metric.fields.get("mem_used_mb", 0))
    total = float(metric.fields.get("mem_total_mb", 0))
    if total > 0:
      metric.fields["mem_used_pct_calc"] = used / total * 100.0
  except:
    pass
  return metric
'''
```

### 4.6 输出到 Azure Monitor (Log Analytics) 方式
两种常见路径：
1. Azure Monitor Output 插件（若使用官方/社区扩展）
2. HTTP Data Collector API：使用 `outputs.http` 手工 POST。此处给出通用方案（HTTP Data Collector），适用于 Global 与 China。

#### 4.6.1 使用 HTTP Data Collector
创建环境变量或在 systemd unit 中注入：
```
export LA_WORKSPACE_ID="<your-workspace-id>"
export LA_SHARED_KEY="<primary-or-secondary-key>"
```
计算签名需要脚本；为简化，可使用一个外部包装脚本（shell 或 python）接受 JSON 输入后发送。为了降低复杂度，我们建议：
- 先输出到本地文件或 Influx，再使用 fluent-bit / logstash 转发。
- 或使用社区现成 plugin。如果必须直连，可编写 `outputs.exec`。

为便捷起见，这里示例使用 InfluxDB line 协议转储到文件 + Azure Monitor Custom Logs（通过 Azure Monitor Agent/旧 OMS Agent 收集）。此方案最简单但多一跳。

#### 4.6.2 更直接：利用 `outputs.file` + AMA 自定义收集
1. 配置 Telegraf：
```
[[outputs.file]]
  files = ["/var/log/telegraf/gpu_metrics.out"]
  influx_sort_fields = true
```
2. 在 VM 上安装 Azure Monitor Agent (AMA)，并在数据收集规则 (Data Collection Rule, DCR) 中：
   - 源类型：`Linux Syslog` 不适合，需使用“自定义文本日志”。
   - 指定路径 `/var/log/telegraf/gpu_metrics.out`。
   - 解析：使用正则或 Kusto ingestion-time parsing 将 Influx line 拆分。

3. 在 DCR 中将解析后的字段写入自定义表（例如 `GpuMetrics_CL`）。

（注意：此路线需要对 DCR 自定义解析；若团队可投入脚本签名工作，建议直接 HTTP Data Collector）

#### 4.6.3 直接通过 HTTP (示例脚本)
创建脚本 `/usr/local/bin/post_gpu_metrics.sh`：
```
#!/usr/bin/env bash
set -euo pipefail
WS_ID="${LA_WORKSPACE_ID}"   # 预先 export
WS_KEY="${LA_SHARED_KEY}"    # 预先 export
LOG_TYPE="GpuMetrics"
API_VERSION="2016-04-01"
RESOURCE="/api/logs"
CONTENT_TYPE="application/json"
BODY_FILE=$(mktemp)

# 将 stdin 的 Influx 行转成简化 JSON 数组（示例，仅处理单行或多行分割）
# 解析格式: measurement,tagk=tagv fieldk=fieldv[,field2=..] timestamp
# 这里只演示概念性转换，生产建议用更健壮的解析（jq / awk 正则 / telegraf json 输出）。

convert_line(){
  line="$1"
  meas_tags=${line%% *}
  fields_ts=${line#* }
  fields_part=${fields_ts%% *}
  ts=${fields_ts#* }
  # tags
  meas=${meas_tags%%,*}
  tag_string=${meas_tags#*,}
  IFS=',' read -ra tag_pairs <<< "$tag_string"
  tags_json=""
  for kv in "${tag_pairs[@]}"; do
    k=${kv%%=*}; v=${kv#*=}
    [ -n "$tags_json" ] && tags_json+=" ,"
    tags_json+="\"$k\":\"$v\""
  done
  # fields
  IFS=',' read -ra field_pairs <<< "$fields_part"
  fields_json=""
  for kv in "${field_pairs[@]}"; do
     k=${kv%%=*}; v=${kv#*=}
     v=${v%%i} # remove trailing i if integer
     [ -n "$fields_json" ] && fields_json+=" ,"
     if [[ $v =~ ^[0-9.]+$ ]]; then
        fields_json+="\"$k\":$v"
     else
        fields_json+="\"$k\":\"$v\""
     fi
  done
  echo "{\"Measurement\":\"$meas\", $tags_json , $fields_json , \"TimestampNs\":\"$ts\"}" >> "$BODY_FILE"
}

# Read stdin lines
while IFS= read -r l; do
  [ -z "$l" ] && continue
  convert_line "$l"
done

BODY_JSON="["$(paste -sd, "$BODY_FILE")"]"
CONTENT_LENGTH=$(echo -n "$BODY_JSON" | wc -c | tr -d ' ')
RFC1123_DATE=$(LC_ALL=C TZ=GMT date "+%a, %d %b %Y %H:%M:%S GMT")
STRING_TO_SIGN="POST\n$CONTENT_LENGTH\n$CONTENT_TYPE\nx-ms-date:$RFC1123_DATE\n$RESOURCE"
SIGNATURE=$(echo -n "$STRING_TO_SIGN" | openssl sha256 -binary -hmac $(echo -n $WS_KEY | base64 -d) | base64)
AUTH="SharedKey $WS_ID:$SIGNATURE"
DOMAIN_SUFFIX="opinsights.azure.com"
if [[ ${AZURE_CLOUD:-Global} == "China" ]]; then
  DOMAIN_SUFFIX="opinsights.azure.cn"
fi
ENDPOINT="https://$WS_ID.ods.$DOMAIN_SUFFIX$RESOURCE?api-version=$API_VERSION"

curl -sS -X POST -H "Content-Type: $CONTENT_TYPE" -H "Log-Type: $LOG_TYPE" -H "x-ms-date: $RFC1123_DATE" -H "Authorization: $AUTH" \
     -d "$BODY_JSON" "$ENDPOINT"
```

Telegraf 输出引用脚本：
```
[[outputs.exec]]
  command = ["/usr/local/bin/post_gpu_metrics.sh"]
  data_format = "influx"  # 接收来自 processor / input 的 line 协议
  timeout = "10s"
  namepass = ["nvidia_gpu"]
```
安全提示：
- 共享密钥放在受限权限文件 `/etc/telegraf/secrets` 并在 systemd unit 中 `EnvironmentFile=` 引入。
- 或使用 Key Vault + 托管身份：若未来 Azure Monitor 支持 MSI 直连则替换方案。

### 4.7 systemd 单元（可选）
检查 `/lib/systemd/system/telegraf.service`，如需自定义：
```
[Service]
EnvironmentFile=-/etc/telegraf/secrets
```
`/etc/telegraf/secrets`：
```
LA_WORKSPACE_ID=xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
LA_SHARED_KEY=xxxxxxxxxxxxxxxxxxxxxxxx
AZURE_CLOUD=Global   # 或 China
```
权限：`chmod 600 /etc/telegraf/secrets`。

重启：
```
sudo systemctl daemon-reload
sudo systemctl enable --now telegraf
sudo systemctl status telegraf -n 50
```

### 4.8 Global 与 China 区差异总结
| 项目 | Global | China (21V) |
|------|--------|-------------|
| Log Analytics 端点域 | `*.opinsights.azure.com` | `*.opinsights.azure.cn` |
| Azure Portal | `portal.azure.com` | `portal.azure.cn` |
| 管理 API Base | `management.azure.com` | `management.chinacloudapi.cn` |
| Grafana 托管 | Managed Grafana (全局) | 现阶段请参考区域可用性 | 
| 时间同步建议 | NTP 公共源 | 使用中国大陆可达 NTP (如 ntp.aliyun.com) |

### 4.9 Kusto (KQL) 示例查询
假设自定义表名：`GpuMetrics_CL`，字段：`Measurement_s`, `index_s`, `util_gpu_pct_d`, `mem_used_mb_d`, `mem_total_mb_d`, `mem_used_pct_calc_d`, `TimeGenerated`。

1. 近 1 小时 GPU 利用率平均：
```
GpuMetrics_CL
| where TimeGenerated > ago(1h)
| summarize AvgGpuUtil = avg(util_gpu_pct_d) by bin(TimeGenerated, 5m), index_s
| render timechart
```
2. 显存使用率 Top N：
```
GpuMetrics_CL
| where TimeGenerated > ago(30m)
| extend MemUsedPct = iff(isnull(mem_used_pct_calc_d), mem_used_mb_d*100.0/mem_total_mb_d, mem_used_pct_calc_d)
| summarize MaxMemPct = max(MemUsedPct) by index_s
| top 5 by MaxMemPct desc
```
3. 温度与功耗关联：
```
GpuMetrics_CL
| where TimeGenerated > ago(2h)
| project TimeGenerated, index_s, temp_gpu_c_d, power_draw_w_d
| render timechart
```
4. 告警基础（过去 10 分钟平均 GPU 利用率 < 10% 且显存使用 > 70%）：
```
GpuMetrics_CL
| where TimeGenerated > ago(10m)
| extend MemUsedPct = iff(isnull(mem_used_pct_calc_d), mem_used_mb_d*100.0/mem_total_mb_d, mem_used_pct_calc_d)
| summarize AvgGpu=avg(util_gpu_pct_d), AvgMem=avg(MemUsedPct) by index_s
| where AvgGpu < 10 and AvgMem > 70
```

### 4.10 验证步骤
1. 本地验证 `nvidia-smi` 正常：
```
nvidia-smi -L
```
2. 手动运行一次 Telegraf 测试：
```
telegraf --config /etc/telegraf/telegraf.conf --test --input-filter exec | grep nvidia_gpu
```
3. 检查日志：`journalctl -u telegraf -n 100 --no-pager`。
4. 若使用 HTTP Data Collector：
   - 确认脚本返回 HTTP 200。
   - 若 403，检查签名、时间偏差（<15 分钟）。
5. 在 Log Analytics：
```
GpuMetrics_CL | take 5
```
6. 构建 Workbook：
   - 新建 -> 添加查询 -> 选择图表类型（折线/热力）。
7. 创建告警规则：
   - KQL 结果 > 0 触发。

### 4.11 常见问题 (FAQ)
| 问题 | 可能原因 | 处理建议 |
|------|----------|----------|
| 无数据写入 LA | 签名错误 / 时间漂移 / Key 错误 | 校准系统时间 (chrony)，重新生成签名逻辑，检查 Key |
| GPU 指标为空或 -1 | 驱动未加载 / 权限 | 重装驱动，确认 `nvidia-modprobe`，使用 root 运行或加入 video 组 |
| 温度/功耗缺失 | nvidia-smi 查询字段不支持 | 检查驱动版本，去掉不支持字段重新测试 |
| 多 GPU 只显示一行 | 查询命令无问题但解析异常 | 检查 `csv_column_names` 与实际字段数量是否一致 |
| 延迟高 | 间隔太短 / 网络抖动 | 调整 `interval` >= 10s；批量发送；压缩 | 
| China 区域 404 | 使用了 `.azure.com` 域名 | 切换为 `.azure.cn` 并设置环境变量 `AZURE_CLOUD=China` |

## 5. 参考与致谢
- Microsoft Tech Community 原文（思路参考）：https://techcommunity.microsoft.com/blog/azurehighperformancecomputingblog/comprehensive-nvidia-gpu-monitoring-for-azure-n-series-vms-using-telegraf-with-a/4257402
- Telegraf 官方文档：https://github.com/influxdata/telegraf
- Azure Monitor / Log Analytics 自定义日志 / Data Collector API 文档
- NVIDIA System Management Interface (nvidia-smi) 文档

## 6. 后续扩展建议
- 使用 DCGM Exporter 结合 `inputs.prometheus` 获取更完整数据集。
- 将指标同步到 Managed Grafana（或自建 Grafana）制作 GPU 资源使用看板。
- 引入告警：GPU 利用率低 + 显存高 => 可能内存碎片或模型驻留等待；功耗接近上限 + 温度高 => 预防热降频。
- 容器化部署：以 sidecar 形式注入到 GPU 工作负载节点。
- 安全与合规：使用 MSI + Key Vault（未来如 Azure Monitor 提供更安全的采集凭据接口）。

---
**完成标记**：至此你已经使用 Telegraf 在 Azure（Global / China）采集 T4 GPU 核心指标并写入 Azure Monitor，可进行可视化与告警。

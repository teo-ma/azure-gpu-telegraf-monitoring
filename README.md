# Azure NVIDIA GPU (T4) 监控 - 基于 Telegraf


---
## 目录
- [Azure NVIDIA GPU (T4) 监控 - 基于 Telegraf](#azure-nvidia-gpu-t4-监控---基于-telegraf)
  - [目录](#目录)
  - [1. 为什么需要第三方开源组件监控 Azure GPU？](#1-为什么需要第三方开源组件监控-azure-gpu)
  - [2. 什么是 Telegraf？](#2-什么是-telegraf)
  - [3. 方案架构概览](#3-方案架构概览)
    - [3.1 架构说明](#31-架构说明)
    - [3.2 ASCII 架构图](#32-ascii-架构图)
  - [4. 配置指南](#4-配置指南)
    - [4.1 前置条件](#41-前置条件)
    - [4.2 安装 Telegraf](#42-安装-telegraf)
    - [4.3 采集 GPU 指标方式选择](#43-采集-gpu-指标方式选择)
    - [4.4 构造 nvidia-smi 查询](#44-构造-nvidia-smi-查询)
    - [4.5 Telegraf 配置示例](#45-telegraf-配置示例)
    - [4.6 输出到 Azure Monitor (Log Analytics) 方式](#46-输出到-azure-monitor-log-analytics-方式)
      - [4.6.1 HTTP Data Collector 环境变量](#461-http-data-collector-环境变量)
      - [4.6.2 `outputs.file` + AMA 自定义日志](#462-outputsfile--ama-自定义日志)
      - [4.6.3 直接 HTTP 上传脚本 `/usr/local/bin/post_gpu_metrics.sh`](#463-直接-http-上传脚本-usrlocalbinpost_gpu_metricssh)
    - [4.7 systemd 单元（可选）](#47-systemd-单元可选)
    - [4.8 Global 与 China 区差异总结](#48-global-与-china-区差异总结)
    - [4.9 Kusto (KQL) 示例](#49-kusto-kql-示例)
    - [4.10 验证步骤](#410-验证步骤)
    - [4.11 常见问题 (FAQ)](#411-常见问题-faq)
  - [5. 参考与致谢](#5-参考与致谢)
  - [6. 后续扩展建议](#6-后续扩展建议)

---
## 1. 为什么需要第三方开源组件监控 Azure GPU？
### 背景：开源模型推动 AI 民主化
近年来，开源大语言模型（如 LLaMA、Mistral、Qwen 等）与推理框架（如 vLLM、TensorRT-LLM、Transformers）的能力快速提升，大大降低了客户使用 AI 的门槛。企业和开发者无需专业的 AI 专家或机器学习工程师，即可在 Azure N 系列虚拟机上部署和管理高性能的 AI 模型推理平台。这种普及化趋势使得 GPU 推理监控变得更加重要且亟需简化。

### 统一监控体验的重要性
理想的监控方案应提供云服务组件的统一监控体验，将 CPU、GPU、内存、存储、网络等指标集成到同一平台。Azure Monitor 作为 Azure 原生监控服务，为客户提供了这种统一体验。然而，**默认情况下，Azure Monitor 无法直接监控 GPU 的关键指标**（如利用率、显存占用、温度、功耗、时钟频率等），这些细粒度指标只能通过客体 OS 内的 NVIDIA 驱动（nvidia-smi / DCGM）获取。

### 解决方案：第三方开源组件集成
本文提供的解决方案通过轻量级第三方开源监控组件（Telegraf）监控 Azure 上的 NVIDIA GPU，并将监控数据无缝集成到 Azure Monitor，实现：

**技术优势：**
- **即插即用**：单一二进制 + 插件配置，无需复杂编程或专业运维团队。
- **指标全面**：抓取 GPU 核心利用率、显存使用、显存总量、计算模式、功耗、温度、风扇转速、进程级显存占用等。
- **格式标准化**：统一转换为 Influx Line Protocol，输出到 Azure Monitor（Log Analytics / Metrics / Event Hub / Storage 等）。
- **统一管理**：同一代理同时收集 CPU、内存、磁盘、网络、高级系统指标，降低运维复杂度。
- **多云一致性**：跨 Azure Global 与 China、甚至本地或其他云保持统一监控形态。

**针对 T4（NVIDIA Turing Tensor Core）的典型监控需求：**
- **推理性能**：GPU 利用率波动是否符合模型推理预期？
- **资源瓶颈**：显存占用是否接近 16GB 上限，影响并发推理？
- **热管理**：温度和功耗是否接近限制导致性能降频？
- **多租户场景**：多进程或多模型部署是否发生资源争用？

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
```
wget -qO- https://repos.influxdata.com/influxdata-archive_compat.key | sudo gpg --dearmor -o /usr/share/keyrings/influxdata-archive-keyring.gpg
. /etc/os-release
echo "deb [signed-by=/usr/share/keyrings/influxdata-archive-keyring.gpg] https://repos.influxdata.com/debian stable main" | sudo tee /etc/apt/sources.list.d/influxdata.list
sudo apt-get update && sudo apt-get install -y telegraf
which telegraf
telegraf --version
```

### 4.3 采集 GPU 指标方式选择
| 方式 | 适用性 | 优点 | 缺点 |
|------|--------|------|------|
| inputs.exec + nvidia-smi | 快速入门 | 简单、无额外守护进程 | 指标集合有限，不含细分 SM 利用率等高级项 |
| DCGM + exporter + inputs.prometheus | 深度监控 | 指标丰富（SM、Clock、Retired Pages） | 组件多、维护复杂 |
| inputs.nvidia_smi (若版本支持) | 中等 | 内置解析 | 需最新 Telegraf 版本，有字段命名固定 |

本指南采用最通用的 `inputs.exec + nvidia-smi` 模式。

### 4.4 构造 nvidia-smi 查询
```
nvidia-smi --query-gpu=index,name,uuid,temperature.gpu,utilization.gpu,utilization.memory,memory.total,memory.used,power.draw,power.limit,clocks.sm,clocks.gr,clocks.mem,clocks.video --format=csv,noheader,nounits
```
示例输出：
```
0, Tesla T4, GPU-aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee, 55, 72, 40, 15109, 6243, 56.84, 70.00, 1590, 1590, 5001, 1320
```

### 4.5 Telegraf 配置示例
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
可选派生字段：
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
两路径：
1. Azure Monitor Output 插件（若存在）
2. HTTP Data Collector API (通用)

#### 4.6.1 HTTP Data Collector 环境变量
```
export LA_WORKSPACE_ID="<your-workspace-id>"
export LA_SHARED_KEY="<primary-or-secondary-key>"
```
如想减少难度，可先写文件再由 AMA/DCR 采集。

#### 4.6.2 `outputs.file` + AMA 自定义日志
```
[[outputs.file]]
  files = ["/var/log/telegraf/gpu_metrics.out"]
  influx_sort_fields = true
```
然后用数据收集规则把该路径解析进 `GpuMetrics_CL`。

#### 4.6.3 直接 HTTP 上传脚本 `/usr/local/bin/post_gpu_metrics.sh`
(节选要点——详见原 `docs` 文件)：
```
#!/usr/bin/env bash
# ... 读取 Influx 行 -> JSON -> 计算签名 -> curl POST 到 https://<workspace>.ods.opinsights.azure.(com|cn)
```
Telegraf 输出：
```
[[outputs.exec]]
  command = ["/usr/local/bin/post_gpu_metrics.sh"]
  data_format = "influx"
  timeout = "10s"
  namepass = ["nvidia_gpu"]
```
安全：密钥放置 `/etc/telegraf/secrets`，`chmod 600`。

### 4.7 systemd 单元（可选）
```
[Service]
EnvironmentFile=-/etc/telegraf/secrets
```
`/etc/telegraf/secrets`：
```
LA_WORKSPACE_ID=xxxx
LA_SHARED_KEY=xxxx
AZURE_CLOUD=Global   # 或 China
```
重启：
```
sudo systemctl daemon-reload
sudo systemctl enable --now telegraf
sudo systemctl status telegraf -n 50
```

### 4.8 Global 与 China 区差异总结
| 项目 | Global | China (21V) |
|------|--------|-------------|
| Log Analytics 域 | `*.opinsights.azure.com` | `*.opinsights.azure.cn` |
| Portal | portal.azure.com | portal.azure.cn |
| 管理 API | management.azure.com | management.chinacloudapi.cn |
| Grafana 托管 | 可用 | 需查区域支持 |
| 时间同步 | 公共 NTP | 国内可达 NTP |

### 4.9 Kusto (KQL) 示例
```
GpuMetrics_CL
| where TimeGenerated > ago(1h)
| summarize AvgGpuUtil = avg(util_gpu_pct_d) by bin(TimeGenerated, 5m), index_s
| render timechart
```
```
GpuMetrics_CL
| where TimeGenerated > ago(30m)
| extend MemUsedPct = iff(isnull(mem_used_pct_calc_d), mem_used_mb_d*100.0/mem_total_mb_d, mem_used_pct_calc_d)
| summarize MaxMemPct = max(MemUsedPct) by index_s
| top 5 by MaxMemPct desc
```

### 4.10 验证步骤
```
nvidia-smi -L
telegraf --config /etc/telegraf/telegraf.conf --test --input-filter exec | grep nvidia_gpu
journalctl -u telegraf -n 100 --no-pager
```
Log Analytics:
```
GpuMetrics_CL | take 5
```

### 4.11 常见问题 (FAQ)
| 问题 | 原因 | 处理 |
|------|------|------|
| 无数据 | 签名/时间偏差 | 校准 NTP, 校验签名 | 
| 指标 -1 | 驱动未加载 | 重装驱动/权限 | 
| 温度缺失 | 字段不支持 | 去掉该字段 | 
| 只一行 | CSV 列不匹配 | 对齐 `csv_column_names` | 
| 延迟高 | 间隔太短 | interval>=10s | 
| 404 (China) | 域名错误 | 使用 `.azure.cn` |

## 5. 参考与致谢
- Microsoft Tech Community 原文：https://techcommunity.microsoft.com/blog/azurehighperformancecomputingblog/comprehensive-nvidia-gpu-monitoring-for-azure-n-series-vms-using-telegraf-with-a/4257402
- Telegraf：https://github.com/influxdata/telegraf
- Azure Monitor / Log Analytics / Data Collector API
- NVIDIA nvidia-smi 文档

## 6. 后续扩展建议
- DCGM Exporter + Prometheus 指标。
- Managed Grafana Dashboard JSON 模板。
- 告警（低 GPU 高显存 / 高温高功耗 / 显存碎片）。
- 容器化（DaemonSet / sidecar）。
- Key Vault + 托管身份（待官方更优集成）。

---
**完成标记**：已将完整指南直接整合进 README；原 `docs/azure-gpu-telegraf-monitoring.md` 仍然保留以便引用或差异对比。

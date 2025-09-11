# Nvidia GPU Monitoring Using Telegraf with Azure Monitor


---
## 目录
- [Nvidia GPU Monitoring Using Telegraf with Azure Monitor](#nvidia-gpu-monitoring-using-telegraf-with-azure-monitor)
  - [目录](#目录)
  - [1. 为什么需要第三方开源组件监控 Azure GPU？](#1-为什么需要第三方开源组件监控-azure-gpu)
    - [背景：开源模型推动 AI 民主化](#背景开源模型推动-ai-民主化)
    - [统一监控体验的重要性](#统一监控体验的重要性)
    - [解决方案：第三方开源组件集成](#解决方案第三方开源组件集成)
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
### 4.1 前置条件与环境准备
#### 4.1.1 Azure VM 创建
- 已创建 Azure N 系列 GPU VM（含 T4，如 Standard_NC4as_T4_v3 / NC8as_T4_v3 等）
- 操作系统推荐：Ubuntu 20.04/22.04 LTS
- 确保 VM 具有足够权限访问 Azure Monitor

#### 4.1.2 安装 NVIDIA 驱动和 CUDA Toolkit
**验证是否已安装：**
```bash
nvidia-smi          # 检查驱动状态
nvcc --version      # 检查 CUDA 版本
```

**一键安装脚本（Ubuntu）：**
```bash
#!/bin/bash
# 保存为 install_cuda.sh
CUDA_VERSION="12.0"
DRIVER_VERSION="525"

echo "=== 更新系统 ==="
sudo apt-get update && sudo apt-get upgrade -y

echo "=== 安装依赖 ==="
sudo apt-get install build-essential dkms wget -y

echo "=== 安装 NVIDIA 驱动 ==="
sudo apt-get install -y nvidia-driver-${DRIVER_VERSION}

echo "=== 重启提示 ==="
echo "驱动安装完成，需要重启 VM 才能生效"
echo "重启后运行：./install_cuda.sh continue"
if [ "$1" != "continue" ]; then
    exit 0
fi

echo "=== 下载并安装 CUDA Toolkit ==="
wget https://developer.download.nvidia.com/compute/cuda/${CUDA_VERSION}.0/local_installers/cuda_${CUDA_VERSION}.0_525.60.13_linux.run
chmod +x cuda_${CUDA_VERSION}.0_525.60.13_linux.run
sudo ./cuda_${CUDA_VERSION}.0_525.60.13_linux.run --silent --toolkit

echo "=== 配置环境变量 ==="
echo 'export PATH=/usr/local/cuda/bin:$PATH' | sudo tee -a /etc/profile
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' | sudo tee -a /etc/profile
source /etc/profile

echo "=== 验证安装 ==="
nvidia-smi
nvcc --version
echo "✅ 安装完成！"
```

**执行安装：**
```bash
# 创建并运行脚本
nano install_cuda.sh
chmod +x install_cuda.sh
./install_cuda.sh

# 重启后继续安装 CUDA
sudo reboot
# 重启后
./install_cuda.sh continue
```

#### 4.1.3 启用 VM 托管标识（推荐）
```bash
# 使用 Azure CLI 启用托管标识
az vm identity assign \
  --resource-group <your-resource-group> \
  --name <your-vm-name>

# 分配监控指标发布者角色
PRINCIPAL_ID=$(az vm show --resource-group <your-rg> --name <your-vm> --query identity.principalId -o tsv)
az role assignment create \
  --assignee $PRINCIPAL_ID \
  --role "Monitoring Metrics Publisher" \
  --scope /subscriptions/$(az account show --query id -o tsv)
```

#### 4.1.4 网络与访问验证
确保 VM 能访问 Azure Monitor 端点：
- Global: `https://<region>.monitoring.azure.com`
- China: `https://<region>.monitoring.azure.cn`

### 4.2 安装 Telegraf
**推荐方式：直接下载 DEB 包**
```bash
# 进入临时目录
cd /tmp

# 下载最新稳定版 Telegraf
wget https://dl.influxdata.com/telegraf/releases/telegraf_1.31.3-1_amd64.deb

# 安装
sudo dpkg -i telegraf_1.31.3-1_amd64.deb

# 修复依赖（如果需要）
sudo apt --fix-broken install -y

# 验证安装
telegraf --version
which telegraf

# 检查可用插件
telegraf --output-filter azure_monitor config
```

**备用方式：APT 仓库安装**
```bash
wget -qO- https://repos.influxdata.com/influxdata-archive_compat.key | sudo gpg --dearmor -o /usr/share/keyrings/influxdata-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/influxdata-archive-keyring.gpg] https://repos.influxdata.com/debian stable main" | sudo tee /etc/apt/sources.list.d/influxdata.list
sudo apt-get update && sudo apt-get install -y telegraf
```

### 4.3 GPU 指标采集配置
#### 4.3.1 采集方式对比
| 方式 | 适用性 | 优点 | 缺点 |
|------|--------|------|------|
| **inputs.nvidia_smi** | **推荐** | 内置插件、配置简单、性能稳定 | 需 Telegraf 1.18+ |
| inputs.exec + nvidia-smi | 通用兼容 | 兼容老版本、灵活定制 | 需解析 CSV、性能略低 |
| DCGM + inputs.prometheus | 高级监控 | 指标最丰富、企业级特性 | 配置复杂、资源消耗高 |

#### 4.3.2 获取VM元数据信息
```bash
# 获取 VM 信息（用于后续配置）
RESOURCE_GROUP=$(curl -s -H Metadata:true --noproxy "*" "http://169.254.169.254/metadata/instance?api-version=2021-02-01" | python3 -c "import sys, json; print(json.load(sys.stdin)['compute']['resourceGroupName'])")
SUBSCRIPTION_ID=$(curl -s -H Metadata:true --noproxy "*" "http://169.254.169.254/metadata/instance?api-version=2021-02-01" | python3 -c "import sys, json; print(json.load(sys.stdin)['compute']['subscriptionId'])")
VM_NAME=$(curl -s -H Metadata:true --noproxy "*" "http://169.254.169.254/metadata/instance?api-version=2021-02-01" | python3 -c "import sys, json; print(json.load(sys.stdin)['compute']['name'])")

echo "Resource Group: $RESOURCE_GROUP"
echo "Subscription ID: $SUBSCRIPTION_ID"  
echo "VM Name: $VM_NAME"
```

#### 4.3.3 测试 GPU 访问
```bash
# 验证 nvidia-smi 可用性
nvidia-smi
nvidia-smi --query-gpu=index,name,uuid,temperature.gpu,utilization.gpu,utilization.memory,memory.total,memory.used,power.draw,power.limit --format=csv,noheader,nounits

# 示例输出：
# 0, Tesla T4, GPU-aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee, 55, 72, 40, 15109, 6243, 56.84, 70.00
```

### 4.4 Telegraf 完整配置
#### 4.4.1 主配置文件
创建 `/etc/telegraf/telegraf.conf`：
```bash
sudo tee /etc/telegraf/telegraf.conf > /dev/null <<EOF
# Telegraf Configuration for Azure GPU Monitoring
[global_tags]
  vm_name = "$VM_NAME"
  resource_group = "$RESOURCE_GROUP"

[agent]
  interval = "30s"
  round_interval = true
  metric_batch_size = 1000
  metric_buffer_limit = 10000
  collection_jitter = "0s"
  flush_interval = "30s"
  flush_jitter = "0s"
  precision = ""
  debug = false
  quiet = false
  logfile = "/var/log/telegraf/telegraf.log"
  hostname = ""
  omit_hostname = false

# NVIDIA GPU 监控 (推荐方式)
[[inputs.nvidia_smi]]
  bin_path = "/usr/bin/nvidia-smi"
  timeout = "10s"

# 系统性能指标
[[inputs.cpu]]
  percpu = true
  totalcpu = true
  collect_cpu_time = false
  report_active = false

[[inputs.disk]]
  ignore_fs = ["tmpfs", "devtmpfs", "devfs", "iso9660", "overlay", "aufs", "squashfs"]

[[inputs.diskio]]

[[inputs.mem]]

[[inputs.system]]

# Azure Monitor 输出
[[outputs.azure_monitor]]
  resource_id = "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.Compute/virtualMachines/$VM_NAME"
  namespace_prefix = "Telegraf/"
  timeout = "20s"

# 本地文件输出（调试用）
[[outputs.file]]
  files = ["/var/log/telegraf/metrics.out"]
  rotation_interval = "24h"
  rotation_max_archives = 5
  data_format = "json"
EOF
```

#### 4.4.2 环境变量配置
```bash
# 设置 systemd 环境变量
sudo mkdir -p /etc/systemd/system/telegraf.service.d/
sudo tee /etc/systemd/system/telegraf.service.d/override.conf > /dev/null <<'EOF'
[Service]
Environment="DBUS_SESSION_BUS_ADDRESS=/dev/null"
Environment="AZURE_RESOURCE_ID=auto"
EOF

# 重新加载 systemd
sudo systemctl daemon-reload
```

#### 4.4.3 日志目录准备
```bash
# 创建日志目录
sudo mkdir -p /var/log/telegraf
sudo chown telegraf:telegraf /var/log/telegraf
sudo chmod 755 /var/log/telegraf
```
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

### 4.5 启动和验证
#### 4.5.1 配置测试
```bash
# 设置环境变量并测试配置
export DBUS_SESSION_BUS_ADDRESS=/dev/null
sudo -E telegraf --config /etc/telegraf/telegraf.conf --test --input-filter nvidia_smi

# 测试特定输入插件
sudo -E telegraf --config /etc/telegraf/telegraf.conf --input-filter nvidia_smi --output-filter file --test --once
```

#### 4.5.2 启动服务
```bash
# 启动并启用 Telegraf 服务
sudo systemctl enable telegraf
sudo systemctl restart telegraf

# 检查服务状态
sudo systemctl status telegraf

# 实时查看日志
sudo journalctl -u telegraf -f

# 查看最近日志
sudo journalctl -u telegraf -n 100 --no-pager
```

#### 4.5.3 验证数据收集
```bash
# 1. 检查本地指标输出文件
sudo tail -f /var/log/telegraf/metrics.out

# 2. 验证 GPU 指标格式
sudo cat /var/log/telegraf/metrics.out | grep nvidia | head -5

# 3. 检查托管标识令牌（如已配置）
curl -H Metadata:true --noproxy "*" \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://monitoring.azure.com/"
```

#### 4.5.4 GPU 负载测试
```bash
# 安装 GPU 压力测试工具
git clone https://github.com/wilicc/gpu-burn
cd gpu-burn
make

# 运行 10 秒负载测试
./gpu_burn 10

# 或使用 nvidia-smi 持续监控
nvidia-smi dmon -s pucvmet -c 10

# 在测试期间检查 Telegraf 指标
sudo tail -f /var/log/telegraf/metrics.out | grep -E "(utilization_gpu|memory_used)"
```

### 4.6 Azure Monitor 集成验证
#### 4.6.1 在 Azure 门户检查指标
1. 登录 Azure 门户
2. 导航到您的 VM
3. 选择"指标"(Metrics)  
4. 在指标命名空间中查找"Telegraf/"前缀的自定义指标
5. 选择GPU相关指标进行可视化

#### 4.6.2 常用 KQL 查询验证
在 Log Analytics 中执行以下查询：
```kql
// 检查是否有数据写入
AzureMetrics 
| where TimeGenerated > ago(1h)
| where MetricName startswith "Telegraf"
| take 10

// GPU 利用率趋势
AzureMetrics
| where TimeGenerated > ago(2h)
| where MetricName == "Telegraf/nvidia_smi_utilization_gpu"
| render timechart
```

### 4.7 故障排除指南
#### 4.7.1 常见问题诊断表
| 症状 | 可能原因 | 诊断命令 | 解决方案 |
|------|----------|----------|----------|
| **服务无法启动** | 配置文件语法错误 | `telegraf --config /etc/telegraf/telegraf.conf --test` | 检查配置语法，修复错误 |
| **GPU 指标为空** | nvidia-smi 访问权限 | `sudo nvidia-smi` | 添加 telegraf 用户到 video 组 |
| **Azure Monitor 认证失败** | 托管标识未配置 | 检查上述令牌获取命令 | 重新配置托管标识和角色 |
| **指标延迟高** | 网络或配置问题 | `ping <region>.monitoring.azure.com` | 调整 timeout、检查网络 |
| **部分指标缺失** | 驱动版本不兼容 | `nvidia-smi --help-query-gpu` | 移除不支持的查询字段 |

#### 4.7.2 详细诊断步骤
```bash
# 1. 验证基础环境
echo "=== 系统信息 ==="
lsb_release -a
uname -r

echo "=== GPU 驱动状态 ==="
nvidia-smi
lsmod | grep nvidia

echo "=== Telegraf 版本与配置 ==="
telegraf --version
sudo telegraf --config /etc/telegraf/telegraf.conf --test

# 2. 权限检查
echo "=== 用户权限 ==="
groups telegraf
ls -la /usr/bin/nvidia-smi
ls -la /dev/nvidia*

# 3. 网络连通性测试（国内用户改为 .azure.cn）
echo "=== 网络测试 ==="
curl -I https://eastus.monitoring.azure.com
nslookup eastus.monitoring.azure.com

# 4. 详细日志分析
echo "=== Telegraf 详细日志 ==="
sudo journalctl -u telegraf --since "10 minutes ago" --no-pager
```

#### 4.7.3 配置调优建议
```bash
# 高频监控场景（15秒间隔）
# 在 [agent] 部分修改：
# interval = "15s"
# flush_interval = "15s"

# 资源受限环境优化
# 减少并发指标：
# metric_batch_size = 500
# metric_buffer_limit = 5000

# 中国区域配置示例
# [[outputs.azure_monitor]]
# resource_id = "/subscriptions/.../virtualMachines/..."
# region = "chinaeast2"  # 或其他中国区域
```

#### 4.7.4 日志分析技巧
```bash
# 过滤关键错误
sudo journalctl -u telegraf | grep -E "(ERROR|WARN|authentication|network)"

# 检查指标发送成功率
sudo journalctl -u telegraf | grep -c "azure_monitor.*sent"
sudo journalctl -u telegraf | grep -c "azure_monitor.*error"

# 监控内存使用
ps aux | grep telegraf
sudo cat /proc/$(pgrep telegraf)/status | grep -E "(VmRSS|VmSize)"
```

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

# Azure NVIDIA GPU Monitoring Using Telegraf with Azure Monitor


---
## 目录
- [Azure NVIDIA GPU Monitoring Using Telegraf with Azure Monitor](#azure-nvidia-gpu-monitoring-using-telegraf-with-azure-monitor)
  - [目录](#目录)
  - [1. 为什么需要第三方开源组件监控 Azure GPU？](#1-为什么需要第三方开源组件监控-azure-gpu)
    - [Azure Monitor 的 GPU 监控局限性](#azure-monitor-的-gpu-监控局限性)
    - [统一监控体验的需求](#统一监控体验的需求)
    - [第三方开源组件的解决方案](#第三方开源组件的解决方案)
  - [2. 什么是 Telegraf？](#2-什么是-telegraf)
  - [3. 方案架构概览](#3-方案架构概览)
    - [3.1 架构说明](#31-架构说明)
    - [3.2 ASCII 架构图](#32-ascii-架构图)
  - [4. 配置指南](#4-配置指南)
    - [4.1 前置条件与环境准备](#41-前置条件与环境准备)
      - [4.1.1 Azure VM 创建](#411-azure-vm-创建)
      - [4.1.2 安装 NVIDIA 驱动和 CUDA Toolkit](#412-安装-nvidia-驱动和-cuda-toolkit)
      - [4.1.3 启用 VM 托管标识（推荐）](#413-启用-vm-托管标识推荐)
      - [4.1.4 网络与访问验证](#414-网络与访问验证)
    - [4.2 安装 Telegraf](#42-安装-telegraf)
    - [4.3 GPU 指标采集配置](#43-gpu-指标采集配置)
      - [4.3.1 获取VM元数据信息](#431-获取vm元数据信息)
      - [4.3.2 测试 GPU 访问](#432-测试-gpu-访问)
    - [4.4 Telegraf 完整配置](#44-telegraf-完整配置)
      - [4.4.1 主配置文件](#441-主配置文件)
      - [4.4.2 环境变量配置](#442-环境变量配置)
      - [4.4.3 日志目录准备](#443-日志目录准备)
    - [4.5 启动和验证](#45-启动和验证)
      - [4.5.1 配置测试](#451-配置测试)
      - [4.5.2 启动服务](#452-启动服务)
      - [4.5.3 验证数据收集](#453-验证数据收集)
      - [4.5.4 GPU 负载测试](#454-gpu-负载测试)
    - [4.6 Azure Monitor 集成验证](#46-azure-monitor-集成验证)
      - [4.6.1 在 Azure 门户检查指标](#461-在-azure-门户检查指标)
  - [5. 参考与致谢](#5-参考与致谢)
  - [6. 详细文档](#6-详细文档)
  - [7. 后续扩展建议](#7-后续扩展建议)

---
## 1. 为什么需要第三方开源组件监控 Azure GPU？

### Azure Monitor 的 GPU 监控局限性
**Azure Monitor 不提供对 GPU 的直接监控**。虽然 Azure Monitor 作为 Azure 原生监控服务，能够很好地监控 CPU、内存、存储、网络等基础设施指标，但默认情况下无法获取 GPU 的关键性能指标，如：
- GPU 核心利用率
- 显存使用率和总量
- GPU 温度和功耗
- 时钟频率
- 进程级显存占用

这些细粒度的 GPU 指标只能通过虚拟机内部的 NVIDIA 驱动工具（如 nvidia-smi、DCGM）获取。

### 统一监控体验的需求
理想的监控方案应该将所有基础设施指标集成到同一平台，提供统一的监控体验。对于使用 GPU 进行 AI/ML 工作负载的企业来说，能够在 Azure Monitor 中同时查看 CPU、内存、网络和 GPU 指标至关重要。

### 第三方开源组件的解决方案
通过 Telegraf 等轻量级开源监控组件，我们可以：

**收集全面的 GPU 指标**：
- 利用 nvidia-smi 或 DCGM 获取详细的 GPU 性能数据
- 支持所有 NVIDIA GPU 型号（包括 Tesla、RTX、Quadro 等系列）
- 实时监控 GPU 利用率、显存占用、温度、功耗等关键指标

**集成到 Azure Monitor**：
- 将 GPU 指标标准化为 Influx Line Protocol 格式
- 通过 Azure Monitor 输出插件直接发送到 Log Analytics
- 实现与其他 Azure 资源指标的统一管理和可视化

**简化运维管理**：
- 单一代理同时收集系统和 GPU 指标
- 插件化配置，无需复杂编程
- 支持容器化部署和 systemd 服务管理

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
1. Azure N 系列 GPU VM 安装 NVIDIA 驱动（官方驱动 / CUDA Toolkit / DCGM 可选）。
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
| (NVIDIA GPU, Linux)  |          |  (Log Analytics Workspace)|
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
- 已创建 Azure N 系列 GPU VM（如 Standard_NC 系列、Standard_ND 系列、Standard_NV 系列等）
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
**方法1：通过 Azure 门户**
1. 转到 Azure 门户中的虚拟机页面
2. 在左侧菜单中选择"标识"
3. 在"系统分配"选项卡中，将状态切换为"开启"
4. 点击"保存"

**方法2：通过 Azure CLI**
```bash
# 启用托管标识
az vm identity assign \
  --resource-group <your-resource-group> \
  --name <your-vm-name>

# 手动获取主体 ID 并分配角色
# 1. 在 Azure 门户中找到 VM -> 标识 -> 对象(主体)ID
# 2. 转到订阅 -> 访问控制(IAM) -> 添加角色分配
# 3. 选择"Monitoring Metrics Publisher"角色
# 4. 分配给VM的托管标识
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
#### 4.3.1 获取VM元数据信息
```bash
# 手动设置 VM 信息（替换为您的实际值）
export RESOURCE_GROUP="your-resource-group-name"
export SUBSCRIPTION_ID="your-subscription-id"
export VM_NAME="your-vm-name"

echo "Resource Group: $RESOURCE_GROUP"
echo "Subscription ID: $SUBSCRIPTION_ID"  
echo "VM Name: $VM_NAME"
```

**获取信息的方法：**
- **资源组名称**：在 Azure 门户中查看 VM 所在的资源组
- **订阅 ID**：在 Azure 门户 -> 订阅页面查看（格式如：xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx）
- **VM 名称**：在 Azure 门户中查看虚拟机名称

#### 4.3.2 测试 GPU 访问
```bash
# 验证 nvidia-smi 可用性
nvidia-smi
nvidia-smi --query-gpu=index,name,uuid,temperature.gpu,utilization.gpu,utilization.memory,memory.total,memory.used,power.draw,power.limit --format=csv,noheader,nounits

# 示例输出（不同GPU型号会显示不同信息）：
# 0, Tesla V100-SXM2-16GB, GPU-aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee, 45, 85, 60, 16160, 8243, 156.84, 300.00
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

## 5. 参考与致谢
- Microsoft Tech Community 原文：https://techcommunity.microsoft.com/blog/azurehighperformancecomputingblog/comprehensive-nvidia-gpu-monitoring-for-azure-n-series-vms-using-telegraf-with-a/4257402
- Telegraf：https://github.com/influxdata/telegraf
- Azure Monitor / Log Analytics / Data Collector API
- NVIDIA nvidia-smi 文档

## 6. 详细文档
📚 更多详细文档请查看 [docs/](docs/) 目录：

- [📋 文档索引](docs/README.md) - 完整文档列表和导航
- [⚡ 快速开始](docs/01-quick-start.md) - 15分钟快速部署指南
- [🔧 高级配置](docs/02-advanced-configuration.md) - 深度配置选项
- [📊 Grafana集成](docs/04-grafana-dashboards.md) - 可视化仪表板
- [🚨 智能告警](docs/05-azure-monitor-alerts.md) - 告警规则配置
- [🐳 容器化部署](docs/06-containerized-deployment.md) - Kubernetes/Docker部署
- [🔍 故障排除](docs/07-troubleshooting.md) - 问题诊断指南

## 7. 后续扩展建议
- DCGM Exporter + Prometheus 指标。
- Managed Grafana Dashboard JSON 模板。
- 告警（低 GPU 高显存 / 高温高功耗 / 显存碎片）。
- 容器化（DaemonSet / sidecar）。
- Key Vault + 托管身份（待官方更优集成）。

---
**完成标记**：已将完整指南直接整合进 README；原 `docs/azure-gpu-telegraf-monitoring.md` 仍然保留以便引用或差异对比。

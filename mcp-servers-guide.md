# MCP Server 选型文档

## 项目概览

本文档记录了两个核心 MCP Server 的详细信息，用于在 Agent 中操作 Grafana 和 Prometheus。

---

## 1. grafana/mcp-grafana

**基本信息**
- **GitHub**: https://github.com/grafana/mcp-grafana
- **Stars**: 2.4k ⭐
- **语言**: Go
- **许可**: Apache-2.0
- **维护方**: Grafana Labs 官方
- **Docker Hub**: https://hub.docker.com/r/grafana/mcp-grafana

**核心定位**: 在 Agent 中全面操作 Grafana 实例，包括仪表盘管理、数据源查询、告警管理等

---

### 1.1 部署配置

#### 1.1.1 前置要求
- Grafana 9.0 或更高版本
- Service Account Token（推荐）或 API Key

#### 1.1.2 创建 Service Account
1. 在 Grafana UI 中进入: Configuration → Service Accounts → Add Service Account
2. 角色建议: `Editor`（可读写仪表盘）或 `Admin`（完整权限）
3. 复制生成的 Token: `glsa_xxxxxxxxxxxx`

#### 1.1.3 Claude Desktop 配置
```json
{
  "mcpServers": {
    "grafana": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "GRAFANA_URL",
        "-e", "GRAFANA_SERVICE_ACCOUNT_TOKEN",
        "grafana/mcp-grafana:latest",
        "-t", "stdio"
      ],
      "env": {
        "GRAFANA_URL": "http://your-internal-grafana:3000",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "glsa_xxxxxxxxxxxx"
      }
    }
  }
}
```

#### 1.1.4 环境变量配置

| 变量名 | 说明 | 必需 | 示例 |
|--------|------|------|------|
| `GRAFANA_URL` | Grafana 实例地址 | ✅ | `http://localhost:3000` |
| `GRAFANA_SERVICE_ACCOUNT_TOKEN` | Service Account Token（推荐） | ✅ | `glsa_xxxxx` |
| `GRAFANA_API_KEY` | 旧版 API Key（已弃用） | ❌ | - |
| `GRAFANA_ORG_ID` | 组织 ID（多租户） | ❌ | `2` |
| `GRAFANA_EXTRA_HEADERS` | 自定义 HTTP Headers（JSON 格式） | ❌ | `{"X-Custom": "value"}` |

#### 1.1.5 Docker 运行命令
```bash
# STDIO 模式（推荐用于 Claude/Cursor）
docker run --rm -i \
  -e GRAFANA_URL="http://internal-grafana:3000" \
  -e GRAFANA_SERVICE_ACCOUNT_TOKEN="glsa_xxxxx" \
  grafana/mcp-grafana:latest -t stdio

# SSE 模式（独立 HTTP 服务）
docker run --rm -p 8000:8000 \
  -e GRAFANA_URL="http://internal-grafana:3000" \
  -e GRAFANA_SERVICE_ACCOUNT_TOKEN="glsa_xxxxx" \
  grafana/mcp-grafana:latest

# Streamable HTTP 模式
docker run --rm -p 8000:8000 \
  -e GRAFANA_URL="http://internal-grafana:3000" \
  -e GRAFANA_SERVICE_ACCOUNT_TOKEN="glsa_xxxxx" \
  grafana/mcp-grafana:latest -t streamable-http
```

---

### 1.2 CLI 启动参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `-t, --transport` | 传输模式 (`stdio`, `sse`, `streamable-http`) | `stdio` |
| `--address` | SSE/HTTP 服务地址 | `localhost:8000` |
| `--base-path` | SSE/HTTP 基础路径 | - |
| `--debug` | 启用调试日志 | `false` |
| `--log-level` | 日志级别 (`debug`, `info`, `warn`, `error`) | `info` |
| `--metrics` | 启用 Prometheus 指标端点 | `false` |
| `--metrics-address` | 指标服务地址 | - |

#### 1.2.1 工具控制参数

| 参数 | 说明 |
|------|------|
| `--enabled-tools` | 启用特定工具类别（逗号分隔） |
| `--disable-search` | 禁用搜索工具 |
| `--disable-datasource` | 禁用数据源工具 |
| `--disable-dashboard` | 禁用仪表盘工具 |
| `--disable-write` | **禁用所有写入操作（只读模式）** |
| `--disable-prometheus` | 禁用 Prometheus 查询工具 |
| `--disable-loki` | 禁用 Loki 工具 |
| `--disable-alerting` | 禁用告警工具 |
| `--disable-oncall` | 禁用 OnCall 工具 |
| `--disable-admin` | 禁用管理员工具 |
| `--disable-rendering` | 禁用渲染工具 |

#### 1.2.2 只读模式示例
```bash
# 启用只读模式，禁止任何写入操作
docker run --rm -i \
  -e GRAFANA_URL="http://internal-grafana:3000" \
  -e GRAFANA_SERVICE_ACCOUNT_TOKEN="glsa_xxxxx" \
  grafana/mcp-grafana:latest -t stdio --disable-write
```

---

### 1.3 完整工具列表

#### 1.3.1 仪表盘管理工具

| 工具名 | 描述 | 所需权限 | 场景 |
|--------|------|----------|------|
| `search_dashboards` | 搜索仪表盘 | `dashboards:read` | 查找仪表盘 |
| `get_dashboard_by_uid` | 获取完整仪表盘 JSON | `dashboards:read` | 备份/迁移 |
| `get_dashboard_summary` | 获取仪表盘概览（省 token） | `dashboards:read` | 快速浏览 |
| `get_dashboard_property` | 用 JSONPath 提取特定部分 | `dashboards:read` | 精准读取 |
| `update_dashboard` | 创建/更新仪表盘 | `dashboards:create`, `dashboards:write` | 创建/修改 |
| `patch_dashboard` | **局部修改仪表盘** | `dashboards:write` | **添加面板/修改变量** |
| `get_dashboard_panel_queries` | 获取面板查询信息 | `dashboards:read` | 分析查询 |
| `run_panel_query` | 执行面板查询 | `dashboards:read`, `datasources:query` | 测试面板 |

#### 1.3.2 数据源工具

| 工具名 | 描述 | 所需权限 | 支持类型 |
|--------|------|----------|----------|
| `list_datasources` | 列出所有数据源 | `datasources:read` | 全部 |
| `get_datasource_by_uid` | 通过 UID 获取数据源 | `datasources:read` | 全部 |
| `get_datasource_by_name` | 通过名称获取数据源 | `datasources:read` | 全部 |
| `query_prometheus` | 执行 PromQL 查询 | `datasources:query` | Prometheus |
| `list_prometheus_metric_metadata` | 列出指标元数据 | `datasources:query` | Prometheus |
| `list_prometheus_metric_names` | 列出指标名称 | `datasources:query` | Prometheus |
| `list_prometheus_label_names` | 列出 Label 名称 | `datasources:query` | Prometheus |
| `list_prometheus_label_values` | 列出 Label 值 | `datasources:query` | Prometheus |
| `query_prometheus_histogram` | 计算直方图百分位 | `datasources:query` | Prometheus |
| `query_loki_logs` | 执行 LogQL 查询 | `datasources:query` | Loki |
| `list_loki_label_names` | 列出日志 Label | `datasources:query` | Loki |
| `list_loki_label_values` | 列出日志 Label 值 | `datasources:query` | Loki |
| `query_loki_stats` | 获取日志流统计 | `datasources:query` | Loki |
| `query_loki_patterns` | 查询日志模式 | `datasources:query` | Loki |

#### 1.3.3 告警管理工具

| 工具名 | 描述 | 所需权限 |
|--------|------|----------|
| `list_alert_rules` | 列出告警规则 | `alert.rules:read` |
| `get_alert_rule_by_uid` | 获取告警规则详情 | `alert.rules:read` |
| `create_alert_rule` | 创建告警规则 | `alert.rules:write` |
| `update_alert_rule` | 更新告警规则 | `alert.rules:write` |
| `delete_alert_rule` | 删除告警规则 | `alert.rules:write` |
| `list_contact_points` | 列出通知渠道 | `alert.notifications:read` |

#### 1.3.4 事件管理工具

| 工具名 | 描述 | 所需权限 |
|--------|------|----------|
| `list_incidents` | 列出事件 | Viewer role |
| `create_incident` | 创建事件 | Editor role |
| `add_activity_to_incident` | 添加事件活动 | Editor role |
| `get_incident` | 获取事件详情 | Viewer role |

#### 1.3.5 OnCall 工具

| 工具名 | 描述 | 所需权限 |
|--------|------|----------|
| `list_oncall_schedules` | 列出值班表 | `grafana-oncall-app.schedules:read` |
| `get_oncall_shift` | 获取班次详情 | `grafana-oncall-app.schedules:read` |
| `get_current_oncall_users` | 获取当前值班人员 | `grafana-oncall-app.schedules:read` |
| `list_oncall_teams` | 列出 OnCall 团队 | `grafana-oncall-app.user-settings:read` |
| `list_oncall_users` | 列出 OnCall 用户 | `grafana-oncall-app.user-settings:read` |
| `list_alert_groups` | 列出告警组 | `grafana-oncall-app.alert-groups:read` |
| `get_alert_group` | 获取告警组详情 | `grafana-oncall-app.alert-groups:read` |

#### 1.3.6 管理员工具（默认禁用）

| 工具名 | 描述 | 所需权限 |
|--------|------|----------|
| `list_teams` | 列出团队 | `teams:read` |
| `list_users_by_org` | 列出用户 | `users:read` |
| `list_all_roles` | 列出角色 | `roles:read` |
| `get_role_details` | 获取角色详情 | `roles:read` |
| `get_role_assignments` | 获取角色分配 | `roles:read` |
| `list_user_roles` | 列出用户角色 | `roles:read` |
| `list_team_roles` | 列出团队角色 | `roles:read` |
| `get_resource_permissions` | 获取资源权限 | `permissions:read` |
| `get_resource_description` | 获取资源描述 | `permissions:read` |

#### 1.3.7 其他工具

| 工具名 | 描述 | 备注 |
|--------|------|------|
| `generate_deeplink` | 生成仪表盘链接 | 无需权限 |
| `get_annotations` | 获取注释 | `annotations:read` |
| `create_annotation` | 创建注释 | `annotations:write` |
| `update_annotation` | 更新注释 | `annotations:write` |
| `patch_annotation` | 局部更新注释 | `annotations:write` |
| `get_panel_image` | 渲染面板为 PNG | 需 Image Renderer |

---

### 1.4 使用示例

#### 示例1：搜索并获取仪表盘概览
```python
# 搜索监控相关仪表盘
search_dashboards(query="monitoring")

# 获取特定仪表盘概览（推荐，省 token）
get_dashboard_summary(uid="abc123")
# 返回: {title: "Monitoring Dashboard", panels_count: 5, variables: [...]}
```

#### 示例2：添加新面板到仪表盘（局部修改）
```python
# 使用 patch_dashboard 添加新面板，无需完整 JSON
patch_dashboard(
    dashboard_uid="abc123",
    operations=[
        {
            "op": "add",
            "path": "/panels/-",
            "value": {
                "title": "CPU Usage",
                "type": "timeseries",
                "targets": [
                    {
                        "expr": "100 - (avg by(instance) (irate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
                        "refId": "A"
                    }
                ],
                "gridPos": {"h": 8, "w": 12, "x": 0, "y": 0}
            }
        }
    ]
)
```

#### 示例3：修改变量值
```python
patch_dashboard(
    dashboard_uid="abc123",
    operations=[
        {
            "op": "replace",
            "path": "/templating/list/0/current/text",
            "value": "production"
        }
    ]
)
```

#### 示例4：移动面板位置
```python
patch_dashboard(
    dashboard_uid="abc123",
    operations=[
        {"op": "move", "from": "/panels/5", "path": "/panels/2"}
    ]
)
```

#### 示例5：使用 JSONPath 精准提取数据
```python
# 只获取仪表盘标题和所有面板标题
get_dashboard_property(
    uid="abc123",
    property_path="$.title"
)
# 返回: "Monitoring Dashboard"

get_dashboard_property(
    uid="abc123",
    property_path="$.panels[*].title"
)
# 返回: ["CPU", "Memory", "Disk", "Network"]
```

#### 示例6：查询 Prometheus 数据
```python
# 执行即时查询
query_prometheus(
    datasource_uid="prometheus-uid",
    expr="up",
    time="2024-01-01T00:00:00Z"
)

# 执行范围查询
query_prometheus(
    datasource_uid="prometheus-uid",
    expr="rate(http_requests_total[5m])",
    start="now-1h",
    end="now",
    step="1m"
)
```

#### 示例7：列出所有告警规则
```python
list_alert_rules()

# 创建新告警规则
create_alert_rule(
    folder_uid="alerts-folder",
    rule={
        "title": "High CPU Usage",
        "condition": "A",
        "data": [
            {
                "refId": "A",
                "queryType": "",
                "relativeTimeRange": {"from": 300, "to": 0},
                "datasourceUid": "prometheus-uid",
                "model": {
                    "expr": "cpu_usage_percent > 80",
                    "refId": "A"
                }
            }
        ]
    }
)
```

---

### 1.5 RBAC 权限配置指南

#### 1.5.1 快速配置（推荐用于开发）
```bash
# 在 Grafana 中创建 Service Account，分配 Editor 角色
# Editor 角色包含大部分读写权限，适合快速启动
```

#### 1.5.2 精细化权限配置（生产环境）

**只读场景（查询数据、查看仪表盘）**:
```
datasources:* (datasources:read, datasources:query)
dashboards:* (dashboards:read)
annotations:* (annotations:read)
folders:* (folders:read)
```

**仪表盘管理场景（创建/修改仪表盘）**:
```
datasources:* (datasources:read, datasources:query)
dashboards:* (dashboards:read, dashboards:create, dashboards:write)
folders:* (folders:read, folders:create, folders:write)
```

**完整监控场景（含告警）**:
```
datasources:* (datasources:read, datasources:query)
dashboards:* (dashboards:read, dashboards:create, dashboards:write)
folders:* (folders:read, folders:create, folders:write)
alert.rules:* (alert.rules:read, alert.rules:write)
alert.notifications:* (alert.notifications:read)
annotations:* (annotations:read, annotations:write)
```

#### 1.5.3 多组织支持
```json
{
  "mcpServers": {
    "grafana": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GRAFANA_URL", "-e", "GRAFANA_SERVICE_ACCOUNT_TOKEN", "-e", "GRAFANA_ORG_ID", "grafana/mcp-grafana:latest", "-t", "stdio"],
      "env": {
        "GRAFANA_URL": "http://internal-grafana:3000",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "glsa_xxxxx",
        "GRAFANA_ORG_ID": "2"
      }
    }
  }
}
```

---

### 1.6 工具类别启用/禁用

#### 1.6.1 默认启用的工具
- Dashboard 工具
- Datasource 工具
- Search 工具
- Prometheus 工具
- Loki 工具
- Alerting 工具
- Navigation 工具
- Annotations 工具
- Rendering 工具

#### 1.6.2 默认禁用的工具（需显式启用）
```bash
# 启用 Admin 工具
--enabled-tools=admin

# 启用多个类别
--enabled-tools=admin,runpanelquery,examples

# 启用所有可选工具
--enabled-tools=admin,runpanelquery,examples,clickhouse,cloudwatch,elasticsearch,searchlogs
```

#### 1.6.3 常用组合配置
```bash
# 只读数据查询模式
docker run --rm -i \
  -e GRAFANA_URL="http://internal-grafana:3000" \
  -e GRAFANA_SERVICE_ACCOUNT_TOKEN="glsa_xxxxx" \
  grafana/mcp-grafana:latest -t stdio \
  --disable-write --disable-oncall --disable-alerting

# 仪表盘管理专用模式
docker run --rm -i \
  -e GRAFANA_URL="http://internal-grafana:3000" \
  -e GRAFANA_SERVICE_ACCOUNT_TOKEN="glsa_xxxxx" \
  grafana/mcp-grafana:latest -t stdio \
  --disable-prometheus --disable-loki --disable-alerting --disable-oncall
```

---

## 2. pab1it0/prometheus-mcp-server

**基本信息**
- **GitHub**: https://github.com/pab1it0/prometheus-mcp-server
- **Stars**: 371 ⭐
- **语言**: Python 3.10+
- **许可**: MIT
- **维护方**: 社区（pab1it0）
- **Docker Hub**: https://hub.docker.com/r/pab1it0/prometheus-mcp-server

**核心定位**: 专门用于在 Agent 中查询和分析 Prometheus 指标数据

---

### 2.1 部署配置

#### 2.1.1 前置要求
- Prometheus 服务器可访问
- MCP 兼容客户端（Claude Desktop, VS Code, Cursor, Windsurf 等）

#### 2.1.2 Claude Desktop 配置
```json
{
  "mcpServers": {
    "prometheus": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "PROMETHEUS_URL",
        "ghcr.io/pab1it0/prometheus-mcp-server:latest"
      ],
      "env": {
        "PROMETHEUS_URL": "http://your-internal-prometheus:9090"
      }
    }
  }
}
```

#### 2.1.3 Claude Code CLI 安装
```bash
claude mcp add prometheus \
  --env PROMETHEUS_URL=http://your-prometheus:9090 \
  -- docker run -i --rm -e PROMETHEUS_URL \
  ghcr.io/pab1it0/prometheus-mcp-server:latest
```

#### 2.1.4 环境变量配置

| 变量名 | 说明 | 必需 | 默认值 |
|--------|------|------|--------|
| `PROMETHEUS_URL` | Prometheus 服务器地址 | ✅ | - |
| `PROMETHEUS_USERNAME` | Basic Auth 用户名 | ❌ | - |
| `PROMETHEUS_PASSWORD` | Basic Auth 密码 | ❌ | - |
| `PROMETHEUS_TOKEN` | Bearer Token 认证 | ❌ | - |
| `PROMETHEUS_URL_SSL_VERIFY` | SSL 验证开关 | ❌ | `True` |
| `PROMETHEUS_DISABLE_LINKS` | 禁用结果中的 Prometheus UI 链接 | ❌ | `False` |
| `PROMETHEUS_REQUEST_TIMEOUT` | 请求超时（秒） | ❌ | `30` |
| `ORG_ID` | 多租户组织 ID | ❌ | - |
| `PROMETHEUS_MCP_SERVER_TRANSPORT` | 传输模式 | ❌ | `stdio` |
| `PROMETHEUS_MCP_BIND_HOST` | HTTP 模式绑定地址 | ❌ | `127.0.0.1` |
| `PROMETHEUS_MCP_BIND_PORT` | HTTP 模式绑定端口 | ❌ | `8080` |
| `PROMETHEUS_CUSTOM_HEADERS` | 自定义 Headers（JSON 格式） | ❌ | - |
| `TOOL_PREFIX` | 工具名前缀（多实例用） | ❌ | - |

#### 2.1.5 Docker 运行命令
```bash
# 基础运行（无认证）
docker run -i --rm \
  -e PROMETHEUS_URL="http://your-prometheus:9090" \
  ghcr.io/pab1it0/prometheus-mcp-server:latest

# 带 Basic Auth
docker run -i --rm \
  -e PROMETHEUS_URL="http://your-prometheus:9090" \
  -e PROMETHEUS_USERNAME="admin" \
  -e PROMETHEUS_PASSWORD="secret" \
  ghcr.io/pab1it0/prometheus-mcp-server:latest

# 带 Bearer Token
docker run -i --rm \
  -e PROMETHEUS_URL="http://your-prometheus:9090" \
  -e PROMETHEUS_TOKEN="your-token" \
  ghcr.io/pab1it0/prometheus-mcp-server:latest

# 禁用 SSL 验证（自签名证书）
docker run -i --rm \
  -e PROMETHEUS_URL="https://your-prometheus:9090" \
  -e PROMETHEUS_URL_SSL_VERIFY="False" \
  ghcr.io/pab1it0/prometheus-mcp-server:latest

# 自定义 Headers（企业认证网关场景）
docker run -i --rm \
  -e PROMETHEUS_URL="http://your-prometheus:9090" \
  -e PROMETHEUS_CUSTOM_HEADERS='{"X-Custom-Auth": "token123", "X-Tenant": "prod"}' \
  ghcr.io/pab1it0/prometheus-mcp-server:latest
```

#### 2.1.6 传输模式配置
```bash
# HTTP 传输模式
docker run -i --rm \
  -e PROMETHEUS_URL="http://your-prometheus:9090" \
  -e PROMETHEUS_MCP_SERVER_TRANSPORT="http" \
  -e PROMETHEUS_MCP_BIND_HOST="0.0.0.0" \
  -e PROMETHEUS_MCP_BIND_PORT="8080" \
  -p 8080:8080 \
  ghcr.io/pab1it0/prometheus-mcp-server:latest

# SSE 传输模式
docker run -i --rm \
  -e PROMETHEUS_URL="http://your-prometheus:9090" \
  -e PROMETHEUS_MCP_SERVER_TRANSPORT="sse" \
  ghcr.io/pab1it0/prometheus-mcp-server:latest
```

---

### 2.2 完整工具列表

#### 2.2.1 系统工具

| 工具名 | 描述 | 场景 |
|--------|------|------|
| `health_check` | 健康检查端点 | 容器监控、状态验证 |

#### 2.2.2 查询工具

| 工具名 | 描述 | 参数 |
|--------|------|------|
| `execute_query` | 执行 PromQL 即时查询 | `query`, `time` (可选) |
| `execute_range_query` | 执行 PromQL 范围查询 | `query`, `start`, `end`, `step` |

#### 2.2.3 发现工具

| 工具名 | 描述 | 参数 |
|--------|------|------|
| `list_metrics` | 列出所有可用指标（支持分页/过滤） | `match[]` (可选), `limit` (可选) |
| `get_metric_metadata` | 获取指标元数据（支持批量） | `metric` (可选), `limit` (可选) |
| `get_targets` | 获取所有抓取目标信息 | - |

---

### 2.3 使用示例

#### 示例1：健康检查
```python
health_check()
# 返回: {"status": "healthy", "prometheus_url": "http://prometheus:9090"}
```

#### 示例2：执行即时查询
```python
# 查询当前所有 UP 的实例
execute_query(
    query="up"
)

# 查询特定时间点的 CPU 使用率
execute_query(
    query="100 - (avg by(instance) (irate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
    time="2024-01-01T00:00:00Z"
)

# 查询带标签过滤
execute_query(
    query='http_requests_total{job="api", status=\"200\"}'
)
```

#### 示例3：执行范围查询
```python
# 查询过去1小时的 HTTP 请求率
execute_range_query(
    query='rate(http_requests_total[5m])',
    start='2024-01-01T00:00:00Z',
    end='2024-01-01T01:00:00Z',
    step='1m'
)

# 使用相对时间（Prometheus 支持的时间表达式）
execute_range_query(
    query='node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100',
    start='now-1h',
    end='now',
    step='30s'
)
```

#### 示例4：列出所有指标
```python
# 列出所有指标
list_metrics()

# 使用匹配模式过滤
list_metrics(match=['node_cpu_seconds_total'])

# 限制返回数量
list_metrics(limit=100)
```

#### 示例5：获取指标元数据
```python
# 获取单个指标的元数据
get_metric_metadata(metric="node_cpu_seconds_total")

# 批量获取元数据
get_metric_metadata(limit=50)

# 返回示例:
# {
#   "node_cpu_seconds_total": {
#     "type": "counter",
#     "help": "Seconds the CPUs spent in each mode",
#     "unit": "s"
#   }
# }
```

#### 示例6：获取抓取目标
```python
get_targets()

# 返回示例:
# {
#   "activeTargets": [
#     {
#       "discoveredLabels": {"__address__": "localhost:9090", "__scheme__": "http"},
#       "labels": {"instance": "localhost:9090", "job": "prometheus"},
#       "scrapePool": "prometheus",
#       "scrapeUrl": "http://localhost:9090/metrics",
#       "lastError": "",
#       "lastScrape": "2024-01-01T00:00:00Z",
#       "health": "up"
#     }
#   ]
# }
```

#### 示例7：复杂查询场景
```python
# 查询 P99 延迟
execute_query(
    query='histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))'
)

# 查询 Error Rate
execute_range_query(
    query='sum(rate(http_requests_total{status=~\"5..\"}[5m])) / sum(rate(http_requests_total[5m])) * 100',
    start='now-6h',
    end='now',
    step='5m'
)

# 查询 Top 10 CPU 消耗实例
execute_query(
    query='topk(10, sum by(instance) (rate(node_cpu_seconds_total{mode!=\"idle\"}[5m])))'
)
```

---

### 2.4 多实例配置

使用 `TOOL_PREFIX` 支持连接多个 Prometheus 实例：

```json
{
  "mcpServers": {
    "prometheus-prod": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "PROMETHEUS_URL", "-e", "TOOL_PREFIX", "ghcr.io/pab1it0/prometheus-mcp-server:latest"],
      "env": {
        "PROMETHEUS_URL": "http://prometheus-prod:9090",
        "TOOL_PREFIX": "prod"
      }
    },
    "prometheus-staging": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "PROMETHEUS_URL", "-e", "TOOL_PREFIX", "ghcr.io/pab1it0/prometheus-mcp-server:latest"],
      "env": {
        "PROMETHEUS_URL": "http://prometheus-staging:9090",
        "TOOL_PREFIX": "staging"
      }
    }
  }
}
```

生成的工具名：
- `prod_execute_query`, `prod_execute_range_query`, ...
- `staging_execute_query`, `staging_execute_range_query`, ...

---

### 2.5 性能优化配置

```bash
# 禁用结果中的 Prometheus UI 链接（节省 context token）
docker run -i --rm \
  -e PROMETHEUS_URL="http://your-prometheus:9090" \
  -e PROMETHEUS_DISABLE_LINKS="True" \
  ghcr.io/pab1it0/prometheus-mcp-server:latest

# 增加超时时间（大数据量查询）
docker run -i --rm \
  -e PROMETHEUS_URL="http://your-prometheus:9090" \
  -e PROMETHEUS_REQUEST_TIMEOUT="60" \
  ghcr.io/pab1it0/prometheus-mcp-server:latest
```

---

## 3. 双 MCP Server 协同使用示例

### 场景1：创建 Grafana 仪表盘展示 Prometheus 数据

```python
# 1. 使用 prometheus-mcp-server 探索可用指标
metrics = list_metrics(match=["node_cpu"])

# 2. 使用 prometheus-mcp-server 测试查询
query_result = execute_query(
    query="100 - (avg by(instance) (irate(node_cpu_seconds_total{mode='idle'}[5m])) * 100)"
)

# 3. 使用 grafana-mcp-grafana 创建仪表盘
update_dashboard(
    dashboard={
        "title": "Node CPU Dashboard",
        "panels": [
            {
                "title": "CPU Usage",
                "type": "timeseries",
                "targets": [
                    {
                        "expr": "100 - (avg by(instance) (irate(node_cpu_seconds_total{mode='idle'}[5m])) * 100)",
                        "legendFormat": "{{instance}}",
                        "refId": "A"
                    }
                ],
                "gridPos": {"h": 8, "w": 24, "x": 0, "y": 0}
            }
        ]
    }
)
```

### 场景2：基于 Prometheus 数据创建 Grafana 告警

```python
# 1. 使用 prometheus-mcp-server 获取指标信息
metadata = get_metric_metadata(metric="http_requests_total")

# 2. 使用 grafana-mcp-grafana 创建告警规则
create_alert_rule(
    folder_uid="alerts",
    rule={
        "title": "High Error Rate",
        "condition": "B",
        "data": [
            {
                "refId": "A",
                "relativeTimeRange": {"from": 300, "to": 0},
                "datasourceUid": "prometheus-prod",
                "model": {
                    "expr": "sum(rate(http_requests_total{status=~\"5..\"}[5m])) / sum(rate(http_requests_total[5m]))",
                    "refId": "A"
                }
            },
            {
                "refId": "B",
                "relativeTimeRange": {"from": 0, "to": 0},
                "datasourceUid": "__expr__",
                "model": {
                    "type": "threshold",
                    "expression": "A",
                    "conditions": [
                        {
                            "evaluator": {"params": [0.1], "type": "gt"}
                        }
                    ]
                }
            }
        ],
        "noDataState": "NoData",
        "execErrState": "Error",
        "for": "5m"
    }
)
```

### 场景3：诊断监控数据问题

```python
# 1. 使用 grafana-mcp-grafana 获取仪表盘面板查询
panels = get_dashboard_panel_queries(uid="monitoring-dashboard")

# 2. 使用 prometheus-mcp-server 直接在 Prometheus 中测试查询
for panel in panels:
    for target in panel['targets']:
        result = execute_query(query=target['expr'])
        print(f"Panel: {panel['title']}, Query: {target['expr']}, Result count: {len(result)}")

# 3. 使用 prometheus-mcp-server 检查抓取目标健康状态
targets = get_targets()
unhealthy = [t for t in targets['activeTargets'] if t['health'] != 'up']
```

---

## 4. 故障排查指南

### 4.1 Grafana MCP Server 故障排查

#### 连接失败
```bash
# 检查 Grafana URL 是否可访问
curl http://your-grafana:3000/api/health

# 检查 Service Account Token 是否有效
curl -H "Authorization: Bearer glsa_xxxxx" http://your-grafana:3000/api/org
```

#### 权限不足
- 确认 Service Account 角色 >= Viewer
- 确认拥有所需 scopes
- 查看 Grafana 日志: `tail -f /var/log/grafana/grafana.log`

#### 工具未显示
- 检查 `--enabled-tools` 配置
- 确认 Grafana 版本 >= 9.0
- 检查 Grafana 插件是否启用（OnCall、Sift 等）

### 4.2 Prometheus MCP Server 故障排查

#### 连接失败
```bash
# 检查 Prometheus 是否可访问
curl http://your-prometheus:9090/-/healthy

# 检查认证
curl -u username:password http://your-prometheus:9090/api/v1/query?query=up
```

#### 查询超时
- 增加 `PROMETHEUS_REQUEST_TIMEOUT`
- 优化 PromQL 查询（减少时间范围、增加 step）
- 检查 Prometheus 资源使用情况

#### SSL 证书错误
- 设置 `PROMETHEUS_URL_SSL_VERIFY=False`（仅开发环境）
- 或挂载 CA 证书到容器

---

## 5. 安全最佳实践

### 5.1 Service Account 权限最小化
```bash
# 生产环境建议使用精细化权限，而非 Editor 角色
# 1. 创建自定义角色
# 2. 只分配必要的 actions
# 3. 限制 scopes 到特定资源
```

### 5.2 网络隔离
```bash
# 使用 Docker 网络隔离
docker network create monitoring

docker run --rm -i --network monitoring \
  -e GRAFANA_URL="http://grafana:3000" \
  grafana/mcp-grafana:latest
```

### 5.3 密钥管理
```bash
# 使用 Docker Secrets（Swarm 模式）
docker secret create grafana_token token.txt

docker service create \
  --secret grafana_token \
  -e GRAFANA_SERVICE_ACCOUNT_TOKEN_FILE=/run/secrets/grafana_token \
  grafana/mcp-grafana:latest
```

---

## 6. 附录

### 6.1 参考链接

**grafana/mcp-grafana**:
- GitHub: https://github.com/grafana/mcp-grafana
- Docker Hub: https://hub.docker.com/r/grafana/mcp-grafana
- MCP Registry: https://registry.modelcontextprotocol.io/
- Grafana RBAC 文档: https://grafana.com/docs/grafana/latest/administration/roles-and-permissions/access-control/

**pab1it0/prometheus-mcp-server**:
- GitHub: https://github.com/pab1it0/prometheus-mcp-server
- Docker Hub: https://hub.docker.com/r/pab1it0/prometheus-mcp-server
- MCP 协议: https://modelcontextprotocol.io

### 6.2 版本信息

| 项目 | 当前版本 | 更新时间 |
|------|----------|----------|
| grafana/mcp-grafana | v0.x.x | 2025-02 |
| pab1it0/prometheus-mcp-server | v1.5.3 | 2025-01-21 |

### 6.3 相关工具对比

| 特性 | grafana/mcp-grafana | pab1it0/prometheus-mcp-server |
|------|---------------------|-------------------------------|
| **定位** | Grafana 全面管理 | Prometheus 数据查询 |
| **仪表盘管理** | ✅ 完整支持 | ❌ 不支持 |
| **PromQL 查询** | ✅ 支持 | ✅ 完整支持 |
| **告警管理** | ✅ 支持 | ❌ 不支持 |
| **数据源管理** | ✅ 支持 | ❌ 不支持 |
| **认证方式** | Service Account / API Key | Basic Auth / Bearer Token |
| **传输模式** | stdio, SSE, HTTP | stdio, SSE, HTTP |
| **官方维护** | ✅ Grafana Labs | ❌ 社区 |

---

*文档生成时间: 2025-02-22*
*最后更新: 2025-02-22*

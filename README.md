# Jim WPS MCP Server

一个用于 WPS Webhook 集成的 MCP (Model Context Protocol) 服务器，让 AI 应用直接查询 WPS 文档数据。

## 功能

| 工具名称 | 描述 |
|---------|------|
| `list_configs` | 获取所有可用的 WPS 配置名称和描述（用于 `tokenName` 参数） |
| `get_table_list` | 获取 WPS 文档中的所有表/工作表信息（表名与列信息） |
| `search` | 在指定表中进行多条件 AND 搜索，返回匹配的记录 |
| `batch_search` | 在指定表中进行批量搜索，每个查询支持独立条件与返回列 |
| `get_image_urls` | 获取指定单元格中图片的临时 URL |
| `get_range_data` | 获取工作表指定区域的数据（适用于 Excel / 表格模式） |
| `get_table_details` | 获取数据表的详细信息与示例数据（适用于多维表格模式） |

> 说明：当前 MCP Server 仅暴露只读/查询类工具；仓库中的 `airscript/airscript_sheet_edit_template.js` 为后续扩展写入/编辑类工具预留的 AirScript 模板。

## 快速使用 (npx)

无需安装，直接使用 npx 运行：

```bash
# stdio 模式 (本地 AI 应用)
npx jim-wps-mcp-server

# HTTP 模式 (局域网访问)
npx jim-wps-mcp-http
```

需要设置环境变量：
```bash
export WPS_WEBHOOK_URL="https://airscript.wps.cn/your-webhook-path"
export WPS_TOKEN="your-airscript-token"
```

## MCP 客户端配置

### stdio 模式 (推荐)

在 Claude Desktop 或其他 MCP 客户端的配置中添加：

```json
{
  "mcpServers": {
    "wps": {
      "command": "npx",
      "args": ["-y", "jim-wps-mcp-server@latest"],
      "env": {
        "WPS_WEBHOOK_URL": "https://airscript.wps.cn/your-webhook-path",
        "WPS_TOKEN": "your-airscript-token"
      }
    }
  }
}
```

### 多 Webhook 配置 (可选)

如果你需要连接多个 WPS 表格，可以使用 `WPS_CONFIG` 环境变量传入 JSON 数组：

```json
{
  "mcpServers": {
    "wps": {
      "command": "npx",
      "args": ["-y", "jim-wps-mcp-server@latest"],
      "env": {
        "WPS_CONFIG": "[{\"name\":\"main\",\"description\":\"主数据表\",\"webhookUrl\":\"...\",\"token\":\"...\"},{\"name\":\"backup\",\"description\":\"备份数据\",\"webhookUrl\":\"...\",\"token\":\"...\"}]"
      }
    }
  }
}
```

每个配置项支持以下字段：
- `name` (必填): 配置名称，用于 `tokenName` 参数
- `webhookUrl` (必填): WPS Webhook URL
- `token` (必填): AirScript Token
- `description` (可选): 配置描述，便于 AI 理解该配置的用途

配置完成后，可以通过 `list_configs` 工具查看所有可用配置，通过 `tokenName` 参数指定使用哪个配置（默认为第一个）。

### HTTP/SSE 模式 (局域网访问)

先启动 HTTP 服务器：
```bash
WPS_WEBHOOK_URL="..." WPS_TOKEN="..." npx jim-wps-mcp-http
```

或者使用多配置：
```bash
WPS_CONFIG='[{"name":"main","description":"主数据表","webhookUrl":"...","token":"..."}]' npx jim-wps-mcp-http
```

然后配置客户端：
```json
{
  "mcpServers": {
    "wps": {
      "url": "http://192.168.1.100:3001/sse"
    }
  }
}
```

## 本地开发

### 安装依赖

```bash
npm install
```

### 配置环境变量

复制环境变量模板并编辑：
```bash
cp .env.example .env
```

编辑 `.env`：
```env
WPS_WEBHOOK_URL=https://airscript.wps.cn/your-webhook-path
WPS_TOKEN=your-airscript-token
HTTP_PORT=3001      # SSE 模式的端口
HTTP_HOST=0.0.0.0   # SSE 模式的监听地址
```

### 启动方式

本项目支持两种传输模式，请根据你的使用场景选择：

| 模式 | 命令 | 使用场景 |
|------|------|----------|
| **stdio** | `npm start` | 本地 AI 应用（如 Claude Desktop）通过标准输入/输出通信 |
| **SSE/HTTP** | `npm run start:http` | 局域网访问，通过 HTTP SSE 协议通信 |

#### stdio 模式（本地使用）

```bash
# 生产模式
npm start

# 开发模式（支持热重载）
npm run dev
```

适用于：Claude Desktop 等本地 MCP 客户端，通过 `command` 配置启动。

#### SSE/HTTP 模式（网络访问）

```bash
# 生产模式
npm run start:http

# 开发模式（支持热重载）
npm run dev:http
```

启动后会输出：
```
WPS MCP Server (SSE) 已启动
  地址: http://0.0.0.0:3001
  SSE 端点: http://0.0.0.0:3001/sse
  健康检查: http://0.0.0.0:3001/health
```

适用于：需要通过网络访问的场景，MCP 客户端使用 `url` 配置连接。

### 构建

```bash
npm run build
```

## 通过 npm 安装使用

```bash
npm install jim-wps-mcp-server
```

## 工具示例

### list_configs
```json
{}
```

### get_table_list
```json
{
  "tokenName": "main"
}
```

### search
```json
{
  "sheetName": "零件表",
  "criteria": [
    { "columnName": "件号", "searchValue": "ABC123", "op": "Contains" }
  ],
  "returnColumns": ["件号", "名称", "价格"]
}
```

### batch_search
```json
{
  "sheetName": "零件表",
  "batchCriteria": [
    { "id": "Q1", "criteria": [{ "columnName": "件号", "searchValue": "ABC", "op": "Contains" }] },
    { "id": "Q2", "criteria": [{ "columnName": "件号", "searchValue": "XYZ", "op": "Equals" }] }
  ]
}
```

### get_image_urls
```json
{
  "sheetName": "零件表",
  "cells": ["D5", "D6", "D7"]
}
```

### get_range_data
```json
{
  "sheetName": "零件表",
  "range": "A1:E100",
  "hasHeader": true
}
```

### get_table_details
```json
{
  "sheetName": "零件表",
  "sampleSize": 5
}
```

## License

MIT

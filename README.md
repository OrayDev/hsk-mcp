# 映射 API 的 MCP Server

本项目是一个使用 Go 编写的 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) 服务器实现。它将多种映射与网络工具封装为 MCP 工具，使 AI 模型能够与花生壳（或类似的）映射服务进行交互。

## 功能特性

- **MCP 实现**：基于 `github.com/mark3labs/mcp-go` 构建。
- **可流式传输的 HTTP 服务器**：支持通过 Server-Sent Events (SSE) 进行 MCP 通信。
- **映射管理**：提供用于列出、创建、更新、删除和管理网络映射的工具。
- **系统信息**：提供用于检查端口可用性、获取域名列表以及转发服务状态的工具。

## 配置

请将以下配置添加到你的 MCP 客户端设置中：

```json
{
  "mcpServers": {
    "mcp-server": {
      "url": "https://api.hsk.oray.com/v1/mcp-server/mcp",
      "headers": {
        "X-API-Key": "xxxx-xxxxxxx"
      }
    }
  }
}
```

## 可用工具

以下工具已注册，可供 MCP 客户端使用：

| 工具名称                  | 说明                                                                                     | 关键参数                                                                            |
| :------------------------ | :--------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| `get_domain_list`         | 获取可用于映射的域名列表。                                                               | 无                                                                                  |
| `get_forward_service`     | 获取转发服务信息（配额、带宽、支持的协议）。                                             | 无                                                                                  |
| `check_port_availability` | 检查指定端口是否可用（当 `create_mapping` 使用 `port=0` 时无需调用）。                   | `port`                                                                              |
| `list_mappings`           | 列出所有已启用的花生壳内网穿透映射。                                                     | 无                                                                                  |
| `get_mapping_info`        | 根据域名和端口获取映射信息。                                                             | `domain`、`port`、`fwtype`                                                          |
| `search_mappings_by_memo` | 根据备注/名称搜索映射。                                                                  | `memo`                                                                              |
| `create_mapping`          | 创建新的内网穿透隧道映射。                                                               | `domain`、`fwtype`、`service_host`、`service_port`、`memo`、[`port`]、[`type`]     |
| `update_mapping`          | 更新现有映射。                                                                           | `domain`、`port`、`fwtype`、`service_host`、`new_service_port`、`memo`、[`type`]    |
| `mapping_status_switch`   | 启动或停止一个映射（切换开关状态）。                                                     | `domain`、`port`、`fwtype`、`switch`（`'on'`=停止/禁用，`'off'`=启动/启用）         |
| `delete_mapping`          | 根据域名和外部端口删除映射。                                                             | `domain`、`port`、`fwtype`                                                          |

## 许可证

Copyright (c) 2026 Oray Inc. 保留所有权利。

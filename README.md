# MCP注册服务器搜索工具 glama-registry

提供MCP注册服务器的搜索功能，用于查询匹配特定字符串的MCP服务器。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| search_mcp_servers |  Search the Glama MCP registry for MCP servers matching the query string. Args:     query (str): Search keywords (e.g., 'telegram', 'docker') Returns:     list: List of MCP servers (dicts) matching the query  |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419067003907](https://mcp.xiaobenyang.com/inspector/1777419067003907)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419067003907](https://mcp.xiaobenyang.com/inspector/1777419067003907)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "MCP注册服务器搜索工具": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419067003907/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "MCP注册服务器搜索工具": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419067003907/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "MCP注册服务器搜索工具": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419067003907",
          },
          "transport": "stdio"
        }
      }
}

```

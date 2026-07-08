# Codex Desktop (Windows MSIX) 代理配置指南

## 背景

Codex Desktop 从 Microsoft Store 安装后是 MSIX 封装的 Electron 应用，有两个进程：

| 进程 | 作用 | 读什么文件 |
|------|------|-----------|
| `codex.exe app-server`（Rust） | 处理 AI 对话、API 调用 | `~/.codex/.env` |
| `Codex.exe --type=renderer`（Electron/Chromium） | 显示界面、用户名、头像、余额 | **Chromium Preferences** |

## 核心问题

- app-server 读 `.env` 走代理 → API 调用正常
- 渲染进程 **不读 `.env`**，直接发 HTTP 请求到 `/wham/accounts/check`、`/wham/usage` 等端点
- 因不走代理，全部 `net::ERR_CONNECTION_TIMED_OUT`
- 结果：用户名不显示、余额不显示、启动极慢（等超时）

## ❌ 无效方案

| 方案 | 原因 |
|------|------|
| `~/.codex/.env` | 只有 app-server 读，渲染进程不读 |
| `set HTTP_PROXY=...` + BAT 启动 | `shell:AppsFolder` 不传递环境变量到 MSIX 容器 |
| `setx HTTP_PROXY ...` | 影响其他程序（curl、npm 等） |
| Windows 系统代理 (Internet Options) | 会导致所有浏览器走代理 |

## ✅ 正确方案：写入 Chromium Preferences

### 步骤

**1. 完全退出 Codex**（包括托盘图标）

**2. 定位 Preferences 文件：**
```
C:\Users\<用户名>\AppData\Local\Packages\OpenAI.Codex_<版本号>\LocalCache\Roaming\Codex\web\Codex\Default\Preferences
```

**3. 在 Preferences JSON 根级别添加 `proxy` 键：**
```json
"proxy": {
  "mode": "fixed_servers",
  "server": "http://127.0.0.1:7890"
}
```

注意：Preferences 是单行 JSON，修改后保持单行格式。

**4. 重启 Codex**

### Node.js 一键脚本

```javascript
const fs = require('fs');
const prefsPath = 'C:\\Users\\<用户名>\\AppData\\Local\\Packages\\OpenAI.Codex_<版本号>\\LocalCache\\Roaming\\Codex\\web\\Codex\\Default\\Preferences';

// 备份
fs.copyFileSync(prefsPath, prefsPath + '.bak');

// 添加代理
const prefs = JSON.parse(fs.readFileSync(prefsPath, 'utf8'));
prefs.proxy = { mode: 'fixed_servers', server: 'http://127.0.0.1:7890' };
fs.writeFileSync(prefsPath, JSON.stringify(prefs));

console.log('Done');
```

## 诊断命令参考

### 查看 Electron 渲染进程日志
```
C:\Users\<用户名>\AppData\Local\Packages\OpenAI.Codex_<版本号>\LocalCache\Local\Codex\Logs\
```

关键错误：
```
sa_server_request_failed | net::ERR_CONNECTION_TIMED_OUT | /wham/accounts/check
sa_server_request_failed | net::ERR_CONNECTION_TIMED_OUT | /wham/usage
```

### 查看 Rust app-server 日志（SQLite）
```
~\.codex\logs_2.sqlite
```
表：`logs`，字段：`ts`、`level`、`target`、`feedback_log_body`

### 测试代理可用性
```powershell
curl.exe -x http://127.0.0.1:7890 -s -o nul -w "%{http_code}" https://chatgpt.com
# 返回 403 = 代理正常（Cloudflare 拒绝无头请求）
# 返回 000 = 代理不通
```

### 解码 auth.json 中的 JWT 查看用户信息
```javascript
const auth = JSON.parse(fs.readFileSync('.codex/auth.json', 'utf8'));
const parts = auth.tokens.id_token.split('.');
const payload = JSON.parse(Buffer.from(parts[1], 'base64url').toString());
console.log(payload.name, payload.email);
```

## 注意事项

- 代理地址用 `127.0.0.1` 而非自定义域名，避免 DNS 解析延迟
- 端口 7890 是 HTTP 代理，**不是** SOCKS5
- MSIX 包版本号会更新，脚本中可能需调整版本号路径
- Preferences 文件在 Codex 运行期间被锁定，必须退出后才能修改

# 连接云端 New API 后端

本项目使用同源请求：浏览器请求前端域名下的接口，由开发服务器或生产反向代理转发到 `https://api.example.com`。Axios、fetch 和 SSE 均通过这一入口，无需分别修改业务接口地址。

## 本地开发

创建 `.env.local`，将示例中的 `api.example.com` 替换为自己的 New API 后端域名。该文件已被 Git 忽略，不会提交。

新检出项目时，在项目根目录执行：

```powershell
Copy-Item .env.example .env.local
# 编辑 .env.local，填写真实后端地址后再启动。
pnpm install
pnpm run dev
```

通过启动日志显示的本地地址打开前端。修改 `.env.local` 后需要重启开发服务器。

```dotenv
VITE_REACT_APP_SERVER_URL=https://api.example.com
```

地址须包含协议，不要附加 `/api` 或 `/v1`。现有 `rsbuild.config.ts` 已将 `/api`、`/v1`、`/mj`、`/pg` 转发到这个地址。连接本地后端时可改为 `http://localhost:3000`。

## 使用 Nginx 部署生产前端

1. 执行 `pnpm run build`，将生成的 `dist` 上传到服务器，例如 `/var/www/new-api-frontend/dist`。
2. 参考 `deploy/nginx.conf.example`，将所有 `console.example.com` 替换为前端域名，将所有 `api.example.com` 替换为后端域名，并替换证书路径和静态文件目录，将配置放入 Nginx 的 `http` 上下文。
3. 示例使用 Debian/Ubuntu 的系统 CA 路径；其他发行版须调整 `proxy_ssl_trusted_certificate`，保持上游 HTTPS 证书校验开启。
4. 在服务器执行 `nginx -t`，检查通过后再重载 Nginx。

示例将四组接口路径转发到云端后端，保留原始路径、查询参数及 Cookie 路径，关闭代理缓冲以支持流式响应，并为页面路由提供 `index.html` 回退。根据业务需要调整上传大小和代理空闲超时。

前端域名须解析到提供静态页面的服务器，上游域名须继续指向后端。若用当前后端域名直接提供这套前端，需要在现有入口配置静态文件，并将接口转发到后端内部地址；不要把该域名再代理回自身，以免循环。

`VITE_REACT_APP_SERVER_URL` 配置的是 Rsbuild 服务器代理，不会将云端地址写入浏览器 API 客户端。仅设置环境变量后上传 `dist`，不能替代生产反向代理。部署到其他静态托管平台时，也须同时配置四组接口路径的代理和 SPA 页面回退；接口路径不能回退到 `index.html`。

## 后端配置与验收

- 在后端系统设置中，将 `server_address` 从 `http://localhost:3000` 改为真实对外 API 地址（例如 `https://api.example.com`，须替换为实际域名）。该字段用于 API 地址展示、代码示例和客户端导入，不控制本项目前端的代理。
- 启用 OAuth、Passkey 或 Turnstile 时，同步配置最终前端域名、允许的来源及回调地址。
- 保持当前同源请求模式及 `withCredentials`。直接跨域连接需要额外处理 CORS、刷新 Cookie、会话提示 Cookie 和独立的 fetch/SSE 请求，仅修改 Axios 的 `baseURL` 不足以完成迁移。

部署后依次检查：

1. 从前端域名访问 `/api/status`，应返回 JSON，且 `success` 为 `true`。
2. 使用有效账号登录，刷新页面后仍可恢复会话；退出后刷新页面仍保持退出。
3. 直接打开 `/sign-in` 等页面路由，确认不会返回 404。
4. 在 Playground 发起请求，确认内容逐步显示；按权限验证日志导出等流式操作。

匿名调用 `/api/user/auth/refresh` 返回 `401 AUTH_UNAUTHORIZED` 属于正常行为。状态接口正常及刷新接口存在，仅能证明基础连通性；完整业务兼容性仍需有效账号联调。

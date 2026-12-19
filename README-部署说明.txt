NEXUS SSH - WebSSH2 6.4.3 前端美化独立构建包

重要：
1. 此包基于上传的 webssh2-main.zip，根 package.json 标记版本为 6.4.3。
2. SSH 服务端、认证流程、Socket.IO、WebSocket、终端组件逻辑均未改写。
3. 仅调整 LoginModal.tsx 的展示结构/双语占位文案、app.css 样式和 index.html 页面标题/背景。
4. server.mjs 原样保留；Dockerfile 改为使用包内 webssh2-source 本地构建，不再在构建时从 GitHub 拉取源码。
5. 请在 ProductEcho 创建一个新的独立应用/部署，先不要覆盖当前可用实例。

构建：
- Build Context：本压缩包解压后的 deployment 目录
- Dockerfile：deployment/Dockerfile
- 监听端口：8080
- 仍需设置 APP_AUTH_USER、APP_AUTH_PASSWORD
- 其余原部署环境变量按现有实例保持一致

构建阶段：
- npm ci --include=dev
- npm run build
- npm prune --omit=dev

上线验证：
1. /healthz 返回 ok
2. /ssh 页面加载
3. SSH 密码登录
4. SSH 私钥登录（如启用）
5. 登录后执行 pwd、uname -a
6. 确认终端输入、输出、复制粘贴正常
7. 确认刷新后可重新连接

回滚：
测试失败时，继续使用原来的 ProductEcho 应用，不删除原实例。本包不会自动覆盖现有服务。

安全：
请沿用原来的 APP_AUTH_USER / APP_AUTH_PASSWORD，并配置固定 WEBSSH2_SESSION_SECRET。
强烈建议配置 ssh.allowedSubnets 限制可连接目标，避免将网页 SSH 网关变成任意 SSH 转发入口。

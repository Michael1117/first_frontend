# frontend

基于 **Next.js 16.5.3（App Router）+ React 19 + TypeScript 7 + pnpm** 的前端工程，用于与 Spring Boot 后端联调。

## 常用命令

```bash
pnpm install          # 安装依赖
pnpm dev              # 启动开发服务器（http://localhost:3000）
pnpm test             # 运行 Vitest 测试
pnpm typecheck        # TypeScript 类型检查
pnpm lint             # oxlint
pnpm build            # 生产构建（生成 .next/）
pnpm start            # 启动生产构建服务
```

## 开发代理

`next.config.ts` 将 `/api/:path*` 代理到 `http://localhost:8080/api/:path*`，因此开发期页面内 `fetch('/api/v1/ping')` 会直接转发到本地后端，无需额外 CORS 配置。

如前后端不同源部署，可设置环境变量（构建期注入浏览器）：

```text
NEXT_PUBLIC_API_BASE_URL=https://api.example.com
```

## 目录结构

```text
src/
├── app/                  # App Router：layout.tsx、page.tsx、globals.css
├── components/           # HomeClient.tsx 联调示例组件与测试
├── api/                  # client.ts（ApiResponse 解析）与 backend.ts（ping / echo）
└── test/setup.ts
```

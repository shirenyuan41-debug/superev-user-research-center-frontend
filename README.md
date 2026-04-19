# SUPEREV 用户研究中心前端

这是从原始全栈仓库中拆出的前端独立版本，只保留 Vite + React 运行和部署所需文件，适合直接接入 Vercel 做前端静态部署。

## 项目特性

- 不包含 `backend/`、`api/`、数据库脚本和服务端依赖
- 前端可作为标准 Vite/React 项目独立运行
- 默认构建命令为 `npm run build`
- 默认产物目录为 `dist`

## 本地开发

```bash
npm install
npm run dev
```

默认开发地址为 `http://127.0.0.1:3000`。

如果本地后端运行在 `http://127.0.0.1:3001`，可直接使用 `.env.example` 中的默认代理配置。

## 环境变量

开发环境示例见 `.env.example`：

```bash
VITE_API_BASE_URL=""
VITE_API_PROXY_TARGET="http://127.0.0.1:3001"
```

Vercel 前端独立部署时，需要把 `VITE_API_BASE_URL` 配置成已上线的后端地址，示例见 `.env.production.example`：

```bash
VITE_API_BASE_URL="https://your-backend-domain.example.com"
```

## 构建

```bash
npm run build
```

构建产物输出到 `dist/`。

## 部署到 Vercel

1. 将该仓库导入 Vercel。
2. 安装命令使用 `npm install`。
3. 构建命令使用 `npm run build`。
4. 输出目录填写 `dist`。
5. 在 Vercel 项目环境变量中设置 `VITE_API_BASE_URL` 指向后端服务。

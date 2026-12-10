## 项目目标

- 维护 Yukino Wan stickers 静态站点与贴纸展示体验
- 核心工作是贴纸素材管理、元数据生成、UI/交互优化

## 目录约定

- `src/assets/stickers/`：PNG/JPG 贴纸素材
- `src/data/stickers-generated.ts`：自动生成的贴纸数据（尽量不要手动改）
- `src/pages/`：页面路由
- `src/components/`：组件（含 React Islands）
- `public/twemoji/`：Twemoji SVG 资源输出目录
- `public/favicon-*.png`、`public/favicon.ico`：favicon 输出
- `dist/`：构建产物（无需手动编辑）

## 贴纸工作流

- 将贴纸图片放入 `src/assets/stickers/`（PNG/JPG）
- 自动生成 metadata（推荐）：
  - 设置 `GOOGLE_GENERATIVE_AI_API_KEY` 或 `GEMINI_API_KEY`
  - 运行 `pnpm generate-metadata`
  - 脚本会生成/更新 `src/data/stickers-generated.ts`
- `src/data/stickers-generated.ts` 可手动微调，但再次运行脚本会覆盖

## Twemoji 资源

- 运行 `pnpm fetch-twemoji` 以下载贴纸对应 emoji 的 SVG
- 可选环境变量：`TWEMOJI_VERSION`、`TWEMOJI_BASE_URL`

## Git/提交规范

- 提交信息使用 Conventional Commits（如 `feat(ui): add sticker filter`）

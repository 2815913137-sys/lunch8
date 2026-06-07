# 午饭搭子｜分支逻辑优化版 GitHub 部署包

这是根据《午饭搭子网页 PRD 需求文档｜分支逻辑优化版》生成的可部署前端项目。

## 本次重点

- 一人食与匹配午饭搭子拆分为两个独立业务分支。
- `solo` 分支不展示：发送给搭子、午饭搭子、聊天确认、搭子评价、交换联系方式。
- `buddy` 分支保留：发送餐厅、搭子匹配、发起邀约、聊天确认、餐厅评价 + 搭子评价。
- 使用 Vite 构建，适合直接部署到 Vercel。

## 项目结构

```text
lunch-buddy-branch-optimized/
├─ index.html
├─ package.json
├─ vercel.json
├─ src/
│  ├─ main.js
│  └─ style.css
├─ public/assets/favicon.svg
└─ docs/午饭搭子_分支逻辑优化_PRD需求文档.md
```

## 本地运行

```bash
npm install
npm run dev
```

## 打包

```bash
npm run build
```

构建产物会输出到 `dist/`。

## Vercel 部署

1. 将本项目文件上传到 GitHub 仓库根目录。
2. 在 Vercel 中导入该 GitHub 仓库。
3. Vercel 会自动读取 `vercel.json`：
   - Framework: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. 点击 Deploy。

## GitHub Pages 部署

如果使用 GitHub Pages，建议先运行：

```bash
npm run build
```

再将 `dist` 目录内容发布到 Pages。

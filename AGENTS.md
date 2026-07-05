# 智能剧本创作平台

## 自动化部署配置

### Git 版本控制
- `.gitignore`: 排除敏感文件（.env*、node_modules、dist）、IDE配置、系统文件
- `.env.example`: 环境变量模板，包含 VITE_SUPABASE_URL 和 VITE_SUPABASE_ANON_KEY
- 当前分支: `onedaybot-dev`（需推送到GitHub后配置CI/CD）

### Vercel 部署
- `vercel.json`: SPA路由重定向配置，静态资源长期缓存（31536000秒），HTML文件不缓存
- `.github/workflows/deploy.yml`: GitHub Actions CI/CD，push到main分支时自动类型检查、构建并部署到Vercel
- 构建命令: `pnpm run build`，输出目录: `dist/`
- 需要配置的Vercel Secrets: VERCEL_TOKEN, VERCEL_ORG_ID, VERCEL_PROJECT_ID, VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY

### 推送GitHub步骤
1. 在GitHub创建新仓库，获取远程URL
2. 执行 `git remote add origin <URL>`
3. 如需main分支：`git checkout -b main && git push -u origin main`
4. 保持onedaybot-dev分支：`git push -u origin onedaybot-dev`
5. 在GitHub Settings > Secrets中配置Vercel所需Secrets
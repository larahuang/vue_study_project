# Vue 3 + Vite

This template should help get you started developing with Vue 3 in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about IDE Support for Vue in the [Vue Docs Scaling up Guide](https://vuejs.org/guide/scaling-up/tooling.html#ide-support).

### node & npm版本號
node 22.13.0
npm 10.9.2

### npm 改成pnpm 安裝
```
npm install -g pnpm
rm -rf node_modules
rm -rf package-lock.json
```
日常開發與 CI/CD 指令對照：
• 安裝全部套件：npm install → pnpm install（或縮寫 pnpm i）
• 安裝指定套件：npm install <pkg> → pnpm add <pkg>
• 移除套件：npm uninstall <pkg> → pnpm remove <pkg>
• 執行腳本：npm run dev → pnpm dev（或 pnpm run dev）


### 全部重新套用 .gitignore（適合大改規則時）：
```
git rm -r --cached .
git add .
git commit -m "Apply .gitignore rules"
```

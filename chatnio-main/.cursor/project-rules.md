项目技术规范 (Project Rules)
1. 技术栈 (Tech Stack)

核心框架: React 18 + TypeScript

样式方案: Tailwind CSS

UI 组件库: Shadcn/ui

状态管理: Redux Toolkit

API 请求: Axios

2. 环境配置 (Environment)

后端接口地址: VITE_API_BASE_URL=http://$ ssh root@143.198.56.183:3000

代理设置: 本地开发环境使用 Vite 代理解决跨域问题。

3. 代码风格与规范 (Coding Standards)

组件规范: 优先使用函数组件 (Function Components) 和 Hooks (useState, useEffect)。

命名规范:

组件文件/函数名: PascalCase (大驼峰)，例如 UserProfile.tsx。

变量/函数名: camelCase (小驼峰)。

类型安全: 严禁使用 any类型，必须定义明确的 TypeScript Interface 或 Type。

4. 业务逻辑约束 (Business Logic)

核心功能: 本项目为 AI 对话中转站，需严格对接 One API 规范。

鉴权: 所有受保护的路由需在 Header 中携带有效的 Authorization Token。

错误处理: 统一使用项目封装的 useToast或 message组件提示网络错误或鉴权失败。
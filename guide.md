# XingHuiSama 博客项目指南

## 项目结构

```
XinghuisamaBlogs/
├── XHBlogs/              # 博客主站（面向读者）
│   ├── app/               # Next.js App Router
│   ├── components/        # React 组件
│   ├── posts/             # Markdown 文章
│   ├── chatters/          # 碎片化内容
│   ├── data/              # 配置文件
│   └── siteConfig.ts      # 站点配置中心
├── my-blog-manager/       # 博客管理后台（博主编辑系统）
└── picture/               # 图片资源
```

---

## 技术栈

### 核心框架

| 类别 | 技术 | 版本 |
|------|------|------|
| 前端框架 | Next.js | 16.2.1 |
| UI 库 | React | 19.2.4 |
| 类型系统 | TypeScript | ^5 |
| 富文本编辑器 | Tiptap | ^3.20.5 |

### 样式方案

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| CSS 框架 | Tailwind CSS | ^4 | 原子化 CSS |
| 排版插件 | @tailwindcss/typography | ^0.5.19 | 文章内容排版 |
| PostCSS | @tailwindcss/postcss | ^4 | Tailwind v4 集成 |

### 动画与交互

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 动画库 | Framer Motion | ^12.38.0 | 页面过渡、组件动画 |
| 图标库 | Lucide React | ^1.7.0 | SVG 图标 |

### 内容处理

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| Markdown 解析 | gray-matter | ^4.0.3 | 解析 frontmatter |
| Markdown 转换 | remark/rehype | ^11-16 | Markdown → HTML |
| 代码高亮 | highlight.js | ^11.11.1 | 代码语法高亮 |

### 外部集成

| 类别 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 评论系统 | Gitalk | ^1.8.0 | GitHub Issues 评论 |
| AI 对话 | OpenAI SDK | ^6.33.0 | Gemini API 调用 |

---

## 前端风格指南

### 设计哲学

- **毛玻璃效果 (Glassmorphism)** - 半透明磨砂质感
- **极简主义** - 干净、留白、聚焦内容
- **昼夜双主题** - 完整实现的明暗切换
- **流畅动画** - 有呼吸感、不过度

### 颜色系统

```css
/* 浅色模式 */
背景: slate-50 (#f8fafc)
文字: slate-900 (#0f172a)
边框: white/40

/* 深色模式 */
背景: slate-950 (#020617)
文字: slate-100 (#f1f5f9)
边框: white/10

/* 主色调 */
indigo-500 / indigo-400

/* 背景渐变（可选）*/
#a18cd1 → #fbc2eb → #a1c4fd → #c2e9fb
```

### 字体系统

```css
/* 中文衬线字体 - 文章、标题 */
font-family: var(--font-serif)

/* Google Fonts */
- Noto Serif SC (字重: 400, 700, 900)
- Geist Sans
- Geist Mono

/* 标题样式 */
font-weight: 900
letter-spacing: -0.02em
```

### 组件样式规范

#### 毛玻璃卡片

```tsx
<div className="
  bg-white/40 dark:bg-slate-800/50
  backdrop-blur-md
  border border-white/40 dark:border-white/10
  shadow-xl
  rounded-3xl
  p-6 md:p-12
">
```

#### 导航栏

```tsx
<nav className="
  bg-white/40 dark:bg-slate-900/50
  backdrop-blur-xl
  border-b border-white/20 dark:border-white/5
  shadow-sm
">
```

#### 悬浮播放器（胶囊形）

```tsx
<div className="
  bg-white/70 dark:bg-slate-800/80
  backdrop-blur-xl
  border border-white/40 dark:border-white/10
  shadow-2xl
  p-2 pr-4
  rounded-full
">
```

#### 按钮样式

```tsx
// 社交按钮
<button className="
  w-10 h-10
  rounded-xl
  bg-white/50 dark:bg-slate-700/50
  hover:bg-indigo-500 hover:text-white
  border border-white/40 dark:border-white/10
  shadow-sm
  hover:scale-110 active:scale-95
  transition-all duration-300
" />

// 主题切换按钮
<button className="
  rounded-3xl
  backdrop-blur-md
  border shadow-xl
  bg-gradient-to-tr from-sky-300 to-yellow-200  // 日间
  dark:from-indigo-900 dark:to-slate-800        // 夜间
" />
```

### 动画时长

| 动画类型 | 时长 |
|----------|------|
| 微交互 (hover) | 300ms |
| 标准过渡 | 500-700ms |
| 页面过渡 | 800-1000ms |
| 加载动画 | 4000ms (重复) |

### 间距系统

```tsx
// 页面容器
w-[90%] max-w-6xl mx-auto

// 卡片内边距
p-6, p-8, md:p-12

// 卡片间距
gap-6

// 圆角
rounded-3xl  // 主要
rounded-xl    // 次要
rounded-full  // 按钮、标签
```

### 响应式断点

```tsx
// 移动优先策略
md: col-span-7      // ≥768px
lg: w-[320px]       // ≥1024px
hidden md:flex       // ≥768px 显示
```

### 背景特效

| 特效 | 适用模式 | 描述 |
|------|----------|------|
| 樱花飘落 | 浅色 | 40片花瓣从顶部飘落 |
| 萤火虫 | 深色 | 50个发光粒子漂浮 |
| 风草摇曳 | 全天 | 150根草随风摆动 |
| 弹幕背景 | 可选 | 文字从右向左滚动 |

### 代码高亮主题

```css
/* 使用 atom-one-dark 风格 */
.hljs {
  background: transparent !important;
}
```

### 滚动条样式

```css
/* WebKit 浏览器 */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-thumb {
  background: rgba(99, 102, 241, 0.3);
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: rgba(99, 102, 241, 0.8);
}
```

---

## AI 代码生成提示词

当需要生成新的组件或页面时，使用以下提示词：

### 基础组件提示词

```
【任务】创建一个新的 [组件名称]

【风格要求】
1. 使用 Tailwind CSS v4
2. 毛玻璃效果: bg-white/40 dark:bg-slate-800/50 backdrop-blur-md
3. 边框: border border-white/40 dark:border-white/10
4. 圆角: rounded-3xl
5. 阴影: shadow-xl
6. 支持暗黑模式 (使用 dark: 前缀)
7. 使用 Framer Motion 添加流畅动画
8. 响应式设计，优先考虑移动端

【动画要求】
- 入口动画: fade-in + slide-up
- 悬停效果: scale-105 或 translate-y-1
- 过渡时长: 300-500ms
- 使用 ease-out 缓动函数

【颜色】
- 主色: indigo-500 / indigo-400
- 成功: green-500
- 警告: amber-500
- 错误: red-500
- 文字: slate-900 (浅) / slate-100 (深)
```

### 页面级别提示词

```
【任务】创建一个新的 [页面名称]

【布局要求】
- 使用 w-[90%] max-w-6xl mx-auto 容器
- 移动端单列，平板/桌面多列布局
- 保持足够的留白 (gap-6 到 gap-12)

【组件层级】
1. 页面容器
2. 区块容器 (毛玻璃卡片)
3. 内容元素

【导航集成】
- 使用 Navbar 组件
- 添加 page transition 包装

【SEO 考虑】
- 使用 generateMetadata
- 添加 Open Graph 标签
```

### 交互组件提示词

```
【任务】创建一个 [交互组件名称]

【交互要求】
- 涟漪效果 (click effect)
- 拖拽支持 (可选)
- 键盘导航 (accessibility)
- 手势支持 (移动端)

【状态管理】
- 使用 React useState/useReducer
- 动画状态使用 Framer Motion
- 避免不必要的重渲染

【性能考虑】
- 使用 React.memo 优化
- 懒加载大型组件
- 动画使用 will-change 优化
```

---

## Tiptap 编辑器配置

```tsx
// 编辑器扩展列表
const extensions = [
  StarterKit,
  Underline,
  Link.configure({ openOnClick: false }),
  Image,
  Highlight,
  TextAlign.configure({ types: ['heading', 'paragraph'] }),
  TaskList,
  TaskItem.configure({ nested: true }),
  TextStyle,
  Color,
  Underline,
  Subscript,
  Superscript,
  Placeholder.configure({ placeholder: '开始写作...' }),
]
```

---

## 环境变量

```env
# AI 对话
GEMINI_API_KEY=your_api_key
OPENAI_API_KEY=your_api_key

# Gitalk 评论
GITALK_CLIENT_ID=your_client_id
GITALK_CLIENT_SECRET=your_client_secret
GITALK_REPO=your_repo
GITALK_OWNER=your_github_username

# 网易云音乐 (可选)
NEXT_PUBLIC_MUSIC_ID=your_music_id
```

---

## 常用脚本

```bash
# 开发
npm run dev

# 构建
npm run build

# 生产预览
npm run start

# 代码检查
npm run lint
```

---

## 设计资源

| 资源 | 链接/备注 |
|------|-----------|
| Tailwind CSS | https://tailwindcss.com |
| Framer Motion | https://www.framer.com/motion |
| Lucide Icons | https://lucide.dev |
| Tiptap | https://tipt.dev |
| Google Fonts | Noto Serif SC, Geist |

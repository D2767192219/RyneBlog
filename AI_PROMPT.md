# AI 前端开发完整提示词

> 当你需要让 AI 从头生成或重建这个博客项目时，使用以下完整提示词。

---

## 完整项目生成提示词

```
你是一个专业的 Next.js 全栈开发者。请根据以下规范，从零开始构建一个现代化的个人博客系统。

## 项目概览

创建一个名为 "XHBlogs" 的个人博客系统，包含：
- 博客前台展示站点 (XHBlogs)
- 博主后台管理编辑器 (my-blog-manager)

## 技术栈

### 核心依赖
- next: 16.2.1
- react: 19.2.4
- typescript: ^5
- tailwindcss: ^4
- @tailwindcss/typography: ^0.5.19
- @tailwindcss/postcss: ^4
- framer-motion: ^12.38.0
- lucide-react: ^1.7.0
- @tiptap/react: ^3.20.5
- @tiptap/starter-kit: ^3.20.5
- gray-matter: ^4.0.3
- highlight.js: ^11.11.1
- gitalk: ^1.8.0

### 项目结构
```
my-blog/
├── app/                    # Next.js App Router
│   ├── layout.tsx          # 根布局（含 Navbar）
│   ├── page.tsx           # 首页
│   ├── posts/             # 博客文章路由
│   │   └── [slug]/
│   │       └── page.tsx   # 文章详情页
│   ├── chatters/          # 碎片化内容
│   ├── photowall/         # 照片墙
│   ├── music/             # 音乐页面
│   ├── about/             # 关于页面
│   ├── globals.css        # 全局样式
│   └── providers.tsx      # 全局 Providers
├── components/            # 组件目录
│   ├── Navbar.tsx
│   ├── ThemeProvider.tsx
│   ├── BackgroundEffects.tsx
│   ├── FloatingPlayer.tsx
│   ├── Comments.tsx
│   ├── ClientTOC.tsx
│   ├── SplashScreen.tsx
│   └── ui/                # 基础 UI 组件
├── posts/                 # Markdown 文章
├── data/                  # 数据配置
│   └── siteConfig.ts
├── lib/                   # 工具函数
│   ├── posts.ts          # 文章读取
│   └── utils.ts
└── public/               # 静态资源
```

## 设计系统

### 整体风格
- **主题**: 日式极简 + 毛玻璃效果 (Glassmorphism)
- **昼夜双主题**: 完整实现的明暗切换
- **动画哲学**: 流畅、自然、有呼吸感
- **个性元素**: 赛博朋克猫咪管家、可交互背景

### 颜色方案

```typescript
// 浅色模式
const lightTheme = {
  background: 'slate-50',
  foreground: 'slate-900',
  card: 'white/40',
  cardBorder: 'white/40',
  primary: 'indigo-500',
  accent: 'purple-500',
  muted: 'slate-200',
}

// 深色模式
const darkTheme = {
  background: 'slate-950',
  foreground: 'slate-100',
  card: 'slate-800/50',
  cardBorder: 'white/10',
  primary: 'indigo-400',
  accent: 'purple-400',
  muted: 'slate-800',
}
```

### 字体配置

```css
/* globals.css */
@import "tailwindcss";

@theme {
  --font-serif: "Noto Serif SC", "Songti SC", "SimSun", serif;
}

body {
  font-family: var(--font-serif);
  letter-spacing: 0.02em;
}

h1, h2, h3, h4, h5, h6 {
  font-weight: 900;
  letter-spacing: -0.02em;
}
```

### 组件样式规范

#### 1. 毛玻璃卡片
```tsx
<div className="
  bg-white/40
  dark:bg-slate-800/50
  backdrop-blur-md
  border border-white/40
  dark:border-white/10
  shadow-xl
  rounded-3xl
  p-6 md:p-8 lg:p-12
">
```

#### 2. 导航栏
```tsx
<nav className="
  fixed top-0 left-0 right-0 z-50
  bg-white/40 dark:bg-slate-900/50
  backdrop-blur-xl
  border-b border-white/20 dark:border-white/5
  shadow-sm
  px-6 py-4
">
```

#### 3. 悬浮播放器（胶囊形）
```tsx
<div className="
  fixed bottom-4 right-4 z-50
  bg-white/70 dark:bg-slate-800/80
  backdrop-blur-xl
  border border-white/40 dark:border-white/10
  shadow-2xl
  p-2 pr-4
  rounded-full
  flex items-center gap-3
">
```

#### 4. 按钮样式
```tsx
// 基础按钮
<button className="
  px-6 py-3
  bg-indigo-500 hover:bg-indigo-600
  text-white
  rounded-full
  shadow-lg shadow-indigo-500/30
  hover:scale-105 active:scale-95
  transition-all duration-300
">
  按钮文字
</button>

// 图标按钮
<button className="
  w-10 h-10
  rounded-xl
  bg-white/50 dark:bg-slate-700/50
  hover:bg-indigo-500 hover:text-white
  border border-white/40 dark:border-white/10
  shadow-sm
  hover:scale-110 active:scale-95
  transition-all duration-300
">
  <Icon className="w-5 h-5" />
</button>

// 主题切换按钮
<button className="
  rounded-3xl
  backdrop-blur-md
  border shadow-xl
  bg-gradient-to-tr from-sky-300 to-yellow-200
  dark:from-indigo-900 dark:to-slate-800
  hover:scale-105 active:scale-95
  transition-all duration-500
  p-2
">
  {/* 太阳/月亮图标切换 */}
</button>
```

#### 5. 输入框
```tsx
<input className="
  w-full
  bg-white/50 dark:bg-slate-800/50
  border border-white/40 dark:border-white/10
  rounded-xl
  px-4 py-3
  backdrop-blur-sm
  focus:outline-none focus:ring-2 focus:ring-indigo-500/50
  placeholder:text-slate-400
  transition-all duration-300
">
```

#### 6. 标签/徽章
```tsx
<span className="
  inline-block
  px-3 py-1
  bg-indigo-500/10 dark:bg-indigo-400/20
  text-indigo-600 dark:text-indigo-400
  rounded-full
  text-sm font-medium
">
  标签文字
</span>
```

### 动画规范

```tsx
// 页面过渡
<motion.div
  initial={{ y: 20, opacity: 0 }}
  animate={{ y: 0, opacity: 1 }}
  exit={{ y: -20, opacity: 0 }}
  transition={{ ease: "easeOut", duration: 0.8 }}
>

// 卡片悬停
hover:scale-[1.02] hover:-translate-y-1
transition-all duration-500

// 微交互
hover:scale-105 active:scale-95
transition-all duration-300

// 涟漪效果
// Canvas 覆盖层，监听 click 事件
// 从点击位置扩散，opacity 渐变为 0
// 颜色: rgba(129, 140, 248, 0.6)
```

### 间距系统

```tsx
// 页面容器
max-w-6xl mx-auto px-4 sm:px-6 lg:px-8

// 卡片间距
gap-4 sm:gap-6 lg:gap-8

// 内边距
p-4 sm:p-6 lg:p-8

// 圆角
rounded-full  // 按钮、标签、胶囊
rounded-xl     // 输入框、小按钮
rounded-3xl    // 卡片、容器
```

### 响应式断点

```tsx
// 移动优先
// sm: 640px
// md: 768px
// lg: 1024px
// xl: 1280px

// 示例
grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3
hidden md:block
text-sm md:text-base lg:text-lg
```

## 核心组件实现

### 1. 主题切换 (ThemeProvider)

```tsx
// components/ThemeProvider.tsx
"use client";

import { createContext, useContext, useEffect, useState } from "react";

type Theme = "light" | "dark";

const ThemeContext = createContext<{
  theme: Theme;
  toggleTheme: () => void;
}>({
  theme: "light",
  toggleTheme: () => {},
});

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");

  useEffect(() => {
    const stored = localStorage.getItem("theme") as Theme;
    if (stored) {
      setTheme(stored);
      document.documentElement.classList.toggle("dark", stored === "dark");
    }
  }, []);

  const toggleTheme = () => {
    const newTheme = theme === "light" ? "dark" : "light";
    setTheme(newTheme);
    localStorage.setItem("theme", newTheme);
    document.documentElement.classList.toggle("dark", newTheme === "dark");
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export const useTheme = () => useContext(ThemeContext);
```

### 2. 导航栏 (Navbar)

```tsx
// components/Navbar.tsx
"use client";

import { useTheme } from "./ThemeProvider";
import { Menu, X, Sun, Moon } from "lucide-react";
import { motion, AnimatePresence } from "framer-motion";
import { useState } from "react";

const navLinks = [
  { href: "/", label: "首页" },
  { href: "/posts", label: "文章" },
  { href: "/chatters", label: "碎片" },
  { href: "/photowall", label: "相册" },
  { href: "/music", label: "音乐" },
  { href: "/about", label: "关于" },
];

export default function Navbar() {
  const { theme, toggleTheme } = useTheme();
  const [mobileOpen, setMobileOpen] = useState(false);

  return (
    <nav className="
      fixed top-0 left-0 right-0 z-50
      bg-white/40 dark:bg-slate-900/50
      backdrop-blur-xl
      border-b border-white/20 dark:border-white/5
    ">
      <div className="max-w-6xl mx-auto px-4">
        <div className="flex items-center justify-between h-16">
          {/* Logo */}
          <a href="/" className="text-xl font-black">
            XingHui
          </a>

          {/* Desktop Nav */}
          <div className="hidden md:flex items-center gap-8">
            {navLinks.map((link) => (
              <a
                key={link.href}
                href={link.href}
                className="text-sm font-medium hover:text-indigo-500 transition-colors"
              >
                {link.label}
              </a>
            ))}
          </div>

          {/* Theme Toggle */}
          <button
            onClick={toggleTheme}
            className="rounded-full p-2 hover:bg-white/20 transition-colors"
          >
            {theme === "light" ? <Moon className="w-5 h-5" /> : <Sun className="w-5 h-5" />}
          </button>

          {/* Mobile Menu Button */}
          <button
            onClick={() => setMobileOpen(!mobileOpen)}
            className="md:hidden p-2"
          >
            {mobileOpen ? <X /> : <Menu />}
          </button>
        </div>
      </div>

      {/* Mobile Nav */}
      <AnimatePresence>
        {mobileOpen && (
          <motion.div
            initial={{ opacity: 0, height: 0 }}
            animate={{ opacity: 1, height: "auto" }}
            exit={{ opacity: 0, height: 0 }}
            className="md:hidden bg-white/80 dark:bg-slate-900/80 backdrop-blur-xl"
          >
            <div className="px-4 py-4 space-y-2">
              {navLinks.map((link) => (
                <a
                  key={link.href}
                  href={link.href}
                  className="block py-2 text-sm font-medium"
                >
                  {link.label}
                </a>
              ))}
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </nav>
  );
}
```

### 3. 樱花飘落效果 (Sakura)

```tsx
// components/Sakura.tsx
"use client";

import { useEffect, useRef } from "react";

interface SakuraPiece {
  x: number;
  y: number;
  size: number;
  opacity: number;
  speed: number;
  rotation: number;
  rotationSpeed: number;
}

export default function Sakura() {
  const canvasRef = useRef<HTMLCanvasElement>(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    const resize = () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    };
    resize();
    window.addEventListener("resize", resize);

    const petals: SakuraPiece[] = Array.from({ length: 40 }, () => ({
      x: Math.random() * window.innerWidth,
      y: Math.random() * window.innerHeight - window.innerHeight,
      size: 8 + Math.random() * 8,
      opacity: 0.4 + Math.random() * 0.4,
      speed: 1 + Math.random() * 2,
      rotation: Math.random() * 360,
      rotationSpeed: 1 + Math.random() * 2,
    }));

    let animationId: number;

    const animate = () => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      petals.forEach((petal) => {
        petal.y += petal.speed;
        petal.x += Math.sin(petal.y / 50) * 0.5;
        petal.rotation += petal.rotationSpeed;

        if (petal.y > canvas.height + 20) {
          petal.y = -20;
          petal.x = Math.random() * canvas.width;
        }

        ctx.save();
        ctx.translate(petal.x, petal.y);
        ctx.rotate((petal.rotation * Math.PI) / 180);
        ctx.globalAlpha = petal.opacity;
        ctx.fillStyle = "rgba(255, 182, 193, 0.8)";
        ctx.shadowColor = "rgba(255, 182, 193, 0.6)";
        ctx.shadowBlur = 5;
        ctx.beginPath();
        ctx.ellipse(0, 0, petal.size, petal.size * 0.6, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      });

      animationId = requestAnimationFrame(animate);
    };

    animate();

    return () => {
      window.removeEventListener("resize", resize);
      cancelAnimationFrame(animationId);
    };
  }, []);

  return (
    <canvas
      ref={canvasRef}
      className="fixed inset-0 pointer-events-none z-0"
      style={{ opacity: 0.6 }}
    />
  );
}
```

### 4. 萤火虫效果 (Fireflies)

```tsx
// components/Fireflies.tsx
"use client";

import { useEffect, useRef } from "react";

interface Firefly {
  x: number;
  y: number;
  radius: number;
  opacity: number;
  speedX: number;
  speedY: number;
  pulseSpeed: number;
  pulseOffset: number;
}

export default function Fireflies() {
  const canvasRef = useRef<HTMLCanvasElement>(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    const resize = () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    };
    resize();
    window.addEventListener("resize", resize);

    const fireflies: Firefly[] = Array.from({ length: 50 }, () => ({
      x: Math.random() * window.innerWidth,
      y: Math.random() * window.innerHeight,
      radius: 1.5 + Math.random() * 1.5,
      opacity: 0,
      speedX: (Math.random() - 0.5) * 0.3,
      speedY: (Math.random() - 0.5) * 0.3,
      pulseSpeed: 0.01 + Math.random() * 0.02,
      pulseOffset: Math.random() * Math.PI * 2,
    }));

    let animationId: number;
    let time = 0;

    const animate = () => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      time += 1;

      fireflies.forEach((fly) => {
        fly.x += fly.speedX;
        fly.y += fly.speedY;

        if (fly.x < 0 || fly.x > canvas.width) fly.speedX *= -1;
        if (fly.y < 0 || fly.y > canvas.height) fly.speedY *= -1;

        const pulse = Math.sin(time * fly.pulseSpeed + fly.pulseOffset);
        fly.opacity = Math.max(0.2, Math.min(1, 0.5 + pulse * 0.5));

        ctx.beginPath();
        ctx.arc(fly.x, fly.y, fly.radius, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(200, 255, 200, ${fly.opacity})`;
        ctx.shadowColor = `rgba(100, 255, 150, ${fly.opacity * 0.8})`;
        ctx.shadowBlur = 10;
        ctx.fill();
      });

      animationId = requestAnimationFrame(animate);
    };

    animate();

    return () => {
      window.removeEventListener("resize", resize);
      cancelAnimationFrame(animationId);
    };
  }, []);

  return (
    <canvas
      ref={canvasRef}
      className="fixed inset-0 pointer-events-none z-0"
    />
  );
}
```

### 5. 毛玻璃卡片组件

```tsx
// components/ui/GlassCard.tsx
"use client";

import { motion } from "framer-motion";
import { ReactNode } from "react";

interface GlassCardProps {
  children: ReactNode;
  className?: string;
  hover?: boolean;
}

export function GlassCard({ children, className = "", hover = true }: GlassCardProps) {
  return (
    <motion.div
      whileHover={hover ? { scale: 1.02, y: -4 } : undefined}
      transition={{ duration: 0.3 }}
      className={`
        bg-white/40 dark:bg-slate-800/50
        backdrop-blur-md
        border border-white/40 dark:border-white/10
        shadow-xl
        rounded-3xl
        p-6 md:p-8
        ${className}
      `}
    >
      {children}
    </motion.div>
  );
}
```

### 6. 点击涟漪效果

```tsx
// components/ClickEffect.tsx
"use client";

import { useEffect, useRef } from "react";

interface Ripple {
  x: number;
  y: number;
  size: number;
  opacity: number;
  id: number;
}

export default function ClickEffect() {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const ripplesRef = useRef<Ripple[]>([]);
  const idRef = useRef(0);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    const resize = () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    };
    resize();
    window.addEventListener("resize", resize);

    const handleClick = (e: MouseEvent) => {
      ripplesRef.current.push({
        x: e.clientX,
        y: e.clientY,
        size: 0,
        opacity: 0.6,
        id: idRef.current++,
      });
    };

    window.addEventListener("click", handleClick);

    let animationId: number;

    const animate = () => {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      ripplesRef.current = ripplesRef.current.filter((ripple) => {
        ripple.size += 4;
        ripple.opacity -= 0.02;

        if (ripple.opacity <= 0) return false;

        ctx.beginPath();
        ctx.arc(ripple.x, ripple.y, ripple.size, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(129, 140, 248, ${ripple.opacity})`;
        ctx.lineWidth = 2;
        ctx.shadowBlur = 15;
        ctx.shadowColor = `rgba(129, 140, 248, ${ripple.opacity})`;
        ctx.stroke();

        return true;
      });

      animationId = requestAnimationFrame(animate);
    };

    animate();

    return () => {
      window.removeEventListener("resize", resize);
      window.removeEventListener("click", handleClick);
      cancelAnimationFrame(animationId);
    };
  }, []);

  return (
    <canvas
      ref={canvasRef}
      className="fixed inset-0 pointer-events-none z-[9999]"
    />
  );
}
```

## 页面实现指南

### 首页布局

```
┌─────────────────────────────────────────────────────────┐
│  Navbar (毛玻璃固定顶部)                                 │
├─────────────────────────────────────────────────────────┤
│  背景特效 (樱花/萤火虫/风草)                             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  博客统计    │  │  最新文章    │  │  博主卡片   │     │
│  │  仪表盘     │  │  列表        │  │  Profile   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  网易云音乐悬浮播放器 (右下角固定)               │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 文章页面布局

```
┌─────────────────────────────────────────────────────────┐
│  Navbar                                                │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  文章标题 (h1, 居中, 大字号)                    │   │
│  │  元信息 (日期、分类、标签)                       │   │
│  │  封面图 (可选)                                   │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌──────────┐  ┌────────────────────────────────────┐   │
│  │ 文章目录 │  │  文章正文                          │   │
│  │ (TOC)   │  │  (prose 排版)                      │   │
│  │         │  │                                    │   │
│  │         │  │  代码块高亮                        │   │
│  │         │  │                                    │   │
│  └──────────┘  └────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Gitalk 评论区                                   │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Markdown 处理

### Frontmatter 结构

```yaml
---
title: "文章标题"
date: "2024-01-15"
tags: ["标签1", "标签2"]
categories: ["分类"]
cover: "/images/cover.jpg"
excerpt: "文章摘要"
---
```

### 渲染流程

```typescript
// lib/posts.ts
import fs from "fs";
import path from "path";
import matter from "gray-matter";
import { remark } from "remark";
import html from "remark-html";

const postsDirectory = path.join(process.cwd(), "posts");

export function getSortedPostsData() {
  const fileNames = fs.readdirSync(postsDirectory);
  const allPostsData = fileNames.map((fileName) => {
    const slug = fileName.replace(/\.md$/, "");
    const fullPath = path.join(postsDirectory, fileName);
    const fileContents = fs.readFileSync(fullPath, "utf8");
    const { data } = matter(fileContents);

    return {
      slug,
      ...(data as { title: string; date: string; tags: string[]; cover?: string }),
    };
  });

  return allPostsData.sort((a, b) => (a.date < b.date ? 1 : -1));
}

export async function getPostData(slug: string) {
  const fullPath = path.join(postsDirectory, `${slug}.md`);
  const fileContents = fs.readFileSync(fullPath, "utf8");
  const { data, content } = matter(fileContents);

  const processedContent = await remark()
    .use(html)
    .process(content);
  const contentHtml = processedContent.toString();

  return {
    slug,
    contentHtml,
    ...(data as { title: string; date: string; tags: string[]; cover?: string }),
  };
}
```

## SEO 与 Metadata

```tsx
// app/posts/[slug]/page.tsx
import { Metadata } from "next";

interface Props {
  params: Promise<{ slug: string }>;
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  const postData = await getPostData(slug);

  return {
    title: `${postData.title} | XingHui Blog`,
    description: postData.excerpt,
    openGraph: {
      title: postData.title,
      description: postData.excerpt,
      images: [postData.cover || "/default-cover.jpg"],
    },
  };
}
```

## 环境变量

```env
# .env.local

# AI 对话 (可选)
GEMINI_API_KEY=
OPENAI_API_KEY=

# Gitalk 评论
GITALK_CLIENT_ID=
GITALK_CLIENT_SECRET=
GITALK_REPO=
GITALK_OWNER=
GITALK_ADMIN=

# 网易云音乐 (可选)
NEXT_PUBLIC_MUSIC_ID=867647920
```

## 构建与部署

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

### next.config.ts

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    unoptimized: true,
  },
  output: "export",  // 或 standalone
};

export default nextConfig;
```

## 开发规范

### 命名规范
- 组件: PascalCase (e.g., `Navbar.tsx`)
- 函数: camelCase (e.g., `getPostData`)
- 常量: UPPER_SNAKE_CASE (e.g., `MAX_POSTS`)
- CSS 类: kebab-case + Tailwind 工具类

### 代码风格
- 使用 TypeScript strict 模式
- 组件使用 `"use client"` 指令标记客户端组件
- 优先使用 Server Components
- 动画使用 Framer Motion
- 图标使用 Lucide React

### 性能优化
- 图片使用 Next.js Image 组件
- 大组件使用 dynamic import 懒加载
- 动画使用 `will-change` 优化
- 使用 React.memo 避免不必要的重渲染

---

## 示例：生成完整首页

```
请生成博客首页，包含：

1. 顶部毛玻璃导航栏
   - Logo "XingHui"
   - 链接: 首页、文章、碎片、相册、音乐、关于
   - 右侧: 主题切换按钮 (太阳/月亮图标切换动画)

2. 背景特效
   - 浅色模式: 樱花飘落
   - 深色模式: 萤火虫漂浮

3. 主内容区 (max-w-6xl, 居中)
   - 统计卡片: 3列网格，显示 文章数、访问量、字数
   - 最新文章列表: 毛玻璃卡片，显示最近5篇文章
   - 博主信息卡片: 头像、简介、社交链接

4. 右下角悬浮播放器
   - 胶囊形状毛玻璃
   - 显示当前歌曲名和播放/暂停按钮
   - 使用网易云音乐 API

5. 页面过渡动画
   - 使用 Framer Motion
   - 初始: opacity 0, y 20
   - 进入: opacity 1, y 0
   - 时长: 0.8s, ease-out

6. 点击涟漪效果
   - Canvas 全屏覆盖
   - 点击位置扩散圆环
   - 颜色: 靛蓝色 rgba(129, 140, 248, 0.6)
```

---

这就是完整的 AI 前端开发提示词！复制上面的内容发送给 AI 即可生成完整的博客前端。

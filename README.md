# LuckyPacket - Crypto Red Packets on Base

一个现代化的 Web3 红包应用，让用户可以轻松在 Base 网络上发送和接收加密货币红包。

## 功能特性

- 🎁 **创建红包**: 快速创建加密货币红包，设置数量、金额等参数
- 💰 **领取红包**: 一键领取随机金额的加密货币
- 📋 **任务红包**: 可设置任务要求（Twitter、Discord、Farcaster 等）
- 📊 **活动统计**: 查看创建和领取的红包历史
- 🏆 **排行榜**: 查看社区互动排行榜
- 👤 **个人档案**: 管理个人信息和成就
- 🌓 **暗黑模式**: 支持明暗主题切换
- 📱 **响应式设计**: 适配手机、平板和桌面

## 响应式设计特性

本项目已增强为完全响应式设计，支持以下设备：

### 移动端 (< 1024px)
- 底部导航栏
- 全宽布局
- 触摸优化的交互元素
- 横向滚动的卡片列表

### 桌面端 (≥ 1024px)
- 顶部导航栏
- 容器居中布局（最大宽度 1280px）
- 网格布局的卡片展示
- 增强的悬停效果
- 优化的间距和字体大小

## 技术栈

- **React 18** + **TypeScript** - 前端框架
- **Vite** - 构建工具
- **React Router** - 路由管理
- **Tailwind CSS** - 样式框架
- **Material Symbols** - 图标库

## 页面列表

1. **欢迎页** (`/`) - 首次使用的引导页面
2. **钱包连接** (`/wallet-connect`) - 连接 Web3 钱包
3. **首页** (`/home`) - 热门红包和活动动态
4. **创建红包** (`/create`) - 创建新的红包
5. **红包详情** (`/packet/:id`) - 查看红包详情和任务
6. **个人档案** (`/profile`) - 查看个人信息和设置
7. **活动** (`/activity`) - 红包创建和领取历史
8. **排行榜** (`/leaderboard`) - 社区排行榜
9. **创作者仪表板** (`/creator-dashboard`) - 创作者数据统计和分析
10. **通知中心** (`/notifications`) - 查看所有通知消息
11. **创建成功** (`/packet-success`) - 红包创建成功页面
12. **领取成功** (`/claim-success`) - 领取红包成功页面

## 设计特点

- 使用 **Plus Jakarta Sans** 字体
- **Material Symbols** 图标系统
- Tailwind CSS 实用类设计
- 完全响应式布局
- 暗黑模式支持
- 流畅的动画效果
- 玻璃态效果 (Glassmorphism)

## 部署方式

### 静态部署

这些文件是已经构建好的静态文件，可以直接部署到任何静态网站托管服务：

- **Vercel**: 拖拽 `index.html` 所在目录到 Vercel
- **Netlify**: 上传整个文件夹到 Netlify
- **GitHub Pages**: 推送到 gh-pages 分支
- **Cloudflare Pages**: 连接 Git 仓库自动部署

### 本地预览

使用任何简单的 HTTP 服务器：

```bash
# 使用 Python
python -m http.server 8000

# 使用 Node.js
npx serve -s .

# 使用 PHP
php -S localhost:8000
```

然后在浏览器中访问 `http://localhost:8000`

## 响应式断点

项目使用以下 Tailwind CSS 断点：

- **xs**: 475px
- **sm**: 640px (小屏幕)
- **md**: 768px (平板)
- **lg**: 1024px (桌面)
- **xl**: 1280px (大桌面)
- **2xl**: 1536px (超大屏幕)

## 色彩系统

### 主色调
- **Primary**: #ea2a33 (红色)
- **Background Light**: #f8f6f6 (浅灰)
- **Background Dark**: #211111 (深色)

### 功能色
- **Accent Blue**: #007AFF
- **Accent Green**: #34C759
- **Accent Orange**: #FF9500
- **Success**: #00B87A
- **Warning**: #FFAA00

## 许可证

MIT

## 源码

完整的源码位于：`/Users/ruolynnchen/Documents/GitHub/lp-dapp-design-stitch-v1`

## 构建信息

- 构建时间: 2025年
- React 版本: 18.2.0
- Vite 版本: 5.0.8
- Tailwind CSS: 3.3.6


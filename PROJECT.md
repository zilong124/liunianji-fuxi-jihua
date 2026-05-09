# Project Overview

## Project Name

六年级复习计划及实施

## Description

为小学六年级（小升初）生成涵盖语文、数学、英语的全面复习计划 HTML 页面。响应式设计：桌面端单页长滚动 + 手机端底部 5 Tab 栏。支持 PWA 安装到主屏幕及离线访问。

## Tech Stack

- Language: HTML + CSS + Vanilla JS
- Framework: 无（零外部依赖）
- Database: 无（localStorage 持久化，4 键）
- PWA: Service Worker (cache-first) + Web App Manifest
- Icons: PNG（Pillow 生成，支持 Android + iOS）

## Key Files

| 文件 | 说明 |
|------|------|
| `六年级复习计划.html` | 主页面（2313行，桌面+手机响应式） |
| `manifest.json` | PWA 配置（display:standalone, theme_color, icons） |
| `sw.js` | Service Worker（cache-first，离线缓存） |
| `icon-192.png` | PWA 图标 192x192 |
| `icon-512.png` | PWA 图标 512x512 |
| `icon-180.png` | iOS apple-touch-icon 180x180 |
| `style-preview.html` | 设计阶段视觉预览 |
| `docs/superpowers/specs/` | 设计规格文档 |

## Architecture

```
桌面端 (>768px):              手机端 (≤768px):
顶部固定导航（7锚点）           底部固定Tab栏（5Tab）
长滚动单页                     CSS class切换Tab页面
FAB番茄钟                      全屏遮罩番茄钟
7列打卡日历                    横滑打卡条
```

## Getting Started

1. 桌面：双击 `六年级复习计划.html` 在浏览器中打开
2. 手机 PWA：`npx serve .` → 手机浏览器访问 `http://<IP>:3000` → 添加到主屏幕
3. 无需构建或安装任何依赖

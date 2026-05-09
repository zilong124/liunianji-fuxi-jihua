# AGENTS.md

## Project

六年级复习计划及实施 — 小升初复习计划 HTML 页面（桌面+移动响应式 PWA）

## Purpose

为 AI agent 提供项目上下文，确保后续修改一致。

## Conventions

- 单文件 HTML，零外部依赖（仅 PWA 配套文件独立）
- CSS 使用 CSS 自定义属性（`--gold`, `--blue`, `--english`, `--bg-*` 等）
- JS 约 400 行，处理滚动/折叠/checklist/打卡/番茄钟/Tab 切换
- 暗色沉浸风格，主色 #d4a853（暖金，语文）、辅色 #7c8cf8（蓝紫，数学）、#56c9b6（teal，英语）
- 桌面端 >768px：顶部导航 + 锚点滚动
- 手机端 ≤768px：底部 5 Tab 栏（总览/语文/数学/英语/我的）
- 所有交互状态 localStorage 持久化，桌面手机共享同一键空间
- 内容以中文为主，代码/变量名用英文

## Key Files

- `六年级复习计划.html` — 主页面（2313行，桌面+手机响应式）
- `manifest.json` — PWA 配置
- `sw.js` — Service Worker 离线缓存
- `icon-192.png`, `icon-512.png`, `icon-180.png` — PWA 图标
- `style-preview.html` — 设计阶段视觉预览
- `docs/superpowers/specs/2026-05-09-review-plan-design.md` — 设计规格

## localStorage Keys

| Key | 用途 |
|-----|------|
| `cn-checks` | 语文清单 13 项 |
| `ma-checks` | 数学清单 15 项 |
| `en-checks` | 英语清单 15 项 |
| `daily-checks` | 每日打卡（按日期+学科） |

## Commands

- 桌面预览：双击 HTML 打开
- 手机 PWA：`npx serve .` → 手机浏览器访问 → 添加到主屏幕
- 测试：`agent-browser open <url> && agent-browser snapshot -i`

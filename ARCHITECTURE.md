# SPlayer 架构文档 / Architecture Documentation

## 📋 目录 / Table of Contents

- [项目概述 / Project Overview](#项目概述--project-overview)
- [技术栈 / Tech Stack](#技术栈--tech-stack)
- [架构设计 / Architecture Design](#架构设计--architecture-design)
- [目录结构 / Directory Structure](#目录结构--directory-structure)
- [核心模块 / Core Modules](#核心模块--core-modules)
- [数据流 / Data Flow](#数据流--data-flow)
- [部署架构 / Deployment Architecture](#部署架构--deployment-architecture)
- [设计模式 / Design Patterns](#设计模式--design-patterns)

---

## 项目概述 / Project Overview

**SPlayer** 是一个基于 Vue 3 和 Electron 构建的跨平台音乐播放器，支持 Web 端和桌面客户端。项目采用现代化的前端架构，集成了网易云音乐 API，提供了丰富的音乐播放、管理和社交功能。

**SPlayer** is a cross-platform music player built with Vue 3 and Electron, supporting both web and desktop clients. The project adopts a modern frontend architecture, integrates NetEase Cloud Music API, and provides rich music playback, management, and social features.

### 核心特性 / Core Features

- 🎵 **多平台支持** / Multi-platform: Web (PWA) + Electron Desktop
- 🎨 **现代化 UI** / Modern UI: Naive UI + 响应式设计 / Responsive Design
- 🎧 **高级音频** / Advanced Audio: Howler.js 音频引擎 + 频谱可视化 / Audio Engine + Spectrum Visualization
- 💾 **状态管理** / State Management: Pinia + 数据持久化 / Persistent State
- ☁️ **云服务集成** / Cloud Integration: 云盘上传/下载/匹配 / Upload/Download/Match

---

## 技术栈 / Tech Stack

### 前端核心 / Frontend Core

| 技术 / Technology | 版本 / Version | 用途 / Purpose |
|------------------|----------------|----------------|
| **Vue.js** | 3.5.22 | 核心框架 / Core Framework |
| **Vite** | 5.4.20 | 构建工具 / Build Tool |
| **Vue Router** | 4.5.1 | 路由管理 / Routing |
| **Pinia** | 2.3.1 | 状态管理 / State Management |
| **Naive UI** | 2.43.1 | UI 组件库 / UI Component Library |

### 桌面端 / Desktop

| 技术 / Technology | 版本 / Version | 用途 / Purpose |
|------------------|----------------|----------------|
| **Electron** | 35.7.5 | 桌面应用框架 / Desktop Framework |
| **electron-vite** | 2.3.0 | Electron 构建工具 / Build Tool |
| **electron-builder** | 26.0.12 | 应用打包 / App Packaging |
| **electron-store** | 8.2.0 | 持久化存储 / Persistent Storage |
| **electron-updater** | 6.6.2 | 自动更新 / Auto Update |

### 音频 & 媒体 / Audio & Media

| 技术 / Technology | 版本 / Version | 用途 / Purpose |
|------------------|----------------|----------------|
| **Howler.js** | 2.2.4 | 音频播放引擎 / Audio Engine |
| **PixiJS** | 7.4.3 | 频谱可视化 / Spectrum Visualization |
| **music-metadata** | 7.14.0 | 音频元数据解析 / Metadata Parsing |
| **node-taglib-sharp** | 5.2.3 | ID3 标签读写 / Tag Reading/Writing |
| **Plyr** | 3.8.3 | 视频播放器 / Video Player |

### 歌词系统 / Lyrics System

| 技术 / Technology | 版本 / Version | 用途 / Purpose |
|------------------|----------------|----------------|
| **@applemusic-like-lyrics** | 0.1.x ~ 0.2.x | Apple Music 风格歌词 / Apple Music-style Lyrics |
| Custom Parsers | - | LRC / YRC / TTML 解析 / Parsers |

### 后端 & API / Backend & API

| 技术 / Technology | 版本 / Version | 用途 / Purpose |
|------------------|----------------|----------------|
| **@neteaseapireborn/api** | 4.29.8 | 网易云音乐 API / NetEase API |
| **Express** | 4.21.2 | HTTP 服务器 / HTTP Server |
| **express-http-proxy** | 2.1.2 | API 代理 / API Proxy |
| **Axios** | 1.12.2 | HTTP 客户端 / HTTP Client |

### 工具库 / Utilities

| 技术 / Technology | 用途 / Purpose |
|------------------|----------------|
| **@vueuse/core** | Vue 组合式工具集 / Vue Composition Utilities |
| **dayjs** | 日期时间处理 / Date/Time Handling |
| **lodash-es** | 工具函数库 / Utility Library |
| **gsap** | 动画库 / Animation Library |
| **colorthief** | 颜色提取 / Color Extraction |
| **@material/material-color-utilities** | Material 配色工具 / Material Color Utils |

---

## 架构设计 / Architecture Design

### 整体架构 / Overall Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        SPlayer Application                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌────────────────────┐              ┌─────────────────────┐    │
│  │   Web (PWA) Mode   │              │   Electron Mode     │    │
│  │                    │              │                     │    │
│  │  Browser Engine    │              │  Chromium + Node    │    │
│  │  Service Worker    │              │  Main Process       │    │
│  │  IndexedDB         │              │  Preload Script     │    │
│  └─────────┬──────────┘              └──────────┬──────────┘    │
│            │                                    │               │
│            └────────────────┬───────────────────┘               │
│                             ▼                                   │
│            ┌────────────────────────────────┐                   │
│            │   Renderer Process (Vue 3)     │                   │
│            │                                │                   │
│            │  ┌──────────┐   ┌───────────┐ │                   │
│            │  │   Views  │◄──┤  Router   │ │                   │
│            │  └─────┬────┘   └───────────┘ │                   │
│            │        │                       │                   │
│            │  ┌─────▼──────────┐            │                   │
│            │  │   Components    │            │                   │
│            │  └─────┬──────────┘            │                   │
│            │        │                       │                   │
│            │  ┌─────▼──────────┐            │                   │
│            │  │   Pinia Store   │◄──────────┤ Persistent State │
│            │  │                 │            │                   │
│            │  │ • musicData     │            │                   │
│            │  │ • siteSettings  │            │                   │
│            │  │ • siteStatus    │            │                   │
│            │  │ • siteData      │            │                   │
│            │  │ • indexedDB     │            │                   │
│            │  └─────┬──────────┘            │                   │
│            │        │                       │                   │
│            │  ┌─────▼──────────┐            │                   │
│            │  │   API Layer     │            │                   │
│            │  │                 │            │                   │
│            │  │ • song.js       │            │                   │
│            │  │ • playlist.js   │            │                   │
│            │  │ • user.js       │            │                   │
│            │  │ • cloud.js      │            │                   │
│            │  │ • search.js     │            │                   │
│            │  │ • ...           │            │                   │
│            │  └─────┬──────────┘            │                   │
│            │        │                       │                   │
│            └────────┼───────────────────────┘                   │
│                     │                                           │
│            ┌────────▼──────────┐                                │
│            │   Axios (HTTP)     │                                │
│            └────────┬──────────┘                                │
│                     │                                           │
├─────────────────────┼───────────────────────────────────────────┤
│                     ▼                                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Backend Services (Electron Only)             │  │
│  │                                                           │  │
│  │  ┌────────────────────┐      ┌─────────────────────┐    │  │
│  │  │  Express Server    │◄─────┤  NetEase API Server │    │  │
│  │  │  (Port 7899)       │      │  (Port 11451)       │    │  │
│  │  │                    │      │                     │    │  │
│  │  │  • Static Files    │      │  @neteaseapireborn  │    │  │
│  │  │  • API Proxy       │      │                     │    │  │
│  │  └────────────────────┘      └─────────────────────┘    │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                     External Services                           │
│                                                                 │
│  • NetEase Cloud Music API (Online Deployment)                 │
│  • UnblockNeteaseMusic Server (Optional)                       │
│  • TTML Lyrics API (Optional)                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 进程通信架构 (Electron) / IPC Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Main Process                              │
│                                                               │
│  • Window Management                                          │
│  • System Tray                                                │
│  • Global Shortcuts                                           │
│  • Auto Updater                                               │
│  • File System Operations                                     │
│  • Download Manager                                           │
│                                                               │
│  ┌────────────────────────────────────────────────────┐      │
│  │              mainIpcMain.js                         │      │
│  │                                                     │      │
│  │  • window-* events                                  │      │
│  │  • shortcut-* events                                │      │
│  │  • selectDir / getDirContents                       │      │
│  │  • getMusicCover / getMusicLyric                    │      │
│  │  • downloadFile                                     │      │
│  │  • copyData / deleteFile                            │      │
│  │  • set-proxy / remove-proxy                         │      │
│  │  • check-updates                                    │      │
│  └────────────┬───────────────────────────────────────┘      │
│               │                                               │
└───────────────┼───────────────────────────────────────────────┘
                │
                │ IPC Communication
                │
┌───────────────▼───────────────────────────────────────────────┐
│                  Preload Script                               │
│                                                               │
│  • contextBridge.exposeInMainWorld                            │
│  • ipcRenderer wrapper                                        │
│  • Security sandboxing                                        │
└───────────────┬───────────────────────────────────────────────┘
                │
                │ window.electron API
                │
┌───────────────▼───────────────────────────────────────────────┐
│                  Renderer Process                             │
│                                                               │
│  • Vue Application                                            │
│  • Player.js (Audio Engine)                                   │
│  • globalShortcut.js (Shortcut Management)                    │
│  • stores/* (State Management)                                │
└───────────────────────────────────────────────────────────────┘
```

---

## 目录结构 / Directory Structure

```
SPlayer/
├── electron/                      # Electron 主进程 / Main Process
│   ├── main/                      # 主进程代码 / Main Process Code
│   │   ├── index.js              # 主进程入口 / Entry Point
│   │   ├── mainIpcMain.js        # IPC 事件处理 / IPC Handlers
│   │   ├── startMainServer.js    # Express 服务器 / Express Server
│   │   ├── startNcmServer.js     # 网易云 API 服务器 / NCM API Server
│   │   ├── loginWin.js           # 登录窗口 / Login Window
│   │   └── utils/                # 工具函数 / Utilities
│   │       ├── checkPort.js      # 端口检查 / Port Checker
│   │       ├── checkUpdates.js   # 更新检查 / Update Checker
│   │       ├── createGlobalShortcut.js  # 全局快捷键 / Global Shortcuts
│   │       ├── createSystemTray.js      # 系统托盘 / System Tray
│   │       ├── getNeteaseMusicUrl.js    # 音乐 URL 获取 / Music URL
│   │       ├── kwDES.js          # 酷我加密 / KuWo Encryption
│   │       └── readDirAsync.js   # 异步目录读取 / Async Dir Reader
│   └── preload/                  # 预加载脚本 / Preload Scripts
│       └── index.mjs             # 预加载入口 / Preload Entry
│
├── src/                          # 渲染进程源码 / Renderer Source
│   ├── main.js                   # 应用入口 / App Entry
│   ├── App.vue                   # 根组件 / Root Component
│   ├── env.d.ts                  # 环境类型声明 / Env Types
│   │
│   ├── api/                      # API 接口层 / API Layer
│   │   ├── album.js             # 专辑 API / Album API
│   │   ├── artist.js            # 艺术家 API / Artist API
│   │   ├── cloud.js             # 云盘 API / Cloud API
│   │   ├── comment.js           # 评论 API / Comment API
│   │   ├── dj.js                # 电台 API / DJ API
│   │   ├── login.js             # 登录 API / Login API
│   │   ├── other.js             # 其他 API / Other API
│   │   ├── playlist.js          # 歌单 API / Playlist API
│   │   ├── recommend.js         # 推荐 API / Recommend API
│   │   ├── search.js            # 搜索 API / Search API
│   │   ├── song.js              # 歌曲 API / Song API
│   │   ├── ttml.js              # TTML 歌词 API / TTML Lyrics API
│   │   ├── user.js              # 用户 API / User API
│   │   └── video.js             # 视频 API / Video API
│   │
│   ├── assets/                   # 静态资源 / Static Assets
│   │   ├── emoji.json           # 表情配置 / Emoji Config
│   │   ├── icon.json            # 图标配置 / Icon Config
│   │   ├── idMeta.json          # ID 元数据 / ID Metadata
│   │   └── themeColor.json      # 主题颜色 / Theme Colors
│   │
│   ├── components/               # 组件库 / Components
│   │   ├── Cover/               # 封面组件 / Cover Components
│   │   │   ├── CoverDropdown.vue
│   │   │   ├── MainCover.vue
│   │   │   ├── SpecialCover.vue
│   │   │   └── SpecialCoverCard.vue
│   │   ├── Global/              # 全局组件 / Global Components
│   │   │   ├── MainLayout.vue
│   │   │   ├── Menu.vue
│   │   │   ├── Pagination.vue
│   │   │   ├── Playlist.vue
│   │   │   ├── Provider.vue
│   │   │   └── SvgIcon.vue
│   │   ├── List/                # 列表组件 / List Components
│   │   │   ├── CommentList.vue
│   │   │   ├── SongList.vue
│   │   │   └── SongListDropdown.vue
│   │   ├── Modal/               # 弹窗组件 / Modal Components
│   │   │   ├── AddPlaylist.vue
│   │   │   ├── CloudSongMatch.vue
│   │   │   ├── CreatePlaylist.vue
│   │   │   ├── DonateCreator.vue
│   │   │   ├── DownloadSong.vue
│   │   │   ├── PlaylistUpdate.vue
│   │   │   ├── Settings.vue
│   │   │   ├── SongDetail.vue
│   │   │   ├── UpCloudSong.vue
│   │   │   └── UserAgreement.vue
│   │   ├── Nav/                 # 导航组件 / Nav Components
│   │   │   ├── MainNav.vue
│   │   │   └── UserData.vue
│   │   ├── Player/              # 播放器组件 / Player Components
│   │   │   ├── CountDown.vue
│   │   │   ├── FullPlayer.vue
│   │   │   ├── Lyric.vue
│   │   │   ├── MainControl.vue
│   │   │   ├── PlayerControl.vue
│   │   │   ├── PlayerCover.vue
│   │   │   └── PrivateFm.vue
│   │   ├── Search/              # 搜索组件 / Search Components
│   │   │   ├── SearchHot.vue
│   │   │   ├── SearchInp.vue
│   │   │   └── SearchSuggestions.vue
│   │   └── WinDom/              # 窗口组件 / Window Components
│   │       └── TitleBar.vue
│   │
│   ├── router/                   # 路由配置 / Router
│   │   ├── index.js             # 路由入口 / Router Entry
│   │   └── routes.js            # 路由定义 / Route Definitions
│   │
│   ├── stores/                   # 状态管理 / State Management
│   │   ├── index.js             # Store 入口 / Store Entry
│   │   ├── indexedDB.js         # IndexedDB Store
│   │   ├── musicData.js         # 音乐数据 Store / Music Data Store
│   │   ├── shortcut.js          # 快捷键 Store / Shortcut Store
│   │   ├── siteData.js          # 站点数据 Store / Site Data Store
│   │   ├── siteSettings.js      # 站点设置 Store / Site Settings Store
│   │   └── siteStatus.js        # 站点状态 Store / Site Status Store
│   │
│   ├── style/                    # 样式文件 / Styles
│   │   ├── amll.scss            # AMLL 歌词样式 / AMLL Lyrics Style
│   │   ├── animate.scss         # 动画样式 / Animation Style
│   │   └── main.scss            # 主样式 / Main Style
│   │
│   ├── types/                    # TypeScript 类型 / TypeScript Types
│   │   ├── amll.d.ts
│   │   └── main.d.ts
│   │
│   ├── utils/                    # 工具函数 / Utilities
│   │   ├── auth.js              # 认证工具 / Auth Utils
│   │   ├── base64.js            # Base64 工具 / Base64 Utils
│   │   ├── color-utils.js       # 颜色工具 / Color Utils
│   │   ├── cover-color.js       # 封面颜色提取 / Cover Color
│   │   ├── debounce.js          # 防抖 / Debounce
│   │   ├── formatData.js        # 数据格式化 / Data Formatter
│   │   ├── formRules.js         # 表单规则 / Form Rules
│   │   ├── globalEvents.js      # 全局事件 / Global Events
│   │   ├── globalShortcut.js    # 全局快捷键 / Global Shortcuts
│   │   ├── helper.js            # 辅助函数 / Helper Functions
│   │   ├── lyric.ts             # 歌词处理 / Lyrics Handler
│   │   ├── parseLyric.js        # 歌词解析 / Lyrics Parser
│   │   ├── Player.js            # 播放器核心 / Player Core
│   │   ├── processTTML.ts       # TTML 处理 / TTML Processor
│   │   ├── request.js           # 请求封装 / Request Wrapper
│   │   ├── throttle.js          # 节流 / Throttle
│   │   ├── time.ts              # 时间工具 / Time Utils
│   │   ├── timeTools.js         # 时间工具 / Time Tools
│   │   └── userSignIn.js        # 用户签到 / User Sign-in
│   │
│   └── views/                    # 页面视图 / Views
│       ├── Artist/              # 艺术家页面 / Artist Pages
│       │   ├── index.vue
│       │   ├── albums.vue
│       │   ├── hot.vue
│       │   ├── songs.vue
│       │   └── videos.vue
│       ├── Discover/            # 发现页面 / Discover Pages
│       │   ├── index.vue
│       │   ├── artists.vue
│       │   ├── new.vue
│       │   ├── playlists.vue
│       │   └── toplists.vue
│       ├── Dj/                  # 电台页面 / DJ Pages
│       │   ├── index.vue
│       │   └── type.vue
│       ├── Like/                # 收藏页面 / Like Pages
│       │   ├── index.vue
│       │   ├── albums.vue
│       │   ├── artists.vue
│       │   ├── djs.vue
│       │   ├── playlists.vue
│       │   └── videos.vue
│       ├── List/                # 列表页面 / List Pages
│       │   ├── album.vue
│       │   ├── dj.vue
│       │   └── playlist.vue
│       ├── Local/               # 本地音乐页面 / Local Pages
│       │   ├── index.vue
│       │   ├── albums.vue
│       │   ├── artists.vue
│       │   └── songs.vue
│       ├── Search/              # 搜索页面 / Search Pages
│       │   ├── index.vue
│       │   ├── albums.vue
│       │   ├── artists.vue
│       │   ├── djs.vue
│       │   ├── playlists.vue
│       │   ├── songs.vue
│       │   └── videos.vue
│       ├── Setting/             # 设置页面 / Settings Pages
│       │   └── index.vue
│       ├── State/               # 状态页面 / State Pages
│       │   ├── 403.vue
│       │   ├── 404.vue
│       │   └── 500.vue
│       ├── Cloud.vue            # 云盘页面 / Cloud Page
│       ├── Comment.vue          # 评论页面 / Comment Page
│       ├── DailySongs.vue       # 每日推荐 / Daily Songs
│       ├── History.vue          # 历史记录 / History Page
│       ├── Home.vue             # 主页 / Home Page
│       ├── Player.vue           # 播放器页面 / Player Page
│       ├── Song.vue             # 歌曲详情 / Song Detail
│       ├── SongDetail.vue       # 歌曲详情(备用) / Song Detail Alt
│       └── Test.vue             # 测试页面 / Test Page
│
├── public/                       # 公共资源 / Public Assets
│   ├── favicon.ico
│   ├── favicon.png
│   ├── font/                    # 字体文件 / Fonts
│   └── imgs/                    # 图片资源 / Images
│
├── .env.example                  # 环境变量示例 / Env Example
├── electron.vite.config.mjs      # Electron Vite 配置 / Config
├── electron-builder.yml          # Electron Builder 配置 / Builder Config
├── package.json                  # 项目配置 / Project Config
├── vite.config.js               # Vite 配置 / Vite Config (if exists)
└── README.md                     # 项目说明 / Project README
```

---

## 核心模块 / Core Modules

### 1. 播放器模块 (Player Module)

**位置 / Location**: `src/utils/Player.js`

**核心功能 / Core Features**:
- 基于 Howler.js 的音频引擎
- 播放模式管理（顺序、随机、单曲循环、列表循环、私人FM）
- 音频渐入渐出 (Fade In/Out)
- 音频频谱分析 (Spectrum Analysis)
- 播放进度记忆 (Memory Seek)
- 歌词同步 (Lyrics Sync)
- 无损音质支持 (Hi-Res Audio)

**关键方法 / Key Methods**:
```javascript
initPlayer(playNow)          // 初始化播放器
playOrPause()                // 播放/暂停
changePlayIndex(type)        // 切换歌曲
setVolume(value)             // 设置音量
seekTo(time)                 // 跳转播放
soundStop()                  // 停止播放
```

**音频处理流程 / Audio Processing Flow**:
```
获取歌曲信息 → 获取播放URL → 解析歌词 → 创建Howler实例 
→ 音频加载 → 播放控制 → 进度更新 → 频谱分析 → 播放完成
```

### 2. 状态管理模块 (State Management)

#### 2.1 musicData Store

**位置 / Location**: `src/stores/musicData.js`

**管理的数据 / Managed Data**:
- `playList`: 当前播放列表
- `playSongData`: 当前播放歌曲数据
- `playSongLyric`: 当前歌词数据 (LRC, YRC, TTML)
- `privateFmData`: 私人FM数据
- `historyPlaylist`: 播放历史
- `localSongPath`: 本地歌曲路径

#### 2.2 siteSettings Store

**位置 / Location**: `src/stores/siteSettings.js`

**配置项分类 / Configuration Categories**:

| 类别 / Category | 配置项 / Settings |
|-----------------|-------------------|
| **基础配置** / Basic | 关闭提示、自动签到、侧边栏显示、更新检查 |
| **主题配置** / Theme | 深浅模式、自动切换、主题色、封面自适应 |
| **播放配置** / Playback | 音质选择、自动播放、音量渐变、解灰功能 |
| **歌词配置** / Lyrics | 字体、大小、位置、逐字歌词、AMLL模式 |
| **下载配置** / Download | 下载路径、元信息、封面、歌词 |
| **网络配置** / Network | 自定义服务器、代理、真实IP |

#### 2.3 siteStatus Store

**位置 / Location**: `src/stores/siteStatus.js`

**运行时状态 / Runtime State**:
- 播放状态 (playing/paused)
- 播放模式 (normal/shuffle/loop/fm)
- 播放索引
- 音量控制
- 播放进度
- 页面加载状态

#### 2.4 indexedDB Store

**位置 / Location**: `src/stores/indexedDB.js`

**缓存管理 / Cache Management**:
- 音乐文件缓存
- 封面图片缓存
- 数据持久化

### 3. API 接口层 (API Layer)

**位置 / Location**: `src/api/`

**模块划分 / Module Division**:

| 模块 / Module | 文件 / File | 主要功能 / Main Functions |
|--------------|-------------|--------------------------|
| **歌曲** / Song | song.js | 获取歌曲详情、URL、歌词 |
| **歌单** / Playlist | playlist.js | 歌单详情、创建、编辑、收藏 |
| **专辑** / Album | album.js | 专辑详情、动态评论 |
| **艺术家** / Artist | artist.js | 艺术家详情、歌曲、专辑、MV |
| **用户** / User | user.js | 用户信息、歌单、关注、粉丝 |
| **搜索** / Search | search.js | 综合搜索、建议、热搜 |
| **评论** / Comment | comment.js | 评论列表、点赞、发送 |
| **云盘** / Cloud | cloud.js | 云盘列表、上传、下载、匹配 |
| **推荐** / Recommend | recommend.js | 每日推荐、私人FM、相似歌曲 |
| **视频** / Video | video.js | MV详情、播放URL、相关视频 |
| **电台** / DJ | dj.js | 电台详情、分类、推荐 |
| **登录** / Login | login.js | 二维码登录、手机登录、登出 |
| **其他** / Other | other.js | 横幅、签到、点赞等 |
| **TTML** / TTML | ttml.js | TTML歌词获取和解析 |

**请求拦截器 / Request Interceptor** (`src/utils/request.js`):
- 动态 baseURL 配置
- Cookie 自动附加
- 真实IP设置
- 代理配置
- 错误处理

### 4. 歌词系统 (Lyrics System)

**支持的歌词格式 / Supported Formats**:

| 格式 / Format | 特性 / Features | 解析器 / Parser |
|--------------|----------------|-----------------|
| **LRC** | 标准歌词、翻译、音译 | `parseLyric.js` |
| **YRC** | 逐字歌词 (word-by-word) | `lyric.ts` |
| **TTML** | 时间文本标记语言 | `processTTML.ts` |
| **AMLL** | Apple Music 风格 | `@applemusic-like-lyrics` |

**歌词处理流程 / Lyrics Processing Flow**:
```
API获取原始歌词 → 格式检测 → 解析为结构化数据 → 转换为渲染格式
→ 时间同步 → 滚动控制 → 样式渲染
```

**核心方法 / Core Methods**:
```javascript
parseLyricsData(lrcData)        // 解析LRC歌词
parseLocalLyric(lyricText)      // 解析本地歌词
parseTTMLToAMLL(ttmlData)       // TTML转AMLL格式
```

### 5. 路由系统 (Router System)

**位置 / Location**: `src/router/routes.js`

**路由结构 / Route Structure**:

```javascript
/ (Home)                         // 主页
├── /search                      // 搜索
│   ├── /songs                   // 歌曲搜索
│   ├── /artists                 // 艺术家搜索
│   ├── /albums                  // 专辑搜索
│   ├── /playlists               // 歌单搜索
│   ├── /videos                  // 视频搜索
│   └── /djs                     // 电台搜索
├── /discover                    // 发现
│   ├── /playlists               // 歌单广场
│   ├── /toplists                // 排行榜
│   ├── /artists                 // 艺术家
│   └── /new                     // 最新音乐
├── /artist                      // 艺术家详情
│   ├── /hot                     // 热门50
│   ├── /songs                   // 全部歌曲
│   ├── /albums                  // 专辑
│   └── /videos                  // 视频
├── /like                        // 我的收藏
│   ├── /albums                  // 收藏的专辑
│   ├── /artists                 // 收藏的艺术家
│   ├── /playlists               // 收藏的歌单
│   ├── /videos                  // 收藏的视频
│   └── /djs                     // 收藏的电台
├── /local (Electron Only)       // 本地音乐
│   ├── /songs                   // 歌曲列表
│   ├── /artists                 // 艺术家
│   └── /albums                  // 专辑
├── /playlist/:id                // 歌单详情
├── /album/:id                   // 专辑详情
├── /song/:id                    // 歌曲详情
├── /cloud                       // 云盘
├── /daily-songs                 // 每日推荐
├── /history                     // 播放历史
├── /comment                     // 评论
├── /dj-hot                      // 热门电台
├── /dj-type                     // 电台分类
├── /setting                     // 设置
├── /videos-player               // 视频播放器
└── /test                        // 测试页面
```

**路由守卫 / Route Guards**:
- 登录验证 (`needLogin`)
- 本地音乐验证 (`needLocal`)
- 平台检测 (`show`)

### 6. Electron 主进程 (Main Process)

**位置 / Location**: `electron/main/`

#### 6.1 窗口管理 (Window Management)

**关键功能 / Key Features**:
- 窗口创建与配置
- 窗口大小持久化
- 无边框窗口 (Frameless)
- 自定义标题栏
- 窗口状态管理 (最小化、最大化、关闭)

#### 6.2 IPC 通信 (IPC Communication)

**事件分类 / Event Categories**:

| 类别 / Category | 事件 / Events |
|-----------------|---------------|
| **窗口操作** / Window | window-min, window-maxOrRestore, window-close |
| **快捷键** / Shortcuts | register-all-shortcut, unregister-all-shortcut |
| **文件操作** / File System | selectDir, getDirContents, deleteFile |
| **音乐元数据** / Metadata | getMusicCover, getMusicLyric |
| **下载** / Download | downloadFile |
| **系统** / System | copyData, set-proxy, check-updates |
| **解灰** / Unblock | getMusicNumUrl |

#### 6.3 系统托盘 (System Tray)

**功能 / Features**:
- 最小化到托盘
- 播放控制菜单
- 快速访问设置
- 退出应用

#### 6.4 全局快捷键 (Global Shortcuts)

**默认快捷键 / Default Shortcuts**:

| 功能 / Function | 快捷键 / Shortcut (Windows/Linux) | 快捷键 / Shortcut (macOS) |
|-----------------|-----------------------------------|---------------------------|
| 播放/暂停 / Play/Pause | `Ctrl+Alt+P` | `Cmd+Alt+P` |
| 上一曲 / Previous | `Ctrl+Alt+Left` | `Cmd+Alt+Left` |
| 下一曲 / Next | `Ctrl+Alt+Right` | `Cmd+Alt+Right` |
| 音量+ / Volume Up | `Ctrl+Alt+Up` | `Cmd+Alt+Up` |
| 音量- / Volume Down | `Ctrl+Alt+Down` | `Cmd+Alt+Down` |
| 隐藏窗口 / Hide | `Ctrl+Alt+H` | `Cmd+Alt+H` |

#### 6.5 自动更新 (Auto Update)

**位置 / Location**: `electron/main/utils/checkUpdates.js`

**更新流程 / Update Flow**:
```
检查更新 → 下载更新 → 验证签名 → 安装提示 → 重启应用
```

---

## 数据流 / Data Flow

### 播放器数据流 / Player Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│                      User Interaction                        │
│            (点击播放按钮 / Click Play Button)                  │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│            initPlayer(playNow = true)                        │
│         (初始化播放器 / Initialize Player)                     │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ├──► 检查播放模式 (FM / Normal)
                  ├──► 获取歌曲数据 (musicData.getPlaySongData)
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                  API Call: getSongUrl()                      │
│            (获取播放URL / Get Playback URL)                   │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ├──► 成功: 返回 URL
                  ├──► 失败: 尝试解灰 (getMusicNumUrlNew)
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                API Call: getSongLyric()                      │
│            (获取歌词 / Get Lyrics)                            │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              Parse Lyrics & Update Store                     │
│         (解析歌词并更新Store / Parse and Update)               │
│                                                              │
│  musicData.playSongLyric = {                                │
│    hasYrc, hasLrcTran, lrc, yrc, ...                        │
│  }                                                           │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│             Create Howler Instance                           │
│          (创建Howler音频实例 / Create Audio)                  │
│                                                              │
│  player = new Howl({                                         │
│    src: [url],                                               │
│    html5: true,                                              │
│    format: ['mp3', 'flac', ...],                             │
│    onload, onplay, onpause, onend                            │
│  })                                                          │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ├──► 音量渐入 (Volume Fade In)
                  ├──► 开始播放进度更新
                  ├──► 启动频谱分析
                  ├──► 更新播放状态
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                Component Re-render                           │
│         (组件重新渲染 / Component Update)                     │
│                                                              │
│  • Lyric Component (歌词滚动)                                │
│  • PlayerControl (播放按钮状态)                              │
│  • ProgressBar (进度条更新)                                  │
│  • PlayerCover (封面旋转)                                    │
└─────────────────────────────────────────────────────────────┘
```

### 用户登录数据流 / Login Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│                   选择登录方式 / Choose Login Method          │
│                                                              │
│            ┌──────────────┐      ┌──────────────┐           │
│            │ QR Code Login│      │ Phone Login  │           │
│            │  二维码登录   │      │  手机号登录   │           │
│            └──────┬───────┘      └──────┬───────┘           │
└───────────────────┼──────────────────────┼──────────────────┘
                    │                      │
                    ▼                      ▼
        ┌───────────────────┐  ┌────────────────────┐
        │ getQrKey()        │  │ sendCaptcha()      │
        │ getQrCreate()     │  │ verifyCaptcha()    │
        │ checkQrStatus()   │  │ login()            │
        └─────────┬─────────┘  └─────────┬──────────┘
                  │                      │
                  └──────────┬───────────┘
                             ▼
                ┌──────────────────────────┐
                │   Set Cookie (MUSIC_U)   │
                │   (保存认证Cookie)        │
                └─────────────┬────────────┘
                              │
                              ▼
                ┌──────────────────────────┐
                │   getUserDetail()        │
                │   (获取用户信息)          │
                └─────────────┬────────────┘
                              │
                              ▼
                ┌──────────────────────────┐
                │  Update siteData Store   │
                │  (更新用户数据到Store)     │
                │                          │
                │  userData: {...}         │
                │  userPlaylist: [...]     │
                └─────────────┬────────────┘
                              │
                              ▼
                ┌──────────────────────────┐
                │   Auto Sign-in           │
                │   (自动签到 - 如果启用)   │
                └──────────────────────────┘
```

### 云盘上传数据流 / Cloud Upload Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    选择本地文件 / Select File                 │
│             (ipcRenderer: selectDir)                         │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              读取文件元数据 / Read Metadata                   │
│           (music-metadata / node-taglib-sharp)               │
│                                                              │
│  • 歌曲名 / Title                                             │
│  • 艺术家 / Artist                                            │
│  • 专辑 / Album                                               │
│  • 时长 / Duration                                            │
│  • 封面 / Cover                                               │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│                API: getCloudUploadUrl()                      │
│            (获取上传Token和URL)                               │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              Upload File to Cloud Storage                    │
│            (上传文件到云存储服务器)                            │
│                                                              │
│  • FormData: file, token, md5                                │
│  • Progress tracking (进度跟踪)                               │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              API: cloudUploadCheck()                         │
│            (检查上传状态)                                     │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│           Refresh Cloud Music List                           │
│         (刷新云盘音乐列表)                                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 部署架构 / Deployment Architecture

### Web 部署 (Vercel/Netlify/Self-hosted)

```
┌──────────────────────────────────────────────────────────────┐
│                         用户浏览器 / User Browser             │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              SPlayer Web App (Vue 3)                 │    │
│  │                                                      │    │
│  │  • Static HTML/CSS/JS                                │    │
│  │  • Service Worker (PWA)                              │    │
│  │  • IndexedDB (Cache)                                 │    │
│  └─────────────────┬───────────────────────────────────┘    │
│                    │                                         │
└────────────────────┼─────────────────────────────────────────┘
                     │
                     │ HTTPS Requests
                     │
┌────────────────────▼─────────────────────────────────────────┐
│                  CDN / Edge Network                           │
│              (Vercel Edge / Cloudflare)                       │
│                                                               │
│  • Static asset caching                                       │
│  • GZIP/Brotli compression                                    │
│  • Global distribution                                        │
└────────────────────┬─────────────────────────────────────────┘
                     │
                     │
┌────────────────────▼─────────────────────────────────────────┐
│            NetEase Cloud Music API Server                     │
│           (自部署 / Self-hosted on Vercel)                    │
│                                                               │
│  • @neteaseapireborn/api                                     │
│  • Serverless Functions                                      │
│  • API proxying                                               │
└───────────────────────────────────────────────────────────────┘
```

**配置要点 / Configuration**:

1. **环境变量 / Environment Variables**:
   ```bash
   RENDERER_VITE_SERVER_URL=https://api.example.com
   RENDERER_VITE_SITE_URL=https://player.example.com
   ```

2. **API 代理配置 / API Proxy** (vercel.json):
   ```json
   {
     "rewrites": [
       {
         "source": "/api/:path*",
         "destination": "https://your-ncm-api.vercel.app/:path*"
       }
     ]
   }
   ```

3. **构建输出 / Build Output**:
   ```bash
   npm run build
   # Output: out/renderer/
   ```

### Electron 桌面部署 / Desktop Deployment

```
┌──────────────────────────────────────────────────────────────┐
│                    Electron Application                       │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌────────────────────────────────────────────────────┐      │
│  │              Main Process (Node.js)                 │      │
│  │                                                     │      │
│  │  ┌──────────────────────────────────────────┐     │      │
│  │  │    Express Server (Port 7899)            │     │      │
│  │  │                                          │     │      │
│  │  │  • Serve static files (out/renderer/)   │     │      │
│  │  │  • Proxy /api requests                   │     │      │
│  │  └──────────────────────────────────────────┘     │      │
│  │                                                     │      │
│  │  ┌──────────────────────────────────────────┐     │      │
│  │  │  NetEase API Server (Port 11451)        │     │      │
│  │  │                                          │     │      │
│  │  │  • @neteaseapireborn/api                │     │      │
│  │  │  • localhost only                        │     │      │
│  │  └──────────────────────────────────────────┘     │      │
│  │                                                     │      │
│  │  • Window management                                │      │
│  │  • System tray                                      │      │
│  │  • Global shortcuts                                 │      │
│  │  • File system operations                           │      │
│  │  • Auto updater                                     │      │
│  └─────────────────┬───────────────────────────────────┘      │
│                    │ IPC                                      │
│  ┌─────────────────▼───────────────────────────────────┐      │
│  │         Renderer Process (Chromium)                 │      │
│  │                                                     │      │
│  │  • Vue 3 Application                                │      │
│  │  • Load from http://127.0.0.1:7899                 │      │
│  │  • API calls to /api → Express → NCM Server        │      │
│  └─────────────────────────────────────────────────────┘      │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

**打包配置 / Build Configuration** (electron-builder.yml):
```yaml
productName: SPlayer
appId: com.splayer.app
directories:
  buildResources: build
  output: dist
files:
  - out/**/*
  - package.json
win:
  target:
    - nsis
  icon: build/icon.ico
mac:
  target:
    - dmg
  icon: build/icon.icns
linux:
  target:
    - AppImage
  icon: build/icon.png
```

**自动更新配置 / Auto Update**:
- 使用 electron-updater
- 支持增量更新
- GitHub Releases 作为更新服务器

---

## 设计模式 / Design Patterns

### 1. 组合式 API (Composition API)

所有 Vue 组件使用 `<script setup>` 语法，采用组合式 API：

```vue
<script setup>
import { ref, computed, onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { musicData } from '@/stores'

const music = musicData()
const { playList } = storeToRefs(music)

const currentIndex = ref(0)
const currentSong = computed(() => playList.value[currentIndex.value])

onMounted(() => {
  // 初始化逻辑
})
</script>
```

### 2. 状态管理模式 (State Management Pattern)

使用 Pinia + persistedstate 实现状态持久化：

```javascript
const useMusicDataStore = defineStore('musicData', {
  state: () => ({
    playList: [],
    playSongData: {}
  }),
  getters: {
    getPlaySongData(state) {
      // getter logic
    }
  },
  actions: {
    setPlayHistory(data) {
      // action logic
    }
  },
  persist: [
    {
      key: 'musicData',
      storage: localStorage
    }
  ]
})
```

### 3. 工厂模式 (Factory Pattern)

Player 实例创建：

```javascript
let player;

export const initPlayer = async (playNow = false) => {
  soundStop(); // 停止旧实例
  
  player = new Howl({
    src: [url],
    html5: true,
    format: ['mp3', 'flac', 'ogg'],
    onload: () => { /* ... */ },
    onplay: () => { /* ... */ },
    onend: () => { /* ... */ }
  });
  
  if (playNow) player.play();
}
```

### 4. 单例模式 (Singleton Pattern)

Electron 单例锁：

```javascript
if (!app.requestSingleInstanceLock()) {
  app.quit();
  return false;
}

app.on('second-instance', () => {
  if (mainWindow) {
    mainWindow.show();
    if (mainWindow.isMinimized()) mainWindow.restore();
    mainWindow.focus();
  }
});
```

### 5. 观察者模式 (Observer Pattern)

IPC 事件通信：

```javascript
// Main Process
ipcMain.on('shortcut-playOrPause', () => {
  win?.webContents?.send('shortcut-playOrPause');
});

// Renderer Process
ipcRenderer.on('shortcut-playOrPause', () => {
  playOrPause();
});
```

### 6. 策略模式 (Strategy Pattern)

播放模式切换：

```javascript
const playModeStrategies = {
  normal: (index, list) => (index + 1) % list.length,
  shuffle: (index, list) => Math.floor(Math.random() * list.length),
  loop: (index) => index,
  listLoop: (index, list) => (index + 1) % list.length
};

const getNextIndex = (mode, currentIndex, playList) => {
  return playModeStrategies[mode](currentIndex, playList);
};
```

### 7. 代理模式 (Proxy Pattern)

Axios 请求拦截：

```javascript
axios.interceptors.request.use(
  (request) => {
    const settings = siteSettings();
    if (settings.useCustomNCMServer) {
      axios.defaults.baseURL = settings.ncmServer;
    }
    if (settings.useRealIP) {
      request.params.realIP = settings.realIP;
    }
    return request;
  }
);
```

### 8. 装饰器模式 (Decorator Pattern)

歌词解析增强：

```javascript
const parseLyricsData = (lrcData) => {
  let result = basicParseLyric(lrcData); // 基础解析
  
  if (hasTTML) {
    result = enhanceWithTTML(result); // TTML增强
  }
  
  if (hasYrc) {
    result = enhanceWithYrc(result); // YRC增强
  }
  
  return result;
};
```

---

## 性能优化 / Performance Optimization

### 1. 代码分割 (Code Splitting)

- 路由懒加载
- 组件按需导入 (Naive UI)
- 动态 import()

```javascript
component: () => import('@/views/Home.vue')
```

### 2. 资源优化 (Asset Optimization)

- Gzip/Brotli 压缩
- 图片懒加载
- 字体子集化
- CDN 加速

### 3. 缓存策略 (Caching Strategy)

- Service Worker (PWA)
- IndexedDB 音乐缓存
- LocalStorage 配置缓存
- HTTP 缓存头

### 4. 渲染优化 (Rendering Optimization)

- 虚拟滚动 (长列表)
- 防抖/节流
- requestAnimationFrame (频谱动画)
- CSS 硬件加速

---

## 安全性 / Security

### 1. XSS 防护

- Vue 自动 HTML 转义
- CSP (Content Security Policy)
- 用户输入验证

### 2. CSRF 防护

- Cookie with SameSite
- Token validation

### 3. Electron 安全

- nodeIntegration: false
- contextIsolation: true
- webSecurity: true
- Preload script sandboxing

---

## 开发工具链 / Development Toolchain

### 构建工具 / Build Tools

- **Vite**: 快速开发服务器和构建
- **electron-vite**: Electron 专用 Vite 配置
- **electron-builder**: 应用打包

### 代码质量 / Code Quality

- **ESLint**: 代码检查
- **Prettier**: 代码格式化
- **TypeScript**: 类型检查 (部分文件)

### 调试工具 / Debugging

- Vue DevTools
- Electron DevTools
- electron-log (日志记录)

---

## 扩展性 / Extensibility

### 插件系统

项目架构支持以下扩展：

1. **新增音乐源**：在 API 层添加新的服务接口
2. **新增歌词格式**：在 `utils/lyric.ts` 添加解析器
3. **新增主题**：在 `assets/themeColor.json` 配置
4. **新增快捷键**：在 `shortcut.js` store 注册
5. **新增语言**：集成 vue-i18n (预留)

---

## 总结 / Summary

SPlayer 是一个架构清晰、模块化程度高的现代音乐播放器项目。它采用了前后端分离、状态管理、组件化等最佳实践，同时通过 Electron 实现了跨平台桌面应用支持。项目的设计充分考虑了可维护性、可扩展性和性能优化，是学习 Vue 3 + Electron 开发的优秀范例。

SPlayer is a modern music player project with clear architecture and high modularity. It adopts best practices such as frontend-backend separation, state management, and componentization, while achieving cross-platform desktop application support through Electron. The project's design fully considers maintainability, extensibility, and performance optimization, making it an excellent example for learning Vue 3 + Electron development.

---

**文档版本 / Document Version**: 1.0  
**最后更新 / Last Updated**: 2025-10-18  
**维护者 / Maintainer**: SPlayer Development Team

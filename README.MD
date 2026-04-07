# 网易云音乐后端 API 增强版（学习复刻项目）
> 本项目为个人学习与技术展示用途，完整后端源码基于开源项目 **[NeteaseCloudMusicApiEnhanced/api-enhanced](sslocal://flow/file_open?url=https%3A%2F%2Fgithub.com%2FNeteaseCloudMusicApiEnhanced%2Fapi-enhanced&flow_extra=eyJsaW5rX3R5cGUiOiJjb2RlX2ludGVycHJldGVyIn0=)** 整理存档，未对核心业务逻辑进行修改，仅做学习备份与部署演示。
> 所有代码版权归原作者所有，本项目严格遵循原项目 **MIT 开源协议**，仅用于个人学习、技术交流，禁止任何形式的商业使用。

---

## 📌 项目说明
### 项目背景
本项目是我在前端全栈学习过程中，为深入理解 Node.js 后端架构、RESTful API 设计、前后端分离交互逻辑而学习的开源项目。通过完整复刻网易云音乐后端增强版服务，系统掌握了后端服务搭建、接口开发、工程化配置、多环境部署等全流程技术栈，为后续独立开发全栈项目打下了坚实基础。

### 原项目介绍
本项目基于 **NeteaseCloudMusicApiEnhanced/api-enhanced** 二次整理，该项目是网易云音乐 Node.js API 服务的增强版，在原版 v4.28.0 基础上进行了重构与功能增强，是目前社区维护的高可用网易云音乐后端开源项目。

### 技术栈
- **运行环境**：Node.js
- **开发语言**：JavaScript + TypeScript
- **包管理**：pnpm / npm
- **工程化工具**：ESLint、Prettier
- **部署方案**：Vercel、Docker、云函数（SCF）
- **测试框架**：单元测试

### 核心功能
- 音乐搜索、推荐歌单、热门榜单、新歌速递
- 歌曲详情、歌词获取、播放地址生成、音质切换
- 用户登录、个人信息管理、收藏/喜欢歌曲、歌单管理
- 评论、点赞、私信、动态等社交功能
- 电台、主播、有声书、播客等内容接口
- 随机中文IP、日志增强等实用功能

---

## 🚀 快速开始
### 环境要求
- Node.js >= 16.x
- pnpm >= 7.x（或 npm/yarn）

### 安装依赖
```bash
pnpm install
# 或 npm install

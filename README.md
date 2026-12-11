<p align="center">
  <a href="https://github.com/yi923507762-lgtm/kaolaode/releases/latest">
    <img src="docs/hero-banner.png" alt="犒劳德 Kaolaode — 面向远端 Claude Code 的原生感 macOS 桌面客户端" width="100%" />
  </a>
</p>

<div align="center">
  <p>
    <a href="https://github.com/yi923507762-lgtm/kaolaode/releases/latest">
      <img src="https://img.shields.io/github/v/release/yi923507762-lgtm/kaolaode?style=for-the-badge&color=d97757&label=Download%20DMG&labelColor=1c1a19" alt="Download DMG" />
    </a>
    <a href="GUIDE.md">
      <img src="https://img.shields.io/badge/20%E5%88%86%E9%92%9F%E4%BF%9D%E5%A7%86%E7%BA%A7%E9%83%A8%E7%BD%B2%E6%95%99%E7%A8%8B-GUIDE.md-2b6cb0?style=for-the-badge&labelColor=1c1a19" alt="20分钟保姆级部署教程" />
    </a>
    <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20%2F%20Intel-1c1a19?style=for-the-badge&logo=apple&logoColor=white" alt="macOS" />
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-Personal%20Use%20Only-1c1a19?style=for-the-badge" alt="Personal Use Only" />
    </a>
  </p>
  <p>
    <a href="GUIDE.md"><strong>保姆级部署教程</strong></a> &nbsp;·&nbsp;
    <a href="#界面一览">界面一览</a> &nbsp;·&nbsp;
    <a href="#核心特性">核心特性</a> &nbsp;·&nbsp;
    <a href="#架构说明">架构说明</a> &nbsp;·&nbsp;
    <a href="#快速开始">快速开始</a> &nbsp;·&nbsp;
    <a href="#快捷键">快捷键</a> &nbsp;·&nbsp;
    <a href="#使用许可与声明">使用许可</a>
  </p>
</div>

<br />

**犒劳德（Kaolaode）** 是一个面向远端 **Claude Code** 的 macOS 桌面客户端。

当你把 Claude Code 部署在自己的 Linux / AWS EC2 服务器上运行时，不再需要每天面对纯黑终端。犒劳德通过本机私有 SSH 直连远端环境，以接近官方桌面端的交互颗粒度提供图形化工作台，并原生集成 **多账号无感号池**、**一键接入码**、**Mac 本机文件与技能镜像** 以及 **26 周用量热力图**。

> 本仓库为「犒劳德」官方发布主页与问题反馈区。最新 macOS 安装包请直接前往 [Releases](https://github.com/yi923507762-lgtm/kaolaode/releases/latest) 下载，欢迎点 Star 关注版本更新，或在 [Issues](https://github.com/yi923507762-lgtm/kaolaode/issues) 提交建议与反馈。

---

## 界面一览

### 主工作台 · 对话、内联预览与运行中排队
支持内联图片缩略图与全屏灯箱（滚轮缩放、拖拽、访达定位）、`⌘F` 页内查找高亮、模型与思考强度即时切换，以及对话运行中按 `⌘↩` 将后续指令加入待发送队列。

<p align="center">
  <img src="docs/screenshots/chat-dark.png" alt="深色主工作台" width="96%" />
</p>

### 一键接入 · 零私钥明文，5 项自动体检
支持粘贴 `kaolaode://connect?...` 一键接入码，或自动扫描本机 `~/CloudClaudeMac/install-state.json` 与 `~/.ssh/config`，点击后自动检测 SSH 连通、Python3、Claude Code、登录态与 Mac 双向桥接。

<p align="center">
  <img src="docs/screenshots/onboarding-connect.png" alt="一键接入与自动发现" width="96%" />
</p>

### 自定义中心 · MCP 连接器与本机自动发现
统一管理云端 EC2 与本机 Mac 的 `CLAUDE.md`、Skills、MCP 连接器、Plugins 与权限规则。内置 6 套 EC2 开箱可用 MCP 模板、Mac 本机 MCP 一键导入以及中文连通诊断。

<p align="center">
  <img src="docs/screenshots/connectors-light.png" alt="MCP 连接器与联网权限" width="96%" />
</p>

### 双栏设置与浅色模式
完整的双栏设置（通用与外观、分级桌面通知与 Dock 弹跳、代码字体与字号、号池管理、云端连接），原生适配深色 / 浅色双主题与 `⌘P` 快速打开文件。

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/settings-dark.png" alt="双栏设置与精细通知" />
    </td>
    <td width="50%">
      <img src="docs/screenshots/quick-open-light.png" alt="浅色主题与快速打开文件" />
    </td>
  </tr>
  <tr>
    <td align="center"><sub>双栏设置 · 权限请求 / 提问确认 / 任务完成分级提醒与 Dock 弹跳</sub></td>
    <td align="center"><sub>浅色主题 · <code>⌘P</code> 全局快速打开文件与本地路径直达</sub></td>
  </tr>
</table>

---

## 核心特性

| 能力 | 纯 SSH 终端 | 官方桌面端 | 犒劳德 |
| :--- | :--- | :--- | :--- |
| 远端 Linux / EC2 图形化操控 | — | 仅本机 | 原生 SSH 直连，零第三方中转 |
| 一键接入码与环境自动发现 | — | — | `kaolaode://connect?...` + 5 项连通体检 |
| 多账号无感号池与 OAuth 实时额度 | 手动切换 | — | 配合 `cswap` 自动同步 5h / 周额度与限额切号 |
| 斜杠命令补全与 `@` 引用 | 基础补全 | 支持 | 同时检索项目文件与历史对话 |
| 回复内联图片与全屏灯箱 | — | 基础预览 | 缩略图内联、滚轮缩放、多图切换、访达定位 |
| 右侧多标签编辑器与内置终端 | — | 支持 | 同时读写远端 EC2 与本机 Mac 文件（自动保存） |
| Mac 本机 Skills 与 MCP 镜像 | 手动同步 | 仅本机 | 可视化编辑并一键同步至云端 |
| 首页用量洞察与 26 周热力图 | — | — | 会话数、Token 总量、缓存命中率与活跃热力图 |
| 双图标切换与连接指示灯 | — | — | `Claude` / `犒劳德` 一键切换，侧栏绿/黄/红状态灯 |

---

## 架构说明

```mermaid
flowchart LR
  subgraph Mac["macOS 本机"]
    App["犒劳德 (Kaolaode.app)<br/>工作台 · 号池 · 热力图 · 编辑器"]
    SSH["私有 SSH 隧道<br/>(~/.ssh/config 或本机私钥)"]
    Bridge["本机工具桥 (127.0.0.1)<br/>7676 文件/命令 · 7677 独立 Edge"]
  end

  subgraph Server["自有云服务器 (EC2 / Linux)"]
    Helper["remote_helper.py<br/>会话同步 · 额度 · MCP · 终端"]
    CC["Claude Code CLI<br/>官方授权 · tmux 会话保活"]
  end

  App <--> SSH
  SSH <--> Helper
  Helper <--> CC
  CC <-. 加密回环反向转发 .-> Bridge
```

- **直连无中转**：所有通信仅发生在你的 Mac 与你自己的服务器之间，不经过任何第三方服务，不收集遥测数据。
- **私钥不出本机**：接入码仅传递服务器别名/地址与本机私钥路径，严禁包含私钥正文、密码或 Token。
- **配置本地隔离**：服务器配置仅保存在 `~/Library/Application Support/犒劳德/servers.json`。

---

## 快速开始

### 1. 下载安装

前往 [GitHub Releases](https://github.com/yi923507762-lgtm/kaolaode/releases/latest) 下载最新的 `Kaolaode-0.25.0-macOS.dmg`，打开后将 **犒劳德.app** 拖入 `应用程序`。

> 还没搭好远端云端 Claude？直接看 [**20 分钟保姆级部署教程（附一条龙提示词）**](GUIDE.md)，复制一段提示词交给本地 Agent 即可自动搭好并生成一键接入码。

> 首次打开若 macOS 提示“无法验证开发者”，右键应用选择 **打开**，或在 **系统设置 → 隐私与安全性** 点击 **仍要打开** 即可。

### 2. 接入你的远端服务器

前置要求：远端 Linux / EC2 已安装 `python3` 与官方 `claude`（Claude Code CLI），且本机可通过 SSH 免密连接。

首次打开犒劳德后，在接入向导中选择任一方式：
1. **一键接入码**：粘贴 `kaolaode://connect?...`，点击 **立即测试并接入**；
2. **自动发现本机环境**：直接点击检测到的 `CloudClaudeMac` 条目一键接入；
3. **导入 `~/.ssh/config` 或手动填写 SSH**：选择已有别名，或填写 IP、用户名、端口与本机 `.pem` / `id_ed25519` 私钥路径。

### 接入码格式

```text
# 推荐：引用本机 SSH 别名
kaolaode://connect?mode=ssh-config&host=my-ec2&name=我的云端Claude

# 直连：指定 IP、用户名与本机私钥绝对路径（仅传路径，不含私钥正文）
kaolaode://connect?host=203.0.113.10&user=ec2-user&port=22&key=/Users/you/.ssh/my.pem&name=我的云端Claude
```

---

## 快捷键

| 快捷键 | 功能 |
| :--- | :--- |
| `⌘K` | 全局命令面板（切换会话、跳转自定义中心、切换服务器） |
| `⌘P` | 快速打开项目文件 |
| `⌘F` | 当前对话页内查找与高亮跳转 |
| `⌘[` / `⌘]` | 历史视图后退 / 前进 |
| `⌘↩` | 对话运行中将新消息加入待发送队列 |
| `⇧⌘Y` | 展开 / 收起右侧工作区文件树 |
| `/` | 唤出斜杠命令实时补全 |
| `@` | 同时检索并引用项目文件或历史对话 |

---

## 支持项目

「犒劳德」个人版完全免费自用。如果这款工具帮你省下了大量折腾时间、用得顺手，欢迎顺手点一个 **Star**，或者在爱发电自愿请作者喝杯咖啡，支持项目持续维护与适配新版本：

<p>
  <a href="https://ifdian.net/a/kaolaode">
    <img src="https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5-%E8%AF%B7%E4%BD%9C%E8%80%85%E5%96%9D%E6%9D%AF%E5%92%96%E5%95%A1-946ce6?style=for-the-badge&logoColor=white" alt="在爱发电请作者喝杯咖啡" />
  </a>
</p>

---

## 使用许可与声明

- **个人免费自用**：本软件免费提供给个人用户下载并连接至本人自有的远端服务器使用。
- **禁止商用与二次分发**：未经作者书面授权，禁止将本软件或其安装包用于任何形式的商业销售、付费打包、换壳分发或二次封装。
- **品牌权利保留**：「犒劳德 / Kaolaode」名称、专属图形 Logo 与文档视觉素材的权利归作者所有。
- 详见 [LICENSE](LICENSE)。

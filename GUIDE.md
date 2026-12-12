# 20 分钟保姆级部署教程：云端 Claude Code + 犒劳德桌面端

[返回项目主页](README.md) &nbsp;·&nbsp; [下载最新版 DMG](https://github.com/yi923507762-lgtm/kaolaode/releases/latest) &nbsp;·&nbsp; [问题反馈](https://github.com/yi923507762-lgtm/kaolaode/issues)

> [!TIP]
> **10 秒看懂这篇教程能帮你做到什么**
>
> 让 Claude Code 安全运行在你自己的 AWS EC2 云端服务器上，通过加密 SSH 私有隧道，直接读写你授权的 Mac 本机文件、执行本机命令、操控独立 Edge 浏览器，再配合 **犒劳德（Kaolaode）** 桌面端获得原生级图形化工作台（多账号无感号池、26 周用量热力图、一键接入）。
>
> **预计耗时**：15–20 分钟 &nbsp;|&nbsp; **准备清单**：一台 Mac、已开通的 Claude 账号、可注册 AWS 的邮箱与银行卡、一个本地 AI Agent（如 Codex / Antigravity / Cursor）。

---

## 一、先别慌：你只需亲自点 4 下，剩下 90% 交给 Agent

整套流程不需要你背任何 Linux 或 SSH 命令。把下面的「一条龙部署提示词」发给你的本地 Agent 后，它会自动帮你查配置、写脚本、装环境、做验收；**只有涉及本人账号、验证码和确认费用时，才会停下来让你点一下：**

| 环节 | 操作方 | 具体做什么 |
| :--- | :--- | :--- |
| **1. AWS 注册与验证** | 你来点 | 填自己的邮箱、收验证码、绑卡并登录 AWS 控制台 |
| **2. 确认服务器报价** | 你来点 | 看一眼 Agent 算好的区域报价与抵扣金，回复「同意创建」 |
| **3. Claude 邮箱授权** | 你来点 | 在安全转发页面里输入收到的邮箱验证码（绝不在 Mac 本机登录 Claude） |
| **4. 粘贴接入码** | 你来点 | 复制 Agent 最后吐出的一行 `kaolaode://connect?...`，粘贴进「犒劳德」即用 |
| **其余全部步骤** | Agent 自动做 | 核对抵扣金、创建 EC2、设置私钥权限、安装 Claude Code、搭建 Mac 文件/浏览器桥、全链路验收 |

<p align="center">
  <img src="docs/guide/01-architecture.png" alt="整体链路图解" width="90%" />
  <br />
  <sub>图 1：整体链路——文件原件始终留在你的 Mac，云端仅通过加密回环隧道按授权访问</sub>
</p>

---

## 二、一条龙部署提示词（唯一主路径，直接整段复制）

把下面整段提示词复制发给你的本地 Agent（已无缝打通 **云端服务器部署 + Mac 双向桥接 + 生成犒劳德一键接入码** 全流程）。发出去之后，跟着 Agent 的提示点上面那 4 下，最后拿它吐出的接入码贴进「犒劳德」即可。

```text
我是 Mac 用户。我的目标是：Claude Code 只在我自己的 EC2 上运行，通过私有 SSH 连接读写我授权的 Mac 文件、执行 Mac 命令、操作 Mac 上的独立 Edge 并返回页面截图。文件原件留在 Mac，读取的内容会交给云端处理。日常使用无需再找安装 Agent。
你是我在 Mac 上的安装 Agent。先读取已有安装记录并复用真实配置；没有记录时，先检查电脑、工具、账号入口和权限。不要沿用教程作者的 IP、账户、密钥路径或个人文件夹。把非敏感进度写入你在我 Mac 上建立的 CloudClaudeMac 安装目录中的 RESUME.md 和 install-state.json；记录当前阶段、路径、版本、端口、区域、实例、验收结果和下一步。密码、验证码、私钥及 token 单独存放在仅本人可读的位置，不写进这些记录、共享源码或聊天输出。
普通检查、安装和可恢复修复连续执行。需要本人登录、验证码、系统授权、确定费用或删除现有资料时，说明具体动作后停在该动作；得到本次范围的授权后继续，不重复确认已授权内容。不关闭现有连接，不重置已有账号，不擅自更换计费方式。
每一步必须用实际结果验收。失败时记录原始错误并定位原因，不把安装成功、网页打开或 MCP 显示 Connected 当作全链路成功。

AWS 任务抵扣金检查：先在控制台首页 Explore AWS 中筛选 Earn AWS credits，读取本人可参与的任务、每项金额、完成期限、已领取金额和剩余奖励上限。按 2026-12-11 官方规则，新客户有 7 项活动可选，任选 5 项，每项 20 美元，任务奖励累计最多额外 100 美元；这是 AWS 服务抵扣金，不能提现，也不能保证每个账户都有资格。以本人的活动卡片和当前官方规则为准。先检查奖励资格，再决定注册路径或是否启用高级功能；官方列出激活高级功能、加入 AWS Organizations 或设置 Control Tower 后不能继续赚取任务奖励，不为领奖更改账户结构。
按预计实际成本和对现有环境的影响筛选任务，不按奖励金额直接判断划算。先展示方案和成本，未获具体授权不创建资源、不调用收费模型、不发布应用、不删除资源。EC2 活动可能要求创建后终止实例，绝不能终止正在跑 Claude 的服务器；任务临时资源的创建、费用与清理须在方案中说清楚并获授权。任务完成后读取活动状态，再到 Credits 核对实际到账，不能把待领取或预计奖励写成已到账。只检查和提醒不等于已获执行任务的授权。
官方依据：https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans-activities.html

请按顺序执行下面的整条链路，不要只写计划或交给我一串命令。
阶段 01：核对本地 Agent 能力、账号入口和 AWS 计划；协助注册或使用已有账户；登录和身份验证由我完成。
阶段 02：核对成本并获准后创建或复用 EC2；记录区域、实例 ID、系统、架构、当前地址、密钥位置和安全组；先验证 Mac 到 EC2 的 SSH。
阶段 03：只在 EC2 安装并完成官方 Claude Code 授权，确认该用户能发起一次最小对话。若登录需浏览器，用仅通过 SSH 转发访问的服务器端浏览器；本人验证时暂停录制或日志采集，不在 Mac 浏览器、本地 claude 命令或桌面客户端上登录 Claude。
阶段 04：接通 Mac 的文件、编辑、目录与命令能力，先做随机码读写验收。
阶段 05：接通 Mac 独立 Edge 的打开、快照、填写、点击与截图，做本地计数器验收。
阶段 06：配置登录自启、保活、断线重连和最小权限的来源 IP 更新，再验证恢复后的同一条链路。
阶段 07：我需要手机时，用 SSH 接回同一个云端 tmux 会话并做真机验证。
阶段 08：逐项最终验收，交付日常入口和维护方法。
故障时按阶段 09 先检查实际断点，再做最小修复。继续工作时从状态文件恢复，已经通过的步骤不重装。

实现要求：
1. 按当前官方文档安装。EC2 的系统与架构先检测，再选对应命令。先确认 Claude 账号能够使用 Claude Code，再创建收费资源；Claude 订阅与 AWS 账单分别核对。
2. EC2 仅允许我确认的来源 IP 通过 SSH 进入。私钥保留在 Mac；验证首次主机指纹。Mac 文件服务和浏览器服务均只监听 127.0.0.1。SSH 反向转发在 EC2 端也只绑定 127.0.0.1。示例默认端口为文件 7676、浏览器 7677；遇到冲突选择空闲端口并同步两端配置，不能覆盖无关服务。不要把这些端口、远程桌面或调试端口直接开放到公网。
3. 文件和命令优先复用当前官方 DevSpace：先查已装版本、当前 CLI 帮助和官方配置；选择我授权的 allowedRoots；先连接专用测试目录。保留官方认证，正确配置回环 URL、OAuth resource 和本机回调。若这一版本不支持预期私有连接，保留鉴权、记录具体限制并提出最小修正，不改用无认证公网服务。工具名称随版本变化，必须从 tools/list 核对实际的读、写、编辑、列目录和执行命令能力，不要求必须叫某个固定名字。
4. 云端 Claude 的 MCP 配置写在 EC2 的该用户作用域，让新项目和新会话都能加载。分别记录文件桥与浏览器桥的名称、端点和认证方式。需要重新加载会话时保留现有对话并告知我。
5. 浏览器能力单独接入。优先复用本目录中已有的桥接源码；新机器没有源码时，按官方 MCP TypeScript SDK 和 Playwright 实现最小的浏览器服务：browser_open(url)、browser_snapshot()、browser_click(selector)、browser_fill(selector,text)、browser_screenshot(include_image)、browser_finish()。独立 Edge 上下文；点击和填写以最新快照定位；返回实际结果；截图保存到 Mac 并作为 MCP image 内容返回云端；超过客户端上限时缩放或压缩后返回图像，原图仍留在 Mac。浏览器桥使用单独随机 Bearer token、受保护文件和常量时间比较，日志不得记录 token 或表单内容。系统 Edge 与 Playwright 兼容性先检测，依赖使用锁文件。不得冒充控制了我平时已登录的浏览器；需要网站登录时由我在专用窗口完成。
6. shell 命令必须真实在 Mac 运行，返回 stdout、stderr、退出码、超时信息。按我已授权的目录和行为限制执行。全盘访问、命令执行、浏览器控制、系统辅助功能和屏幕录制分别核对；不能把跳过确认当作新增工具，也不尝试绕过 macOS 的系统保护。页面截图与整屏截图分开说明。
7. 第一次最小验证通过后，再配置 Mac 登录自启、服务依赖顺序、SSH 保活和有限退避重连。不要把临时 token 写死在脚本里。Mac 重启或睡眠会影响桥接，登录启动不等于未登录也能工作。动态公网 IP 变化时只更新指定实例/安全组的指定 SSH 来源规则，IAM 权限按所需资源最小化，禁止账户管理员密钥。保留手机和其他已授权客户端的独立规则。更新后读回确认；不要无限重试或自动扩成 0.0.0.0/0。
8. 云端用 tmux 保存会话。手机阶段是可选项：让我的 SSH 客户端接回同一云端会话；先在同一 Wi-Fi 验证，需要蜂窝网络时单独核对来源地址及授权。不要宣称 Claude 手机 App 已自动接入，也不要替我购买手机软件。
9. 付费资源创建、扩大实例、增加磁盘或把账户升级到付费计划之前，给出当前区域的具体报价、抵扣规则与费用范围，等我确认。AWS 预算提醒不等于硬性封顶；严格“不得扣卡”时，先核实是否有满足需求的免费计划及其限制，无法保证就停在创建资源之前。
10. 云端登录浏览器按需启停：在 EC2 上保留云端浏览器环境（Xvnc :1、仅监听 127.0.0.1:6081 的 noVNC、Firefox 及 ~/.local/share/claude-registration-browser/vnc-password），但在完成 Claude 登录后务必关闭云端 Firefox 释放内存，避免小内存实例长期占用导致卡顿；后续若登录凭证过期，「犒劳德」客户端会经 SSH 隧道按需拉起云端 Firefox 并在授权完成后自动关闭。

最终验收：
A. 在 Mac 专用测试目录生成一个随机码文件，云端 Claude 经 MCP 读取并准确返回随机码。
B. 云端 Claude 经 MCP 新建第二个文件，修改其中一行；在 Mac 本地读取核对。未经授权不删除测试文件或真实资料，不把文件同步到云盘来替代原件本地保存。
C. 云端通过命令工具返回 Mac 的系统类型、主机名和测试目录，不得把 EC2 的命令结果当作 Mac 结果。
D. 在 Mac 的本地网页放一个无网络请求、可点击的计数器和一个输入框，云端打开、填写、点击后读取变化，再通过 MCP 取回页面截图并核对内容。不能只返回图片路径，也不能用 EC2 浏览器截图代替。
E. 核对目录边界、未授权请求会被拒绝、两端监听仅为回环地址、服务无需开放公网端口。不要仅凭 401 就断言所有安全条件都通过。
F. 新开一个云端 Claude 会话再验证两座桥。安排一次已获准、不会影响其他任务的断线/重连测试；重连后重做 A、B、D。重启 Mac、换网络、EC2 停启和手机真机测试分别记录，没实测的写未实测。
交付启动入口、日常打开步骤、故障排查入口、状态文件和本次证据；逐项写清通过、失败或未实测，不笼统宣布全部成功。

优先阅读这些官方入口，CLI 参数以本机已装版本的 --help 为准，不要杜撰教程作者的安装包或 SETUP-FOR-AI.md：
AWS：https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html
Claude 安装：https://code.claude.com/docs/en/quickstart
Claude 授权：https://code.claude.com/docs/en/authentication
Claude MCP：https://code.claude.com/docs/en/mcp
DevSpace：https://github.com/Waishnav/devspace
DevSpace 配置：https://devspace.run/docs/reference/configuration/
Playwright：https://playwright.dev/docs/library
现在先做只读检查；从已有状态继续，只问真正缺少且无法自行取得的信息。

---

完成上面全部服务器部署与验收后，请再执行最后一步——生成「犒劳德」桌面客户端的一键接入码（严格禁止在接入码中放入私钥正文、密码或 Token）：

1. 读取本机本次部署写入的 SSH 配置路径、SSH 别名（或服务器公网 IP、SSH 用户名、端口与本机私钥文件路径）。
2. 先用该配置执行一次独立 SSH 检查，确认可免密连通远端服务器。
3. 按以下标准格式拼出一条单行接入码并单独成行输出给我，让我直接复制到「犒劳德」客户端的「一键接入码」输入框里：
   - 优先使用 SSH 别名格式（最干净）：
     kaolaode://connect?mode=ssh-config&host=<SSH别名>&sshConfig=<SSH配置文件绝对路径，若在 ~/.ssh/config 可省略>&name=<服务器显示名称>
   - 若未配置 SSH 别名，则使用直连格式：
     kaolaode://connect?host=<服务器公网IP>&user=<SSH用户名>&port=22&key=<本机私钥绝对路径>&name=<服务器显示名称>
4. 对 URL 参数值做标准百分号编码（如路径含空格或中文）。
5. 输出接入码后，用一句话提示我：「请复制上面这一行接入码，打开『犒劳德』客户端，粘贴后点击『立即测试并接入』即可开始使用。」
```

> [!NOTE]
> **断点续跑提示**：如果中途断线或换个对话窗口继续，不用重头来。Agent 会在你 Mac 的 `~/CloudClaudeMac/` 目录下自动维护 `RESUME.md` 和 `install-state.json`，再次发这段提示词会自动从断点续跑，已通过的步骤不会重装。

---

## 三、图文分步导览

### 阶段 01：AWS 注册、最高 \$100 任务抵扣金与费用核对

- **你需要点**：打开 `aws.amazon.com` 点击右上角「创建账户」，填写自己的邮箱、收验证码、完成联系资料与付款方式验证并登录控制台。
- **Agent 自动做**：帮你检查控制台首页 **Explore AWS → Earn AWS credits** 的任务资格、抵扣金余额/有效期，并按目标区域报出实例、磁盘、公网 IPv4 和流量的预计月费，**未经你明确同意绝不创建收费资源**。

> [!IMPORTANT]
> **小白避坑提醒**
> 1. 按 2026-12-11 官方规则，符合资格的新客户在 **Earn AWS credits** 中有 7 项任务任选 5 项，每项 \$20，累计最多额外 **\$100 AWS 服务抵扣金**（不能提现，以本人控制台卡片为准）。
> 2. **先查资格再改设置**：官方规定激活高级功能、加入 AWS Organizations 或设置 Control Tower 后无法继续赚取任务奖励。
> 3. **EC2 任务切勿误删主服务器**：不要为了做 EC2 领奖任务终止正在跑 Claude 的服务器。

| 可领奖任务（7 选 5，每项 \$20） | 任务内容 |
| :--- | :--- |
| **Budgets** | 创建成本预算（最省心，优先推荐） |
| **EC2** | 创建临时实例并按活动要求终止（勿动 Claude 主机） |
| **Bedrock** | 在模型体验区完成一次对话 |
| **Lambda** | 创建 Web 应用 |
| **RDS** | 创建数据库（用完记得按方案清理） |
| **DynamoDB** | 创建数据表 |
| **Amplify** | 部署全栈应用 |

<table>
  <tr>
    <td width="45%" align="center">
      <img src="docs/guide/02-aws-signup.png" alt="AWS 注册入口" />
      <br /><sub>图 2：AWS 官网右上角「创建账户」入口</sub>
    </td>
    <td width="55%" align="center">
      <img src="docs/guide/03-aws-credits.png" alt="Credits 抵扣金核对" />
      <br /><sub>图 3：Billing and Cost Management → Credits 核对抵扣金余额与有效期</sub>
    </td>
  </tr>
</table>

---

### 阶段 02：创建 EC2、保存私钥与验证 SSH 连通

- **你需要点**：看一眼 Agent 汇总的区域报价（实例 + 磁盘 + IPv4），回复「同意创建」；下载生成的 `.pem` 私钥文件留在本机安全目录（不要发给任何人或传到网盘）。
- **Agent 自动做**：创建实例、配置最小权限安全组、自动在 Mac 执行 `chmod 400` 保护私钥、写入 SSH 配置、核对首次主机指纹并验证 `whoami / uname -s / uname -m` 真实连通。

> [!TIP]
> **推荐参考配置（小白照抄）**
> - **系统镜像**：Amazon Linux 2023（架构 `x86_64`）
> - **实例规格**：参考 `t3.small`（2 GiB 内存），具体以当期区域报价和你的用途为准
> - **系统盘**：`20 GiB gp3` &nbsp;|&nbsp; **密钥格式**：`ED25519 + .pem`
> - **安全组（最重要）**：**只放行你自己当前出口 IP（`/32`）的 SSH 22 端口**，绝不开放 `0.0.0.0/0`，也无需开放 HTTP / HTTPS / 文件桥或远程桌面端口。

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/guide/04-ec2-os.png" alt="EC2 实例与系统选择" />
      <br /><sub>图 4：选择 Amazon Linux 2023 与 x86_64 架构</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/guide/05-ec2-ssh-storage.png" alt="SSH 来源白名单与系统盘" />
      <br /><sub>图 5：安全组仅放行本人 /32 来源 IP 的 SSH 22 端口，系统盘选 20 GiB gp3</sub>
    </td>
  </tr>
</table>

---

### 阶段 03：云端安装 Claude Code 与官方邮箱授权

- **Agent 自动做**：按官方 Linux 原生安装文档在 EC2 安装 Claude Code（直到 `claude --version` 成功）、配置 `tmux` 会话保活，并运行 `claude auth login --claudeai` 通过私有 SSH 隧道打开云端授权页。
- **你需要点**：在安全转发的页面里填入你的 Claude 邮箱并输入收到的验证码完成授权。**注意：全程绝不在 Mac 本地浏览器或 Mac 本机登录 Claude。**

授权完成后，Agent 会在 EC2 运行 `claude auth status` 确认 `loggedIn=true`，并自动接通 Mac 本地文件/命令桥（默认 `127.0.0.1:7676`）与独立 Edge 浏览器桥（默认 `127.0.0.1:7677`），执行随机码读写、本机命令与浏览器截图全链路验收。

<table>
  <tr>
    <td width="58%" align="center">
      <img src="docs/guide/06-claude-auth-flow.png" alt="云端 Claude 安全授权流程" />
      <br /><sub>图 6：通过 SSH 私有隧道在 EC2 端完成 Claude 官方授权的完整步骤</sub>
    </td>
    <td width="42%" align="center">
      <img src="docs/guide/07-claude-auth-status.png" alt="claude auth status 核对" />
      <br /><sub>图 7：运行 claude auth status 确认 loggedIn=true</sub>
    </td>
  </tr>
</table>

---

## 四、最后一步：下载「犒劳德」桌面端，粘贴接入码一步开用

不习惯每天对着黑黑的终端窗口？到这里，Agent 已经在最后一步为你吐出了一行 **一键接入码**（格式如 `kaolaode://connect?mode=ssh-config&host=...`，**严格不含私钥正文、密码或 Token**）。接下来只需 30 秒：

1. **下载安装「犒劳德」**：前往 [GitHub Releases](https://github.com/yi923507762-lgtm/kaolaode/releases/latest) 下载最新的 **`Kaolaode-0.25.0-macOS.dmg`**，打开后把 **犒劳德.app** 拖入 `应用程序` 文件夹即可。
2. **粘贴接入码（或一键自动发现）**：首次打开「犒劳德」会自动进入「一键接入」引导页：
   - **方式 A（推荐）**：直接粘贴 Agent 输出的 `kaolaode://connect?...` 一键接入码 → 点击 **立即测试并接入**。
   - **方式 B（本机直连更省事）**：点击检测到本机环境卡片旁的 **一键接入**，自动读取 `~/CloudClaudeMac/install-state.json` 填好 SSH 参数。
3. **5 项绿勾体检秒进工作台**：客户端会自动检测 SSH 连通、Python3、Claude Code、登录状态以及 Mac 7676/7677 双向桥接，全部通过后直接进入工作台。

<p align="center">
  <img src="docs/screenshots/onboarding-connect.png" alt="犒劳德一键接入引导页" width="94%" />
  <br />
  <sub>图 8：「犒劳德」首次启动一键接入引导页（支持粘贴接入码或自动发现 CloudClaudeMac）</sub>
</p>

<p align="center">
  <img src="docs/screenshots/home-heatmap-dark.png" alt="犒劳德首页热力图与环境切换" width="94%" />
  <br />
  <sub>图 9：「犒劳德」桌面端工作台首页（26 周用量热力图 + 左下角云端服务器快捷切换）</sub>
</p>

> [!TIP]
> **10 秒分清两个“码”，永远不迷糊**
> - **连接码（`kaolaode://connect?...`）**：连上你 AWS 服务器的门卡，**只在首次打开「犒劳德」时粘 1 次**，以后每次启动自动直连（只有一台服务器时，平时不用管设置里的多服务器切换）。
> - **授权码（`Authentication code`）**：在云服务器里登录 Claude 账号的通行证，仅在首次部署或以后某天提示「登录已过期」时使用。

---

## 五、日常维护与常见排障

### 以后提示「登录已过期」怎么办？（3 步全在客户端点完）

> [!CAUTION]
> **安全铁律**：重新登录 Claude 时，**请勿用手机扫码，也不要在 Mac 本机浏览器直接打开授权链接**，以免本机网络环境触发风控。全程通过「犒劳德」内置的云端安全浏览器完成（100% 走你的 AWS 服务器 IP）。

1. **点报错卡片进入号池**：聊天里弹出「登录已过期」中文卡片时，点主按钮直达「号池与账号管理」→ 点右上角 **`添加 / 重新登录`**。
2. **点「一键打开云端浏览器安全登录（推荐）」**：「犒劳德」会自动在后台建好加密 SSH 隧道、自动填好 VNC 密码并弹出云端 Firefox 窗口（自动清理僵死旧进程）。
3. **过验证 → 点 `Authorize` → 粘回授权码**：复制云端页面显示的授权码贴回输入框，点 **`完成云端授权并自动体检`**。客户端会自动保留 `mac-devspace` 本机桥接、自动关闭云端 Firefox 释放内存，并立刻回报 `Pro/Max 订阅正常` 或 `订阅可能已到期`。

### 常见问题秒查表

| 遇到的问题 | 最常见原因 | 解决方法 |
| :--- | :--- | :--- |
| **提示「登录已过期」/ `OAuth session expired`** | 云端 Claude 登录 Token 到期无法自动刷新（通常不是订阅到期） | 按上方 3 步在「犒劳德」点 **一键打开云端浏览器安全登录**，贴回授权码即可恢复，不丢聊天记录也不掉本机工具桥 |
| **SSH 连接超时 / 突然连不上** | 换了 Wi-Fi 或路由器重拨，你本机的公网 IP 变了 | 让 Agent 按阶段 06 最小权限更新安全组里的 SSH `/32` 来源 IP（不要改成 `0.0.0.0/0`） |
| **Mac 休眠或重启后文件桥断开** | Mac 睡眠期间本地 7676/7677 服务和 SSH 隧道会暂停 | 解锁 Mac 后等待自启保活重连，或在「犒劳德」左下角点击状态灯重连 |
| **只想用云端 Claude，暂不接 Mac 文件/浏览器** | 不需要反向读写 Mac 本机文件 | 「犒劳德」本身不强依赖 DevSpace；远端只要装好 `python3` + `claude` 并配置 SSH 免密，粘接入码即可直接使用 |
| **想用手机随时接回同一个云端对话** | 出门在外想看进度或发一句指令 | 云端已默认启用 `tmux` 保活；手机 SSH 客户端连入后执行 `tmux attach` 即可接回同一会话 |

### 费用与隐私边界

- **计费独立**：AWS 服务器/磁盘/公网 IPv4 费用与 Claude 订阅分开计费；AWS 预算提醒不是硬性封顶，请以本人控制台账单与 Credits 到账记录为准。
- **隐私安全**：私钥永远保存在你的 Mac 本机（权限 `400`），不上传仓库、不写入接入码；文件桥与浏览器桥仅监听 `127.0.0.1` 回环地址，绝不暴露公网端口。

### 官方文档直达

- AWS 注册选项：https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html
- AWS 任务抵扣金规则：https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans-activities.html
- AWS EC2 SSH 连接指南：https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html
- Claude Code 快速开始：https://code.claude.com/docs/en/quickstart
- Claude Code 官方授权：https://code.claude.com/docs/en/authentication
- Claude Code MCP 配置：https://code.claude.com/docs/en/mcp
- DevSpace 官方仓库：https://github.com/Waishnav/devspace
- Playwright 官方文档：https://playwright.dev/docs/library

# 麦迹 · mai-recap

本开源项目已链接并认可 [LINUX DO 社区](https://linux.do/)。

<p align="center">
  <img src="docs/readme-cover.svg" width="100%" alt="麦迹：把日常，再回味一遍。近期点餐记录，五页回顾，一张分享卡。">
</p>

<p align="center"><strong>把每个平常的饭点，打包成一份回忆。</strong></p>

麦迹把近期麦当劳点餐记录串成五页可以翻看的回顾：什么时候下单、哪些门店常出现、哪一口总想再点。最后，把这些片刻收进一张可以保存的分享小票。

## 先看一份不用登录的回顾

下载并解压仓库后，双击 [麦迹-演示.html](麦迹-演示.html)。浏览器会展示 10 笔虚构订单。可以点开饭点和门店，再翻到最后一页保存分享小票。GitHub 文件页展示的是源文件，想直接看效果可先看[页面截图](docs/preview.jpg)。

| 你想做什么 | 从哪里开始 |
| --- | --- |
| 只看演示 | 打开随附 HTML，无需账号、凭证或 Python |
| 了解回顾怎么生成 | 用 Python 3.10 或以上运行 `python recap.py --demo --output sample-recap.html`，然后打开生成的文件 |
| 查看自己的订单 | 先读 [MCP 接入说明](MCP_INTEGRATION.md)，再选网页查询或本地生成。连接凭证和含个人记录的回顾文件请留在自己设备上 |

**统计口径**　“出现笔数”按含该餐品的订单数计算，“实际份数”按餐品数量相加。同一单买两份中薯，分别计为一笔、两份。

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square" alt="Python 3.10 或更新版本">
  <img src="https://img.shields.io/badge/dependencies-0-26734D?style=flat-square" alt="零第三方依赖">
  <img src="https://img.shields.io/badge/local_checks-23_passed-26734D?style=flat-square" alt="14 项数据检查与 9 项网页接口检查通过，共 23 项">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-7B1728?style=flat-square" alt="MIT License"></a>
</p>

<p align="center">
  <a href="https://mai-recap.vercel.app/"><strong>在线体验</strong></a> ·
  <a href="#五页回顾"><strong>页面预览</strong></a> ·
  <a href="#在网页查看自己的订单"><strong>查看我的订单</strong></a> ·
  <a href="#mcp-调用教程"><strong>MCP 调用教程</strong></a> ·
  <a href="https://github.com/dandan1232/mai-recap/archive/refs/heads/main.zip"><strong>下载项目 ZIP</strong></a> ·
  <a href="#一条命令生成回顾"><strong>命令启动</strong></a> ·
  <a href="#快速体验">快速体验</a> ·
  <a href="#生成自己的回顾">生成自己的回顾</a> ·
  <a href="MCP_INTEGRATION.md">MCP 接入说明</a>
</p>

麦当劳程序员创意开发大赛开源参赛项目 · **非麦当劳官方产品** · 回顾范围以实际可查询记录为准。

## 五页回顾

经典红黄、金拱门、餐盘和纸质小票，贯穿整份回顾。文字与订单数据由网页展示，饭点、门店券和餐品都可以点开，查看对应记录。

**开场：把日常，再回味一遍。** 从餐盘前的一张小票出发，翻开这段时间的点餐回忆。

![麦迹新版开场页：餐品主视觉与可点击的小票，使用虚构示例订单](docs/preview.jpg)

<table>
  <tr>
    <td width="50%" valign="top"><strong>饭点的节奏</strong><br>餐厅夜景搭配饭点小票，点击时段，回看对应订单。<br><br><img src="docs/story-time.jpg" width="100%" alt="新版饭点页：餐厅氛围图、饭点圆环与可点击的时段小票，虚构示例中午间5笔"></td>
    <td width="50%" valign="top"><strong>熟悉的门店</strong><br>金拱门店景与三张展开的门店券，点开看看那些熟悉的店名。<br><br><img src="docs/story-stores.jpg" width="100%" alt="新版门店页：金拱门店景、红黄白门店券与虚构门店频次"></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>常点的滋味</strong><br>把餐品排进点单回忆单，分清出现笔数和实际份数。<br><br><img src="docs/story-meals.jpg" width="100%" alt="新版餐品页：餐品画面与常点小票，虚构示例中中薯和麦辣鸡腿汉堡并列最多"></td>
    <td width="50%" valign="top"><strong>把回忆带走</strong><br>打包纸袋前的一张分享小票，打开后可以保存为 PNG 图片。<br><br><img src="docs/story-share.jpg" width="100%" alt="新版分享页：打包纸袋、薯条与可保存的分享小票，使用虚构示例数据"></td>
  </tr>
</table>

这份演示包含 **10 笔虚构订单**：午间 5 笔，“示例·河畔餐厅”出现 5 笔，中薯和麦辣鸡腿汉堡各出现在 4 笔订单中。

*以上均为实际运行页面的截图，非本人消费记录。餐品与餐厅背景是 AI 生成的氛围图，不代表对应订单或具体出餐门店实拍。*

## 在网页查看自己的订单

**推荐直接使用网页。** 页面提供“我的订单”入口，包含**连接账号、历史订单、MCP 教程**。MCP Token 是麦当劳官方签发的账号连接凭证，相当于连接本人账号的一把钥匙。

1. 打开[麦迹网站](https://mai-recap.vercel.app/)，点击顶部的**“我的订单”**。
2. 还没有凭证时，先打开**“MCP 教程”**，按提示到[麦当劳官方 MCP 平台](https://open.mcd.cn/mcp)登录并申请自己的 MCP Token。
3. 回到**“连接账号”**粘贴凭证，点击**“获取我的订单”**。提交后输入框会清空，查询完成后进入**“历史订单”**。
4. 按日期、门店或餐品搜索订单，点击**“翻开我的回顾”**阅读五页回顾；在最后一页打开分享卡，保存 PNG 图片。

未查询过订单时，历史列表会提示先连接账号；查询成功但没有订单时，保留空白结果。凭证无效、查询失败或查询超时会单独提示，不会用虚构示例代替自己的记录。可在查询过程中取消，或查询完成后点击“清除本次记录”。

网页通过同站的 `/api/orders` 临时转发到官方 MCP，只调用 `order-list {}`。凭证与订单不写入数据库或应用日志，返回页面前会去除订单号、手机号和配送地址等字段。本次结果只保留在当前页面，刷新、关闭或点击“清除本次记录”后清除。历史列表展示本次返回的订单，回顾只纳入已完成或已评价的记录，不承诺完整全年。

服务需要在支持 Node.js 函数的 Vercel 环境部署；直接双击离线 HTML 时，仍可阅读已有回顾、生成分享卡，并按教程使用下方本地命令查询。网页查询功能的上线状态以实际部署为准。

## MCP 调用教程

**在麦迹网页使用：**“我的订单 → MCP 教程”包含官方凭证申请步骤、客户端配置示例、可复制的查询提示词和常见问题。获取自己的订单时，在“连接账号”填入凭证即可。

**在其他 AI 助手里调用：**选择支持 Streamable HTTP（可持续接收服务响应的 HTTP 连接方式）的 MCP 客户端，按[官方接入文档](https://github.com/M-China/mcd-mcp-server)添加服务：

| 设置项 | 填写内容 |
|---|---|
| 服务地址 | `https://mcp.mcd.cn` |
| 传输协议 | Streamable HTTP |
| 认证请求头 | `Authorization: Bearer YOUR_MCP_TOKEN`，仅在自己的客户端里替换占位符 |
| 历史订单工具 | `order-list` |
| 调用参数 | `{}` |

连接成功后，可以发送：

```text
请调用麦当劳 MCP 的 order-list 工具，参数使用 {}，查询我近期的到店与外送历史订单。整理每笔订单的下单时间、门店、餐品和状态，明确说明本次可查询范围。
```

仓库提供 [MCP 配置示例](mcp-config.example.json)，其中的环境变量占位符需要客户端支持变量替换。凭证应填在客户端的认证设置中，不要发到聊天里。麦迹实际的只读调用流程、数据处理和验证范围见 [MCP 接入说明](MCP_INTEGRATION.md)。

## 一条命令生成回顾

**已下载项目，并在项目文件夹打开终端后，复制运行：**

```powershell
python recap.py --live
```

需要 Python 3.10 或更新版本，无需安装第三方依赖。命令会提示你输入[麦当劳官方 MCP 平台](https://open.mcd.cn/mcp)申请的连接凭证 Token（输入不显示），调用 `order-list` 查询近期订单，并在本机生成 `麦迹-我的回顾.html`；双击文件即可查看。凭证不要写进命令或发到聊天里。

**首次运行：**先[下载 ZIP](https://github.com/dandan1232/mai-recap/archive/refs/heads/main.zip)并解压，或按[快速体验](#快速体验)中的步骤下载源码；申请凭证的步骤见[生成自己的回顾](#生成自己的回顾)。想先看效果，可以运行 `python recap.py --demo`，或直接打开[在线演示](https://mai-recap.vercel.app/)。

<details>
<summary><strong>想让 AI 助手帮忙启动？复制这句话</strong></summary>

适用于能够下载项目、运行本地命令的 AI 助手：

```text
请帮我运行麦迹：https://github.com/dandan1232/mai-recap。先阅读 README，检查本机是否有 Python 3.10 或更新版本，再下载项目，在项目目录运行 python recap.py --live。连接凭证由我在终端隐藏输入，不要让我在聊天里发送 Token，也不要把它写入文件。生成后告诉我回顾文件的保存位置；没有订单时保留空状态。
```

</details>

当前命令支持查询订单和生成回顾；优惠点餐尚未上线。

## 一份回顾，可以留下什么

| 你想回顾的事 | 麦迹会怎样呈现 |
|---|---|
| 查看自己的历史订单 | 在“我的订单”输入本人 MCP 凭证，获取近期记录，并按日期、门店或餐品搜索 |
| 不知道如何连接账号 | 在“MCP 教程”查看凭证申请步骤、客户端配置和查询示例 |
| 什么时候下单 | 北京时间的饭点分布；点击时段，展开对应订单 |
| 哪家店经常出现 | 按出餐门店统计频次，点击门店小票或店名查看记录 |
| 最近反复点什么 | 分开统计订单频次与份数，点击餐品展开明细；套餐不重复拆算 |
| 想留一份纪念 | 在最后一页弹出分享卡预览，再保存 PNG 图片；也可生成本地 HTML |
| 账号还没有订单 | 留下空白页，主动切换后才显示带标记的示例 |

适合想回顾近期点餐记录的麦当劳会员，也适合想体验只读 MCP 接入和本地报告生成的开发者。

## 快速体验

**在线体验：**打开 [麦迹](https://mai-recap.vercel.app/)，手机和电脑都可访问。默认回顾使用虚构订单，无需登录或 Token；部署查询接口后，可从“我的订单”填入自己的凭证获取近期订单，或查看 MCP 教程。

**离线体验：**点击上方“下载项目 ZIP”，解压后双击 `麦迹-演示.html`。无需 Token、Python 或额外安装；离线页面不能直接联网查询，可按教程使用本地命令。

进入页面后，点击“翻开这份回忆”，也可以直接向下滚动。点击饭点、门店或餐品可展开对应记录；最后一页点击“打开分享卡”，预览后保存图片。右上角菜单可跳转章节或体验空账户页面。

页面支持普通滚动、章节翻页、点击明细与弹层转场；手机使用底部面板，并适配系统的“减少动态效果”设置。餐厅与餐品图片已内嵌，离线 HTML 也能完整显示；动画和分享图片生成均在浏览器内完成，无需额外服务。

**想从源码生成演示：**需要 Python 3.10 或更新版本，使用标准库即可运行。

```powershell
git clone https://github.com/dandan1232/mai-recap.git
cd mai-recap
python recap.py --demo
```

生成后打开 `麦迹-演示.html`。演示始终保留“虚构示例”标记。

## 部署到 Vercel

仓库包含 Vercel 配置。静态页面只内置虚构订单，另外通过 `api/orders.js` 提供用户主动发起的近期订单查询。部署时无需设置 MCP Token 或其他环境变量，每位用户在页面输入自己的凭证。线上版支持历史订单查询、五页回顾、MCP 教程、空账户效果演示和 PNG 分享卡下载。

1. 登录 [Vercel](https://vercel.com/new)，导入 GitHub 仓库 `dandan1232/mai-recap`。
2. 根目录保持仓库根目录，框架选择 **Other**。仓库配置会指定构建命令 `node scripts/build-demo.mjs` 和输出目录 `dist`。
3. 点击 **Deploy**。连接 GitHub 后，后续推送到 `main` 会自动更新网站。

构建使用 Node.js 内置功能，无需安装第三方依赖或在 Vercel 运行 Python。本地可执行同一条命令，生成 `dist/index.html`。

**修改界面或图片后：**先在本机重新生成演示，再预览网站构建结果，并把更新后的演示 HTML 一起提交。

```powershell
python recap.py --demo
node scripts/build-demo.mjs
```

网站构建只复制 `麦迹-演示.html`，不会根据 `template.html` 和 `assets/` 重新生成页面。图片已打包在演示 HTML 里，部署后的页面无需另行加载素材目录。

构建会检查页面内置数据的演示标记；`.vercelignore` 使用部署白名单，已放行演示页面、构建文件和 `api` 目录。不要上传本地个人报告或凭证。`api/orders.js` 只允许向固定官方地址发送固定的历史查询，不提供任意 URL 或任意工具转发。

## 生成自己的回顾

1. 在[麦当劳官方 MCP 平台](https://open.mcd.cn/mcp)登录，进入控制台申请连接凭证 Token。
2. 在项目目录执行下面的命令，按提示输入凭证。输入不会回显，也不会写入文件。
3. 打开生成的 `麦迹-我的回顾.html`，查看本次账号记录的回顾。

```powershell
python recap.py --live
```

完整回顾包含门店和日期，请在本机保管。导出的分享卡会省略门店名、精确地点、订单号和手机号。个人回顾已在 `.gitignore` 中排除。

## 从订单到回忆

真实回顾接入**麦当劳官方 MCP**（服务地址：`https://mcp.mcd.cn`），通过 `order-list {}` 只读查询本人授权账号的近期订单。在线演示使用虚构订单，不连接真实账号。申请入口见[官方 MCP 平台](https://open.mcd.cn/mcp)，协议与验证情况见 [MCP 接入说明](MCP_INTEGRATION.md)。

![麦迹的数据流程：官方只读查询或虚构示例，经过本地整理生成HTML回顾和PNG分享卡](docs/data-flow.svg)

| 环节 | 实际职责 |
|---|---|
| 麦当劳官方 MCP | 通过 `order-list {}` 查询本人授权账号的近期订单 |
| `mcp_client.py` | 建立连接、解析响应，区分空账户和查询失败 |
| `api/orders.js` | 网页临时转发订单查询，处理 JSON / SSE 响应，只返回回顾与历史列表所需字段 |
| `recap.py` | 订单去重、已完成状态筛选、北京时间和餐品频次统计 |
| `template.html` | 展示五页回顾，在浏览器内生成分享图片 |
| `assets/` | 四张餐厅与餐品氛围图；生成回顾时内嵌到 HTML |

网页与本地命令都只调用历史查询工具，凭证和原始响应不落盘。网页查询使用已部署的转发接口；本地命令无需部署网站或配置模型服务。

**结果保存位置：**本地命令生成的真实回顾默认写到项目目录的 `麦迹-我的回顾.html`，演示写到 `麦迹-演示.html`，也可用 `--output` 指定文件。网页查询结果只保留在当前页面。分享卡以 PNG 图片下载，保存位置由浏览器的下载设置决定。个人回顾已在 `.gitignore` 中排除。

## 验证与边界

| 项目 | 当前验证情况 |
|---|---|
| 官方 MCP 真实连接 | 2026-10-20 已使用授权空账户成功查询，返回 `success=true, code=200, data={}` |
| 有历史订单的真实账号 | **待进一步联调**；当前内容演示使用虚构样例 |
| 数据处理 | **14 项本地检查通过**，包含官方示例“订单已完成”状态识别，可用下面的命令复现 |
| 网页查询接口 | **9 项自动检查通过**，覆盖固定工具调用、SSE、空结果、认证失败、限流、私人字段去除及与本地统计一致性；未使用真实凭证联调新网页接口 |
| 页面体验 | 已检查电脑、平板和手机尺寸的翻页、明细、空状态和图片下载；三张门店券分别打开对应记录 |
| 离线图片 | 四张场景图已内嵌到演示及本地生成的 HTML，不依赖外部图片服务 |
| 全年历史记录 | **不承诺覆盖**；目前接口没有翻页或日期筛选参数，公开反馈为最近10单 |
| WorkBuddy 专项 | 当前未提供真实 `workbuddy.md` 开发记录，不声称已满足专项条件 |

```powershell
python -m unittest -v test_recap.py
node --test test_orders.cjs
```

<details>
<summary><strong>展开查看统计口径与隐私处理</strong></summary>

- 回顾仅统计已完成或已评价订单。同一订单多次出现时，若各条都有有效的 `updateTime`，按最新状态统计。缺少可靠更新时间或最新时间相同且状态冲突时，单列冲突笔数，暂不计入回顾。
- 时间统一为北京时间。只有日期的订单仍计入日期范围，缺少时分的记录不会归入深夜。有明确 00:00 的订单按真实零点统计。
- 门店表示出餐门店，不代表实际用餐位置；缺失门店名时不猜测位置。
- 餐品按订单顶层名称统计，套餐子项不会再次累加；笔数、份数分开计算。
- 空账户不会被自动填入示例；业务失败和未知响应格式也不会被当作空账户。
- 分享卡保留记录数量、饭点、常点餐品与日期范围，省略门店名称和精确地点。
- 不推断用户的身体状况、生活经历或全年消费水平。

接口接入与限制见 [MCP_INTEGRATION.md](MCP_INTEGRATION.md) 和[官方历史记录限制反馈](https://github.com/M-China/mcd-mcp-server/issues/13)。

</details>

## 项目结构

```text
mai-recap/
├── recap.py                   # 整理订单与生成本地回顾
├── mcp_client.py              # 官方 MCP 只读连接
├── api/orders.js             # 网页近期订单查询接口
├── template.html             # 叙事式回顾与分享卡
├── assets/                   # 四张氛围图及生成提示词
├── test_recap.py              # 14 项数据与安全检查
├── test_orders.cjs           # 9 项网页接口检查
├── 麦迹-演示.html             # 可直接打开的离线演示
├── scripts/build-demo.mjs    # 将虚构演示构建为网站首页
├── vercel.json              # Vercel 构建命令与网站输出目录
├── .vercelignore             # 部署文件白名单
├── docs/                     # 红黄封面、流程图和五页演示截图
├── MCP_INTEGRATION.md         # 实际调用流程与验证情况
├── mcp-config.example.json    # 环境变量占位符配置示例
├── CONTEST_DECLARATION.md     # 官方参赛声明原文
└── LICENSE                   # 原创代码的 MIT 许可
```

## 图片素材与离线使用

`assets/` 包含首页餐盘、饭点餐厅、金拱门店景、打包纸袋四张 WebP 图片，餐品页复用首页餐品画面。生成方式与提示词见[首页素材说明](assets/meal-hero.txt)和[章节素材说明](assets/chapter-scenes.txt)。

图片只负责营造氛围，标题、订单数据、小票和按钮均由 HTML 展示。`recap.py` 会把图片与回顾数据一起打包进生成文件；生成完成后，单独移动该 HTML 文件也能查看图片与生成分享卡。从源码重新生成时，请保留完整的 `assets/` 目录。

<details>
<summary><strong>参赛材料与开源说明</strong></summary>

本仓库提供项目介绍、目标用户、安装与使用示例、官方声明原文、MCP 接入说明、脱敏配置和可运行源码。官方声明文件名与内容保持不变。

网页通过密码输入框读取凭证，提交后立即清空；本地命令通过终端的隐藏输入读取凭证。`mcp-config.example.json` 供支持环境变量替换的 MCP 客户端参考，其中只保留占位符。

普通参赛不强制使用 WorkBuddy。若参加 WorkBuddy 专项奖励，须真实使用 WorkBuddy 开发并提交对应记录。当前尚未提交正式报名申请，报名与资格以[官方活动规则](https://github.com/M-China/mcd-developer-innovation-challenge/blob/main/activityGuidelines.md)及主办方审核为准。

原创代码使用 [MIT License](LICENSE)。麦当劳品牌、产品名称及官方声明模板的权利归各自权利人，MIT 许可不构成对品牌、官方模板或 MCP 服务的授权。

</details>

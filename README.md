# dsh-notify

DSH（DeepSeek Harness）Host 插件：**需要你介入、或一轮跑完时，主动弹系统通知。**
切去做别的事也不会错过审批、提问和结果。

> Windows 走 WinRT Toast，macOS 走 `osascript`，Linux 走 `notify-send`。
> 通知**标题只说状态**，细节进正文——扫一眼就知道要不要过去。

装它只需要一个地址：

```
https://github.com/DemoJ/dsh-notify
```

---

## 目录

- [通知格式](#通知格式)
- [触发时机分别监听哪个事件](#触发时机分别监听哪个事件)
- [设计约束](#设计约束)
- [安装](#安装)
- [更新](#更新)
- [卸载](#卸载)
- [本地开发](#本地开发)
- [配置](#配置)
- [关于 appId](#关于-appid)
- [自测](#自测)
- [排查](#排查)
- [两个踩过的 Windows 坑](#两个踩过的-windows-坑)
- [从 0.2.0 升级](#从-020-升级)
- [License](#license)

---

## 通知格式

| 场景 | 标题 | 正文 |
| --- | --- | --- |
| 工具需要用户审批 | `⚠️ 需要审批` | `需要审批：工具「××」正在等待你的授权 — 原因` |
| 被沙箱/审批/权限规则拒绝 | `⚠️ 权限问题` | `权限问题：工具「××」执行被拒绝 — 原因` |
| 工具在等你回答问题 | `❓ 需要回答` | `需要回答：问题正文（共 N 个问题）` |
| 任务完成（Agent 转为 idle） | `✅ 任务完成` | `任务完成：本轮处理已结束` |

「原因」会被归纳成中文，例如 `沙箱拒绝（workspace-write 模式）`、`提权审批被拒绝`、
`你拒绝了这次操作`、`审批被取消，操作未执行`、`没有可用的审批通道，操作未执行`。
审批没有原因时不会留一个悬空的破折号。

非正常结束的轮次有各自的状态标题，**不会谎报成"完成"**：

| 结束原因 | 标题 | 正文 |
| --- | --- | --- |
| `error` | `❌ 任务出错` | `任务出错：本轮处理异常结束 — 原因` |
| `aborted` / `interrupted` | `⏹️ 任务已中止` | `任务已中止：本轮处理被中断` |
| `blocked` | `⛔ 任务被阻止` | `任务被阻止：本轮处理被策略阻止` |
| `max-tokens` | `⚠️ 达到输出上限` | `达到输出上限：本轮处理被截断` |

## 触发时机分别监听哪个事件

| 时机 | 事件 |
| --- | --- |
| 等审批 / 审批落地 | `approval/request`（含 `next()` 的返回值） |
| 被沙箱或提权拒绝 | `tools/result` 的失败结果 |
| 等你回答问题 | `user-questions/request` |
| 任务完成 | `agent/status` 的 `running → idle` |

两个容易踩的点：

- **`ask_user_question` 不产生审批事件。** 它走的是 `user-questions/request`，和
  `approval/request` 完全不是一回事；而且提问期间 Agent 仍是 `running`，
  所以「任务完成」也不会覆盖这一段，必须单独监听。
- **完成用 `idle` 而不是 `turn/end`。** `turn/end` 只代表"这一轮关了"，
  goal 自动续轮时它一轮一条、而那时 agent 还在干活；`idle` 才真正等于
  "驱动已停下、在等你"。`turn/end` 在这里只负责记账（轮次号与结束原因），
  供 `idle` 时取用一次。

只认**真实的** `running → idle` 转换：既不会在装载时对着一个本来就 idle 的 agent
补发，也不会因 idle 被重复广播而连发。子代理（subagent）的轮次由
`rootSessionsOnly` 过滤。

## 设计约束

- **只观察，不干预。** 所有 hook 都原样透传流水线返回值，插件不参与任何决策，
  也不写会话状态。
- **不 inject 任何 Service。** 五个事件都是 Host 全局广播，插件只 `import`
  Node 内置模块 + schemastery，因此装载顺序不会成为失败点。
- **纯 JS，没有构建步骤。** 从 GitHub 安装时不会触发 `prepare`/构建脚本，
  因此**不需要** `allowBuilds` 批准，也就没有"装到一半卡在脚本审批"这一步。
- **通知失败绝不影响对话。** 发送全程包在 try/catch 里；即使 `powershell.exe`
  起不来，工具调用和模型回复也照常。
- **去重。** 同一 `callId` 在 `dedupeWindowMs`（默认 1500ms）内只通知一次。
  注意"⚠️ 需要审批"和随后的"⚠️ 权限问题"是**两条不同的状态通知**，不是重复。

---

## 安装

### 前置条件

- DSH 桌面版 / Web（0.2.x 及以上），profile 里有 `plugin-manager`（随 `dsh-base` 提供）。
- 本机能访问 GitHub：**Git 地址不经过 npm 镜像**，装的时候由 pnpm 直接去
  `git ls-remote` + 下载仓库。走了代理的话，pnpm / git 的代理配置要能生效。

### 方式一：插件页粘贴地址（推荐）

1. 侧栏进 **插件（Plugins）**。
2. 点 **添加插件（Add plugin）**。
3. 在「包名或地址」里粘贴：

   ```
   https://github.com/DemoJ/dsh-notify
   ```

4. 确认后等它跑完。对话框会显示 pnpm 的输出；成功后这个组合包出现在列表里
   并**默认启用**。

装上的 bundle 会带着本地化的标题、描述和图标出现在插件页，
行状态是 `active` 就说明插件真的在跑了。

### 方式二：让 Agent 装

直接说：

> 装一下 `https://github.com/DemoJ/dsh-notify`

Agent 会调 `plugin_manager` 的 `install_bundle`，`target` 就是那个地址。
两者走的是同一套安装逻辑，结果一样。

### 装完 profile 里发生了什么

插件管理器把 spec 交给 pnpm，在 profile 目录里装成一条 Git 依赖，
并把这个组合包加进选择列表。大致是：

```jsonc
// ~/.dsh/profiles/desktop/package.json
{
  "dependencies": {
    "dsh-notify": "github:DemoJ/dsh-notify"   // 你输入的形式，pnpm 可能规范化
  },
  "dsh": {
    "profile": {
      "bundles": [ ..., "dsh-notify" ]         // 安装成功后追加，默认启用
    }
  }
}
```

`pnpm-lock.yaml` 会把分支解析成**具体 commit**——所以"装过一次"是钉死在某个
commit 上的，不会自己漂。这也是下一节「更新」的来历。

**不要在 profile 里手写这些文件。** 安装、卸载、换版本都交给插件页/插件管理器，
它们会同时处理 `node_modules`、lockfile 和选择列表，失败还会回滚。

### 为什么它必须是一个 bundle

`package.json` 里声明了：

```json
"dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
```

dsh 启动时读 `dsh.profile.bundles`，对每个包读它声明的 patch 文件，再把
patch 叠加到 loader 树上。没有这个声明（或者 patch 文件没跟着包一起发出去），
安装器会直接判成 `not-bundle` / 读不到 patch，装完也会被撤回。

`cordis.patch.yml` 只声明"挂载哪个模块"，具体配置由 profile 自己的 patch 覆盖
（用户层永远叠加在 bundle 层之后）。

---

## 更新

Git 依赖在 lockfile 里钉的是 commit，所以**"更新"= 用一个新的 spec 重装一次**。
两种做法：

**A. 卸载后重装（最省心）**

插件页 → 该插件 → 卸载 → 再按上面的方式一装一次。会拿到仓库默认分支的最新 commit。

**B. 用带 commit 的地址重装（不卸载）**

```
https://github.com/DemoJ/dsh-notify#<40 位 commit sha>
```

带 `#<sha>` 的地址和已装的那条是不同的 spec，管理器会先把旧版本换掉再装。

> 为什么不能直接再粘一次同样的地址？桌面版开着 HMR，管理器在装之前会拿 spec
> 去对 profile 已声明的依赖：**同一个 spec 已经装过，就直接回 `already-installed`**。
> 这是有意的保护——同一个地址意味着"装回同一个东西"，换 commit 才叫更新。
>
> 用 `#<sha>` 时 pin 到完整 40 位 sha 还有个额外好处：插件会把它标成可更新的
> Git 组合包（`update: git`），以后能走插件页的「更新」。

**装完要不要重启？** 第一次安装可以是热生效的；**替换已装版本后，新的 JS 模块
代次需要重启 DSH 才能完全加载**。插件管理器会把它判断的结果写在返回里
（`applied` / `restart-required`），照那个来就行。

---

## 卸载

插件页 → 该插件 → **卸载**（会先取消选择、停掉插件，再 `pnpm remove`）。

命令行等价物是 `dsh plugin --profile <名字> ...`，但它只是把参数转发给 pnpm，
不会改组合包选择列表——所以还是用插件页/插件管理器，别手工剪配置。

---

## 本地开发

改这个仓库的代码时，用本地目录装：

- 在插件页的「包名或地址」里填**绝对路径**，例如
  `C:\Users\你\Desktop\code\dsh-notify`；
- 或者让 Agent 把 `plugin_manager` 的 `install_bundle` 的 `target` 设成那个绝对路径。

本地目录安装是 `link:` 进 profile 的：**`files` 不生效**（它只影响 git/npm 打包），
插件直接从源码目录加载，改完重启 DSH 就能看到新代码。这和从 GitHub 装的区别只在
"从哪儿读文件"，代码路径和运行时行为一致。

> `lib/*.js` 改完必须重启：Host 用 Node 的 ESM 模块缓存，同一个文件路径只求值一次。
> `lib/toast.ps1` 不用重启（每次通知都是新进程）。改 `cordis.patch.yml` 里的
> `config` 是热生效的。

刚 clone 下来是没有 `node_modules` 的，跑 `test/harness.mjs` 前先让它能解析
`@deepseek-ai/schemastery`，二选一：

```powershell
# A. 复用当前 profile 里已有那一份（不联网）
New-Item -ItemType Junction -Path node_modules\@deepseek-ai\schemastery `
  -Target "$env:USERPROFILE\.dsh\profiles\desktop\node_modules\@deepseek-ai\schemastery"

# B. 从 registry 装一份开发依赖
pnpm add -D @deepseek-ai/schemastery
```

---

## 配置

配置不写在插件仓库里，而是写在 profile 的 `cordis.patch.yml` 里覆盖 bundle 层：

```yaml
- id: dsh-notify
  config:
    bodyPreviewChars: 90
    sound: false
```

改完保存即热生效（HMR）。完整字段：

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `approvals` | `true` | 工具开始等审批时通知 |
| `approvalOutcomes` | `true` | 审批结果为拒绝/取消/无通道时补一条「权限问题」 |
| `denials` | `true` | 被沙箱拒绝或被拒绝提权时通知 |
| `questions` | `true` | 工具在等你回答（`ask_user_question`）时通知 |
| `completion` | `true` | Agent 转为 idle（本轮处理结束）时通知 |
| `rootSessionsOnly` | `true` | 只通知主会话，忽略子代理自己的轮次 |
| `minTurnMs` | `0` | 短于该时长的轮次不通知；`0` = 每轮都通知 |
| `backend` | `auto` | `auto` / `toast` / `log`（`log` 只打印，用来排查） |
| `appId` | `com.deepseek.dsh` | Windows 通知的 AUMID，见下方说明 |
| `sound` | `true` | 是否播放提示音 |
| `dedupeWindowMs` | `1500` | 同一事件去重窗口 |
| `bodyPreviewChars` | `0` | 完成通知正文里附上回答预览的字符数。**默认 0，正文严格是约定文案**；设成 90 会变成 `任务完成：本轮处理已结束 — <回答开头>` |
| `debug` | `false` | 把每次通知追加写入 `~/.dsh/dsh-notify.log` |

需要人做决定的（审批、权限、提问）用 `duration="long"`，横幅停留久一点；
完成通知用默认时长。

### 关于 `appId`

Windows 只显示**已注册的 AppUserModelID** 对应的通知。默认值 `com.deepseek.dsh`
是 DeepSeek Harness 桌面版注册的，所以通知会带着 DSH 的名字和图标出现。

未经注册的 AUMID（比如 `Microsoft.Windows.PowerShell`）会被 Windows **静默丢弃**
——`Show()` 返回成功，屏幕上什么都不会出现。如果你不用桌面版、或想换成自己的应用，
请把 `appId` 改成一个在「开始菜单快捷方式」里有对应项的名字。

---

## 自测

```powershell
node test/harness.mjs      # 假的 ctx 驱动全部触发条件，逐条断言通知文案
node test/toast-probe.mjs  # 真的发一条通知，验证端到端通道
```

`test/harness.mjs` 全部用 `backend: 'log'`，不会弹任何东西，可以放心跑。
它覆盖 19 条断言：文案格式、去重、无原因时不留破折号、沙箱模式解析、
普通失败不误报、idle 才触发完成、首次即 idle 不补发、子代理过滤、
forked 不通知、提问文案、答案原样透传、畸形输入健壮性。

---

## 排查

### 安装被拒：`not-bundle` / 读不到 patch

安装器会在 pnpm 跑完之后读一遍包里的 `dsh.bundle.patch`。读不到就回滚，并报
"declares no bundle" 或 "Cannot validate installed package … ENOENT … cordis.patch.yml"。

**根因几乎总是打包没带上 patch 文件**：从 GitHub 安装时 pnpm 会按 `package.json`
的 `files` 把仓库打成包，`files` 里没列的运行时文件一个都不会进包。
本仓库 0.2.0 的 `files` 只有 `"lib"`，于是 `cordis.patch.yml` 被漏掉——正是
0.3.0 修掉的问题。自己写插件时记住：`files` 必须包含 patch、`locale/`、图标
和所有运行时文件。

### 安装被拒：`already-installed`

同一个 spec 已经装过了（见[更新](#更新)）。用 `#<sha>` 换 spec，或先卸载。

### 安装失败：`failedAt: spec-host` / 「无法访问 GitHub」

GitHub 地址不走 npm 镜像，是 pnpm 直接连接仓库的。插件管理器在启动 pnpm 前会先
`git ls-remote` 探一次（默认 5 秒超时），网络不通会直接停在
`step: 'check'`、profile 保持原样。检查本机能否 `git ls-remote https://github.com/DemoJ/dsh-notify.git`，
以及 git/pnpm 的代理配置。

### 装好了但插件页显示"未运行"

看插件页诊断，或让 Agent 用 `plugin_manager` 的 `list_plugins` /
`cordis_inspect_query` 看 `include:dsh-notify` 这一行的 `fiberPhase`。
常见原因是 `@deepseek-ai/schemastery` 解析不到——本插件只把它声明成
`peerDependencies`（由 DSH 提供的那份），pnpm 会复用 profile 里已有的兼容版本
或补装一份，正常情况下不该缺。

### 装了、也在跑，但通知不弹

先在配置里把 `backend` 设成 `log`，看宿主日志里有没有 `[dsh-notify] ...`：

- 有日志 → 通道问题，检查 `appId`（见上）和系统通知权限；
- 没日志 → 事件没触发，确认 `debug: true` 后看 `~/.dsh/dsh-notify.log`。

---

## 两个踩过的 Windows 坑

改 `lib/toast.ps1` 之前请先读：

1. **`ContentType=WindowsRuntime` 中间不能有空格。** 写成
   `ContentType = WindowsRuntime` 会让类型解析静默失败，随后 `New-Object` 报
   `Cannot find type [Windows.UI.Notifications.ToastNotification]`。
   注意本文件中其他类型加载写成 `ContentType=WindowsRuntime` 是有意的，不要"顺手格式化"。
2. **必须用已注册的 AUMID**（见上方 `appId` 一节）。

标题和正文里是工具名、审批理由、错误信息等外部文本，进 XML 前统一用
`[System.Security.SecurityElement]::Escape()` 转义，所以 `&`、`<`、引号都不会把
toast 打挂。

---

## 从 0.2.0 升级

0.2.0 只能手工装（克隆到 profile、建目录联接、手写 patch 层），而且它的
`files` 少了 `cordis.patch.yml`，**从 GitHub 装会失败**。0.3.0 起是标准 bundle：

| 改动 | 原因 |
| --- | --- |
| `files` 加上 `cordis.patch.yml`、`locale/*.json`、`icon.svg` | git/npm 安装按 `files` 打包，漏了就装不出可用的包 |
| 新增 `locale/en.json`、`locale/zh.json`、`icon.svg` 并导出 | 插件页才能显示标题、描述和图标 |
| `exports` 补上 `./cordis.patch.yml`、`./locale/*.json`、`./icon` | 与官方组合包一致的导出形态 |
| `peerDependencies` 只留真正 `import` 的 `@deepseek-ai/schemastery` | 不再为没 import 的 `cordis` 拉一份副本 |

如果你之前按旧 README 手工装过，迁移两步：

1. 插件页卸载（或手工清掉 profile 里的 `link:` 依赖、`cordis.patch.yml` 的
   `- insert:` 段和 `node_modules` 里的目录联接——**删联接用 `cmd /c rmdir`，
   `Remove-Item -Recurse` 会顺着链接把目标目录清空**）。
2. 按[安装](#安装)粘贴 GitHub 地址。

## License

MIT
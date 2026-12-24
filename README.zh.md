# codEx

[![upstream](https://img.shields.io/github/v/release/openai/codex?style=flat-square&label=upstream&color=412991&logo=github&logoColor=white)](https://github.com/openai/codex/releases/latest)
[![release](https://img.shields.io/github/v/release/NIyueeE/codEx?style=flat-square&label=release&color=2ea44f)](https://github.com/NIyueeE/codEx/releases/latest)
[![license](https://img.shields.io/badge/license-Apache--2.0-003478?style=flat-square)](LICENSE)
[![platforms](https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-0078D6?style=flat-square&logo=linux&logoColor=white)](https://github.com/NIyueeE/codEx/releases/latest)
[![patch queue](https://img.shields.io/badge/patch%20queue-7%20modules-6f42c1?style=flat-square)](#patch-queue-模型)
[![CI](https://img.shields.io/github/actions/workflow/status/NIyueeE/codEx/blocking-ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/NIyueeE/codEx/actions/workflows/blocking-ci.yml)

codEx 是 [openai/codex](https://github.com/openai/codex) 的社区分支,面向 Linux
与 Windows 独立用户:组件更少,默认不进行联网更新检查,内置的 `codex update`
会从本分支的 release 下载经过校验的二进制。

本仓库采用 **patch-queue 模型**:只保存分支的改动(以 `git format-patch`
补丁系列形式)以及从上游 tag 重建完整 codex 代码树的脚本。代码本身在上游;
`BASE_TAG` 固定了当前补丁队列所基于的上游 tag(当前为 `rust-v0.180.0`)。

## 从 Release 安装

Linux 独立用户可以用安装脚本安装或更新 codEx:

```sh
curl -fsSL https://raw.githubusercontent.com/NIyueeE/codEx/main/install.sh | sh
```

安装脚本会解析最新的分支 release,下载 `codex-<target>.tar.gz` 及其发布的
sha256 校验和,在改动任何内容之前先校验校验和,然后安装到
`~/.codex/packages/standalone/releases/<version>-<target>/` 下的独立布局,
这样之后 `codex update` 仍能正常工作。随后将 `codex` 链接到
`~/.local/bin`(或 `CODEX_INSTALL_DIR`)。

归档就是上游发布的那种规范 Codex 包:`codex-package.json` 清单与 `bin/`、
`codex-path/rg`、`codex-resources/` 并列。`bin/` 下是 `codex` 入口与
`codex-code-mode-host`、`codex-exec-server` 辅助程序,`codex-resources/`
下是当前平台的沙箱辅助程序(Linux 上为 `bwrap`,Windows 上为
`codex-command-runner` 与 `codex-windows-sandbox-setup`)。`InstallContext`
识别的正是这个布局,`codex app-server daemon` 安装共享后台服务时复制的也是它。

安装脚本只创建 CLI 包。共享后台服务自己的包
(`~/.codex/packages/app-server-daemon/`)由第一次 `codex` 启动时复制 CLI 包
创建,并不是单独的发布资产;因此在首次启动前只看到 `packages/standalone/`
是正常的。

如果 `codex` 以 `the CLI package version does not match its executable` 退出,
说明安装的清单与二进制版本不一致(较旧的 `codex update` 只替换了二进制)。
重新运行一次安装脚本即可:它会替换整个 release 目录。截至 `0.164.0`(含)的
版本仍只带旧的更新器,所以请先用安装脚本安装 `0.174.0` 或更高版本;此后
`codex update` 就会保持整个包完整。

Windows 用户直接从 release 归档安装:

1. 从最新的分支 release 下载 `codex-x86_64-pc-windows-msvc.tar.gz` 及其
   `.sha256`。
2. 解压前先校验摘要。PowerShell 中执行
   `Get-FileHash codex-x86_64-pc-windows-msvc.tar.gz -Algorithm SHA256`,与
   发布页上资产旁公布的数值对照。
3. 解压后让 `releases/<version>-x86_64-pc-windows-msvc/` 持有该构建,且
   `current` 指向它。布局为
   `~/.codex/packages/standalone/releases/<version>-<target>/`,由 `current`
   选择其中一个。
4. 运行 `codex --version`,必须报出刚安装的版本。

更新没能完成时,就按上面的步骤手动安装:交换过程是先暂存到安装目录旁,再交给新二进制的
分离副本;若该进程在完成前退出,更新就不会完成,此时手动安装就是出路。

### 从 0.155.1 或更早版本升级

截至 `0.155.1`(含)的发布使用的是扁平归档(裸 `codex` 加 `bwrap`)。这类安装
无法用 `codex update` 迁移到包布局:旧二进制会在归档根查找 `codex`,并以
`release archive is missing codex or bwrap` 拒绝新包。

请改为重新运行一次安装脚本,它会把扁平发布目录替换为包发布目录并重新指向
`current`,此后 `codex update` 即可正常工作:

```sh
curl -fsSL https://raw.githubusercontent.com/NIyueeE/codEx/main/install.sh | sh
```

环境变量:

- `CODEX_RELEASE`:要安装的版本,如 `0.180.0`(默认:`latest`)
- `CODEX_INSTALL_DIR`:`codex` 符号链接目录(默认:`~/.local/bin`)
- `CODEX_HOME`:codex 主目录(默认:`~/.codex`)

## 与上游的差异

codEx 保留了上游 `codex` 的二进制名称和配置格式,现有配置可以直接沿用;不同
之处如下:

- **回滚**:`/rewind` 无需 git 即可撤销对话轮次和/或工作区文件改动。
- **输入**:Esc 不再误触中断;双击可停止正在进行的回复。
- **更新**:`codex update` 是纯 Rust 实现的下载器,带校验和验证;不再依赖
  `curl | sh`、npm 或 brew。
- **隐私**:默认启动时不检查更新、不拉取公告。
- **搜索端点**:独立的 Search & Fetch 可以使用与模型提供方不同的基址和
  API Key。
- **纯无头**:彻底移除了指向闭源桌面应用的所有入口:`codex app` 启动器、
  `codex://` 深链、Codex Cloud 浏览器、远程控制中继,以及远程插件市场。
  codEx 只提供 TUI/CLI,没有图形界面,也不连厂商中继服务。
- **发行**:为 Linux 与 Windows 提供规范 Codex 包(与上游发布的
  `codex-package.json` 布局一致),没有 macOS/app-server 包。
- **身份**:CLI 和 TUI 以 codEx 自居,`codex --version` 指向本分支的仓库。

### `/rewind`:回滚对话与工作区文件

`/rewind` 可以撤销某一轮对话和/或该轮造成的文件改动,不需要 git。

**用法**:输入 `/rewind`,然后选择范围:

1. **文件与对话**:在对话记录中挑选一条过往消息;聊天会就地回滚到该消息
   之前(对话截断到那里,prompt 恢复到输入框),同时工作区文件会恢复到
   该消息之前拍摄的快照。执行前会先确认并预览将要恢复/删除的文件数量;
   若找不到匹配快照,对话仍会回滚,只是不碰文件。
2. **仅对话**:在对话记录中挑选一条过往消息并就地回滚到它之前;文件保持不变。
3. **仅文件**:选择一个编号快照;执行前会确认并预览将要恢复/删除的文件
   数量。

两种对话范围都复用对话记录选择器(即旧的双击 Esc 回溯所用的完整历史视图):
最新用户消息开始处于高亮状态,**Left** 向前翻更早的消息,**Right** 向后翻,
**Enter** 确认回滚,**Esc** 取消。

**快照原理**:

- 每个主线程用户回合提交前,TUI 将工作区快照到
  `~/.codex/snapshots/<workspace-hash>/threads/<对话>/<turn>/`(或
  `$CODEX_HOME/snapshots/...`)。每个对话拥有独立的快照链,对话之间互不挤占,
  编号始终与 picker 使用的 transcript 序号一致。侧对话消息和待发送的 steer
  编辑不会创建快照。每个快照包含一个 `manifest.json`(每个文件的相对路径、
  大小、mtime、权限位、对象 id,外加 prompt 摘要、用于精确匹配消息的完整
  prompt 哈希、快照时的 `.gitignore` 设置、拍摄时间戳,以及非 UTF-8 文件名的
  原始路径字节)和一个供 picker 使用的轻量 `meta.json` 侧车文件,打开 picker
  时无需解析所有保留的完整文件清单。
- 存储采用小型**内容寻址对象库**:每个唯一文件内容在一次流式读写中写入
  `objects/`(同一遍完成哈希与复制),快照 manifest 直接引用这些对象;v4
  快照不再为每个快照复制 `files/` 目录树,旧版 v2/v3 快照仍可恢复。未变化的
  文件直接复用上一份快照的对象、无需重新读取,任何早期回合出现过的相同内容
  也绝不会重复存储。与快照拍摄时间接近、大小和 mtime 都没变化的文件会再按
  内容哈希核实(racy-timestamp 保护)。对话的第一份快照还会从同一工作区其它
  对话的最新快照"借种"对象,让恢复/分支后的对话保持低成本;但它的变更计数
  仍报告本次全部捕获文件,因为那不是本对话自己的上一份状态。
- 遍历在进入目录前就跳过 `.git`(根目录和嵌套仓库),默认遵循 `.gitignore`
  文件。
- 每个对话默认保留最近 **100 个**快照(可用 `rewind_max_snapshots` 配置);
  每轮只修剪当前对话链,并清理中断(缺少 manifest)的快照目录。被修剪快照的
  对象记入 `gc-pending.json`,批量回收,因此普通回合不会扫描所有保留的
  manifest。manifest 损坏或版本不受支持时暂停对象回收,而不是删除可能仍被
  引用的对象。
- 无法读取的文件会被跳过而不是让整份快照失败;跳过的路径记录在 manifest
  中、显示在对话记录里,之后的还原也不会碰它们。整份快照失败时同样会在
  对话记录中提示,而不是只写日志。修剪与垃圾回收都是尽力而为,绝不会让已经
  写好的快照变成一次失败。
- 恢复时把快照对象复制回工作区并删除快照之后创建的文件;大小、mtime 和权限位
  都已一致的文件不会被重写。删除集合使用快照时的 `.gitignore` 设置并结合
  当前工作区的 `.gitignore` 规则,且若 `.gitignore` 内容自快照后已变化,会跳过
  删除(新取消忽略的路径在拍摄时不可见,不能删除)。确认预览与实际恢复始终
  一致。还原后的文件会恢复原始 mtime 与权限位,且时间戳在应用最终权限前写入
  临时文件,因此只读文件之后也能继续走低开销快照路径。
- 恢复前会先做整体预检:内容对象缺失、记录了不安全路径或对象 id、目标位置是
  目录、或目标上方存在符号链接时,直接中止、不改动任何文件(祖先目录检查会
  按目录缓存)。目标路径本身是符号链接或其它非普通文件时会被替换为还原出的
  普通文件(绝不穿透写入),恢复写入走快照遍历会忽略的临时文件,设置权限后
  原子 rename 到位。
- **Files only** picker 会列出所有对话的快照(标注短对话 id 与每回合的变更
  文件数);任务运行中或处于侧对话时拒绝还原文件。每次还原前都会先做 dry-run
  预览,报告将恢复和删除的文件数(若没有任何变化则直接跳过),预览在一次工作区
  遍历中同时算出两个计数。当对话回滚需要跨对话查找匹配快照时,若匹配存在
  歧义(多个对话出现过相同 prompt),会拒绝恢复文件而不是猜测。

**配置**(codEx 数据目录下的 `config.toml`):

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `rewind_enabled` | `true` | `/rewind` 总开关。为 `false` 时命令禁用且不再拍摄快照。 |
| `rewind_respect_gitignore` | `true` | 为 `true` 时快照跳过 `.gitignore` 匹配的文件(始终跳过 `.git`);设为 `false` 则快照所有文件。 |
| `rewind_max_snapshots` | `100` | 每个对话保留的快照数量(`1`-`10000`),更旧的会被修剪。 |

示例:

```toml
rewind_enabled = true            # 总开关
rewind_respect_gitignore = true  # 快照时遵循 .gitignore
rewind_max_snapshots = 200       # 每个对话保留 200 份快照
```

**限制**:

- 快照拍摄是尽力而为:失败会显示在对话记录中、回合继续,因此对话回滚可能
  没有对应的文件状态。
- 无法在时限内完成拍摄的工作区,该回合就不会有快照。对话记录会提示一次,
  并且该工作区不再重试;切换到其它工作目录会给新工作区重新尝试的机会。
  被跳过快照的回合,`/rewind` 仍会回滚对话,但不恢复文件。
- 当文件的大小与修改时间都和上一份快照一致时,快照会认为它未变化,但拍摄
  时间附近被改动的文件还会用内容哈希复核。若刻意同时保持旧大小和旧 mtime
  (例如 `touch -r`),这类内容改动仍无法识别。拍摄在独立线程上进行,输入路径
  只等待一个有界时长,因此只要在时限内完成——普通规模的工作区都能完成——
  它仍然反映该回合文件写入之前的状态,而遍历大树时界面不会被冻住。
- 还原会覆盖受影响文件的当前内容,并删除快照之后创建的文件;快照之后的
  手动编辑不会保留。
- Shell 命令可能改变数据库、服务、网络资源、git 状态或活动目录之外的文件;
  rewind 不会逆转这些副作用,其它进程也可能在拍摄与还原之间改动工作区。
- 快照包含被捕获文件的完整内容(默认排除 `.gitignore` 匹配的路径),存放在
  codEx 数据目录下;请像对待源代码一样对待它们,而非无秘密的元数据。
- rewind 是修订近期工作的便利功能,不能替代 git 提交或备份。

### 独立的模型与联网搜索端点

内置的 Search & Fetch 工具(`web.run`)默认向
`{base_url}/alpha/search` 发请求,并使用模型提供方的凭据。模型提供方可以
把这类请求改发到不同的端点并使用单独的 API Key:

```toml
[model_providers.example]
base_url = "https://model.example/v1"
env_key = "MODEL_API_KEY"
supports_standalone_web_search = true

# 可选:为 Search & Fetch 使用不同的端点与凭据。
web_search_base_url = "https://api.deepseek.com"
web_search_env_key = "DEEPSEEK_API_KEY"
# 程序化场景可用(优先于 web_search_env_key):
# web_search_bearer_token = "..."
```

Codex 会在 `web_search_base_url` 后追加 `alpha/search`,仍然使用原生的
Search & Fetch 协议;DeepSeek 的 Codex 接入正是使用这个端点。DeepSeek
另外提供的原始 Search/Fetch API(`/v1/tools/search` 与
`/v1/tools/fetch`)不会被 Codex 调用。设置
`web_search_base_url`、`web_search_env_key` 或 `web_search_bearer_token`
中的任意一项也会启用独立联网搜索工具;三项都不设置时,搜索继续与模型
提供方共用 `base_url` 和凭据,与上游行为一致。
使用 gateway OAuth 的提供方如果为搜索配置了其他 origin,必须同时设置
`web_search_env_key` 或 `web_search_bearer_token`,否则 Codex 会拒绝该配置,
以免把 gateway 凭据发送到其他主机。

### Esc:单击无操作,双击停止回复

- 单次 Esc 无操作。回复进行中时,第一次 **Esc** 会显示底部提示
  ("esc again to stop reply")并开启 **400 ms** 窗口;窗口内的第二次 **Esc**
  会中断当前轮次(与旧行为一致,先提交挂起的 steers)。
- Esc 在模态框、弹出层、`?` 快捷键浮层、历史搜索、bash 模式提示、vim
  插入模式以及请求用户输入面板中仍照常使用。
- 全屏对话记录模式(`tui.fullscreen_transcript`,默认开启)同样如此:Esc 不会
  进入回溯浏览;没有回复在跑时,它只会把暂停的视口带回最新一条。
- `chat.interrupt_turn` 键位**默认不绑定**(可在 `/keymap` 中重新绑定;模态
  视图会遵循它),旧的 "Esc-Esc to edit previous message" 回溯已从主界面
  移除;`/rewind` 现在复用它的对话记录选择器来选择消息。

### `codex update`:纯 Rust 自更新

- `codex update` 不再调用 `curl | sh`、npm 或 brew。它是自包含的 Rust 实现:
  1. 将主机架构映射到分支的发布目标(`x86_64-unknown-linux-musl` 或
     `x86_64-pc-windows-msvc`)。
  2. 从本分支最新的 GitHub release 下载 `codex-<target>.tar.gz` 及其
     `.sha256` 资产。
  3. 在改动任何内容**之前**校验 sha256 校验和。
  4. 读取归档的 `codex-package.json`,确认该包对当前目标平台是完整的,然后把
     **整个包**安装到独立的 `releases/<version>-<target>/` 目录,并把 `current`
     重新指向它,同时删除被替换的那个 release:先写辅助程序与资源,再换 `codex`
     入口,最后写清单;替换二进制期间保留 `.old` 备份。清单与可执行文件保持
     同一版本,`codex app-server daemon` 才能从这个包安装共享后台服务。没有
     清单的归档会被拒绝,并提示重新运行 `install.sh` 完成一次性迁移。
- release 目录始终以自身清单声明的版本命名,因此旧版更新器留下来的、仍以上一个
  版本命名的安装,会在下一次 `codex update` 时被迁到正确名字下。
- 由于归档由分支的 release 工作流构建,新二进制内嵌的 bwrap 摘要始终与
  随附的新 bwrap 匹配。
- Windows 无法替换正在运行的可执行文件,因此更新会先暂存到安装目录旁,再交给
  新二进制的分离副本:它等待 codEx 退出后替换整个包,然后报告更新完成;重新运行
  codEx 即可启动。
- 非独立安装(npm/brew/...)会得到提示,指向分支 release 供手动下载。
- 后台 daemon 同样不会从远程脚本安装:其更新循环只负责看守受管安装,并在外部
  更新替换了二进制后重新执行;`codex app-server daemon update` 必须带
  `--from-cli`:它复制并固定**当前 CLI 自己的包**,不拉取上游安装脚本。

### 无更新打扰、无公告

- `check_for_update_on_startup` 现在默认 **`false`**:TUI 启动时不联网。
  如需开启,在 `config.toml` 中设为 `true`。
- 启动时的**公告拉取**(远程 `announcement_tip.toml`)已彻底移除;只保留
  本地随机提示。
- 更新横幅/通知(如果启用)指向本分支的 release,并提示运行 `codex update`。

### 纯无头:不含任何闭源界面

codEx 面向无头、自托管场景,只提供 TUI 与 CLI。所有会引入 OpenAI 闭源产品
或厂商托管服务的入口都已**删除**(而非仅禁用):

- **`codex app` 与桌面启动器**:子命令、`AppCommand` 与 `desktop_app/`
  下载器均已移除。它在 macOS 上会拉取闭源 `.dmg`,在 Windows 上打开厂商
  安装页。
- **`/app` 与 `codex://` 深链**:斜杠命令、对应 `AppEvent` 以及各平台启动
  逻辑(含查询 `OpenAI.Codex` AppX 包的 PowerShell 路径)全部移除,TUI
  无法再跳转到桌面应用。
- **`codex doctor` 的桌面探测**:`desktop` 模块、appcast 与 Windows Store
  更新源、Sparkle 暂存检查均已移除;`doctor` 不再访问
  `persistent.oaistatic.com`。
- **桌面应用提示语**:任何平台都不再宣传桌面应用;只保留上游的本地提示语。
- **`codex cloud`**(Codex Cloud 任务浏览)与 **`codex remote-control`**
  及守护进程的 `enable-remote-control` / `disable-remote-control` 开关均已
  移除,它们会把本地守护进程与厂商中继配对。
- **远程插件市场**(`openai-curated-remote`,由 chatgpt.com 后端提供)会被
  拒绝;本地与 Git 市场不受影响。

有意保留:agent 实际通信的模型/API 后端,以及 Windows 沙箱相关代码;后者
引用厂商包标识仅用于授权同机沙箱 IPC。

### 品牌

- `codex --version` 输出
  `codEx 0.180.0 (codEx fork, https://github.com/NIyueeE/codEx)`;状态栏
  显示 `codEx <version>`。
- TUI 的欢迎页、会话标题栏和状态标题栏显示 `codEx`;提示语也使用 `codEx`。
- 版本号本身**与上游基础 tag 保持一致**(如 `0.180.0`),因此版本解析保持
  纯 semver,分支 release tag 也保持整洁。

### 发布与 CI(Linux CI + Windows 检查)

- **发布矩阵**:`x86_64-unknown-linux-musl` 与 `x86_64-pc-windows-msvc`
  (上游发布 macOS/ARM64/app-server 包;本分支不发布)。每个目标各发布两个
  资产:
  - `codex-x86_64-unknown-linux-musl.tar.gz`(规范 Codex 包:
    `codex-package.json`、`bin/`、`codex-path/rg`、`codex-resources/`)
  - `codex-x86_64-unknown-linux-musl.tar.gz.sha256`
  - `codex-x86_64-pc-windows-msvc.tar.gz`(同样的布局,入口带 `.exe`
    后缀,Windows 沙箱辅助程序位于 `codex-resources/` 下)
  - `codex-x86_64-pc-windows-msvc.tar.gz.sha256`
- **CI** 在托管 runner 上使用纯 Cargo,并按是否需要先应用补丁队列分层:
  `blocking-ci.yml` 在每个 PR 与每次推送 `main` 时运行轻门,
  `postmerge-ci.yml` 在合并后运行重门;重门也可手动触发或通过
  `**full-ci**` 分支运行。工作流名称沿用上游,内容收窄为 Linux + Windows。

  | 门 | 工作流 | 触发时机 | 内容 |
  | --- | --- | --- | --- |
  | 轻门 | `repo-checks.yml` | 每个 PR、每次推送 `main` | 补丁队列布局、README ASCII、README.zh 排版、shellcheck |
  | 轻门 | `blob-size-policy.yml` | 每个 PR | 新增 blob 体积预算(沿用上游策略) |
  | 轻门 | `codespell.yml` | 每个 PR | 拼写检查 |
  | 重门 | `rust-ci.yml` | 合并后、手动触发、`**full-ci**` 分支 | 队列完整性与导出漂移、package/installer 测试、TUI/core 边界、CLI/TUI/core 编译面的 `cargo check`、config schema 基线、`cargo fmt --check`(cargo-deny 独立运行) |
  | 重门 | `rust-ci-full.yml` | 合并后、手动触发、`**full-ci**` 分支 | `cargo build --release --bin codex`、`codex-tui` 完整套件、`codex-core` 单元测试、Windows 检查 |
  | 重门 | `cargo-deny.yml` | 合并后、手动触发 | 许可证、ban 与安全公告漂移 |

  `blocking-ci.yml` 汇总轻门并报告唯一的必需状态,`postmerge-ci.yml` 汇总重门。
  依赖沙箱的核心集成套件(`suite::*`)与依赖 V8 辅助二进制的
  `code_mode_host::*` 需要托管 CI 不提供的前置条件,已从 core 单元测试运行中
  排除,与上游自己的自托管 runner 配置一致。
- 工作流在代码树缺失时会自行 bootstrap,因此在完整检出和本精简仓库中都能
  工作:先 bootstrap,再在 `tree/` 内构建/测试/发布。

### 本地门禁(同样的命令,先于远端执行)

`scripts/gates.sh` 是唯一的门禁执行器。本地 git hook 和 CI 都调用它,所以
本地通过就等于 CI 通过,而不是另写一套等价逻辑:

```sh
bash scripts/gates.sh light # 不涉及补丁列表、无需 bootstrap:数秒
bash scripts/bootstrap.sh   # 一次性;树上的门禁需要先应用源码
bash scripts/gates.sh tree  # 队列完整性 + 编译面
bash scripts/gates.sh full  # release 构建 + TUI/core 套件
bash scripts/gates.sh heavy # tree + full:CI 合并后跑的那一档
bash scripts/gates.sh all   # light + heavy
```

装好 hook 后,`git commit` 跑轻门、`git push` 再加跑重门。本地这一档先
跑,多数问题不会走到远端 CI:

```sh
pip install pre-commit
pre-commit install                        # 提交 hook:轻门
pre-commit install --hook-type pre-push   # 推送 hook:重门
```

`scripts/gates.sh` 会自动探测代码树,因此在精简仓库、升级期间的
`update-work/` 以及完整检出中都无需加参数即可运行。两档都可以按需裁剪
(`--only`/`--skip`,id 列表见脚本头部注释),CI 的各 job 正是这样选片的。

### Patch-queue 模型

分支的增量按**每个特性模块一个补丁**(而非每个提交一个补丁)组织:

| 组成部分 | 用途 |
| --- | --- |
| `BASE_TAG` | 补丁队列所基于的上游 tag(如 `rust-v0.180.0`) |
| `patches/` | 每个特性模块一个 `git format-patch` 补丁,顺序固定 |
| `scripts/patch-modules.conf` | 模块清单:顺序、subject 与文件归属 |
| `scripts/check-patch-modules.sh` | 用清单机器校验代码树与 `patches/` |
| `scripts/bootstrap.sh` | 稀疏克隆 `openai/codex@BASE_TAG` 并 `git am` 应用补丁 |
| `scripts/update.sh` | 升级到新的上游 tag(应用补丁、与 CI 相同的检查、重新生成) |
| `scripts/gen-patches.sh` | 从代码树历史重新生成 `patches/`;拒绝导出违反清单的布局 |
| `scripts/gates.sh` | 唯一的门禁执行器(`light` / `tree` / `full` / `heavy` / `all`),git hook 与 CI 都调用它 |
| `scripts/asciicheck.py`、`scripts/check_blob_size.py` | 上游的 README 与 blob 预算检查器,按字节原样携带,使轻门无需 bootstrap |

队列**只覆盖分支对上游编译期源码的改动**,因此每个模块拥有的文件都在
`codex-rs/` 之下,没有例外。分支自己的基础设施(`scripts/`、`.github/`、
`install.sh`、两份 README、`AGENTS.md`)就是本仓库根目录上的普通 fork 文件,
不进队列:bootstrap 出来的代码树是一次性构建目录,不对外发布,把这些文件复制
进去只会造成漂移。

七个模块为 `infra`(workspace 锁文件与 cargo 配置)、`rollback`(`/rewind`)、
`updates`(纯 Rust 自更新)、`input`(双击 Esc 中断)、`privacy`(启动无网络
请求)、`identity`(品牌标识)与 `search`(独立联网搜索端点与凭据)。
分支改动的每个文件都归属且仅归属一个模块;`check-patch-modules.sh` 在导出
(gen-patches)、升级(update.sh)、CI(rust-ci)和本地门禁(`gates.sh tree`)
四处强制校验这一划分。

工作流:**新增特性** = 在 `patch-modules.conf` 中加一节并在 bootstrap 树里
建对应提交;**修改已有特性** = 将改动 rebase/折叠进该模块的提交。直接手改
`patches/` 会被检查器拒绝。

`bootstrap.sh` + `git am` 会生成可构建的 codEx 代码树;CI 和 release
工作流在构建前正是这么做的。克隆是稀疏的:树里只带 `codex-rs/`、`scripts/`、
`.github/scripts/`、`.github/actions/setup-msvc-env/`、`third_party/` 和
`.cargo/`,也就是构建、门禁和发布打包会读到的全部内容;上游的 Bazel 配置、
Python SDK、npm 包和 macOS 签名都不进树。参见下面的
[构建](#building-from-this-repository)和
[升级](#upgrading-to-a-new-upstream-tag)。

## 从本仓库构建

精简仓库没有检入 `codex-rs/`,因此要从 bootstrap 的代码树构建:

```sh
bash scripts/bootstrap.sh        # 将 openai/codex@BASE_TAG 克隆到 tree/ 并应用补丁
cd tree/codex-rs
cargo build --release --bin codex
```

如果你恰好有完整代码树检出(存在 `codex-rs/`),可以直接构建:

```sh
cd codex-rs
cargo build --release --bin codex
```

## 升级到新的上游 tag

```sh
bash scripts/update.sh rust-v0.180.0
```

`update.sh` 将新 tag 克隆到 `update-work/`,用 `git am --3way` 应用补丁队列,
然后从 `codex-rs` 工作区运行与 CI 相同的检查(构建、`cargo fmt --check`,
以及 `codex-tui`/`codex-core` 的 nextest 测试)。tag 参数带不带 `rust-v` 前缀
均可(`rust-v0.180.0` 或 `0.180.0`)。如果补丁冲突,在 `update-work/` 中解决
(`git am --continue`),然后在 bootstrap 树内用
`bash scripts/gen-patches.sh rust-v0.180.0` 重新生成(精简仓库没有上游历史,
脚本会拒绝在那里运行)。补丁队列从不改变版本号;分支 release 保持上游
semver,并以 `rust-v<version>` 打 tag(例如 `rust-v0.180.0`),release 工作流
发布 `codex-<target>.tar.gz` + sha256 校验和。

## 许可证

本分支保留上游许可证(Apache-2.0)。参见 `LICENSE`。

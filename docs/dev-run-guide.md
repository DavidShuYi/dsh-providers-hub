# 开发环境运行指南（macOS 实测）

> 本文档记录**在本仓库源码上把插件跑起来**的完整步骤，全部命令于 2026-11-14
> 在 macOS（Apple Silicon，Node 22.19，pnpm 10.33）上实测通过。
> Windows 用户直接用仓库根目录的 `dev.bat` / `service.bat`，见 README
> 「Windows 服务器部署」一节。

## 这个工程是什么

`dsh-providers-hub` 是 **DeepSeek Harness（DSH）的插件**，不是独立应用 ——
它本身没有 `npm start`，必须被 DSH 宿主加载。编译产物 `lib/` 已被
gitignore，所以「跑起来」= ①构建 → ②装入某个 DSH profile → ③启动该
profile 的 dsh 实例 → ④在 Web UI 里点开 **Jet Hub** 登录各家 AI 账号。

README 太长的话，只需要知道三条主线：

| 你想做什么 | 看哪里 |
|---|---|
| 把插件装进本机的 DSH 桌面端 | 本文档「方式 A」 |
| 起一个独立开发实例随便折腾 | 本文档「方式 B」 |
| 部署到 Windows 服务器 | README「Windows 服务器部署」 |

## 前置条件

| 依赖 | 要求 | 本机实测 |
|---|---|---|
| Node.js | `^22.19.0 \|\| >=24.0.0`（`engines` 硬约束） | v22.19.0 ✅ |
| pnpm | 10 或 11 均可 | 10.33.0 ✅ |
| DSH 宿主 | 桌面版 DeepSeek Harness.app，或任意 `dsh` CLI | 0.2.2-rc.2 ✅ |

**找 `dsh` CLI**（桌面版把它藏在 app 内部，PATH 里没有）：

```sh
DSH="/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh"
"$DSH" --version
```

下文统一用 `$DSH` 指代这个路径（`~/.zshrc` 里 `alias dsh=...` 一次即可）。

## 第 1 步：构建（无论哪种方式都要）

```sh
cd /Users/david/Developer/opensource/github/dsh-providers-hub
pnpm install    # 同时自动执行 prepare（= tsc + 拷资源 + 客户端 esbuild）
pnpm build:all # 以后改了 src/ 或 plugin-src/ 后手动重跑这条
```

`prepare` 跑完看到这几行即成功：

```
prepare: Wrote …/lib/qoder-auth-wasm.wasm
prepare: Wrote …/lib/client/jet-hub.js (registered id: dsh-providers-hub)
```

测试（可选）：`pnpm test` —— 13500+ 单测全 mock 无网络。⚠️ 约几十个断言
专测 **Windows 路径拼装**，在 macOS 上必然失败（如
`expect(scoopEntries[0]).toContain('D:\\Other\\Scoop')`），属预期红，勿修。
E2E 探针全部带闸门默认跳过，见 `tests/e2e/README.md`。

## 方式 A：装进日常使用的 DSH 桌面端

⚠️ 日常 profile 已有自己的插件栈，装错名会产生静默失效（详见 README
「从旧包名升级」），所以**先删旧名再装新名**：

```sh
# 1. 构建（见第 1 步，link: 安装不会自动执行 prepare）
pnpm build:all

# 2. 安装到指定 profile（对每个要用的 profile 重复）
$DSH plugin --profile desktop install /Users/david/Developer/opensource/github/dsh-providers-hub

# 3. 验证 bundle 注册成功（应看到 dsh-providers-hub 一项）
$DSH plugin --profile desktop list

# 4. 重启 DeepSeek Harness 桌面端，左侧主导航出现「Jet Hub」
```

`install` 是 `link:` 方式装：profile 的 `node_modules` 直接指到本仓库目录，
**以后每次改完源码只需 `pnpm build:all` + 重启桌面端**。若 dsh 启动
**不会**自动重建 —— 这条 README 原话，实测确认。

### 从旧包名 `dsh-codearts-auth` 升级来的老 profile

两处旧名**必须一起删干净**（只改一处都是静默失效 / 整包不加载）：

```sh
$DSH plugin --profile <name> remove dsh-codearts-auth
$DSH plugin --profile <name> install /Users/david/Developer/opensource/github/dsh-providers-hub
```

症状自查：桌面端报 `N entry did not activate` 并自动禁用插件、Jet Hub
界面不出现 —— 就是 profile 里还留着 `dsh-codearts-auth` 的
`dependencies` 键或 `dsh.profile.bundles[]` 项（或两者都有）。**不要手改
package.json**，按上面两条命令让工具写。

## 方式 B：独立 dev profile 开发实例（推荐，不碰日常 profile）

零风险 —— 全程在 `~/.dsh/profiles/dev` 里操作，不污染 desktop/web 之外
的任何运行实例。

```sh
cd /Users/david/Developer/opensource/github/dsh-providers-hub
pnpm build:all     # 先有 lib/

DSH="/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh"

# 1. 从 web 模板建一个 dev profile（已存在则跳过）
"$DSH" --profile dev --from-default-profile web

# 2. 把本仓库以 link 方式装进去
"$DSH" plugin --profile dev install "$PWD"

# 3. 启动（终端会打印实际 web 地址，详见下方「启动成功标准」）
"$DSH" --profile dev --no-open
```

启动成功标准（本机实测全部满足）：

1. 终端打印（端口号以这行为准）：
   ```
   dsh web: http://127.0.0.1:<端口>/?token=<随机串>
   ```
2. `~/.dsh/profiles/dev/package.json` 的 `dsh.profile.bundles` 里出现
   `dsh-providers-hub`；`--dump-config` 里出现
   `# == dsh-providers-hub` 层（= `cordis.patch.yml` 的 `codearts-auth`
   行被拾取）。
3. **插件宿主侧确已激活**的硬证据（本机实测）：
   ```sh
   ls ~/.dsh/profiles/dev/node_modules/dsh-providers-hub/lib/client/jet-hub.js
   # → 存在；且浏览器 web 页面源码含
   #   dsh-providers-hub/client.js 引用；
   # 网关 8326 端口已被本插件进程监听：
   lsof -nP -iTCP | grep 8326   # LISTEN … DeepSeek
   ```
4. Web UI 打开 → 左主导航点 **Jet Hub** → 「+ 新建账号」弹浏览器授权页。

⚠️ **网关地址栏直接访问 401 是预期行为**（要求 Bearer 头）。密钥在
`~/.dsh/openai-gateway/api-key`（首启自动生成，之后不变）：

```sh
curl -s http://127.0.0.1:8326/v1/models \
  -H "Authorization: Bearer $(cat ~/.dsh/openai-gateway/api-key)"
```

⚠️ **`DSH_PORT` 实测未被宿主采纳**（传了 18123，实际监听 3080）——
端口由宿主自动分配，**以终端打印的 `dsh web: http://127.0.0.1:<真实端口>` 为准**。
要固定端口请直接用桌面端/服务部署流程里的 `DSH_PORT`（那里生效）。

### 常用运维

```sh
# 停止：Ctrl-C 或
kill <终端上打印的 PID>

# 改了源码后重建 + 重启
pnpm build:all
"$DSH" --profile dev --no-open
```

## 登录账号与开始使用

装完后功能入口在 **Jet Hub 设置页**（插件**不注册任何斜杠命令**）：

1. 桌面端主导航点 **Jet Hub**（默认「仅侧栏」入口 —— 设置弹层里
   **没有** Jet Hub 一节，不是没装好；想从设置页进，在插件详情页把
   「面板入口」切为「仅设置页」）。
2. 选择渠道（29 个 provider：codearts / buddy / qoder / trae / minimax /
   zcode / gemini / modelscope …）→ 点「**+ 新建账号**」→
   浏览器打开授权页 → 登录。
3. 多账号重复上一步，账号卡片拖拽顺序即选号优先级。
4. dsh 的模型选择器里选中该渠道模型即可对话；或用本机 OpenAI 网关：
   `http://127.0.0.1:8326/v1` + 上面那个 api-key 文件。

环境变量速查（均可选）：

| 变量 | 默认 | 说明 |
|---|---|---|
| `DSH_OPENAI_GATEWAY_PORT` | `8326` | OpenAI 兼容网关端口 |
| `DSH_OPENAI_GATEWAY_HOST` | `127.0.0.1` | 填 `0.0.0.0` 会被**拒绝**启动 |
| `DSH_OPENAI_GATEWAY_ENABLED` | `1` | `0` 则完全不启动网关 |
| `DSH_OPENAI_GATEWAY_API_KEY` | 自动生成 | 手动指定网关密钥 |
| `DSH_OPENAI_GATEWAY_PUBLIC_URL` | 未设置 | 网关前面有反代/端口映射时填对外地址 |

## 常见坑（本机实测或 README 已注明）

| 现象 | 原因与解法 |
|---|---|
| 装不上 / `prepare` 失败 | link: 安装不执行 prepare → 先手动 `pnpm build:all` |
| `pnpm install` 报 `ERR_PNPM_INVALID_VERSION_UNION` | 本仓库根 pnpm-workspace.yaml 曾有坏键已修；在**别的**目录装报这个 → 检查那份 yaml 里不要有 `包名@git+URL` 形式键 |
| 从 git 安装失败（`ERR_PNPM_GIT_DEP_…`） | 见 README「方式一」，在**消费方 profile** 的 `pnpm-workspace.yaml` 加 `allowBuilds`（pnpm 10/11 键写法互不兼容）或 `dangerouslyAllowAllBuilds: true` |
| 启动报 `N entry did not activate` / 插件被禁用 | profile 里新旧包名残缺（见方式 A 升级节）|
| Web UI 里找不到 Jet Hub | 默认入口是「仅侧栏」，看主导航；或切「面板入口」设置 |
| 浏览器打开 `127.0.0.1:8326` 401 | 预期，需 `Authorization: Bearer <api-key>` |
| 改了代码不生效 | dsh 不会自动重建 → `pnpm build:all` 后重启 dsh |
| macOS 单测几十个红 | Windows 专用路径断言，忽略 |
| `dsh plugin install` 报 `ERR_PNPM_IGNORED_BUILDS` 后中断 | profile 里**别的**插件（如 dsh-purge）的构建没放行，殃及本次安装。⚠️ pnpm 10 认纯包名键（`dsh-purge: true`），pnpm 11 对 git 托管包只认 **`包名@git+完整URL`** 键（本项目实测：`"dsh-purge@https://codeload.github.com/…/tar.gz/refs/heads/master": true`）。写进 profile 的 `pnpm-workspace.yaml` 后重跑 |
| `pnpm install` 报 `ERR_PNPM_UNEXPECTED_STORE`（store v10/v11 不匹配） | 全局 `pnpm`（10.x）与桌面端内置 pnpm（11.x）store 不同。用桌面端随附的那份装：`/Applications/DeepSeek Harness.app/Contents/Resources/runtime/primary-runtime/dependencies/pnpm/bin/pnpm.mjs` |
| `ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY` | 脚本化跑 pnpm 时需要 `CI=true` 前缀 |
| 手动 `pnpm approve-builds` 在管道里把包放行成了 `false` | 用 `expect` 驱动（发 `a` 全选 → `y` 确认），或直接手写 yaml 键 |

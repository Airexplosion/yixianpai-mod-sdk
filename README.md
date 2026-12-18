# 弈仙牌 Mod 开发 SDK

给弈仙牌（Steam 版）写 mod 的起步仓库。**Fork 它，照着走,你就能开发自己的 mod。**

```bash
git clone https://github.com/<你的用户名>/yixianpai-mod-sdk.git
cd yixianpai-mod-sdk
dotnet build examples/roundnote/RoundNote.csproj -c Release   # 零配置，先跑通
dotnet test  examples/roundnote/tests/RoundNote.Tests.csproj
```

编过、测试绿，就可以复制 `my-mod/` 开始写自己的了。完整上手见 **[docs/getting-started.md](docs/getting-started.md)**。

## 里面有什么

| 目录 | 是什么 |
|---|---|
| `my-mod/` | **起步模板**——复制改名就能写。纯 Core，零配置即编，带测试。 |
| `examples/roundnote/` | 教学示例：演示「纯 Core / `#if YX_GAME` 分层」，核心逻辑零配置即编、有测试；有 `refs/` 再点亮面板。 |
| `examples/hello/` | 全功能巡览：Toast、GameAPI、Hook、配置、热键、RPC 一网打尽。**需要先生成 `refs/`**。 |
| `sdk/` | SDK DLL（`Yx.ModSdk.Core` / `Yx.ModSdk` / `Yx.ModSdk.Testing`，当前 **1.0.2**，与 MOD 管理器 1.0.1+ 随附的游戏内运行时一致；另有可选附加组件 `Yx.ModSdk.ClassicUi`），已随仓库带好。 |
| `tools/` | `yx-patch`——生成 refs、代码校验、打包。 |
| `docs/` | 开发文档（上手、两层模型、API、Hook、manifest、ILRuntime 铁律、测试、原生库、发布到在线清单）。 |

## 前置

- **.NET 8 SDK**（`dotnet` 命令能用即可）。
- 想写碰游戏的功能：一份你自己安装的弈仙牌，用来生成 `refs/`（见下）。
- 实机测试：弈仙牌 MOD 管理器。

## 关于 refs/（重要）

碰游戏的代码要引用游戏 / Unity 的 DLL。**这些是厂商版权，本仓库不包含、你也永远不要提交**（`.gitignore` 已挡住 `refs/`）。你从**自己安装的游戏**里生成：

```bash
tools/yx-patch refs --game "<你的弈仙牌安装目录>" --out refs
```

没有 `refs/` 时，一切照常按「纯 Core」构建——不碰游戏的逻辑、测试都能跑，只是 `#if YX_GAME` 里的代码不编进去。有了 `refs/`，同一条 build 命令自动带上游戏能力。原理见 [docs/two-layer-model.md](docs/two-layer-model.md)。

## 许可

本仓库自带的内容（SDK、示例、模板、文档、工具）按 [MIT](LICENSE) 授权。
游戏 / Unity / 你生成的 `refs/` 不在此列，属各自厂商版权。

## SDK 1.0.2 更新

- `ctx.Lang` / `ctx.T(zh, en)`：跟随游戏语言切换中 / 英文案。
- `ctx.Rpc.Register`：把 mod 的函数注册成可按名字调用的 RPC。
- `ctx.Native` + manifest `natives`：随 mod 分发原生库，多线程 / 重计算不再卡在热更域（[native-mods.md](docs/native-mods.md)）。
- `CardUi`（原生图鉴卡片 + 角标）、`NativeUi`（克隆游戏原生按钮）、`Ui.ApplyFont`。
- `TestHost` 支持模拟原生库；`yx-patch pack` 打包 `native/**`、`data/**`，并拒绝比源码旧的插件 DLL。
- 新文档：[发布到 MOD 管理器在线清单](docs/publishing.md)（含收录审核要求：**必须公开源码**）。

新接口需要玩家使用 MOD 管理器 1.0.1 及以后版本。旧 mod 无需改动即可继续使用（接口只增不减）。完整记录见 [CHANGELOG.md](CHANGELOG.md)。

## 旧版预测UI组件

窗框、布局、马牌展示、赔率文字和下注控件已独立整理为SDK附加组件。使用[Classic UI说明](docs/classic-prediction-ui.md)及[可编译示例](examples/classic-prediction)，不包含游戏资源或业务计算。

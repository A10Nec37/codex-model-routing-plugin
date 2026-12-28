# Codex Model Routing 插件

这是一个不依赖 MCP 服务的 Skill 插件，包含便携式 `plugin.json` 和 Codex 兼容清单。

## 在其他设备安装

1. 在支持 GitHub marketplace 的 Codex 客户端运行 `codex plugin marketplace add A10Nec37/codex-model-routing-plugin`。若使用本地目录，先解压 ZIP，再运行 `codex plugin marketplace add <解压后的 codex-model-routing-plugin 目录>`。
2. 运行 `codex plugin add codex-model-routing@richard-codex-tools`。在 ChatGPT 桌面端，也可以重启应用后到插件目录中选择 `Richard's Codex Tools`，安装 `Codex Model Routing`。各客户端的 marketplace 支持范围可能不同。

仓库根目录须保留 `.agents/plugins/marketplace.json` 和 `plugins/codex-model-routing/` 的相对位置。更新技能后，修改包内 `SKILL.md`、提高 `plugin.json` 及兼容清单的版本号，再更新仓库和 marketplace。

插件安装后可在对话中显式调用该 Skill。若希望每个会话都读取它，还需在目标设备或项目的 `AGENTS.md` 中加入：

> 在每个会话开始时，读取并使用 codex-model-routing 插件中的技能，并遵守更高优先级指令及当前运行环境的限制。

仅安装插件本身不保证每个会话自动调用。

本插件采用 [MITNC-1.1](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE) 许可证；完整条款见仓库根目录和插件目录内的 `LICENSE`。

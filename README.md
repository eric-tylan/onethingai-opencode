# OneThingAI 多媒体生成 · OpenCode

在 [OpenCode](https://opencode.ai)（命令行和桌面应用）里用 OneThingAI 生成、编辑图片和生成视频。

这个仓库由 [onethingai-plugins](https://github.com/eric-tylan/onethingai-plugins) 自动生成，插件说明、版本历史和常见问题都在那里。

## 安装和更新

先装好 [Node.js](https://nodejs.org/) 20 或以上，然后在终端（Windows 用 PowerShell）运行：

```sh
npx -y github:eric-tylan/onethingai-opencode
```

装完后完全退出 OpenCode（命令行和桌面应用都是）再打开。以后更新，重新运行同一条命令即可。

安装程序会：

1. 把插件放到 `~/.config/opencode/onethingai/`；
2. 把技能放到 `~/.config/opencode/skills/onethingai-media-generation/`；
3. 在 `~/.config/opencode/opencode.jsonc`（或 `opencode.json`）里加一个名为 `onethingai` 的 MCP 服务。会自动识别 OpenCode 1 和 2 的配置格式，原有的设置和注释都会保留；第一次改动前会备份为 `opencode.jsonc.onethingai-backup`。配置文件格式有误时不做任何改动，并指出是第几行。

## 第一次使用

新建一个对话，说“设置 OneThingAI”。插件会创建配置文件并打开，把 API Key 粘贴到 `"apiKey": ""` 的两个引号中间，保存后回复“好了”。在 Codex、Claude 等软件里设置过的，不用再设置。

**不要把 API Key 发到聊天里**；万一发了，请到控制台换一个新的。

## 卸载

```sh
npx -y github:eric-tylan/onethingai-opencode --uninstall
```

会删除插件、技能和配置文件里的 `onethingai` 服务；API Key 配置文件（`~/.config/onethingai-plugin/config.json`）保留，其他软件还在用它。

## 选项

- `--v1` / `--v2`：自动识别不准时，强制使用 OpenCode 1 或 2 的配置格式。
- `--config <文件>`：改用其他位置的 OpenCode 配置文件。

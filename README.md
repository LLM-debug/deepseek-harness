# DeepSeek Harness 定制桌面版

面向中文用户的 Windows 便携版。内置初音工作区主题、DUET 插画入口和作用域管家。解压后即可启动桌面程序。

**[下载 Windows x64 便携版](https://github.com/LLM-debug/deepseek-harness/releases/download/v0.2.2-rc.5-personal.2/DeepSeek-Harness-0.2.2-rc.5-Personal.2-win-x64.zip)** · Personal.2 · 约 739 MB · [查看发行说明](https://github.com/LLM-debug/deepseek-harness/releases/tag/v0.2.2-rc.5-personal.2)

[English](README.en.md) · [上游中文文档与开发说明](README.zh.md)

## 第一次使用

1. 下载 Windows ZIP，解压到一个单独的文件夹。
2. 打开解压后的文件夹，双击 `Start DeepSeek Harness.cmd`。
3. 进入 **工作区**，点击 **新会话**。如果输入框还显示「请选择模型」，先选择模型，再按界面提示完成登录或配置。
4. 发一条简单消息，确认模型能回复后，再开始正式使用。

便携版的应用数据保存在解压目录的 `Data` 文件夹中。直接从这个目录的启动脚本进入，便能继续使用这份配置。

## 定制功能怎么用

| 你想做什么 | 从哪里操作 |
| --- | --- |
| 查看初音工作区主题 | 进入工作区，左栏会显示人物背景。 |
| 在初音套装中启用聊天区双立绘 | [下载初音主题更新包](https://github.com/LLM-debug/deepseek-harness/releases/download/v0.2.2-rc.5-personal.2/miku-work-portraits-personal2.zip)。先退出 Personal.2，把更新包解压到启动脚本所在目录，双击 `Update-Miku.cmd`，再重新启动。切换到其他套装时，这组立绘会自动隐藏。 |
| 展开 DUET 语音控件 | 单击左下角的初音插画。用完点「收起 DUET」，就会回到插画。语音交互与播报见 [DUET 使用说明](https://github.com/YuMS/dsh-duet#使用)。 |
| 打开「功能管理和预设」 | 点左侧栏底部、**设置**上方的入口。同一个入口再点一次即可收起。也可以从 **设置 → 功能管理和预设** 进入。 |
| 为一个工作区或会话设定功能 | 在「功能管理和预设」打开 **作用域**，按目标选择全局、工作区或当前会话，再调整需要的项目。第一次可以先在一条测试会话里试。 |
| 保存一套常用组合 | 打开 **预设** 页创建或选择预设，再保存。角色卡、插件、MCP 和技能各有独立页签。 |

## 插件怎么恢复

压缩包已包含打包时启用的 15 个插件。另有 6 个可选插件的版本和安装来源记录在包内的 `恢复可选插件.md`。需要时，把其中的提示词交给 DeepSeek Harness，它可以按清单逐项恢复。[在线查看恢复提示词](https://github.com/LLM-debug/deepseek-harness/blob/custom/windows-0.2.2-rc.5/customizations/windows-rc5/restore-optional-plugins.md)

## 常见问题

**GitHub 页面上有好几个 ZIP，我应该选哪个？**  
点上方的 **下载 Windows x64 便携版**。它是带启动脚本的桌面包。GitHub 另外列出的 `Source code (zip)` 是源码归档。

**旧对话和登录状态会跟过来吗？**  
这个包附带预设和工作区设置。原本的对话、登录状态和 API 密钥未随包提供。首次使用时，按界面提示重新登录或配置模型。

**Windows 保存预设时报 `ENOENT`，怎么办？**  
确认已下载并打开 **Personal.2**。这个版本修复了旧版的 Windows 预设保存路径。旧版本作为历史发行保留。

## 版本与源码

Personal.2 基于 DeepSeek Harness `0.2.2-rc.5`。已经验证独立桌面启动、初音主题、DUET 封面和作用域管家入口。登录后的模型调用尚未验证。

- [定制补丁与说明](https://github.com/LLM-debug/deepseek-harness/tree/custom/windows-0.2.2-rc.5/customizations/windows-rc5)
- [DeepSeek Harness 上游项目](https://github.com/deepseek-ai/deepseek-harness)
- [MIT 许可证](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md)

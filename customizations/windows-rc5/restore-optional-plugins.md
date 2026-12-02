# 恢复未随个性版安装的插件

需要恢复这些插件时，把下面整段交给 DeepSeek Harness。安装目标是桌面 `desktop` 档案。此操作只针对原来安装过、但未勾选启动的六个插件。

```text
请把以下插件恢复到当前 DeepSeek Harness 的 desktop 档案。用桌面版设置里的「插件 → 添加插件」，可通过你具备的插件管理或桌面操作能力逐项执行。0.2.2-rc.5 的 desktop 档案由 Electron 管理，请走该界面的安装入口。逐个检查，同名已安装则跳过，保留固定版本与来源，不升级现有插件，尤其不要重装或覆盖已定制的 DUET、初音主题和作用域管家。添加后把这六个插件保持为未启用状态（如果添加时自动启用，请在插件管理里取消勾选）。如果某个来源下载失败、版本不兼容或需要源码构建权限，请报告该项，继续处理其他项。

@copylee/dsh-academic@0.5.4
@eddyskywalker/dsh-chatgpt-subscription@0.90.2
@vectorize-io/hindsight-coding-agents@0.9.0
github:nullptr-DZF/dsh-academic-research-skills#a6859a3752cfe582a166ca283c10d3a45e1f9c9c
dsh-academic-web-proxy@0.2.1
https://github.com/ckanner/dsh-plugin-chatgpt/releases/download/v0.1.24/dsh-plugin-chatgpt.tgz

最后逐项告诉我哪些已恢复、哪些已跳过、哪些失败，以及它们的启用状态。
```

最后一个插件从原作者的版本发行包获取。账号登录、授权或重新配置服务只在使用该插件时进行。

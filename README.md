# 深度学习网络设计导师

一个适用于深度学习网络设计和精简的中文 Agent Skill。每个阶段先讨论一个关键判断，解释具体样本和证据，等使用者理解并确认后才进入下一阶段。

## 在 Codex 里一行安装

将下面这一行发给 Codex。安装器会把技能子目录装入本机，无需手动下载 ZIP。

```text
$skill-installer 请安装 https://github.com/1571787077-wang/network-design-mentor/tree/main/network-design-mentor
```

安装成功后，在下一轮对话中输入下面的内容，补上自己的任务。如果已安装同名技能，可以直接调用。

```text
$network-design-mentor
请从第一阶段引导我设计深度学习网络。我的任务是……
```

## 手动安装与跨平台使用

- **Codex**　下载 [network-design-mentor.zip](network-design-mentor.zip)，将内含的 network-design-mentor 文件夹解压到用户目录下的 `.agents/skills/`，或当前项目的 `.agents/skills/`。安装包包含技能正文和 Codex 界面配置。
- **Claude Code**　将同一个文件夹放入用户目录下的 `.claude/skills/`，输入 `/network-design-mentor`。
- **其他 AI**　上传 [跨 AI 通用指令](portable-prompt.md) 或把全文粘贴到新对话，请模型遵循指令。具体效果取决于模型和平台。
- **直接阅读**　[SKILL.md](network-design-mentor/SKILL.md) 包含完整流程，无需运行脚本。

## 六个阶段

1. 明确任务、错误代价和验收条件。
2. 分析数据是否足够，建立简单对照。
3. 推导最小网络，逐层解释信息如何变化。
4. 验证实现，定位实际失败原因。
5. 用对照实验判断模块价值与参数冲突。
6. 删减冗余，在独立数据上验收。

如果还有疑问，直接说“用一个可以手算的例子再解释一遍”。理解并同意后可说“我理解了，确认进入下一阶段”。

## 跨会话接续

在原会话中说“导出设计进度”，检查并去掉敏感信息后，将记录与技能指令一起带到新会话。安装包不包含聊天记录、账号数据或项目数据。

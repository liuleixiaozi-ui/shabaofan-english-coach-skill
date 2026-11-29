# 在 Claude 里使用沙煲饭口语陪练

本仓库的根目录本身就是一个 Claude Skill：入口文件是 [SKILL.md](./SKILL.md)，它会引用主规则和 `languages/` 里的语言包。原来给 Grok 用的文件都没有改动，Grok 用户照旧按 [安装提示词.md](./安装提示词.md) 使用即可。

## 和 Grok 版有什么不同

- **Claude 听不到声音。** Claude 收到的是文字（手机端语音模式也是先转成文字），所以不能"听"出你的发音来纠正。Claude 版会改为讲解音标、重音和连读，请你对照着自己读；用词、语法和表达照常纠正。
- **报告只发在对话里**，没有微信推送。
- **笔记：** 在 Claude Code 里，Claude 可以直接把笔记写进你的 Obsidian「口语学习」文件夹，下次开课时自动读取；在网页或手机端，Claude 会把笔记发给你，由你自己保存。

## 方式一：Claude Code（推荐，能自动读写笔记）

在终端里把仓库克隆到个人 Skill 目录：

```bash
# macOS / Linux
git clone https://github.com/liuleixiaozi-ui/shabaofan-english-coach-skill.git ~/.claude/skills/shabaofan-oral-coach
```

```powershell
# Windows (PowerShell)
git clone https://github.com/liuleixiaozi-ui/shabaofan-english-coach-skill.git "$env:USERPROFILE\.claude\skills\shabaofan-oral-coach"
```

然后在任意目录启动 `claude`，说「开始今天的口语课」或输入 `/shabaofan-oral-coach` 即可。建议在你的 Obsidian 仓库目录里启动，这样 Claude 能直接读写笔记。

以后更新：

```bash
cd ~/.claude/skills/shabaofan-oral-coach && git pull
```

## 方式二：Claude 网页版 / 桌面版 / 手机端

1. 下载仓库 ZIP（GitHub 页面 **Code → Download ZIP**），解压。
2. 把解压出来的文件夹重新压缩成 ZIP，确保 ZIP 里最外层是一个文件夹，`SKILL.md` 就在这个文件夹里。
3. 打开 Claude → **设置（Settings）→ 能力（Capabilities）→ Skills**，上传这个 ZIP 并开启。（需要先在设置里开启代码执行与文件创建功能；具体菜单名称以 Claude 当前版本为准。）
4. 新开一个对话，说「开始今天的口语课」。

## 开始之后

Claude 会按顺序：问你练哪种语言 → 选口音或变体 → 说明练习方式（语音模式或打字）→ 做 3–5 分钟口头测级 → 定级后一次练一个情境。课后给你学习报告并写笔记。

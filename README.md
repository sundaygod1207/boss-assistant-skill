# BOSS Assistant Skill

Claude Code 技能文件，用于 BOSS直聘 HR 自动化助手。

## 快速安装

### 方法一：Clone 方式

```bash
# 1. Clone 这个仓库
git clone https://github.com/sundaygod1207/boss-assistant-skill.git

# 2. 把 SKILL.md 复制到 Claude Code 的 skills 目录
# Windows 示例：
copy SKILL.md %USERPROFILE%\.claude\skills\boss-assistant\

# macOS/Linux 示例：
mkdir -p ~/.claude/skills/boss-assistant/
cp SKILL.md ~/.claude/skills/boss-assistant/
```

### 方法二：手动下载

1. 点击仓库里的 **SKILL.md** 文件
2. 点击右上角的 **Raw** 按钮
3. 复制全部内容
4. 粘贴到本地新建文件，保存为 `SKILL.md`
5. 放入 Claude Code 的 skills 目录

## 什么是这个技能？

这个技能是 **BOSS直聘 HR 自动化助手** 的 Claude Code 集成指南。

安装后，当你在 Claude Code 里提到以下场景，技能会自动触发并提供帮助：

- "帮我用Boss直聘助手自动聊求职者"
- "用AI筛选Boss直聘简历"
- "Boss助手怎么安装？"
- "HR招聘自动化"
- "简历评分"

## 需要安装什么？

| 组件 | 说明 |
|------|------|
| **这个 Skill**（本仓库） | Claude Code 技能文件，安装后自动触发 |
| **BOSSAssistant 工具** | Python 程序本体，用于实际自动化操作 |

## BOSSAssistant 工具安装（一次性）

安装完技能后，如果要实际运行自动化程序，还需要安装 Python 工具：

```powershell
# Windows PowerShell 管理员模式一键安装：
irm https://raw.githubusercontent.com/sundaygod1207/BOSSAssistant/main/install.ps1 | iex
```

安装完成后运行：
```bash
run.bat
```

## 支持的 AI 模型

- **MiniMax**（推荐）- https://www.minimax.chat/
- **DeepSeek** - https://platform.deepseek.com/

## 核心功能

- 🤖 AI 自动分析简历 + 5维度100分评分
- 💬 智能生成针对性回复和面试问题
- 🛡️ 模拟人类行为防封禁
- 📊 自动生成 Word 报告
- 🔒 本地数据安全，不上传任何信息

## 适用人群

- HR 招聘人员
- 猎头顾问
- 需要批量处理 Boss直聘求职者消息的团队

## 二次开发

本技能对应的 Python 工具源码：
https://github.com/sundaygod1207/BOSSAssistant

## License

MIT License

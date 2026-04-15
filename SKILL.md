---
name: agents-md-reader
description: 读取并解析项目中的 AGENTS.md 文件，提取规则约束和工作流配置。当用户提及 AGENTS.md、项目规则、或需要了解当前项目的 AI 工作流约束时使用。
---

# AGENTS.md 阅读器

读取项目根目录下的 `AGENTS.md` 文件，解析其中的规则约束，并应用于当前会话。

## 触发条件

- 用户提及 "AGENTS.md"
- 用户说 "查看项目规则"
- 用户问 "这个项目有什么约束"
- 检测到当前目录有 AGENTS.md 文件
- 用户要求"按项目规则处理"

## 工作流程

### Step 1: 检测 AGENTS.md

检查以下位置的 AGENTS.md（按优先级）：

```python
# 优先级顺序
1. 当前工作目录 (os.getcwd())
2. 用户指定的路径
3. 常见项目根目录 (~/workspace/*/AGENTS.md)
```

### Step 2: 解析规则

读取 AGENTS.md 并提取以下章节：

| 章节 | 内容 |
|------|------|
| **Skills** | Skill 发现规则、使用规则 |
| **Hermes 集成规则** | 与 Hermes 的同步配置 |
| **工作流** | 项目特定的工作流程 |
| **输出要求** | 输出格式和内容要求 |
| **约束** | 项目约束和限制 |

### Step 3: 应用规则

根据解析的内容调整行为：

1. **Skill 路径**: 如果 AGENTS.md 指定了 Skill 主目录，使用该目录
2. **工作流**: 遵循 AGENTS.md 中定义的工作流程
3. **输出格式**: 按照输出要求格式化回复
4. **约束**: 遵守所有项目约束

## 与 my-skills 项目的集成

如果检测到 `~/workspace/my-skills/AGENTS.md`：

1. **Skill 主目录**: 使用 `/Users/shi/.agents/skills`
2. **同步脚本**: 执行 `scripts/sync-skills-to-hermes.py` 保持 Hermes 同步
3. **监控**: 可选启动 `scripts/watch-skills.sh` 自动监控

## 快速同步命令

```bash
# 手动同步 skills 到 Hermes
cd ~/workspace/my-skills && python3 scripts/sync-skills-to-hermes.py

# 演示模式（只检查，不执行）
python3 scripts/sync-skills-to-hermes.py --dry-run

# 检查变更
python3 scripts/sync-skills-to-hermes.py --check
```

## 常见项目 AGENTS.md 位置

```
~/workspace/my-skills/AGENTS.md          # Skill 开发项目
~/workspace/*/AGENTS.md                  # 其他工作区项目
./AGENTS.md                              # 当前项目
```

## 输出格式

读取 AGENTS.md 后，简明扼要地说明：
1. 找到的文件位置
2. 主要规则摘要
3. 对当前任务的影响

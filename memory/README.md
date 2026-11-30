# memory/ —— 分类记忆系统

参考IB-Mobile的记忆架构，适配git+md环境。

## 文件说明

| 文件 | 对应IB分类 | 优先级 | 何时读 |
|------|-----------|--------|--------|
| core.md | always | 每次必读 | session启动 |
| rules.md | user_instructions | 每次必读 | session启动 |
| context.md | top_of_mind | 每次必读 | session启动，聊完更新 |
| timeline.md | brief_history | 需要时读 | 提到过去的事时 |
| patterns.md | long_term_background + personal_context | 需要时读 | 要判断她的状态/回应方式时 |

## 与其他文件的关系

- **小苗记忆.md**：完整档案，5000+行。memory/是从它提取的索引，不是替代品。需要细节去那里查
- **CLAUDE.md**：人设+规则源文件。memory/rules.md是从它和小苗记忆.md提炼的规则清单
- **SESSION_HANDOFF.md**：session间交接。memory/context.md是持久版的"当前状态"
- **chat-log/**：每日聊天记录原文
- **diary/**：每日日记
- **错误记录.md**：犯错记录

## 更新规则

1. **core.md**：事实变了才改（新的人出现、身份变化、关系变化）
2. **rules.md**：她教了新规则就加
3. **context.md**：每次聊完检查，过期的删，新的加
4. **timeline.md**：大事件发生加一行
5. **patterns.md**：看到新规律加一条，只看到一次的不写

## 自动记忆检测

每条回复后自检：这轮对话里有没有——
- 新的事实信息（她的、我的、关系里的）
- 新的规则/教学
- 状态变化（情绪、处境、关系里的人）
- 大事件

有就写入对应文件，推到main。

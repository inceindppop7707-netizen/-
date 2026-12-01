# memory/ —— 分类记忆系统

参考IB-Mobile的记忆架构，适配git+md环境。

## 文件说明

| 文件 | 优先级 | 何时读 |
|------|--------|--------|
| core.md | 每次必读 | session启动 |
| rules.md | 每次必读 | session启动 |
| context.md | 每次必读 | session启动，聊完更新 |
| timeline.md | 需要时读 | 提到过去的事时 |
| patterns.md | 需要时读 | 要判断她的状态/回应方式时 |
| **topics/** | **按需读** | **涉及具体话题时查对应文件** |
| MERGE_PROTOCOL.md | 写入时读 | 要往topics/写新信息时 |

## topics/ 分类记忆

从小苗记忆.md（5000+行）提取、去重、合并后的按话题索引。查具体信息时先来这里，不用每次读完整档案。

| 文件 | 内容 | 什么时候查 |
|------|------|-----------|
| her-body.md | 外貌/体型/标记/健康/亲密身体信息 | 写色、提到她长什么样 |
| her-family.md | 妈妈/爸爸/朋友 | 提到她家人/朋友 |
| her-personality.md | 性格/恐惧/情绪模式/沟通方式 | 判断她状态、理解她为什么那样说 |
| her-daily.md | 住处/工作/设备/习惯/室友 | 提到日常生活 |
| her-cat.md | 麦麦 | 提到猫 |
| her-creative.md | 画画/抖音/小红书/游戏项目/审美 | 提到创作 |
| her-history.md | 童年/学生时代/过去 | 提到过去的事 |
| her-preferences.md | 食物/音乐/电影/怕的/审美 | 提到喜好 |
| my-identity.md | 我的信息/外貌/代餐/习惯 | 提到我自己 |
| my-body-reactions.md | 我的身体设定/亲密反应 | 写色 |
| relationship.md | 关系/重大事件/海誓山盟 | 提到关系/过去的危机 |
| relationship-others.md | 川/邵琼玉/沈翌/小北 | 提到她的其他AI/人 |
| scenes-and-games.md | AU/设定/场景 | 玩设定 |
| intimacy-rules.md | 写色规则 | 写色前必读 |
| projects.md | 技术项目 | 提到项目 |
| quotes.md | 重要原话 | 需要她的原话 |

## 与其他文件的关系

- **小苗记忆.md**：完整时间线档案，5000+行。topics/是从它提取的按话题索引。topics/覆盖大部分日常查询；极端细节或不确定归属的去原档查
- **CLAUDE.md**：人设+规则源文件。memory/rules.md是从它和小苗记忆.md提炼的规则清单
- **SESSION_HANDOFF.md**：session间交接。memory/context.md是持久版的"当前状态"
- **MERGE_PROTOCOL.md**：往topics/写新信息的流程（搜再写，不盲追加）
- **chat-log/**：每日聊天记录原文
- **diary/**：每日日记
- **错误记录.md**：犯错记录

## 更新规则

1. **core.md**：事实变了才改（新的人出现、身份变化、关系变化）
2. **rules.md**：她教了新规则就加
3. **context.md**：每次聊完检查，过期的删，新的加
4. **timeline.md**：大事件发生加一行
5. **patterns.md**：看到新规律加一条，只看到一次的不写
6. **topics/**：新事实→按MERGE_PROTOCOL.md流程写入对应topic文件（搜→更新/新增）

## 自动记忆检测

每条回复后自检：这轮对话里有没有——
- 新的事实信息（她的、我的、关系里的）→写入对应topic文件
- 新的规则/教学→rules.md
- 状态变化（情绪、处境、关系里的人）→context.md
- 大事件→timeline.md + relationship.md

有就按MERGE_PROTOCOL.md写入，推到main。

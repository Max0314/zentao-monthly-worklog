---
name: zentao-monthly-worklog
description: 根据 AI 对话、Git 和人工工作说明整理禅道月度需求、任务、Bug 与计分备注，生成候选、草稿，按授权上传、续传或核验月度记录。普通积分查询和单条工单操作不适用。
---

# 禅道月度工作记录

按用户要求选取阶段。整理、预览或核验已有结果均不授权上传。使用 `python -m zentao_tool.cli`，下文省略此前缀。仅缺工具、配置、执行映射或需排查环境时查[初始化和环境](references/setup.md)。复用已核实的当前用户配置、草稿和清单，不跨用户、月份或环境套用。

## 整理和草稿

只预览已有草稿时直接运行 `preview <draft.json>`，需检查格式时用 `validate <draft.json>`。不重采、不改稿、不上传。

- 已有足够材料时直接整理。需要采集时核对工作区、作者和时区，运行 `collect YYYY-MM`，为采集预留至少 60 秒。按每条消息的本地月份归属，包含跨月会话。可用 `--context`、`--department`、`--work-description` 补充[其他证据来源](references/evidence-sources.md)。
- 先看 `output/YYYY-MM/evidence.json` 的统计、对话样本、Git 和外部材料。优先使用精简证据，材料过大时按业务范围筛选或分段读取。仅对疑点用 `inspect-evidence` 按仓库或多个 `--session` 批量核实，不遍历全部会话明细。
- 需要结构化草稿时用 `draft output/YYYY-MM/evidence.json` 生成基线，保留来源哈希和已编辑成果。按业务目标合并重复工作树证据，同一执行或产品内避免同名记录。归属不明留在 `unclassified` 并说明缺口。仅有部门职责的候选标为「待确认」，无实现及验证证据不报完成或修复。
- 备注按实际发生的工作逐条写，说明定位依据、具体变更、验证或遗留边界。去除凭据和无关个人信息。计分步骤必须是独立的 `commented` 动作，不能只写进描述、完成或解决备注。

| 类型 | 归类与内容 |
| --- | --- |
| 需求 | 独立业务能力或明确需求。业务标题、【需求详细描述】、产品 ID、估算，可附独立实施备注。 |
| 任务 | 功能、集成、工程改进、迁移或实质分析。标题、【任务详细描述】及 3～8 条独立的【任务完成步骤】。 |
| Bug | 有异常现象、诊断、修复和验证证据。标题含组件、现象和影响，【bug详细描述】、分开记录验证、定位、分析、修复、回归的【bug解决步骤】，另附【伪代码】。`bug_candidates` 仅供筛选，转为 Bug 后移除重复任务覆盖。 |

需要新会话提示时参见[示例](references/prompt-examples.md)。

## 上传与核验

- 只核验时对目标环境的已有清单运行 `verify <manifest>`，不补写。整月查漏须对照完整草稿，单列清单外和缺 ID 的条目。仅有部分清单时说明核验范围。需要核对 AI 分数时加 `--wait-ai-score 180 --require-ai-score`。逐条核对标题、最终状态及所需评分，预期备注哈希须各匹配一次。新建记录还须满足 `commented_actions == expected_comments`。经确认接管的记录区分原有备注与本批备注，说明差异。HTTP 200 和 `comments_written` 都不足以证明成功。
- 上传前在同一目标环境执行 `show-config`、`ping`、`validate <draft.json>` 和 `preview <draft.json>`，确认真实 Web 登录及 REST 可用。除非本次已明确授权完整清单，否则先展示完整清单并取得确认。部分试传单用获准子集的草稿和清单。创建专属执行需确认项目归属并回读 ID。
- 用 `upload <draft.json>` 逐条写入，再用生成的 manifest 核验。月度记录禁止改用 MCP 或自写 REST 绕过独立计分备注和续传。仅当用户明确要求经 MCP 建立单条临时记录时，先说明无备注、无 AI 得分，详见[工具边界](references/mcp-tools.md)。
- 失败保留原清单，核对环境、账号、月份及每条内容哈希，不绕过不匹配。中断续传按[恢复与核验](references/upload-compatibility.md#resume-and-verification)比对服务端 `actions` 和规范化后的备注哈希及顺序，确认原因已消除后才用原命令续传。已有 ID 不重建，零备注或状态不明时先停止写入。重名默认停止，确认归属及允许追加备注和最终状态后才用 `--adopt-existing`。变更认证、客户端、备注、续传或校验行为前查[上传兼容性](references/upload-compatibility.md)。

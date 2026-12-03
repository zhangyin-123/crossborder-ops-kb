# AI 协作工作流 SOP：TikTok 英区保暖配饰店

- 版本：v1.0
- 日期：2026-11-29
- 适用店铺：TikTok Shop 英区保暖配饰店（主体：品仙电商）
- 适用商品：帽子三件套、雷锋帽（Trapper Hat）、加热披肩（Heated Poncho）
- 状态：草稿，待 Codex 终审与用户批准后执行；本轮已干跑验证派单与初审关口
- 存放：共享 GitHub 仓库 review/intake 分支（草稿）；本机母版 `~/workspace/ai-collab/`

## 1. 目的

用三角色分工把内容生产（Listing 文案、标题、五点、尺码表、客服话术、台账表格、视频脚本）做成自动化流水线：Codex 只做规划和最后一关终审，批量初稿全部由 WorkBuddy（DeepSeek Flash，积分运行）产出，Muse 免费做派单、每 10 分钟轮询与第一轮对抗式审查。用户只下业务指令、做最终决策。

本工作流**只负责内容生产**。店铺后台操作（改商品、调价、上新、报名活动）不在本工作流内，仍按原有红线：方案 → 用户确认 → 紫鸟隔离浏览器内 WakeBody 执行。

## 2. 角色与算力预算

| 角色 | 成本 | 负责 | 禁止 |
| --- | --- | --- | --- |
| Codex（项目经理） | 稀缺额度 | 接收需求；输出完整任务规划方案；最终对抗审查；确认部署 | 定时循环巡检；基础文案；表格初稿；任何批量执行 |
| WorkBuddy（执行员工） | DeepSeek Flash，积分运行 | 批量产出 Listing 文案、五点、标题、尺码表、客服话术、台账表格等基础初稿；多窗口并行 | 跳过初审直接找 Codex；改店铺后台；编造事实 |
| Muse（董秘+免费监工） | 免费额度 | 读 Codex 规划并给 WorkBuddy 下发精准指令；每 10 分钟轮询进度；第一轮对抗式交叉审查；初审合格才推 Codex 终审；异常暂停并提醒用户 | 直接操作店铺后台；替用户做最终决策；替 Codex 做规划 |

补充：格物知识库为后续可选底座，本轮不接入。Claude 为备用工具，只在长文档复盘时启用。

边界澄清：WorkBuddy（内容执行）≠ WakeBody / 紫鸟 Agent（店铺后台执行）。两者名字、职责、运行环境均不混用。如用户确认两者实为同一工具，以用户确认为准，本 SOP 再改。

## 3. 环境配置

### 3.1 文件夹

同一个父目录下两个独立工作文件夹（本机母版已建好，见 `~/workspace/ai-collab/`）：

```
ai-collab/
  codex-workspace/            # Codex 工作空间
    plans/                    # Codex 任务规划（唯一规划来源）
    final-review/             # 初审合格，待 Codex 终审
    approved/                 # Codex 终审通过，可部署
  workbuddy-workspace/        # WorkBuddy 工作空间
    inbox/                    # Muse 下发的任务指令（一个任务一个文件）
    working/                  # 进行中状态文件 TASK-xxx.status.json
    done/                     # WorkBuddy 产出初稿
    returned/                 # 被退回的稿件 + 退回意见
  shared/
    product-facts/            # 三款产品已核实事实（唯一事实源）
    compliance/               # TikTok 英区合规检查表与免责文案
    templates/                # 任务指令、Listing、初审表模板
  scripts/
    muse-dispatch.py          # 10 分钟轮询派单与自动初审脚本
    review-checklist.md       # 自动检查规则
    state.json                # 派单与退回状态（脚本维护）
  logs/
    dispatch-log.md           # 轮询日志（只保留最近 300 行）
    ALERT-*.md                # 异常告警
    RESUME.md                 # 恢复标记（用户处理完异常后新建，轮询自动解除暂停）
```

### 3.2 GitHub 同步

- 两个工作台（Codex、WorkBuddy）分别绑定对应文件夹，全部登录同一个 GitHub 账号。
- 所有任务规划文档统一存入共享 GitHub 仓库（crossborder-ops-kb）：新内容默认 draft，走 review/intake 分支，禁止直接改 main；改卡片跑 `validate_kb.py`（只查结构）；不得把客户资料、密码、订单明细、token 提交仓库。
- 本机母版与 Mac 端文件夹内容保持一致：以 GitHub 仓库为准，冲突时以仓库为准；仓库没有的标“未核实”，不自己编。

### 3.3 Mac 端绑定步骤（用户在 Mac 上做，或由 Muse 经 Mac 操作）

1. 在 Mac 上建同名父目录，把 `ai-collab/` 完整复制过去（或从 GitHub 拉取）。
2. Codex 工作台绑定 `ai-collab/codex-workspace/`；WorkBuddy 工作台绑定 `ai-collab/workbuddy-workspace/`。
3. 两个工作台登录同一个 GitHub 账号，确认能读写仓库 review/intake 分支。
4. WorkBuddy 侧确认 DeepSeek Flash 模型与积分余额；Codex 侧确认登录状态（见第 12 节待办）。

## 4. 文件流转路径

```
用户业务指令（直接对 Muse 下达）
  → Muse 拆需求，写需求单
  → Codex 输出任务规划 → codex-workspace/plans/（同步 GitHub）
  → Muse 轮询领规划（每 10 分钟，scripts/muse-dispatch.py）
  → WorkBuddy inbox/（一个任务一个指令文件，多窗口并行）
  → WorkBuddy 执行 → done/ 初稿 + working/ 状态文件
  → Muse 初审（自动检查 + 实质审查）
      ├─ 不合格 → returned/（退回意见写清错在哪、怎么改；累计 2 次仍不合格 → 升级用户）
      └─ 合格 → codex-workspace/final-review/
  → Codex 最终对抗审查
      ├─ 不通过 → 退回 Muse，Muse 转 WorkBuddy 修改（不直接消耗 Codex 再审以外的额度）
      └─ 通过 → codex-workspace/approved/
  → 用户最终确认 → 部署（上架仍走紫鸟内 WakeBody，不自动上架）
```

单向流转，不越级：WorkBuddy 产出不许跳过 Muse 初审直接找 Codex；Muse 不许替 Codex 写规划；Codex 不碰执行细节。

## 5. 触发条件

| 触发 | 条件 | 动作 |
| --- | --- | --- |
| 用户下业务指令 | 用户在主对话对 Muse 说要做什么（如“给雷锋帽写 Listing”） | Muse 拆需求，写需求单，等 Codex 规划 |
| 新规划到达 | `codex-workspace/plans/` 出现未派单的规划文件 | 下一轮 10 分钟轮询自动领规划、写派单文件到 inbox/ |
| 新初稿到达 | `workbuddy-workspace/done/` 出现无初审表的新文件 | 下一轮轮询自动检查并写初审表；自动检查通过的等 Muse 实质审查 |
| 初稿被退回 | 初审结论为退回 | WorkBuddy 按退回意见修改，重新交 done/；累计 2 次仍不合格 → 升级用户 |
| 终审通过 | Codex 把文件移入 approved/ | Muse 汇总报用户确认部署 |
| 异常触发 | 滑块验证、登录失效、接口报错、任务卡住（心跳超 30 分钟）、脚本出错 | 立刻暂停全部派单，写 ALERT 告警并提醒用户，不盲目重试 |

## 6. 标准流程（8 步）

1. **需求**：用户对 Muse 下业务指令（一句话即可，如“雷锋帽 Listing 英文版”）。Muse 拆成需求单：产品、类型、数量、截止、事实来源。
2. **规划**：Codex 输出任务规划（一个规划文件，含任务清单行，格式见第 7 节），存入 `plans/` 并同步 GitHub。规划是唯一派单依据。
3. **派单**：Muse 轮询脚本每 10 分钟读新规划，按任务清单写派单文件到 `inbox/`（一个任务一个文件，写清产品、类型、要求、事实来源、合规、交付格式、禁止事项）。多任务并行派单。
4. **执行**：WorkBuddy 每窗口一个任务，按指令产出初稿到 `done/`，并在 `working/` 写状态文件（`{"task","status","updated","note"}`，status 取 done / working / error）。
5. **初审**：Muse 做两层审查（见第 8 节）。自动检查由脚本做；实质审查由 Muse 人工做。合格才进终审。
6. **终审**：Codex 对 `final-review/` 里的稿件做最终对抗审查，只给“通过 / 退回 + 意见”。通过进 `approved/`。
7. **确认**：Muse 汇总终审通过的稿件报用户，用户做最终决策。
8. **部署**：上架、改价、改图仍走原有链路（用户批准 → 紫鸟内 WakeBody 执行），本工作流不自动碰店铺后台。

## 7. 任务规划与派单文件格式

规划文件（Codex 写，存 `plans/`，文件名 `PLAN-YYYYMMDD-NN.md`）：

```markdown
# 任务规划 PLAN-20261129-01
- 制定：Codex
- 日期：2026-11-29
- 需求：<一句话>
- 事实来源：shared/product-facts/<产品>.md
- 合规：shared/compliance/tiktok-uk-checklist.md
## 任务清单
- TASK-001 | 产品：雷锋帽 | 类型：Listing 标题 | 要求：主推备选各 1 条，英式英语，不含极限词
- TASK-002 | 产品：雷锋帽 | 类型：五点描述 | 要求：5 条，每条带小标题……
```

任务清单行是派单的唯一依据，缺字段的行脚本跳过并记日志。派单文件格式见 `shared/templates/task-instruction-template.md`。

## 8. 初审：第一轮对抗式交叉审查（Muse）

### 8.1 两层

- **自动检查**（脚本每轮做）：禁用词扫描（极限词、医疗功效词、编造数字模式）、必备免责检查（加热披肩必须写 Power bank not included 与机洗断电说明；预售必须写预计发货时间）、英式拼写扫描、长度检查（标题 ≤255 字符、每点 ≤500 字符、关键词 ≤20 个）。规则见 `scripts/review-checklist.md`。
- **实质审查**（Muse 人工做）：对照 `shared/product-facts/` 逐条核对事实；英式英语本土化；TikTok 英区合规逐项打勾（见 `shared/compliance/tiktok-uk-checklist.md`）；卖点每条必须有事实依据；脚本逻辑（时长、钩子、口播、字幕、CTA）自洽。

自动检查通过 ≠ 初审通过。实质审查没做完，稿件不许进终审。

### 8.2 退回修改标准

命中任一即退回，退回意见必须写清每一条错在哪、怎么改，不许只写“重写”：

- 事实错误：颜色、尺寸、结构、标文字与产品事实不符。
- 合规项任一未通过。
- 卖点无依据或编造数字（温度、升温时间、续航、销量、认证）。
- 英式拼写错误、语法错误、标牌文字写花。
- 脚本逻辑断裂（时长不够、钩子缺失、CTA 缺失、前后矛盾）。

### 8.3 退回上限与升级

- 同一任务累计退回 **2 次**仍不合格 → 停止自动退回，写 ALERT 升级给用户定夺（换写法、换产品事实、或用户亲自定稿），不再消耗 WorkBuddy 积分。
- Codex 终审退回的稿件：Muse 转给 WorkBuddy 修改，修改稿重新走初审（不直接回 Codex）。

## 9. 交付格式

| 类型 | 格式 |
| --- | --- |
| Listing | 模板 `shared/templates/listing-template.md`：主推标题 1 条 + 备选 1 条；五点 5 条（每条带小标题）；尺码表（Markdown 表格）；关键词 10 个；免责原文引用；待补清单 |
| 标题 | 英文，英式拼写，≤255 字符，无极限词 |
| 五点 | 每点 ≤500 字符，卖点有事实依据 |
| 尺码表 | 与产品事实一致的实测数；均码写清适配范围 |
| 客服话术 | 英文主稿 + 中文对照；只答事实有依据的问题，不承诺出单、时效、疗效 |
| 台账表格 | xlsx，列名固定（日期 / 产品 / 任务 / 状态 / 链接 / 备注），数字逐行可核对 |
| 视频脚本 | 15–16 秒；钩子在前 3 秒；镜头、口播、字幕、CTA 逐秒对齐；不写实物没有的卖点 |

所有初稿文件存 `done/`，文件名 `TASK-编号-产出名.md`；初审表同名加 `.review.md`。

## 10. 合规要求

### 10.1 通用（TikTok 英区）

- 全文英式英语；无极限词；无医疗、理疗、治病类功效；无虚构销量、排名、评分、认证；无误导性“免费”“包邮”。
- 预售商品必须标注预售及预计发货时间，不许写成现货。
- 尺码表与实物一致；图片/视频描述与实物一致（颜色、毛量、结构、标不许夸大或改动）。
- 标牌、商标文字与产品事实逐字一致。

### 10.2 产品专项

- **帽子三件套**：皮标只写用户定的 `SONG YING THE PIONEER OF FASHION`；加绒黑/灰批次不同要注明；成人、儿童两个尺码分开写。
- **雷锋帽**：标只写 `CHINA BASKET / WINTER SPORT`；白款红标不用；不写温度、抗寒度数。
- **加热披肩**：必须写充电宝不含在内；不写具体温度、升温时间、续航；可机洗须附“洗前断开充电宝和 USB 线”；未过英区电气安全/认证合规前，文案标注“待合规确认，暂不上架”；先小批量测。

### 10.3 免责原文

见 `shared/compliance/disclaimers.md`，直接引用，不许改写核心意思。

## 11. 异常处理（立刻暂停，不盲目重试）

| 异常 | 判定 | 处理 |
| --- | --- | --- |
| 滑块验证 | WorkBuddy 状态 error 或出现 *.error 标记 | 暂停全部派单，写 ALERT，提醒用户 |
| 登录失效 | 同上 | 同上；不许用保存的账号密码自动重登 |
| 接口报错 | 同上 | 同上；不换接口、不改参数重试 |
| 任务卡住 | 状态文件心跳超过 30 分钟未更新 | 视为卡住，暂停派单，写 ALERT |
| 脚本出错 | 轮询脚本本身抛错 | 暂停，写 ALERT |
| 退回 2 次仍不合格 | 初审累计退回达 2 次 | 升级用户定夺 |

- **重试预算：0 次自动重试。** 任何异常都不自动重试，不消耗积分与额度。
- **恢复**：用户处理完异常后，在 `logs/` 下新建 `RESUME.md`（任意内容），下一轮 10 分钟轮询自动解除暂停；或直接告诉 Muse，由 Muse 解除。
- 暂停期间：不派新单；已派单的任务保持原状态，等用户定夺。

## 12. Codex 算力节约规则

1. Codex 只碰两类文件：`plans/` 的任务规划与 `final-review/` 的终审稿。
2. 不给 Codex 派巡检、初审、基础执行任务；轮询与初审全部由 Muse（免费）承担。
3. 初审不合格的稿件不许进 `final-review/`，不浪费 Codex 一次审查。
4. 终审批量做：攒够一批再请 Codex 一次审完，不一次只审一条。
5. 规划一次写全：Codex 一个规划覆盖一批任务，不一个任务一个规划。
6. 退回修改走 Muse→WorkBuddy 闭环，不回 Codex 重新规划。
7. 定时任务、状态同步、日志全部走脚本与 cron，不走 Codex。
8. 每月复盘一次 Codex 用量：只统计规划数与终审数，超支即收紧派单。

## 13. 轮询机制

- 定时任务 `ai-collab-dispatch-10min`：每 10 分钟运行一次（Asia/Shanghai），执行 `scripts/muse-dispatch.py`。
- 每轮只做：领规划、派单、查进度、自动初审、写日志；有新初稿待实质审查或有告警时才向用户发消息，其余轮次静默。
- 实质审查由 Muse 在收到轮询提醒后做（读初稿全文、对照事实与合规表、写结论、移动文件）。
- 脚本不联网、不调用模型、不改 ai-collab 以外的文件、不自动重试。

## 14. 与原有店铺运营链路的边界

- 本工作流产出的文案、标题、脚本**不是**上架指令。上架、改价、改图、报名活动仍走原有链路：Muse 出方案 → 用户确认 → 整理成指令 → 紫鸟隔离浏览器内 WakeBody 执行（先验住宅 IP）。
- 三十天运营计划、每日待办（07:30）、进展汇报（10:00）、晚间复盘（20:00）、词元汇总（22:00）等既有定时任务不受影响。
- 定价仍用三张 HTML 计算器（主用版、包邮专用、通用双站版），口径不混用；定价验算不由 WorkBuddy 做，由 Muse 按计算器口径算。

## 15. 试运行记录（2026-11-29）

- 派单：测试规划 PLAN-20261129-01（Muse 起草的样本，待 Codex 审定采用）含 3 条任务，轮询脚本一次领完并写入 inbox/（TASK-001 标题、TASK-002 五点、TASK-003 尺码表），状态文件记录无误。
- 初审关口好稿：用已交付的加热披肩英文素材草稿作测试输入，自动检查全部通过；Muse 实质审查逐条核对事实与合规后结论“通过”，已移入 `codex-workspace/final-review/`，待 Codex 终审。
- 初审关口坏稿：故意放一条含极限词、医疗功效、编造温度与续航、缺免责的测试稿，自动检查命中 8 个禁用词与编造数字模式，退回第 1 次并移入 `returned/`，退回意见完整。
- 结论：派单 → 执行 → 初审（自动 + 实质）→ 终审队列的链路已跑通；Codex 终审一步待通道恢复后接通。

## 16. 上线检查清单（用户需做的事）

1. **Mac 端绑定**：按第 3.3 节把两个文件夹绑到 Codex 与 WorkBuddy 工作台，登录同一个 GitHub 账号，确认能读写 review/intake 分支。
2. **Codex 通道**：本机 Codex 已退出 API Key 登录，改走 ChatGPT 账号订阅额度，但设备码授权已过期（15 分钟有效）。请用户说“准备好了”，现场重新取码完成登录；或确认 Mac 端定时任务是否已粘贴给 Mac 端 Codex。通道不通期间，终审排队等候，不硬发。
3. **WorkBuddy 积分**：确认 DeepSeek Flash 模型可用、积分余额够跑第一批任务（建议先跑雷锋帽 3 条任务试水）。
4. **确认一件事**：WorkBuddy（内容执行）与 WakeBody（店铺后台执行）是否为两个不同工具？本 SOP 按不同工具写；如实为同一工具，请告诉我，我改 SOP。
5. **确认 SOP**：本 SOP 待 Codex 终审（通道恢复后）与用户批准后正式执行；试运行期间可先用雷锋帽 3 条任务走全流程。

## 附录：文件清单

- SOP 本文件：`~/workspace/ai-collab/SOP-AI协作工作流-20261129.md`（Word 版在 `~/workspace/your_files/`）
- 母版目录：`~/workspace/ai-collab/`（README、codex-workspace、workbuddy-workspace、shared、scripts、logs）
- 轮询脚本：`~/workspace/ai-collab/scripts/muse-dispatch.py`
- 定时任务：`ai-collab-dispatch-10min`（每 10 分钟）
- 仓库草稿：`crossborder-ops-kb` review/intake 分支 `reviews/ai-collab-sop-20261129.md`

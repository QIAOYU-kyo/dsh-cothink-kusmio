# dsh-cothink-kusmio · 辅助思辨

> 给复杂问题配一个“思辨搭子”：**7 个核心角色 + 1 个可选角色、7 阶段、8 道门禁、证据权重、迭代收敛、明确停止**。

一个 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的辅助思辨预设，不是“多模型投票器”，而是一套可检查的审议流程：先把问题变成决策，再把论证、证据、竞争假设、因果、决策和对抗复核分开，最后给出一个**有条件、可反驳、可继续验证**的当前最优判断。

当前版本：**0.4.1**（实验性）

---

## 为什么不是“多模型投票”

多模型投票解决“多找几个视角”，但不解决：

- 证据该怎么称重；
- 什么时候证据已经够了；
- 谁有利益冲突该回避；
- 少数意见怎么保留；
- 结论被新证据推翻时怎么迭代。

这个预设把这些问题写成协议、门禁和状态机。模型仍可多开，但多开只是“全会”档的一个可选引擎，不是核心。

---

## 核心机制

### 1. 七个阶段

```text
P0 立题与矛盾定位
P1 论证地图（Argdown）
P2 证据与基准率
P3 假设锦标赛（≥3 假设 + 加权 ACH）
P4 因果与决策
P5 对抗复核（红队 + 独立复核 + 少数意见）
P6 辩证综合（扬弃，不是折中）
```

P2–P5 可循环；每轮只推进一个 **crux**（最可能改变结论的问题），由第 3 节停止规则决定停不停。

### 2. 角色（7 核心 + 1 可选）

| 角色 | 任务 | 边界 |
|---|---|---|
| 主席 Chair | 立题、调度、门禁、收敛判定、综合、记录 | 不站台、不投票、不改写异议 |
| 制图员 Mapper | 定义、Toulmin、Argdown 论证图、隐藏前提 | 不判证据真伪、不推荐选项 |
| 证据员 Evidence | 检索、来源分级、基准率、claim-evidence、证据权重 | 不设计论证、不按立场调权 |
| 倡导者 Advocate | steelman 指定立场、内部批判 | 不伪造证据、不综合 |
| 决策分析员 Decision | 因果、选项、EV/VOI、稳健性、重算 | 不把偏好包装成期望值 |
| 价值审计 Values（可选） | 价值冲突、分配效应、利益相关方 | 不冒充事实、不以价值替代证据 |
| 红队 Red Team | pre-mortem、攻击领先结论、严重度 | 不提新方案、不否决 |
| 独立复核 Reviewer | rubric 审计、权重/停止审计、PASS/FAIL、硬否决 | 不生成内容、不改稿 |

标准档 6 席 / 5 个子代理；全会档 9 席 / 8 个子代理（决策可拆因果/决策两席）。

### 3. 证据权重

每条证据按 6 个 0–5 分维度称重：

```text
w = (相关性 R + 直接性 D + 可靠性 Q + 独立性 I + 时效性 T + (5 - 利益冲突 B)) / 30
```

- 同源证据只算主证据 + 0.3 × 其余；
- 支持 `S=Σw(一致)`，反对 `O=Σw(不一致)`，净支持 `N=S-O`，加权不一致 `I=O`（ACH 用）；
- **不按“每方 50%”归一化**，否则双方各有 10 条弱证据会被误读为等价；
- 权重在评分前冻结，评分后改权必须有新证据或方法错误；
- 每条 w 上下扰动 20%，排名翻转则标 `weight-sensitive`，不得宣称 `CONVERGED`。

### 4. 迭代与停止

每轮输出 `D_t`（当前最优）、`C_t`（置信度）、`M_t`（领先差）、`W_t`（证据权重）、`U_t`（未解决的不确定性）。

停止规则（任一满足，必须写明哪条）：

| 规则 | 条件 | 状态 |
|---|---|---|
| 决策阈值 | C ≥ 80%（不可逆 ≥ 90%），M ≥ 15 | CONVERGED |
| 权重稳定 | 连续 2 轮排名不变，ΔW < 10% | CONVERGED |
| 证据饱和 | 无新增独立证据，或新增不改变权重 | SATURATED |
| 边际收益 | ΔScore < 5 且 ΔC < 5 | DIMINISHING |
| 硬上限 | 标准 3 轮 / 全会 5 轮 | BUDGET |
| 致命反证 | 预注册 kill evidence 出现 | KILL |
| 价值未决 | 价值审计挂起 | ESCALATE |
| 截止时间 | 决策窗口到 | PROVISIONAL |

不能只用“大家同意”当停止条件。共识是社会学事实，不是证据。

### 5. 现实架构对齐

- **英国议会**：一读 → 二读 → 委员会 → 报告 → 三读 → 御准；对应 P0–P6 与门禁。
- **陪审团**：独立判断、证据可采性、hung jury → `ESCALATE`、少数意见报告。
- **Delphi**：匿名多轮、受控反馈、3 轮、80–89% consensus；对应停止阈值。
- **ICD 203**：客观、政治中立、及时、全源、正确判断；对应复核 rubric 外层。
- **Bridgewater**：按领域可信度加权，而非一人一票；对应角色权重参照。
- **董事会/审计委员会**：独立董事、回避、法定人数、会议纪要；对应治理规则。
- **Argdown**（MIT，KIT DebateLab）：论证图格式。

---

## 安装

要求：DeepSeek Harness **0.2.x**。本包在 Windows + DSH `0.2.2-rc.5` 上完成过安装验证；运行时行为仍需在你自己的环境验收。

### 从本地目录

```bash
dsh plugin --profile desktop add /absolute/path/to/dsh-cothink-kusmio
```

### 从 GitHub

```bash
dsh plugin --profile desktop add github:QIAOYU-kyo/dsh-cothink-kusmio
```

安装后**完全退出 DSH（托盘也退）再启动**。新建会话 → 模式选择器 → **辅助思辨**。

> 包名当前保留 `@local/dsh-deliberation-preset`（本机 link 安装用）；GitHub 仓库名是 `dsh-cothink-kusmio`。

> 预设是可信配置，能执行宿主代码。安装前请读 `cordis.patch.yml` 与 `skills/deliberation-protocol/SKILL.md`。

---

## 使用

第一次测试建议用：

> 一个 6 人团队该不该把核心系统重写？

观察四件事：

1. 是否先加载 `deliberation-protocol`，而不是直接开答；
2. 是否只问一个关键问题，而不是一次抛一堆；
3. 是否给出 `D_t / C_t / M_t / 下一个 crux`；
4. 是否以 `CONVERGED / PROVISIONAL / SATURATED / ...` 收尾。

档位：

- **快审**：30 分钟内、可逆、低 stakes；主席独任。
- **标准**：默认；6 席、5 子代理、最多 3 轮。
- **全会**：高 stakes、不可逆、多利益方；9 席、8 子代理、最多 5 轮。

---

## 文件结构

```text
.
├── package.json
├── cordis.patch.yml                 # preset 声明：14 个顶层插件行（含分组共 20 行）
└── skills/
    └── deliberation-protocol/
        └── SKILL.md                 # 完整协议（7 阶段 / 8 门禁 / 角色 / 权重 / 停止）
```

---

## 状态与限制

- 这是**协议层**，不是经过实证 benchmark 的决策引擎；权重和阈值是默认值，需要按领域校准。
- 证据权重仍由模型按 rubric 打分，不是代码级强制计算；靠“权重冻结 + 复核审计 + 敏感性”约束。
- 标准档的复核者兼做红队 pass，存在锚定风险；高风险场景请用全会档。
- 预设是可信配置；安装即执行宿主代码，请自行审查。
- 本项目不是 DeepSeek 官方项目。

---

## License

MIT。见 [LICENSE](LICENSE)。

---

## English

**Assisted Deliberation (dsh-cothink-kusmio)** is an experimental DeepSeek Harness agent preset for complex, contested, high-stakes decisions. It combines Toulmin argument mapping (Argdown), weighted evidence, at least three competing hypotheses with ACH, causal/decision analysis, adversarial review, explicit stopping rules, and a dialectical synthesis that is not a compromise.

Highlights: 7 core roles + 1 optional; 7 phases; 8 gates; evidence weights with a six-dimension rubric; iteration `D_t / C_t / M_t / W_t / U_t`; stop states `CONVERGED / PROVISIONAL / SATURATED / DIMINISHING / BUDGET / KILL / ESCALATE / USER_STOP`; alignment with UK parliamentary stages, jury deliberation, Delphi rounds, ICD 203 analytic standards, and board governance.

Install with DSH 0.2.x, restart, then choose **辅助思辨 / Assisted Deliberation** in a new session. MIT licensed. Not an official DeepSeek project.

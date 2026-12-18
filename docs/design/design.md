# 技术方案：搭搭 DADA

版本 v1.0 ｜ 更新 2026-12-18 ｜ 状态：已冻结（G1 已过）

## 一页架构
本系统为**纯前端单页应用**，无服务端、无数据库。全部逻辑在单个 `index.html` 内，便于离线运行与静态托管。

```
用户输入 → [前端 parseIntent 参数解析] → 参数对象
        → [genPlans 三方案生成] → 方案数组
        → [validate 规则引擎] → 校验结果  ← 读 rules.md
        → [renderBoards 三张看板] → 界面展示
        → [人签字/否决] → 决策日志 → 导出 JSON
```
四个「智能体」在界面上以分工卡片呈现，由 `runAgents()` 顺序驱动，象征多智能体协作流水线；首版用确定性逻辑实现，保证可复现、零成本、无幻觉。

## 模块与边界
| 模块 | 负责人 | 职责 | 目录边界 | 明确不做 |
|---|---|---|---|---|
| 需求解析 + 内核 | B | 参数提取、方案生成、规则校验 | `src/index.html` 的 `parseIntent/genPlans/validate` | 不改契约 schema、不碰样式 |
| 交互前端 | C | 界面、智能体动画、三张看板、导出 | `src/index.html` 的 HTML/CSS/`render*` | 不改生成算法 |
| 知识库 | C | 规则库文档 | `docs/design/rules.md` | 不改代码 |
| 主控 / 评审 | A | 契约、任务、门禁、合并、评审 | `docs/` 全部 | 不写业务代码 |

## 接口契约（最关键一节）

### 契约 1：参数对象
```json
{ "objectType": "shelf", "unit": "mm",
  "params": { "layers": 4, "width": 560, "depth": 220,
              "boardThickness": 18, "material": "plywood",
              "budget": 150, "scene": "桌面" } }
```
| 字段 | 类型 | 单位 | 必填 | 取值范围 | 说明 |
|---|---|---|---|---|---|
| objectType | string | — | 是 | 固定 `shelf` | 设计对象类别 |
| unit | string | — | 是 | 固定 `mm` | 全局单位 |
| layers | int | 层 | 是 | 2–6 | 层数，越界钳制 |
| width | int | mm | 是 | 300–900 | 总宽 |
| depth | int | mm | 是 | 180–400 | 总深 |
| boardThickness | int | mm | 是 | 15/18/21/24 | 板材厚度 |
| material | enum | — | 是 | plywood/oak/mdf | 材料，含单价 |
| budget | int | 元 | 否 | >0 | 预算上限 |
| scene | string | — | 否 | 桌面/客厅/走廊 | 使用场景 |

### 契约 2：生成结果（校验项）
```json
{ "status": "ok | partial | failed",
  "warnings": ["层板跨度偏大，建议加厚至 21mm"],
  "checks": [ { "level": "pass | warn | fail", "name": "层板跨度", "desc": "..." } ] }
```
| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| status | string | 是 | 有 fail 项则 failed；仅 warn 则 partial；全 pass 为 ok |
| warnings | string[] | 是 | 无警告为空数组，不许省略 |
| checks | object[] | 是 | 每条规则判定，含等级、名称、依据 |

### 契约 3：导出设计包（人对齐追溯）
导出 JSON 含 `intent / params / selectedPlan / checks / decision / decisionLog` 六个字段，缺一不可。

## 契约变更流程
任何 schema 改动 → 群内提出 → A 批准 → 更新本文件 → 通知全员。未走流程的改动合并时打回。

## 状态与数据
- 项目文件：本 Git 仓库；大文件不入库。
- 生成结果：浏览器内存，导出为本地 JSON 文件。
- 是否需要账号：否。

## 待定项
| 事项 | 需要什么实测才能定 | 谁负责 |
|---|---|---|
| 托管平台 | 部署后从浏览器访问一次成功 | A |

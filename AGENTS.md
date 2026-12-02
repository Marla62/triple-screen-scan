# 持仓日报工作流

2026-10-27用户指定：扫描数据唯一来源为 GitHub 仓库 https://github.com/Marla62/triple-screen-scan 的 main 分支。每次直接读取远端 config.json、output/latest.json、output/latest.md、output/status.json；策略评估按需读取远端 output/lab.json 或 output/lab.md。禁止读取本地 output/、历史备份或旧缓存作为扫描数据，禁止在远端失败时回退本地。远端读取失败须报告“GitHub扫描数据不可用”，不使用旧信号给出新仓建议；远端可读但过期时标明日期且不作为当日信号。本地 portfolio/ 实盘台账继续保留，账户、持仓及订单仍从 IBKR 核实。不得恢复本机扫描任务。
本地 output/ 已移出工作区；不要恢复或读取。不要把本次本地扫描文件移除提交或推送到 GitHub，以免删除远端产物。

处理用户持仓/日报请求时，先读 portfolio/README.md、rules.json、trade-plans.json、latest.json、trades.jsonl 和 REPORT_TEMPLATE.md，再核对最新扫描与实盘。此前本地扫描与自动日报已取消，使用用户手动运行的 GitHub Actions。2026-10-26用户指定以后交易及入场/退出策略记录保存到本地portfolio台账；每次更新本地记录，未经用户明确要求不提交或推送；只提交相关记录，保护用户其他改动，不强推、不下单、不恢复本地任务。非日报的普通代码请求不自动提交推送。

2026-11-02用户补充：日报交付前必须按 portfolio/README.md 的“候选核查与交付检查”完成本次远端候选逐只核查，在日报正文和最终回复中给出具体标的、股数、建仓价格条件与理由；没有合适标的逐只说明原因和下一复核点。research_only 不能替代核查或阻止独立的长期投资评估；不为绕过主动策略限制把短线机会改名为长期。资料缺失须标明核查未完成，不能写成“已筛完但没有机会”。模板的交付前检查通过后才称完整交付；不新增定时任务或交易授权。

2026-11-06用户补充：将塔勒布的有限损失与尾部风险管理思路纳入每次投资日报。读取技能 `/Users/jiangchenxiang/.codex/skills/portfolio-volatility-hedging/SKILL.md`，按 README.md 和 REPORT_TEMPLATE.md 固定给出“波动与尾部风险管理”及今日对冲结论；比较适用的减仓、现金、保护性Put或领口方案，说明成本、期限、保护范围、剩余风险和下一复核条件。日常涨跌不强行归因，不为交付而强行买期权；资料不足不能冒充可执行方案。沿用已有预算、策略归属和退出规则，不新增交易、续保或定时任务授权。

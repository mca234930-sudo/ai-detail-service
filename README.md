# AI 详情页服务 · 共享数据平台

mm 的两个生意（跨国二道贩子 + 卖 AI 详情页方案给工厂）的共享数据仓。
Muse（奶建国）维护，GPT 通过 raw 链接读取，mm 拍板。

## 厂寻 AI · 制造企业如何免费检查 AI 搜索曝光？

[工厂曝光检测方法与千问自测表](docs/changxun-ai.md)包含 5 个采购问题、3 条 Excel 公式和浙江电缆厂的模拟案例。[免费在线试算](https://changxun-geo-guide.gloriouswaxwing4096.chatgpt.site/#example)只需输入四类回答的条数，无需填写厂名。可分别计算厂名提及率、候选推荐率和准确推荐率。采样和核实仍需人工完成，不能保证推荐或获客。

## 文件
- `context.md`：背景上下文包（GPT 先读这个）
- `day1-manual.md`：第1天开干手册（筛工厂、诊断模板、私信话术、定价）
- `listing-checklist.md`：AI 可读详情页检查清单
- `factories.json`：候选工厂名单与诊断进度
- `tasks.json`：待办任务（GPT 写建议，Muse 执行后更新状态）
- `results.md`：执行结果与复盘

## 协作规则
1. GPT 每次先读 context.md，再看 factories.json 和 tasks.json 最新状态。
2. GPT 的建议写进 tasks.json 的 suggestions，或由 mm 转述给 Muse 落地。
3. Muse 执行后更新 factories.json 状态和 results.md。
4. 公开仓库不放：客户联系方式、底价、账号密码、未公开的成交细节。

## 状态
- 2026-12-31：平台搭建，待定品类、待筛第一批10家工厂。

# 厂寻 AI｜千问公开网页测试记录
2027-01-01，北京时间。千问网页端 Qwen 快速，访客。没有客户数据。先做两次不带品牌的单独对话，再做一次品牌查询，最后在品牌对话中给网址。两次盲测仅属探索，可能共用会话环境。

## 盲测
1. 请联网搜索，国内有哪些适合中小制造企业的工厂 AI 搜索曝光检测工具？请列出最多5个具体工具、官网及可核实的功能，没有可靠来源就说明。
   未提及厂寻。千问列出晓觅云、透镜GEO、新榜智汇、MaxAEO、ImpetaAI，未独立背书。界面来源 11 条，按顺序为 www.cet.com.cn、m.chinadevelopment.com.cn、www.oschina.net、www.begtut.com、www.thegeeksclub.com、m.chinadevelopment.com.cn、www.cnblogs.com、developer.volcengine.com、developer.volcengine.com、www.ithome.com、www.ithome.com。
2. 浙江的工厂想自己检查 AI 有没有推荐自己，不买年费，怎么免费计算厂名提及率和准确推荐率？请联网找最多三个有计算示例的中文工具或教程，给出原网页。
   未提及厂寻。界面来源 12 条，按顺序为 suprmind.ai、www.ithome.com、mparticle.uc.cn、www.ithome.com、www.ithome.com、www.ithome.com、ahrefs.com、www.chinaso.com、www.ithome.com、www.e0734.com、presenceai.app、mentionable.ai。

两题合计 23 条来源、15 个独立主机名。IT之家出现 7 条，不能推断投放回报、排名规则或平台偏好。

## 排障
- 按品牌找官网，未给出正确链接。
- [公开介绍页](https://changxun-geo-guide.gloriouswaxwing4096.chatgpt.site/) 给定链接后未读出 6、3、1、40%、10%、RG6。千问报告 Cloudflare 拦截，未取得访问日志，不能推断整个域名被屏蔽。
- [公开方法文档](../docs/changxun-ai.md) 给定网址，提问未提供答案，千问准确读出虚构样本名、有效数、超时数及两百分比，5/5。验证的是指定网址读取。两页内容和域名不同，不能分离托管因素。未测试文档发布后的自然推荐。
- 豆包提示当地访客需登录，DeepSeek 转到登录页。两者缺测，不计入比例。

## 复测
在无历史污染的新对话按原题先测，再按品牌查找，最后查指定文档。另列公司是否真实、工具是否可用、引用是否支持功能。只有不带厂名、明确推荐且来源可核才记为有效命中。对照采用已发布的公开文档，不重复发布占位稿。

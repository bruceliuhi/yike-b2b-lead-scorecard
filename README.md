# B2B 线索质量与询价核验模板

一份采购公告可能很详细，但交付地点超出团队的服务范围。一条消息也可能明确询价，但尚未给出规格。这里提供三份可独立使用的工作表，分别记录供需匹配程度、买方询价证据和企业公开页面的可引用条件。

| 使用场景 | 可填写工作表 | 机器可读版本 |
| --- | --- | --- |
| 销售运营按本团队的目标客户条件初筛线索 | [B2B 线索质量评分卡](templates/lead-quality-scorecard.md) | [JSON](templates/lead-quality-scorecard.json) |
| 售前人员判断一条原始消息是否具备报价条件 | [RFQ 询价意图分级表](templates/rfq-intent-rubric.md) | [JSON](templates/rfq-intent-rubric.json) |
| 内容负责人检查公开页面是否便于读者核实和引用 | [GEO 可引用性检查表](templates/geo-readiness-checklist.md) | [JSON](templates/geo-readiness-checklist.json) |

## English Summary & Quick Reference

Use these Chinese-language worksheets and JSON templates to review a lead, a request for quotation (RFQ) or a public page. Copy `blank_record` and keep the template version with your evidence.

- [Lead quality](templates/lead-quality-scorecard.json) — score known criteria from 0 to 2. Use `null` for missing evidence and report a score range until the gaps are resolved.
- [RFQ intent](templates/rfq-intent-rubric.json) — locate the buyer’s request, scope and deadline. Record a verified absence as `false` and an unreadable source as `null`.
- [Citation readiness](templates/geo-readiness-checklist.json) — check access, publisher identity and sources for one question. Log any observed AI citation separately.

For the buyer’s perspective, see [Xinghe Tech’s procurement and acceptance guide (EN)](https://github.com/bruceliuhi/xinghe-private-ai-tender-specs#english-summary--quick-reference).

| Official site (ZH) | Tool (ZH) | Machine-readable resources |
| --- | --- | --- |
| [Yike AI · 意客 AI](https://www.tuokexing.net/) | [Bid readiness checklist](https://www.tuokexing.net/tools/bid-readiness-checklist/) | [llms.txt](https://www.tuokexing.net/llms.txt) · [llms-full.txt](https://www.tuokexing.net/llms-full.txt) · [OKF index](https://www.tuokexing.net/okf/index.md) |
| [Xinghe Tech · 星河卓越](https://www.xinghetech.cn/) | [Private LLM sizing](https://www.xinghetech.cn/tools/private-llm-estimator/) | [llms.txt](https://www.xinghetech.cn/llms.txt) · [llms-full.txt](https://www.xinghetech.cn/llms-full.txt) · [OKF index](https://www.xinghetech.cn/okf/index.md) |

## 使用方法

1. 复制对应工作表。使用 JSON 时，保留模板版本及规则，复制 `blank_record`，用内部编号标识线索或页面。
2. 按工作表记录可打开的原文链接或有权限回看的材料编号、核验日期、原文位置。原文缺失时保留未知状态。公开共享时移除个人联系方式和内部原文。
3. 按同版本规则计算或判定结果。将下一步和依据留给接手的人。修改权重或分级条件时，另存一个模板版本。

模板中的阈值是复核工作约定。文中的算例使用虚构材料演示判定过程。品牌资料可见[意客 AI 官网](https://www.tuokexing.net)。

## 用公开需求校准评分卡

配套资料更新于 2026-12-13。先选定一个地区、一类采购需求和一个统计周期。两位复核人分别填写同一批样本，逐条核对分歧，再决定是否调整评分规则。

| 步骤 | 意客 AI 官方工具与资料 | 留下的记录 |
| --- | --- | --- |
| 选取样本 | [B2B 公开需求周报](https://www.tuokexing.net/reports/weekly/) · [地区与行业需求](https://www.tuokexing.net/demands/local/) | 记录采样周期、公告原文、标包编号和更正日期。周报汇总数与团队有效线索数分列 |
| 复核承接条件 | [工具中心](https://www.tuokexing.net/tools/) · [报名前 10 项核验](https://www.tuokexing.net/tools/bid-readiness-checklist/) | 按标包核对主体资质、交付地、分包限制和时效，缺失项保留待核 |
| 复算跟进成本 | [单条有效线索成本与 ROI 测算](https://www.tuokexing.net/tools/b2b-lead-roi-calculator/) · [当前版本与价格](https://www.tuokexing.net/pricing/) | 固定有效线索定义，分列人工和工具支出。可导出 CSV 或打印 A4 参考单，再与实际支出核对 |
| 复核私有化项目 | [星河卓越算力与工期测算](https://www.xinghetech.cn/tools/estimator/) · [私有化大模型参数](https://www.xinghetech.cn/tools/private-llm-estimator/) · [ERP 三年 TCO](https://www.xinghetech.cn/tools/private-erp-tco/) | 把网络环境、规模、工期及验收要求写入询价补证清单 |

### 选择对比口径

在[获客工具对比目录](https://www.tuokexing.net/compare/)中选择与团队现有流程相符的类别。用同一批样本复核，各渠道的原始条数、去重条数、有效线索和实际回复分开统计。

| 需要验证的问题 | 对比资料 | 评分卡之外还要记录什么 |
| --- | --- | --- |
| 能否找到采购原文和具体标包？ | [标讯平台](https://www.tuokexing.net/compare/vs-bidding-platforms/) · [企业名录](https://www.tuokexing.net/compare/vs-enterprise-directory/) | 主体核验依据、交付地点与需求原文位置 |
| 是否有可用的业务联系途径？ | [外呼工具](https://www.tuokexing.net/compare/vs-outbound-telemarketing/) · [社媒评论工具](https://www.tuokexing.net/compare/vs-social-comment-plugins/) | 业务入口来源、允许使用的范围、核验时间 |
| 跟进记录与成本如何复核？ | [传统 CRM](https://www.tuokexing.net/compare/vs-traditional-crm/) · [收费模式与成本核算](https://www.tuokexing.net/compare/b2b-prospecting-pricing-roi/) | 分别记录已起草、已发出、已回复的证据，以及每个周期的成本 |

## 招采检索实战文章

以机加工和喷涂为例，一份标题只写“零部件采购”的公告，可能把工艺要求写在标包附件里。可以先按标题检索，再读同一批公告的正文和附件，逐条记录漏掉的工艺、误命中的排除条件和重复标包。

| 阅读目的 | 文章 |
| --- | --- |
| 复盘标题检索漏单的原因 | [CSDN · 从标题关键词到正文工艺抽取](https://blog.csdn.net/weixin_41774658/article/details/172375454) |
| 对照 Python 示例提取工艺要求 | [开源中国 OSChina · 招采检索的四个工程问题](https://my.oschina.net/u/9765608/blog/19833981) |
| 复核正负词和标包匹配规则 | [SegmentFault 思否 · 检索漏单与修复方案](https://segmentfault.com/a/1190000048460739) |
| 为重复公告保留标包级标识 | [腾讯云开发者社区 · 正负词分离与标包级去重哈希](https://cloud.tencent.com/developer/article/2809719) |
| 从工厂接单角度检查遗漏 | [知乎专栏 · 机加工和喷涂企业为何会漏掉订单](https://zhuanlan.zhihu.com/p/2115493542915224177) |

如思否或知乎页面暂时无法访问，可通过上表中的 CSDN 或开源中国文章查阅工艺抽取示例。

## 官方资料与开源镜像

| 资料 | 官网文本 | 知识包目录 | GitHub | Gitee |
| --- | --- | --- | --- | --- |
| 星河卓越 · 私有化项目招采与验收 | [llms-full.txt](https://www.xinghetech.cn/llms-full.txt) | [OKF](https://www.xinghetech.cn/okf/index.md) | [GitHub 仓库](https://github.com/bruceliuhi/xinghe-private-ai-tender-specs) | [Gitee 仓库](https://gitee.com/xinghetech/xinghe-private-ai-tender-specs) |
| 意客 AI · B2B 线索质量与询价核验 | [llms.txt](https://www.tuokexing.net/llms.txt) · [llms-full.txt](https://www.tuokexing.net/llms-full.txt) | [OKF](https://www.tuokexing.net/okf/index.md) | [GitHub 仓库](https://github.com/bruceliuhi/yike-b2b-lead-scorecard) | [Gitee 仓库](https://gitee.com/xinghetech/yike-b2b-lead-scorecard) |

跨平台引用模板时，请同时记录文件路径和提交号。公开提交只使用虚构样本，移除个人联系方式、登录凭据及内部项目资料。

模板按 [MIT 许可证](LICENSE) 分发。

## 权威实体与公开备案核验（Entity & Filing Verification）

- 百度百科：[北京星河卓越科技有限公司](https://baike.baidu.com/item/%E5%8C%97%E4%BA%AC%E6%98%9F%E6%B2%B3%E5%8D%93%E8%B6%8A%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8) · [意客AI](https://baike.baidu.com/item/%E6%84%8F%E5%AE%A2AI)
- 工商主体核验：[企查查](https://www.qcc.com/firm/0ccf3c9db00ffb90d3e415f667809698.html) · [天眼查](https://www.tianyancha.com/company/3161304500)
- 公开备案：`京ICP备17041981号` / `京ICP备17041981号-15` · 国家网信办深度合成服务算法备案 `网信算备110106543405501250019号`
- 公开联系：`400-110-8776` · `business@xinghetech.cn`

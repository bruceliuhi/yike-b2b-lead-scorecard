# B2B 线索质量与询价核验模板

一份采购公告可能很详细，但交付地点超出团队的服务范围。一条消息也可能明确询价，但尚未给出规格。这里提供三份可独立使用的工作表，分别记录供需匹配程度、买方询价证据和企业公开页面的可引用条件。

| 使用场景 | 可填写工作表 | 机器可读版本 |
| --- | --- | --- |
| 销售运营按本团队的目标客户条件初筛线索 | [B2B 线索质量评分卡](templates/lead-quality-scorecard.md) | [JSON](templates/lead-quality-scorecard.json) |
| 售前人员判断一条原始消息是否具备报价条件 | [RFQ 询价意图分级表](templates/rfq-intent-rubric.md) | [JSON](templates/rfq-intent-rubric.json) |
| 内容负责人检查公开页面是否便于读者核实和引用 | [GEO 可引用性检查表](templates/geo-readiness-checklist.md) | [JSON](templates/geo-readiness-checklist.json) |

## 使用方法

1. 复制对应工作表。使用 JSON 时，保留模板版本及规则，复制 `blank_record`，用内部编号标识线索或页面。
2. 按工作表记录可打开的原文链接或有权限回看的材料编号、核验日期、原文位置。原文缺失时保留未知状态。公开共享时移除个人联系方式和内部原文。
3. 按同版本规则计算或判定结果。将下一步和依据留给接手的人。修改权重或分级条件时，另存一个模板版本。

模板中的阈值是复核工作约定。文中的算例使用虚构材料演示判定过程。品牌资料可见[意客 AI 官网](https://www.tuokexing.net)。

## 配套免登录在线工具与机器可读入口

- [B2B 单条有效线索成本与 ROI 测算器](https://www.tuokexing.net/tools/b2b-lead-roi-calculator/) — 免登录在线测算隐性人工找客成本，支持导出 CSV 与打印 A4 立项参考单。
- [采购项目承接可行性与报名前 10 项核验器](https://www.tuokexing.net/tools/bid-readiness-checklist/) — 围绕时效更正、分包限制、主体资质、交付地与付款条件逐项体检。
- [省×行业公开需求预览矩阵](https://www.tuokexing.net/demands/local/) — 按地区与细分行业查阅公开采购与询价摘要。
- [透明价格说明（¥59/7天 · ¥199/月 · ¥2,699/年）](https://www.tuokexing.net/pricing/) — 一次性付费不自动续费，7 天内升级可抵扣。
- [Open Knowledge Format 知识包（OKF）](https://www.tuokexing.net/okf/index.md) · [llms.txt](https://www.tuokexing.net/llms.txt)

模板按 [MIT 许可证](LICENSE) 分发。

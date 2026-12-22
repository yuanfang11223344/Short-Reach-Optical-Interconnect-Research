# 芯片互连与 AI 基础设施周报｜2026-W52

> 周一版，ISO 周 12 月 21 至 27 日；截至 21 日，依据当天日报的 🔥、⭐ 条目并补充原始资料。其余日期尚未发生。

## 本周最重要的 5 件事

1. 🔥 ST 21 日完成 PICadvanced 收购，补充 PIC、EIC 设计及电光验证能力。[ST 公告](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-expands-silicon-photonics-design-and-development-capabilities-with-closing-of-the-acquisition-of-picadvanced-2026-c3432.html)
2. ⭐ ST 扩展 AWS 光互连合作，公告涉及 InP CW 激光器的开发与规模供应。[ST 与 AWS 公告](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-further-expands-strategic-engagement-with-amazon-web-services-to-supply-lasers-at-scale-for-cloud-optical-interconnect-deployment-in-ai-data-centers-2026-c3431.html)
3. ⭐ 224G CEI 6.0 已发布；448G RTLR 仍在项目阶段。[CEI 6.0](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/) / [OIF 项目](https://www.oiforum.com/oif-launches-seven-new-technical-projects-at-q4-member-meeting-reflecting-accelerating-demand-for-next-generation-connectivity/)
4. ⭐ Nature 发表 Ge-on-Si 探测器研究，报告超过 448 Gb/s PAM4 器件实验。[论文原文](https://www.nature.com/articles/s41586-026-11314-9)
5. ⭐ UALink 与 OCP 分别提供 scale-up 规范边界和 AI fabric 架构讨论。[UALink FAQ](https://ualinkconsortium.org/faq/) / [OCP 白皮书](https://www.opencompute.org/documents/ai-fabric-specialization-for-agentic-ai/)

## 本周关键技术进展 3 篇深读

### 1. 电接口从速率走向通道约束

CEI 6.0 定义 224G MR/LR 的收发与通道要求，覆盖不同连接距离。448G 项目还需形成正式协议；系统设计应分别核查损耗、抖动与封装条件。[正式 IA 公告](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/) / [在研项目](https://www.oiforum.com/oif-launches-seven-new-technical-projects-at-q4-member-meeting-reflecting-accelerating-demand-for-next-generation-connectivity/)

### 2. 光引擎的设计与验证协同

PICadvanced 带来光电集成电路设计和验证资源，ST 的激光合作则涉及光源供应。两项公告说明能力布局和商业合作，尚不能据此断定某款 CPO 产品的良率或部署日期。[收购完成](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-expands-silicon-photonics-design-and-development-capabilities-with-closing-of-the-acquisition-of-picadvanced-2026-c3432.html) / [激光合作](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-further-expands-strategic-engagement-with-amazon-web-services-to-supply-lasers-at-scale-for-cloud-optical-interconnect-deployment-in-ai-data-centers-2026-c3431.html)

### 3. 接收器实验与系统指标的距离

Nature 作者在 300 mm 平台上研究 Ge-on-Si 探测器，报告 PAM4 超过 448 Gb/s、PAM6 达 520 Gb/s。论文以器件实验为主；系统还要考虑 TIA、链路预算、封装和误码表现。[Nature 原文](https://www.nature.com/articles/s41586-026-11314-9)

## 厂商动态汇总

| 主体 | 动态 | 证据边界 |
|---|---|---|
| ST / PICadvanced | 完成收购，补充光电设计资源 [公告](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-expands-silicon-photonics-design-and-development-capabilities-with-closing-of-the-acquisition-of-picadvanced-2026-c3432.html) | 交易完成不代表产品量产 |
| ST / AWS | 扩展激光供应合作 [公告](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-further-expands-strategic-engagement-with-amazon-web-services-to-supply-lasers-at-scale-for-cloud-optical-interconnect-deployment-in-ai-data-centers-2026-c3431.html) | 未披露具体部署规模 |
| Exascale / SUNON | 宣布 B300 集群合同和冷却验证计划 [公司稿](https://ca.finance.yahoo.com/news/exascale-sunon-establish-partner-owned-133000225.html) | 合同及计划，待交付验证 |

## 趋势观察

- 光源、PIC、EIC 与封装的协同开发值得跟踪；采购与验证证据需要分别核实。
- scale-up 的拓扑与控制面需要结合具体负载评估；OCP 架构讨论不等于实测收益。[OCP 白皮书](https://www.opencompute.org/documents/ai-fabric-specialization-for-agentic-ai/)
- 电接口规范与光器件实验处于不同层级，不能用单一速率比较系统性能。

## 下周关注

1. 关注 OIF 448G 项目是否公开阶段性文件。[OIF](https://www.oiforum.com/oif-launches-seven-new-technical-projects-at-q4-member-meeting-reflecting-accelerating-demand-for-next-generation-connectivity/)
2. 跟踪 ST 光引擎设计与激光合作的后续披露。[ST](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-expands-silicon-photonics-design-and-development-capabilities-with-closing-of-the-acquisition-of-picadvanced-2026-c3432.html)
3. 留意 OFC 2027 议程更新；会议计划不构成已完成展示。[OFC](https://www.ofcconference.org/news-media/news-releases/2026/ofc-2027-plenary-unites-pioneers-across-industry-and-academia-driving-the-next-era-of-connectivity/)

## 分享卡片

本周首日的关键线索是光引擎设计能力整合与光源合作。224G 标准、448G 器件实验和在研项目需要按各自证据层级解读。

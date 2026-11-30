# 芯片互连与 AI 基础设施周报｜2026-W49

> 覆盖 2026-11-30 至 2026-12-06；周一生成。本报告先读取 11 月 30 日日报并抽取其中 `🔥` / `⭐` 条目，再以 OIF、OCP、UALink、厂商和论文原始公开资料复核。今日为本周首日，因此不把后续日期的报道或未来事项写成既成事实。

## 本周最重要的 5 件事

1. 🔥 **CEI 6.0 为 224G LR/MR 提供了最新正式 IA 锚点。** OIF 的 11 月版本 Implementation Agreements 已列出 OIF-CEI-06.0；它为 electrical/jitter interoperability 建立文档基线，但并不自动证明每一颗 SerDes、线缆和系统已互通。[来源](https://www.oiforum.com/technical-work/implementation-agreements-ias/)
2. ⭐ **448G 的证据层应与 224G 已发布 IA 分开。** OIF 同时保留 448G framework informative document 与 VSR/LR 在研项目；它们是下一代方向和技术工作，不能用来替代正式产品规范或商用可得性。[来源](https://www.oiforum.com/documents/informative-documents/) / [项目状态](https://www.oiforum.com/technical-work/current-work/)
3. ⭐ **NPO/CPO 被置于接口、管理、供电散热和可维护性的共同约束下。** OIF 的 NPO/外置激光管理工作与 OCP 关于 XPO/NPO/CPO、reliability/resiliency 的会议轨道相互印证：光学靠近封装不只是降低电通道损耗，也会改变管理和维护边界。[OIF](https://www.oiforum.com/technical-work/current-work/) / [OCP](https://www.opencompute.org/news/explore-22-tracks-at-the-2026-ocp-global-summit/)
4. 🔥 **AI 网络的验收维度扩展到数据路径和运行效率。** OCP webinar 把 KV-cache、NVMe-oF、DPU offload、scale-up 与 programmable Ethernet scale-out 放在同一框架；网络能力应以具体 workload、调度和存储路径验证，而不是只比端口线速。[来源](https://www.opencompute.org/events/ocp-educational-webinar/programmable-by-design-building-open-networking-that-evolves-at-the-pace-of-ai/)
5. ⭐ **开放基础设施项目开始覆盖 rack、液冷网络、交换与光背板。** OCP 总结列出 IcePack、IceCube、Optical Backplane Rack、MetaRoCE 和 OSPA；这些是追踪后续规格、测试与维护模式的入口，不能直接等同于大规模部署。[来源](https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/)

## 本周关键技术进展 3 篇深读

### 1. 224G 到 448G：先区分“已发布 IA”与“在研接口”

CEI 6.0 的意义在于把 224G LR/MR 纳入正式 Implementation Agreement；而 448G 仍可从 framework 和 VSR/LR 项目观察其方向。系统设计者应把 lane rate、reach、channel、connector、link training 和 host/modular optical 边界分别核验：同为“224G/448G”并不意味着相同的测试条件、损耗预算或产品就绪度。[CEI 6.0](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/) / [OIF Current Work](https://www.oiforum.com/technical-work/current-work/)

### 2. 近封装光学：性能叙事必须连同管理和维修叙事验证

OIF 的 current-work 页面列出 12.8Tb/s 与 6.4Tb/s NPO module interface，且包含 external light source 相关管理问题；OCP 会议内容则把 XPO、NPO、CPO 与 reliability/resiliency、open standards 放在一起。这说明产品评估不能只看功耗或带宽密度，还要落实到故障隔离、激光源管理、替换路径、热耦合和跨供应商控制面。[OIF](https://www.oiforum.com/technical-work/current-work/) / [OCP](https://www.opencompute.org/news/explore-22-tracks-at-the-2026-ocp-global-summit/)

### 3. AI fabric：数据移动成为 compute、memory 与 storage 的共同问题

OCP 的教育 webinar 明确将较长上下文、KV-cache 增长和连续推理与 memory/storage/networking 的新要求相连，并讨论 DPU、NVMe-oF、scale-up 与 Ethernet scale-out。其工程含义是：即使同一 fabric 在 microbenchmark 上表现良好，实际 job completion time 仍取决于存储路径、缓存布局、拥塞控制和调度策略；该页面为讨论材料，不构成具体实现的性能证明。[来源](https://www.opencompute.org/events/ocp-educational-webinar/programmable-by-design-building-open-networking-that-evolves-at-the-pace-of-ai/)

## 厂商动态汇总

| 主体 | 本周可核公开信息 | 证据边界 |
|---|---|---|
| AMD | OCP 总结称 Helion 是面向 agentic AI 的开放 rack blueprint，并计划贡献 specification | 规格贡献与伙伴配置计划，不等于已完成客户规模部署 [来源](https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/) |
| NVIDIA | OCP 总结称其向社区贡献 Vera Rubin rack/compute-tray designs，并提及 MGX、DSX 和基础设施工作 | 开放设计/生态信息，不是独立系统性能或采用率证明 [来源](https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/) |
| Meta / OCP 社区 | IcePack、IceCube、Optical Backplane Rack、MetaRoCE、OSPA 被列为 Summit 公开项目 | 需追踪各项目的规格、测试和运维材料 [来源](https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/) |
| OIF 成员生态 | 展示页覆盖 224G/448G CEI、CMIS、co-packaging 与 EEI | 展示不自动构成任意产品组合已经量产互通 [来源](https://www.oiforum.com/meetings-events/oif-interoperability-demos-showcase-displays/) |
| UALink 生态 | 成员目录公开参与者分类 | 成员资格不等于特定版本协议或硬件已验证兼容 [来源](https://ualinkconsortium.org/Members/) |

## 趋势观察

- **规范层次正在成为采购与架构讨论的必答题：** 已发布 IA、informative document、在研项目和 demo 的可验证程度不同，报告与选型应明确标识。
- **光学深化会把控制面和维护面一起带入系统工程：** NPO/CPO 的价值不能脱离外置激光、热、故障定位、替换与供应链来评估。
- **AI 网络不再只服务训练通信：** KV-cache、存储和持续推理使 memory/storage/network 路径共同影响加速器利用率和作业完成时间。
- **开放项目需进入“可操作的证据”阶段：** 对 rack、光背板和交换平台，下一步要找的是版本化规格、互操作矩阵、维护流程和现实 workload 验证。

## 下周关注

1. OIF 是否更新 224G/448G、CMIS 或 NPO 项目的版本与互操作材料。
2. 1600ZR、LPO/NPO/CPO 是否出现具体 host/module 互通或维护性数据。
3. UALink 生态是否披露测试、规范或实现状态的可核材料。
4. OCP 开放 AI networking 项目是否发布可下载规格、遥测或验证方法。
5. AI inference 的 KV-cache/存储路径是否出现可复现实测，而不只是架构讨论。

## 分享卡片

📌 **本周结论：** 224G 已有最新正式接口锚点，448G 与近封装光学仍在把“更高速度”转化为“可管理、可维修、可互操作”的系统能力。面对 AI fabric 宣传，先确认它属于规范、项目、展示还是实际运行证据。

## 来源索引

1. https://www.oiforum.com/technical-work/implementation-agreements-ias/
2. https://www.oiforum.com/documents/informative-documents/
3. https://www.oiforum.com/technical-work/current-work/
4. https://www.opencompute.org/news/explore-22-tracks-at-the-2026-ocp-global-summit/
5. https://www.opencompute.org/events/ocp-educational-webinar/programmable-by-design-building-open-networking-that-evolves-at-the-pace-of-ai/
6. https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/
7. https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/
8. https://www.oiforum.com/meetings-events/oif-interoperability-demos-showcase-displays/
9. https://ualinkconsortium.org/Members/

# 芯片互连与 AI 基础设施周报｜2026-W51

> 覆盖 2026-12-14 至 2026-12-20；于周一生成。本周首日先生成并读取 12 月 14 日日报，抽取其中 `🔥` / `⭐` 条目，并以 OIF、OCP、UALink 与 arXiv 原始公开资料复核。周内后续事项尚未发生，不将路线、活动或标准项目写成既成事实。

## 本周最重要的 5 件事

1. 🔥 **224G 与 448G 的证据层级应严格分开。** CEI 6.0 已是 224G MR/LR 的正式 IA；CEI-448G RTLR 仍是 OIF 新立项目，不能把后者写成已定稿接口。[来源](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/) / [项目公告](https://www.oiforum.com/oif-launches-seven-new-technical-projects-at-q4-member-meeting-reflecting-accelerating-demand-for-next-generation-connectivity/)
2. ⭐ **Optical chiplet 的开放接口开始把光学、封装、测试与运维放进一个工作边界。** OCP workstream 不只谈电气/机械接口，也列出 laser/fiber、系统集成、可靠性及管理。[来源](https://www.opencompute.org/projects/semi-private-workstreams/optical-engine/)
3. 🔥 **UALink 提供了 scale-up 互连的公开边界，但并不是整机互操作证明。** 应区分联盟 FAQ 中的 1.0 规范定位与各供应商可用产品、管理面、拓扑和验证矩阵。[来源](https://ualinkconsortium.org/faq/)
4. ⭐ **光模块遥测正成为 AI fabric 的运营条件。** OCP Enhanced Telemetry Optics R1.0.0 面向 400G、800G、1.6T 的软件可观测性；合规实现与故障改善仍需现场资料验证。[来源](https://www.opencompute.org/wp-content/uploads/2026/10/2026_OCP_Enhanced_Telemetry_Optics_Software_Specification_R1.0.0.pdf)
5. ⭐ **AI 基础设施的互连路线已与 rack 供电、安全和热设计耦合。** OCP LVDC workshop 的主题将这些问题放在同一系统边界内，而非把网络作为独立组件。[来源](https://www.opencompute.org/events/past-events/)

## 本周关键技术进展 3 篇深读

### 1. 224G 的标准基线与 448G 的工程风险不能混为一谈

CEI 6.0 让 224G MR/LR PAM4 有了正式可引用的电接口基线；它有助于统一 transmitter、receiver 与 channel 的讨论语言。448G RTLR 则还在项目阶段，未来还要跨越通道、封装、retiming、测试与互操作验证。设计评审应把“正式 IA”“在研项目”“多厂商展示”“产品可用”分别记录，而不以单个公告替代全链路证据。[CEI 6.0](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/) / [OIF 项目](https://www.oiforum.com/oif-launches-seven-new-technical-projects-at-q4-member-meeting-reflecting-accelerating-demand-for-next-generation-connectivity/)

### 2. CPO/xPO 的关键难点正在从带宽密度扩展到维护与管理

OCP Optical Chiplet 工作把 200G/400G SerDes、D2D、电气/机械接口与 laser、fiber、测试、可靠性、管理并列；SROI 则尝试先定义 optical compute I/O 的应用和评估指标。二者共同表明，光学深入 compute fabric 后，需用可测试性、故障隔离、serviceability 和 telemetry 检验价值，不能只以 PIC 或光引擎的单点性能判断成熟度。[Optical Chiplet](https://www.opencompute.org/projects/semi-private-workstreams/optical-engine/) / [SROI](https://www.opencompute.org/projects/future-technologies-initiative/short-reach-optical-interconnect/)

### 3. AI fabric 的架构选择取决于控制面与系统资源协同

UALink 将 accelerator-to-accelerator 放在 scale-up 域；OCP 的 agentic AI fabric 白皮书讨论 Ethernet scale-up、transport 与 in-network compute；OCS 项目又把开放规格与 SDN 集成列为目标。共同的工程问题是如何管理拓扑、作业通信、故障与重配置，而不是仅比较某一端口或 lane 的速率。公开材料是路线和架构信息，性能收益仍需要具体 workload 与可复现实测支持。[UALink FAQ](https://ualinkconsortium.org/faq/) / [AI Fabric](https://www.opencompute.org/documents/ai-fabric-specialization-for-agentic-ai/) / [OCS](https://www.opencompute.org/projects/networking/optical-circuit-switching/)

## 厂商动态汇总

| 主体 | 本周可核公开信息 | 证据边界 |
|---|---|---|
| OIF | CEI 6.0 已发布；Q4 立项 CEI-448G RTLR、BiDi O-band、external-laser 等工作 | 已发布 IA 与新项目不可等同，均不自动证明产品互通或部署 |
| OCP 社区 | Optical Chiplet、SROI、optics telemetry、OCS 等项目提供公开入口 | 项目页面/规范是工程协作依据，不是供应商认证或运行数据 |
| UALink 联盟 | FAQ 描述 1.0 的 scale-up 定位和规范边界 | 不代表所有成员产品可得、兼容或已完成系统互操作 |
| Meta / OCP 生态 | OCP 回顾列出 IcePack、IceCube、Optical Backplane Rack、MetaRoCE、OSPA | 发布汇总没有提供客户、出货或部署规模证据 |

## 趋势观察

- **标准成熟度需分层治理：** 正式 IA、在研工作、会议 demo 和路线图应有不同的设计决策权重。
- **光互连的可运维性进入核心指标：** telemetry、管理接口、可测试性和维修流程与带宽密度同等重要。
- **scale-up 与 scale-out 正在共用系统级难题：** 控制面、拥塞/错误处理、电力热设计和机架可维护性都不能留到集成末期。
- **论文仍是探索性信号：** THz、coherent-lite、silicon photonics 等实验值得跟踪，但须独立验证封装、良率和系统可靠性。

## 下周关注

1. OIF 是否发布 448G、NPO、CMIS 或 external-laser 相关的版本化草案/IA。
2. OCP Optical Chiplet 与 SROI 是否新增开放接口、测试或管理资料。
3. UALink 是否释出版本、实现或独立互操作证据。
4. OCP 遥测与 OCS 是否出现 reference implementation、测试方法或实际运维数据。
5. IEDM/OFC 相关材料是否给出可复核的热循环、对准公差、故障率或 serviceability 数据。

## 分享卡片

📌 **本周结论：** 互连产业的真正分水岭不只是从 224G 走向 448G，而是能否让接口、光学封装、控制面和 rack 级供电/散热共同变得可验证、可观测、可维护。看到“新项目”时，先确认它是 IA、草案、展示还是产品。

## 来源索引

1. https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/
2. https://www.oiforum.com/oif-launches-seven-new-technical-projects-at-q4-member-meeting-reflecting-accelerating-demand-for-next-generation-connectivity/
3. https://www.opencompute.org/projects/semi-private-workstreams/optical-engine/
4. https://ualinkconsortium.org/faq/
5. https://www.opencompute.org/wp-content/uploads/2026/10/2026_OCP_Enhanced_Telemetry_Optics_Software_Specification_R1.0.0.pdf
6. https://www.opencompute.org/events/past-events/
7. https://www.opencompute.org/projects/future-technologies-initiative/short-reach-optical-interconnect/
8. https://www.opencompute.org/documents/ai-fabric-specialization-for-agentic-ai/
9. https://www.opencompute.org/projects/networking/optical-circuit-switching/
10. https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/

# 芯片互连与 AI 基础设施周报｜2026-W50

> 覆盖 2026-12-07 至 2026-12-13；周一生成。本周首日先生成并读取 12 月 7 日日报，抽取其中 `🔥` / `⭐` 条目，并以 OIF、OCP、UALink 和 arXiv 原始公开资料复核。周内后续事项尚未发生，不将活动或路线图写成事实。

## 本周最重要的 5 件事

1. 🔥 **CEI 6.0 是本周判断 224G 电接口成熟度的首要锚点。** OIF 已发布 224G LR/MR 的正式 IA，界定了 transmitter、receiver 与 channel 要求；这应与产品互操作和系统部署证据分开评估。[来源](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/)
2. ⭐ **光模块远程遥测正从“附加功能”成为 AI fabric 运维接口。** OCP R0.9 的设计目标是把 bare-metal 的 transceiver 端点纳入远程可见性，解决运营者在 link 异常时的盲区。[来源](https://www.opencompute.org/wp-content/uploads/2026/10/2026_OCP-Transparent_Remote_Transceiver_Messaging_Design_Specification_V0.9.0.pdf)
3. 🔥 **UALink 2.0 的公开规范将 scale-up 讨论延伸到 in-network compute。** 需继续观察其具体规范、实现及跨供应商验证，不能以联盟发布直接替代系统兼容性结论。[来源](https://ualinkconsortium.org/news/)
4. ⭐ **OCS、可编程 Ethernet 与光学封装正在共同重塑 AI scale-out 的网络选择。** OCP 的 OCS 子项目强调开放规格和 SDN 集成，说明控制面、调度与可运维性是与带宽并列的评估维度。[来源](https://www.opencompute.org/projects/networking/optical-circuit-switching/)
5. ⭐ **AI 基础设施的交付边界从芯片/模块扩展到 rack 的电力与热设计。** OCP 将 LVDC 的 rack interface、安全保护和整体配电列为 12 月 workshop 主题；会后需追踪是否产生公开规格或测量数据。[来源](https://www.opencompute.org/events/)

## 本周关键技术进展 3 篇深读

### 1. 224G：正式 IA 是接口协作的开始，而非互操作的终点

CEI 6.0 把 224G LR/MR 纳入 Implementation Agreement，给 silicon、connector、cable/backplane 与系统开发提供共同的电气和 jitter 语言。工程评审仍要逐层核验 reach、channel loss、link training、封装与测试矩阵：IA 证明可引用的规范边界，不会自动生成完整系统的互通结果。[OIF IA 清单](https://www.oiforum.com/technical-work/implementation-agreements-ias/) / [CEI 6.0 发布](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/)

### 2. 近封装光学：从器件性能转向 serviceability 与热协同

arXiv 论文从 3D optoelectronics 与 CPO 的系统权衡出发，强调 heterogeneous integration、标准化、维护与热设计。OCP 的 photonics 轨道也同时讨论 XPO/NPO/CPO、可靠性与开放标准。二者共同提示：评价 CPO/NPO 不能只看带宽密度或局部功耗，还要问故障隔离、laser/optical engine 更换、热耦合与管理接口如何落地；论文和会议议程均非量产证明。[论文](https://arxiv.org/abs/2603.21313) / [OCP photonics 轨道](https://www.opencompute.org/news/explore-22-tracks-at-the-2026-ocp-global-summit/)

### 3. AI fabric：遥测与 OCS 把控制面推到架构中心

OCP 的 transceiver messaging 设计把端点状态暴露给远程运营者，OCS 子项目则把 open specification 与 SDN integration 列为目标。它们的共同工程含义是，scale-out 的价值不应只以端口速率衡量，还应看 telemetry 的粒度、故障闭环、调度时延与控制面和既有网络软件的集成。公开资料描述的是目标/设计规范，性能收益仍需可复现实测。[遥测设计规范](https://www.opencompute.org/wp-content/uploads/2026/10/2026_OCP-Transparent_Remote_Transceiver_Messaging_Design_Specification_V0.9.0.pdf) / [OCS 项目](https://www.opencompute.org/projects/networking/optical-circuit-switching/)

## 厂商动态汇总

| 主体 | 本周可核公开信息 | 证据边界 |
|---|---|---|
| OIF 成员生态 | CEI 6.0 发布；ECOC 展示覆盖 224G/448G CEI、CMIS、co-packaging、EEI | IA 与展示不能直接证明任意商用品组合互通或量产 [来源](https://www.oiforum.com/meetings-events/oif-interoperability-demos-showcase-displays/) |
| UALink 联盟 | 2.0 规范及 in-network compute 相关发布 | 联盟发布不等于所有成员产品可用或互操作 [来源](https://ualinkconsortium.org/news/) |
| Meta / OCP 社区 | IcePack、IceCube、Optical Backplane Rack、MetaRoCE、OSPA 为公开项目入口 | 需逐项追踪规格、测试和部署材料 [来源](https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/) |
| NVIDIA / AMD | OCP 总结提及 Vera Rubin rack/compute tray 贡献与 Helion blueprint 计划 | 设计贡献或计划不是客户规模部署、性能或可得性证明 [来源](https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/) |

## 趋势观察

- **接口成熟度需要分层：** CEI 6.0 已有正式 IA；448G、封装光学和相关生态仍要分别核对 framework、项目、demo 和产品证据。
- **可观测性成为光学规模化前提：** 端点遥测、remote access 与 link-failure 闭环将影响 AI fabric 的实际可运营性。
- **光学和电力/热不再是独立子系统：** 高带宽互连的可维护性取决于封装、冷却、供电、控制面和替换流程共同设计。
- **开放项目的下一步是可操作证据：** 应优先寻找可下载版本、互操作矩阵、reference implementation、故障数据和真实 workload 评估。

## 下周关注

1. OCP 的 LVDC Power Distribution Part 2 是否形成可下载材料、接口或安全建议。
2. OIF 是否更新 448G、CMIS、NPO 或 CEI 的项目/互操作资料。
3. UALink 2.0 是否新增可核的实施、验证或管理面材料。
4. OCP 遥测和 OCS 项目是否发布版本化规范、代码或测试方法。
5. CPO/NPO 是否出现可区分于论文/展示的服务性和可靠性数据。

## 分享卡片

📌 **本周结论：** AI 互连的竞争重心正在从“单 lane 更快”走向“规范可引用、端点可观测、系统可维护”。CEI 6.0 提供 224G 的正式基线；而 CPO、OCS、UALink 与 AI rack 的真实价值，还须接受互操作、控制面、热/电和运行数据的联合检验。

## 来源索引

1. https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/
2. https://www.opencompute.org/wp-content/uploads/2026/10/2026_OCP-Transparent_Remote_Transceiver_Messaging_Design_Specification_V0.9.0.pdf
3. https://ualinkconsortium.org/news/
4. https://www.opencompute.org/projects/networking/optical-circuit-switching/
5. https://www.opencompute.org/events/
6. https://www.oiforum.com/technical-work/implementation-agreements-ias/
7. https://arxiv.org/abs/2603.21313
8. https://www.opencompute.org/news/explore-22-tracks-at-the-2026-ocp-global-summit/
9. https://www.oiforum.com/meetings-events/oif-interoperability-demos-showcase-displays/
10. https://www.opencompute.org/news/2026-ocp-global-summit-by-the-numbers/

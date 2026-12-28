# 芯片互连与 AI 基础设施周报｜2026-W53

覆盖时间：2026-12-28 至 2027-01-03；截至 12 月 28 日的周一版，后续日期尚未发生。本周素材已纳入 12 月 28 日日报全部 ⭐ 条目；本期侧重既有公开资料复核，日期较早的公告不视为本周新发布。

## 本周最值得关注的五件事

1. **224G 电互连规范**：OIF 11 月发布 CEI 6.0 LR/MR IA，覆盖背板、铜缆和芯片间电接口；其他 224G 条款仍在推进。[OIF](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/)
2. **光 chiplet 开放接口**：OCP 首个目标是 200G per lane PAM4 linear-drive，2027 年白皮书与后续 400G 和 D2D 接口仍属路线计划。[OCP](https://www.opencompute.org/projects/semi-private-workstreams/optical-engine/)
3. **Scale-up 规范拆分**：UALink 2.0 将 200G 数据链路和物理层与公共规范拆开，同时引入管理和 Chiplet 定义；多厂商合规计划仍待推进。[UALink](https://ualinkconsortium.org/wp-content/uploads/2026/04/UALink-2.0-Specification-PR_FINAL.pdf)
4. **高速接收器实验**：Nature 论文报告 Ge-on-Si 器件超过 448 Gb/s PAM4，使用外部仪器；并非完整商业光模块验证。[Nature 论文](https://www.nature.com/articles/s41586-026-11314-9.pdf)
5. **封装内光 I/O 方案**：Ayar Labs 方案页面描述 TeraPHY 与远程光源的组合；UCIe 为下一代兼容计划，方案性能由提供方陈述。[OCP 产品页](https://www.opencompute.org/marketplace/it-infrastructure/ayar-labs-in-package-optical-i-o-solution/)

## 关键技术深读

### 1. 电接口：速率之外先看信道
CEI 6.0 同时给出发射端、接收端和信道要求，并将 LR 与 MR 分别用于更长距离与中距场景。比较方案时应核对信道损耗、测试条件及编码开销，不能仅以 224G 名称推导系统吞吐。OIF 标称 PAM4 符号率范围是 72–116 Gsym/s；其他条款仍属在研。[OIF 原始公告](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/)

### 2. 光 chiplet：开放接口不等于现成生态
OCP 工作组拟先定义物理尺寸、引脚和电气接口，再扩展速率与 D2D 类型。实际替换还需共同的测试、可靠性、激光和光纤连接方法。2027 年白皮书和标准开发均为计划，尚不能据此认定可互换器件量产。[OCP 工作组](https://www.opencompute.org/projects/semi-private-workstreams/optical-engine/)

### 3. 硅光接收器：器件性能与系统验证分开
Nature 论文报告 300 mm 平台上的 Ge-on-Si 探测器，以及 448 Gb/s PAM4 和 520 Gb/s PAM6 测量。论文说明实验使用外部仪器、未集成 TIA；下一阶段仍需将器件、电子电路、误码预算、封装与可靠性结合评估。[论文原文](https://www.nature.com/articles/s41586-026-11314-9.pdf)

## 厂商与组织动态

| 组织 | 已公开内容 | 状态与边界 |
|---|---|---|
| OIF | CEI 6.0 LR/MR 接口 | 已发布 IA；其他条款仍推进。[公告](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/) |
| OCP | Optical Chiplet 电气和机械接口工作 | 200G 首目标、2027 白皮书均属计划。[工作组](https://www.opencompute.org/projects/semi-private-workstreams/optical-engine/) |
| UALink | Common、DL/PL、管理及 Chiplet 规范 | 联盟发布规范，合规与互操作计划待实施。[公告](https://ualinkconsortium.org/wp-content/uploads/2026/04/UALink-2.0-Specification-PR_FINAL.pdf) |
| Ayar Labs | TeraPHY 与远程光源 | 方案规格由提供方陈述，下一代 UCIe 为计划。[产品页](https://www.opencompute.org/marketplace/it-infrastructure/ayar-labs-in-package-optical-i-o-solution/) |
| Qualcomm | CPO 封装与数据移动挑战 | 厂商技术解读，不代表独立部署验证。[文章](https://www.qualcomm.com/news/onq/2026/12/ai-data-movement-co-packaged-optics) |

本期未核验到满足时间与证据要求的国内厂商新增公告，暂不据旧消息推断新进展。

## 趋势观察

电互连与光互连各自推进：电接口规范降低芯片和信道协同的不确定性，光 chiplet 的开放工作则尝试界定封装边界；两者仍要经过跨供应商测试。UALink 将协议、物理层和管理拆分，也使物理层迭代与系统管理需要分别验证。[UALink 规范](https://ualinkconsortium.org/specification/)

## 下周关注

- OIF 后续 224G 条款及公开互操作测试是否出现可核验进展。[OIF](https://www.oiforum.com/oif-publishes-common-electrical-i-o-cei-6-0-ia-with-new-224g-long-reach-and-medium-reach-specifications/)
- OCP 光 chiplet 白皮书的实际发布与接口范围。[OCP](https://www.opencompute.org/projects/semi-private-workstreams/optical-engine/)
- UALink 合规计划及芯片级实现证据，关注测试条件和互操作范围。[UALink](https://ualinkconsortium.org/specification/)

## 分享卡片

224G 电接口已有部分 IA，光 chiplet 开放接口仍在规划，高速光探测器结果则处于实验阶段。判断技术落地，要把规范、测试条件、供应链和系统部署分开看。

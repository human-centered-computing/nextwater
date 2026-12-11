[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextWater

**状态：仅处于规划及仓库搭建阶段。并不表示已实施、部署、获得研究结果或完成采购。拟由哈兰大学开展首个试点，须获得机构和伦理批准；先使用合成数据，之后邀请农户自愿参加。**

## 目标
面向大学场地和农场的共享水资源管理，包括水库、水井、灌溉和节水。

## 子模块与范围
水源、水库、水表、水位、压力、流量和水质观测；库容平衡、漏水及异常标记、灌溉供水计划和抽水能耗。

## 讨论与研究问题
- 能否使用流量、水位与质量平衡区分泄漏、计划灌溉和仪表误差？
- 维持供水的前提下，依据光伏发电时间安排抽水在水和能耗之间有什么取舍？
- 如何用田间及实验室证据验证作物需水量和水质估算？

## 边界与职责
负责水域资产、水量平衡与供水建议；NextIoT 管理原始信号及安全执行，NextEnergy 管理能耗核算，NextGeo 管理场地几何，NextAgro 管理作物需水及农艺。不得颁发水安全证明、直接投药、无约束地操纵泵阀或混用饮水、游泳、养鱼和灌溉回路。

## 拟定的首个里程碑
模拟水井、水库、进出流量和灌区；计算库容平衡，提示低水位和渗漏，仿真比较手动计划和光伏感知计划。标注传感器数值为实测、估算或实验室确认。

## 拟定的评估与验收
合成水量平衡符合测试用例 2% 容差；识别预设的渗漏和低水位情景，水位或压力缺失、无效时阻止指令；测试本地人工接管；在不影响送水量及安全的前提下相对基线比较 m³ 与 kWh/m³。

## 设计依赖（并非运行时集成）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextFlow](https://github.com/human-centered-computing/nextflow) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextRole](https://github.com/human-centered-computing/nextrole)

**预期使用方:** [NextAgro](https://github.com/human-centered-computing/nextagro)

## 相关工作与参考资料
- 独立产品仓库: [NextWater](https://github.com/human-centered-computing/nextwater)
- 规范分析: [NWATER-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextWater/ANALYSIS.md)
- 研究讨论: [NextAgora / NextWater](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-water)
- 框架规范: [NextWater](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextWater)

协同提交的文档拉取请求通过审核并合并后，主分支上的规范链接方可使用。

**参考资料（2026-12-06 核查；候选资料，并非获批版本）:**
- [EPA EPANET](https://www.epa.gov/water-research/epanet)
- [FAO CROPWAT](https://www.fao.org/land-water/land/land-governance-and-planning/land-resources-planning-toolbox/detail/crop-water-and-irrigation-requirements-program-of-fao-%28cropwat%29/en)
- [FAO WaPOR](https://www.fao.org/land-water/resources/tools/databases/wapor/en)

实施前须登记负责维护人员和独立审查人员。文档由 AI 协助编写；研究问题与验收目标属于提案，不是研究结论。

HCC 的默认软件许可证为 AGPL-3.0。模型、数据集及导入资源可能适用其他许可证和权限。未复制第三方代码或数据。

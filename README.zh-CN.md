[English](README.md) | [简体中文](README.zh-CN.md)

# SafeTrace 资产安全决策支持原型

[SafeTrace 创业计划书（中文原稿）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-business-plan-zh-public.pdf) · [SafeTrace 创业计划书（英文译版）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-business-plan-en.pdf)

SafeTrace 是面向电动自行车、跨境行李和高价值设备的交互原型。项目在基础 GPS/北斗定位概念上增加了设备状态、轨迹回放、电子围栏事件、分级提醒和用户响应流程。

SafeTrace 作为北京市级大学生创新创业训练计划项目完成，获评**优秀结项**，并获得**人民币 15,000 元校级创业项目资助**。

![SafeTrace 多场景资产守护控制台与移动端界面](docs/system-showcase.png)

*英文界面由 SafeTrace 原始项目成果站渲染得到，在同一视图中呈现网页控制台、移动端追踪、设备状态、电子围栏、轨迹回放与响应操作。界面中的路线和状态均为模拟数据。*

## 原型功能

- 在电动自行车、行李和高价值设备场景之间切换。
- 展示模拟设备状态、移动路线和事件日志。
- 模拟电子围栏、异常移动、低电量和 SOS 事件。
- 结合资产类型、移动环境、设备状态和时间信息生成可解释的规则风险提示。
- 在风险等级旁给出响应建议与隐私提示。

## 项目材料

项目由中国高校创业训练计划组织，正式材料以中文提交。下列英文译本供国际审阅。

- [SafeTrace 结题报告公开节选（英文译版）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-completion-report-en-public-excerpt.pdf)。
- [SafeTrace 结题报告公开节选（中文原稿）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-completion-report-zh-public-excerpt.pdf)（第 1–7 页）：删除了没有填写内容的校内评审页。
- [SafeTrace 优秀结项证书（中文原件）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/safetrace-outstanding-completion-certificate.pdf)：证书明确记载项目级别为市级、鉴定等级为优秀。

## 查看方式

克隆或下载仓库后，在浏览器中打开 `prototype/index.html`。原型由静态 HTML、CSS 和 JavaScript 构成，无需构建。

## 个人职责

本人在五人团队中负责技术方向，并参与产品规划、原型架构、场景设计、规则逻辑、可行性分析、验证和最终材料整理。主导开发和维护 JavaScript 交互原型，包括路线回放、电子围栏与 SOS 事件、设备状态、结构化日志和可解释响应建议。项目进度与财务统筹由团队协作完成。

## 场景验证与结论

团队用电动自行车、行李和高价值资产三个模拟场景，验证了从事件感知、风险判断到响应建议的完整流程。原型会显示风险等级、判断依据和建议操作。

## 项目边界

公开原型中的路线、设备读数、事件日志和看板数值均为模拟数据。项目完成到产品概念和交互原型阶段，不代表已实现硬件量产、真实销售或大规模用户验证。仓库提供可运行原型、项目材料与官方结项佐证。


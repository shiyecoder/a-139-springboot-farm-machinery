# 基于SpringBoot+Vue的智慧农场农机管理信息系统

**项目编号** `A-139`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-139，基于SpringBoot+Vue的智慧农场农机管理信息系统」。具体材料以回复为准。

## 项目简介

本系统为毕业设计项目，旨在构建一套 智慧农场农机管理信息系统。系统采用前后端分离架构，实现对农机设备的基础信息管理、状态监控、任务调度、维护记录和数据统计等功能，能够完整演示农机管理的核心业务流程。

为管理员提供用户、角色、任务、Machine、Field、报修等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- 不同角色登录后看到不同的菜单和页面。
- 后端接口做基础的权限校验。
- 不需要复杂的动态权限配置，写死两个角色即可。

#### 核心功能

**设计原则**

- **工作量充足**　涵盖用户管理、农机管理、任务调度、维护管理、数据看板等多个模块，体现完整的工程能力。
- **功能务实**　每个模块做到能正常增删改查 + 流程跑通即可，不做过度复杂的业务逻辑。
- **演示友好**　系统预置演示数据，能完整走通从登录到查看报表的全流程。

**监控大屏**

使用百度地图或高德地图 JS API，在地图上放置标记点。农机的经纬度坐标在数据库中预置固定值即可（模拟数据）。不需要真实 GPS 实时定位，用模拟数据演示效果即可。不同状态的农机用不同颜色的图标区分。

**作业参数展示**

作业参数为模拟数据，直接存在数据库中。做成简洁的信息卡片展示即可。

**维修管理**

提交维修申请时，关联农机状态自动变为"故障"。维修完成时，农机状态恢复为"闲置"。维修记录关联到具体农机，在农机详情中可查看历史维修记录。

**保养计划（简化版）**

保养计划只需记录"农机 + 保养内容 + 下次保养日期"。提醒功能只需在列表中对即将到期的记录做颜色高亮即可，不需要做推送通知。

地块在创建任务时作为下拉选项关联。

**报表查询**

数据从后端接口聚合查询，用简单的 SQL 统计即可。不需要做报表导出，能在页面上看到图表即可满足演示要求。

**设计要求**

表结构遵循基本的数据库范式。外键关系清晰（用户-任务、农机-任务、农机-维修等）。

共计 12 个页面，涵盖前端路由、组件封装、表单校验、接口对接等完整的前端工程工作量。

必做功能 20 项，选做功能 4 项，共计 24 项。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 业务流程与规则

**农机状态**

列表中用不同颜色标签区分状态。状态变更记录不需要单独做日志，在任务和维修模块中自然体现。

**任务状态流转**

- **执行中**　农机正在执行该任务，关联农机状态变为"作业中"。
- **已完成**　任务执行完毕，关联农机状态恢复"闲置"。
- 通过按钮操作进行状态变更（如"开始执行""完成任务""取消任务"）。
- 任务状态变更时联动更新农机状态。
- 不需要做复杂的调度算法或冲突检测，手动选择分配即可。

#### 系统设计

- **其他**　ECharts（图表可视化）、百度地图/高德地图 API（地图展示）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:11](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/01.jpg)
[![演示视频 00:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/02.jpg)

[![演示视频 00:36](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/03.jpg)
[![演示视频 00:54](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/04.jpg)

[![演示视频 01:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/05.jpg)
[![演示视频 01:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/06.jpg)

[![演示视频 01:49](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/07.jpg)
[![演示视频 02:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/08.jpg)

[![演示视频 02:59](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/09.jpg)
[![系统登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-139/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-139」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

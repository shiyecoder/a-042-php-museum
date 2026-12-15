# 基于PHP的博物馆管理系统

**项目编号** `A-042`  
**技术栈** 见项目说明

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-042，基于PHP的博物馆管理系统」。具体材料以回复为准。

## 项目简介

本系统是一个基于工作流思想的博物馆信息管理系统，分为 门户前台（面向公众用户）与 管理后台（面向管理员/工作人员）。后端使用 PHP + MySQL，前端使用 HTML/CSS/JavaScript（原生 + ECharts）。

**配色**　商业化深蓝灰 + 金色点缀（禁用紫色和橙色）。

为管理员提供认证、角色、分类、菜单、用户、收藏等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **超级管理员**　拥有所有菜单与功能权限。
- **管理员**　除"菜单管理"和"角色分配菜单"中菜单管理选项外的全部权限。
- **普通用户/访客**　通过门户网站浏览藏品、新闻公告、搜索藏品。
- **实现 RBAC**　用户 → 角色 → 菜单。菜单根据当前登录用户的角色权限动态加载。

#### 核心功能

**后台管理（admin）**

- **首页仪表盘**　5-7 个 ECharts 图表（藏品总数概览卡、藏品分类分布饼图、藏品状态柱图、月度入库趋势折线图、展览统计、外借趋势、用户增长），单屏显示。
- **藏品信息管理**　增删改查，列表分页，搜索（名称、分类、状态、年代），上传藏品图片。
- **藏品入库/入藏管理**　登记入藏单据（藏品、入藏方式、来源、入藏日期、经办人）。
- **藏品保管与状态管理**　保管位置、保管员、状态变更（在库/展览/外借/修复/损毁）。
- **藏品展览/外借管理**　展览创建（名称、起止日期、地点、关联藏品）。外借登记（借出方、归还日期、状态）。
- **公告/资讯管理**　发布、编辑、删除新闻公告，封面图上传。
- **系统用户管理**　用户 CRUD、重置密码、分配角色、启用/禁用。

- **首页**　轮播、馆藏推荐、最新公告、特色展览。

**通用要求**

所有列表分页（默认 10 条/页）。所有图片字段使用上传组件（不接受 URL 输入）。时间统一通过全局 format_time() 函数处理。测试数据时间分布到多日，每张表 ≥ 10 条。

**页面结构与交互**

- **所有页面共用同一套版式**　顶部为 navbar 导航条（品牌名 + 菜单 + 当前用户），主体为内容区，管理端页面在左侧多一列功能菜单，窄屏时自动收起。
- frontend/admin/dashboard.html｜仪表盘 - 博物馆管理后台 —— 管理端首页页面，内联脚本 3 段负责数据渲染。
- frontend/admin/register.html｜注册 - 华夏博物馆管理系统 —— 注册页页面，内联脚本 2 段负责数据渲染。
- frontend/admin/role.html｜角色管理 —— 管理端列表页页面，数据表格列为 ID、角色名、编码、状态、备注、创建时间、操作，内联脚本 3 段负责数据渲染。

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。登录态校验通过装饰器注入到每个接口函数上。

本系统前端为静态页面，未使用前端框架，页面之间通过超链接跳转，数据由后端模板或接口直接渲染。

#### 可演示的业务场景

**测试与验收**

列表分页、搜索、CRUD、文件上传、权限控制全测试。登录注册重做并提供主题背景图。

## 界面截图

[![门户首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-042/10.jpg)

图片来自项目原始截图、项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

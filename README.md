# 基于SpringBoot+Vue的旅游网站管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款融合智能行程推荐与国风视觉体验的旅游网站综合服务平台，针对传统旅游平台路线商品分散、攻略游记互动不足以及个性化出行规划耗时等痛点，将旅游攻略浏览、团购路线与商品下单、游记分享审核、会员专属折扣及 AI 智能推荐整合于统一工程中，构建“攻略种草—智能规划—团购下单—游记沉淀”的完整业务闭环。

系统采用 Spring Boot + Vue3 + TypeScript 前后端分离架构，支持普通用户、会员用户与管理员三类角色协同使用并实现登录自动分流；内置团购订单状态管理、会员权益与定制服务校验、游记发布审核流转及 AI 推荐日志留存等核心规则，适合作为毕业设计、课程设计与智慧文旅平台开发参考。

## 主要功能模块

- **多角色登录与用户体系**：支持普通用户、会员用户与管理员统一入口登录并按角色自动路由分流，后台提供用户账号管理、管理员维护及密码修改功能
- **门户首页与公告展示**：提供国风界面导航、轮播大图推荐、最新系统公告滚动展示以及热门攻略、精品路线与团购商品的一站式聚合浏览
- **旅游攻略与互动收藏**：支持目的地攻略检索与标签筛选，详情页提供点赞、评论及收藏交互，用户可在个人中心集中管理已收藏的攻略内容
- **旅游路线与团购下单**：涵盖精品旅游路线与旅游商品的上下架管理及团购展示，支持用户在线下单购买并在我的订单中追踪订单状态变化
- **游记创作与审核发布**：支持用户在线编写、发布与管理个人旅行游记，管理员可在后台对用户提交的游记内容进行统一审核与上下架治理
- **会员权益与定制服务**：构建会员等级中心，提供会员专属折扣商品购买、会员权益查看以及面向会员的个性化定制旅游服务申请功能
- **AI 智能行程推荐**：接入大模型接口并记录推荐日志，根据会员或用户的出行偏好与预算条件自动生成专属旅行推荐方案供参考选用
- **意见反馈与公告运营**：用户可通过前台提交系统意见反馈，管理员在后台统一查看并回复反馈信息，同时支持系统公告的发布与编辑维护
- **管理后台数据看板**：提供后台运营首页概览，集成用户规模、订单统计、攻略与商品数据汇总展示，辅助管理员高效掌握平台日常运营动态

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis-Plus + Knife4j + Hutool + Lombok
- **前端**：Vue 3.5 + TypeScript + Vue Router + Pinia + Element Plus + Vite
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/03-%E6%97%85%E6%B8%B8%E6%94%BB%E7%95%A5.png" alt="03-旅游攻略" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/04-%E6%97%85%E6%B8%B8%E5%9B%A2%E8%B4%AD.png" alt="04-旅游团购" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/05-%E6%88%91%E7%9A%84%E8%AE%A2%E5%8D%95.png" alt="05-我的订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/06-%E6%88%91%E7%9A%84%E6%94%B6%E8%97%8F.png" alt="06-我的收藏" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/07-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5.png" alt="07-管理后台首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/08-%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86.png" alt="08-用户管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/travelmanage/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）

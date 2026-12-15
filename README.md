# 基于Vue的企业合同质量检测智能审核系统

**项目编号** `A-253`  
**技术栈** Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-253，基于Vue的企业合同质量检测智能审核系统」。具体材料以回复为准。

## 项目简介

用户填写少量关键信息（合同名称、甲乙方、主体、描述等）后，系统可一键生成结构化合同正文并支持导出为 DOCX。

通过「智能信息卡片」仪表盘，将概览统计、风险 Top 合同、风险等级分布、AI 综合洞察、待办事项等信息以可拖拽、可固定、可折叠的卡片形式集中展示。

为管理员提供车辆、合同、质检、登录、上传、Changepasswordbycode等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。
- 本系统采用单一普通用户角色 + 内置 master 管理员的设计，所有注册用户均可访问完整功能，差异主要体现在数据归属（每条 quality_results 与 contracts 都关联 user_id，仅展示属于本人的数据）。

#### 核心功能

- **AI 深度集成**　合同审查、合同起草、智能问答、洞察生成均由阿里云百炼 qwen-plus 大模型驱动，并在 Prompt 中强制要求模型引用具体法律条款。

**合同审查 ContractReview.vue**

- **上传卡片**　el-upload 拖拽框，支持 jpg/jpeg/png/pdf/doc/docx，最大 10MB。选中后展示文件名。
- **进度区**　在 currentStage === 'processing' 时展示，按 handleProcessStep 推进。

- **路径**　/editword，使用 Quill / TinyMCE 实现合同文本在线编辑。

- **媒体查询断点**　@media (max-width: 1200px) 卡片 span 自适应。@media (max-width: 720px) 单列堆叠。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　文件名 / 文件路径 / 文件大小(字节) / 合同内容 / 上传用户ID / 创建时间。

Prompt 中明确要求模型在第 8 节（风险条款解读）和第 9 节（核心条款解读）的每一条都标注「依据：《中华人民共和国 XX 法》第 XX 条」，并禁止编造条号。

输入框支持「Enter 发送 · Ctrl+Enter 换行」，并在请求中维持 loading 状态展示骨架动画。

幂等的关键是「title + source='ai' + related_contract_id 组合查询是否已存在」，保证多次点击「AI 生成待办」按钮不会产生重复记录。

页面挂载时 loadPrefs() 与默认配置合并，丢失或新增的卡片自动按默认顺序补齐，保证版本升级时不会丢卡片。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

前端通过 getLoginStatus 接口检查会话状态。JWT 在客户端缓存，供需要无状态认证的场景使用。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/02.jpg)

[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/03.jpg)
[![演示视频 00:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/04.jpg)

[![邮箱验证页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/05.jpg)
[![合同审查上传页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/06.jpg)

[![合同审查上传页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/07.jpg)
[![合同审查基本信息页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/08.jpg)

[![合同起草页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/09.jpg)
[![合同分析页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-253/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-253」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

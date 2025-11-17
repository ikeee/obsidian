# 学校PPT资源管理系统 产品需求文档(PRD)

## 一、语言与项目信息

### 1.1 文档语言
中文(简体)

### 1.2 编程语言与技术栈
- **前端框架**: Shadcn-ui + TypeScript + Tailwind CSS
- **后端服务**: Supabase (提供认证、数据库、文件存储、实时更新等服务)
- **开发模式**: 全栈Web应用

### 1.3 项目名称
`ppt_resource_management_system` (学校PPT资源管理系统)

### 1.4 原始需求重述
为学校开发一个PPT收集、整合和搜索的应用平台,服务约200名教师用户。系统需要解决当前PPT资源分散、查找困难、复用率低、缺乏统一管理的核心痛点。主要功能包括:用户认证系统、PPT文件上传和存储管理、PPT内容提取和全文检索、多维度筛选和搜索功能、资源分类和标签系统、用户权限管理。技术栈采用Supabase作为后端,前端使用Shadcn-ui、TypeScript和Tailwind CSS。

---

## 二、产品定义

### 2.1 产品目标

本产品旨在构建一个集中化、智能化、易用的校本PPT课件资源管理平台,实现以下三大核心目标:

1. **资源沉淀与复用**: 建立统一的校本PPT资源中心,将分散在教师个人电脑中的优质课件集中存储和管理,形成学校的知识资产,提高资源复用率达60%以上

2. **效率提升与智能检索**: 通过强大的全文检索和多维度筛选功能,帮助教师在5秒内找到所需课件内容,将平均备课时间缩短40%,大幅提升教学准备效率

3. **协作共享与创新**: 打破教师间的资源壁垒,营造开放协作的教研氛围,促进优质教学资源的流通与二次创新,推动教学质量整体提升

### 2.2 用户故事

**故事1: 快速查找相关课件**
- **角色**: 张老师(高中数学教师)
- **需求**: 作为一名数学教师,我希望能够通过关键词快速搜索到其他老师分享的"函数"相关PPT课件
- **价值**: 这样我就可以参考同事的优秀案例,节省备课时间,并获得新的教学思路

**故事2: 上传并分享优质课件**
- **角色**: 李老师(初中语文教师)
- **需求**: 作为一名有多年教学经验的教师,我希望能够方便地上传我精心制作的课件,并添加学科、年级、章节等标签
- **价值**: 这样我的教学成果可以被更多同事看到和使用,实现知识共享,同时也能获得同行的反馈和认可

**故事3: 按学科和年级筛选资源**
- **角色**: 王老师(新入职的初中英语教师)
- **需求**: 作为一名新教师,我希望能够按照"初中-英语-七年级-上册"这样的层级筛选课件资源
- **价值**: 这样我可以快速找到适合我教学进度的课件,降低备课难度,更快适应教学工作

**故事4: 收藏和管理常用课件**
- **角色**: 赵老师(高中物理教师)
- **需求**: 作为一名教师,我希望能够收藏我常用的优质课件,并在个人空间中进行管理
- **价值**: 这样我可以快速访问我需要的资源,不必每次都重新搜索,提高工作效率

**故事5: 查看课件使用统计**
- **角色**: 教务处主任
- **需求**: 作为教务管理者,我希望能够查看各学科课件的上传数量、下载次数等统计数据
- **价值**: 这样我可以了解资源库的使用情况,评估教师参与度,为教学资源建设提供决策依据

### 2.3 竞品分析

#### 竞品1: 百度文库(教育版)
**优势**:
- 海量的文档资源,覆盖各个学科和年级
- 强大的搜索引擎技术,检索准确度高
- 支持在线预览和下载多种格式文档

**劣势**:
- 资源质量参差不齐,需要花时间筛选
- 部分优质资源需要付费或会员才能下载
- 缺乏校本化定制,无法满足学校特定需求
- 数据存储在公有云,存在信息安全隐患

#### 竞品2: 学科网
**优势**:
- 专注教育领域,资源分类清晰(按学科、年级、教材版本)
- 有专业团队审核资源质量
- 提供配套的教学设计和练习题

**劣势**:
- 需要购买会员才能使用完整功能
- 资源以外部来源为主,缺少校本特色
- 不支持学校内部的协作和分享机制
- 无法与学校现有IT基础设施(如群晖NAS)整合

#### 竞品3: 钉钉文档(企业网盘)
**优势**:
- 支持团队协作和文件共享
- 权限管理灵活,可设置不同访问级别
- 与钉钉生态整合,便于组织内沟通
- 支持多种文件格式的在线预览

**劣势**:
- 通用型网盘,缺乏针对PPT课件的专门优化
- 搜索功能较弱,无法进行PPT内容的全文检索
- 缺少教育场景的分类体系(学科、年级等)
- 无法提取PPT内部文本进行智能分析

#### 竞品4: 希沃白板(教学资源平台)
**优势**:
- 专为教育场景设计,界面友好
- 提供丰富的教学工具和互动功能
- 支持课件在线编辑和演示
- 有活跃的教师社区,资源更新快

**劣势**:
- 主要针对希沃品牌硬件设备,生态封闭
- 需要依赖云端服务,对网络要求高
- 不支持私有化部署,数据安全性存疑
- 对传统PPT格式的支持有限

#### 竞品5: SharePoint(微软)
**优势**:
- 企业级文档管理系统,功能强大
- 支持私有化部署,数据安全可控
- 权限管理精细,支持复杂的组织架构
- 与Office套件深度整合

**劣势**:
- 系统复杂,学习成本高,不适合普通教师使用
- 部署和维护成本高,需要专业IT团队
- 界面不够友好,用户体验一般
- 缺少针对教育场景的优化功能

#### 竞品6: 群晖Drive(Synology)
**优势**:
- 学校已有群晖NAS设备,无需额外硬件投入
- 支持私有云存储,数据完全自主可控
- 文件同步和共享功能完善
- 支持多平台客户端(Web、桌面、移动端)

**劣势**:
- 通用文件管理工具,缺少教育场景定制
- 搜索功能基础,无法进行PPT内容全文检索
- 缺少学科、年级等教育专属分类维度
- 用户界面相对传统,交互体验有待提升

#### 竞品7: 石墨文档(企业版)
**优势**:
- 支持多人在线协作编辑
- 界面简洁现代,用户体验好
- 支持多种文档格式导入导出
- 有完善的权限和分享机制

**劣势**:
- 主要针对在线文档编辑,对PPT支持有限
- 需要依赖云端服务,不支持完全私有化部署
- 搜索功能主要针对文本,无法深度解析PPT结构
- 缺少教育行业的专业功能

### 2.4 竞品象限图

```mermaid
quadrantChart
    title "教育资源管理系统竞品分析"
    x-axis "低功能完整度" --> "高功能完整度"
    y-axis "低易用性" --> "高易用性"
    quadrant-1 "理想区域"
    quadrant-2 "功能强但难用"
    quadrant-3 "需要改进"
    quadrant-4 "易用但功能弱"
    "百度文库": [0.75, 0.70]
    "学科网": [0.68, 0.65]
    "钉钉文档": [0.55, 0.72]
    "希沃白板": [0.62, 0.68]
    "SharePoint": [0.85, 0.35]
    "群晖Drive": [0.50, 0.55]
    "石墨文档": [0.58, 0.78]
    "我们的目标产品": [0.72, 0.75]
```

**分析说明**:
- **功能完整度维度**: 评估系统是否具备PPT管理、搜索、分类、权限控制等核心功能
- **易用性维度**: 评估系统的学习成本、操作便捷性、界面友好度
- **我们的定位**: 在保证功能完整的同时,重点优化用户体验,打造易用且功能强大的教育资源管理平台

---

## 三、技术规格说明

### 3.1 需求分析

#### 3.1.1 功能性需求

**1. 用户认证与权限管理**
- 系统必须支持教师用户的注册、登录、登出功能
- 必须基于Supabase Auth实现安全的身份认证机制
- 必须支持密码找回和重置功能
- 应该支持角色分级(普通教师、学科组长、管理员)
- 应该实现基于角色的权限控制(RBAC)

**2. PPT文件上传与存储**
- 系统必须支持PPT/PPTX格式文件的上传
- 单个文件大小限制应该在50MB以内
- 必须基于Supabase Storage实现文件存储
- 应该支持批量上传功能(一次最多10个文件)
- 应该显示上传进度和状态反馈
- 可以支持拖拽上传方式

**3. PPT内容提取与索引**
- 系统必须能够提取PPT文件中的文本内容
- 必须提取幻灯片标题、正文、备注等文本信息
- 应该提取PPT的元数据(作者、创建时间、修改时间等)
- 可以提取PPT中的图片信息(数量、类型)
- 必须建立全文索引以支持快速检索

**4. 资源分类与标签系统**
- 系统必须支持按学科分类(语文、数学、英语、物理、化学、生物、历史、地理、政治等)
- 必须支持按年级分类(初一至初三、高一至高三)
- 必须支持按学期分类(上学期、下学期)
- 应该支持按教材版本分类(人教版、苏教版等)
- 必须支持自定义标签功能
- 应该支持标签的层级结构(如:数学>函数>二次函数)

**5. 搜索与筛选功能**
- 系统必须支持关键词全文搜索
- 必须支持多维度组合筛选(学科+年级+学期)
- 应该支持搜索结果的排序(按上传时间、下载次数、相关度)
- 应该支持搜索历史记录
- 可以支持高级搜索(精确匹配、模糊匹配、排除关键词)
- 应该在搜索结果中高亮显示匹配的关键词

**6. 资源浏览与预览**
- 系统必须支持PPT文件的在线预览
- 应该支持缩略图展示
- 必须显示文件基本信息(文件名、大小、上传者、上传时间)
- 应该显示文件的下载次数和收藏次数
- 可以支持幻灯片逐页预览

**7. 资源下载与收藏**
- 系统必须支持PPT文件的下载功能
- 应该记录下载历史
- 必须支持资源收藏功能
- 应该提供个人收藏夹管理
- 可以支持批量下载功能

**8. 个人中心与资源管理**
- 系统必须提供个人中心页面
- 必须显示用户上传的所有资源
- 应该支持对自己上传资源的编辑(修改标签、描述等)
- 应该支持删除自己上传的资源
- 必须显示用户的收藏列表
- 应该显示用户的下载历史

**9. 统计与分析(管理员功能)**
- 系统应该提供资源上传统计(按学科、年级、时间)
- 应该提供资源下载统计
- 应该提供用户活跃度统计
- 应该提供热门资源排行榜
- 可以提供数据可视化图表

#### 3.1.2 非功能性需求

**1. 性能需求**
- 系统必须支持200个并发用户同时在线
- 搜索响应时间必须在2秒以内
- 页面加载时间应该在3秒以内
- 文件上传速度应该达到网络带宽的80%以上

**2. 可用性需求**
- 系统可用性应该达到99.5%以上
- 必须提供友好的错误提示和操作引导
- 界面设计应该符合教师用户的使用习惯
- 应该支持主流浏览器(Chrome、Edge、Safari、Firefox)

**3. 安全性需求**
- 必须实现用户身份认证和授权
- 必须对敏感数据进行加密存储
- 应该实现文件访问权限控制
- 应该记录关键操作日志
- 必须防止SQL注入、XSS等常见安全漏洞

**4. 可扩展性需求**
- 系统架构应该支持未来功能扩展
- 应该预留与其他系统(如教务系统)对接的接口
- 数据库设计应该考虑未来数据增长

**5. 兼容性需求**
- 必须支持PPT和PPTX格式
- 应该兼容不同版本的Office文件
- 界面应该支持响应式设计,适配不同屏幕尺寸

### 3.2 需求池(按优先级排序)

#### P0 - 必须实现(MVP核心功能)

| 需求ID | 需求描述 | 优先级 | 预计工作量 |
|--------|---------|--------|-----------|
| REQ-001 | 用户注册、登录、登出功能(基于Supabase Auth) | P0 | 3天 |
| REQ-002 | PPT/PPTX文件上传功能(基于Supabase Storage) | P0 | 3天 |
| REQ-003 | 文件列表展示(网格视图/列表视图) | P0 | 2天 |
| REQ-004 | 基本搜索功能(按文件名搜索) | P0 | 2天 |
| REQ-005 | 文件下载功能 | P0 | 1天 |
| REQ-006 | 资源分类(学科、年级、学期)三级分类 | P0 | 3天 |
| REQ-007 | 筛选功能(按学科、年级、学期筛选) | P0 | 2天 |
| REQ-008 | 个人中心-我的上传 | P0 | 2天 |
| REQ-009 | 文件基本信息展示(文件名、大小、上传者、时间) | P0 | 1天 |
| REQ-010 | 响应式界面设计(支持桌面和平板) | P0 | 3天 |

**P0需求总计**: 22天

#### P1 - 应该实现(重要功能)

| 需求ID | 需求描述 | 优先级 | 预计工作量 |
|--------|---------|--------|-----------|
| REQ-011 | PPT内容提取(文本、标题、备注) | P1 | 5天 |
| REQ-012 | 全文检索功能(基于提取的文本内容) | P1 | 4天 |
| REQ-013 | 自定义标签系统 | P1 | 3天 |
| REQ-014 | 资源收藏功能 | P1 | 2天 |
| REQ-015 | 个人中心-我的收藏 | P1 | 2天 |
| REQ-016 | 文件在线预览(基础版) | P1 | 4天 |
| REQ-017 | 批量上传功能(最多10个文件) | P1 | 2天 |
| REQ-018 | 上传进度显示 | P1 | 2天 |
| REQ-019 | 搜索结果排序(按时间、相关度) | P1 | 2天 |
| REQ-020 | 密码找回功能 | P1 | 2天 |
| REQ-021 | 角色权限管理(教师/管理员) | P1 | 3天 |
| REQ-022 | 资源编辑功能(修改标签、描述) | P1 | 2天 |
| REQ-023 | 资源删除功能(仅自己上传的) | P1 | 1天 |
| REQ-024 | 下载次数统计 | P1 | 2天 |

**P1需求总计**: 36天

#### P2 - 可以实现(锦上添花功能)

| 需求ID | 需求描述 | 优先级 | 预计工作量 |
|--------|---------|--------|-----------|
| REQ-025 | 拖拽上传 | P2 | 2天 |
| REQ-026 | 缩略图生成和展示 | P2 | 3天 |
| REQ-027 | 高级搜索(精确匹配、排除关键词) | P2 | 3天 |
| REQ-028 | 搜索历史记录 | P2 | 2天 |
| REQ-029 | 搜索关键词高亮 | P2 | 1天 |
| REQ-030 | 批量下载功能 | P2 | 2天 |
| REQ-031 | 个人中心-下载历史 | P2 | 2天 |
| REQ-032 | 管理员后台-资源统计 | P2 | 4天 |
| REQ-033 | 管理员后台-用户管理 | P2 | 3天 |
| REQ-034 | 热门资源排行榜 | P2 | 2天 |
| REQ-035 | 数据可视化图表(Echarts) | P2 | 3天 |
| REQ-036 | 教材版本分类 | P2 | 2天 |
| REQ-037 | 标签层级结构 | P2 | 3天 |
| REQ-038 | PPT元数据提取(作者、创建时间等) | P2 | 2天 |
| REQ-039 | 幻灯片逐页预览 | P2 | 4天 |
| REQ-040 | 移动端适配优化 | P2 | 3天 |

**P2需求总计**: 41天

### 3.3 UI设计草图

#### 3.3.1 整体布局结构

```
┌─────────────────────────────────────────────────────────┐
│  Header: Logo | 搜索框 | 上传按钮 | 用户头像/菜单          │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────┐  ┌───────────────────────────────────┐ │
│  │             │  │                                   │ │
│  │  侧边栏:    │  │         主内容区                  │ │
│  │             │  │                                   │ │
│  │  - 首页     │  │  筛选条件栏                       │ │
│  │  - 学科分类 │  │  ┌─────┬─────┬─────┬─────┐       │ │
│  │    · 语文   │  │  │学科 │年级 │学期 │标签 │       │ │
│  │    · 数学   │  │  └─────┴─────┴─────┴─────┘       │ │
│  │    · 英语   │  │                                   │ │
│  │    · ...    │  │  资源展示区(网格/列表视图)        │ │
│  │  - 年级分类 │  │  ┌────┐ ┌────┐ ┌────┐ ┌────┐    │ │
│  │  - 我的资源 │  │  │PPT │ │PPT │ │PPT │ │PPT │    │ │
│  │  - 我的收藏 │  │  │缩略│ │缩略│ │缩略│ │缩略│    │ │
│  │  - 上传历史 │  │  │图  │ │图  │ │图  │ │图  │    │ │
│  │             │  │  └────┘ └────┘ └────┘ └────┘    │ │
│  └─────────────┘  │  [标题] [标题] [标题] [标题]      │ │
│                    │  [信息] [信息] [信息] [信息]      │ │
│                    │                                   │ │
│                    │  分页控件                         │ │
│                    └───────────────────────────────────┘ │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

#### 3.3.2 主要页面说明

**1. 登录/注册页面**
- 简洁的表单设计,包含邮箱和密码输入框
- 提供"记住我"和"忘记密码"选项
- 显示学校Logo和系统名称
- 使用Shadcn-ui的Card和Form组件

**2. 首页/资源浏览页**
- 顶部搜索栏:支持关键词搜索,带搜索建议
- 左侧导航栏:学科、年级、我的资源等分类
- 主内容区:
  - 筛选条件栏(学科、年级、学期、标签下拉选择)
  - 视图切换按钮(网格视图/列表视图)
  - 排序选项(最新上传、最多下载、相关度)
  - 资源卡片展示:缩略图、标题、上传者、时间、下载次数
  - 分页组件

**3. 资源详情页**
- 左侧:PPT预览区(显示幻灯片缩略图或在线预览)
- 右侧:
  - 文件基本信息(文件名、大小、格式)
  - 分类和标签
  - 上传者信息和上传时间
  - 下载次数和收藏次数
  - 操作按钮(下载、收藏、编辑、删除)
  - 文件描述和备注

**4. 上传页面**
- 文件上传区(支持点击选择和拖拽上传)
- 上传文件列表(显示文件名、大小、上传进度)
- 文件信息表单:
  - 学科选择(下拉菜单)
  - 年级选择(下拉菜单)
  - 学期选择(单选按钮)
  - 教材版本(可选)
  - 标签输入(支持多标签)
  - 文件描述(文本域)
- 批量操作按钮(全部上传、清空列表)

**5. 个人中心页面**
- 顶部Tab切换:我的上传、我的收藏、下载历史
- 用户信息卡片(头像、姓名、学科、上传数量)
- 资源列表(与首页展示类似,但可编辑和删除)
- 统计信息(上传总数、收藏总数、下载总数)

**6. 管理员后台页面(P2)**
- 左侧菜单:资源管理、用户管理、统计分析
- 资源管理:列表展示所有资源,支持搜索、筛选、删除
- 用户管理:用户列表,支持角色分配、禁用/启用
- 统计分析:
  - 资源上传趋势图(折线图)
  - 学科资源分布(饼图)
  - 热门资源排行(表格)
  - 用户活跃度(柱状图)

#### 3.3.3 关键交互流程

**上传流程**:
```
用户点击"上传"按钮 
  → 进入上传页面 
  → 选择文件(点击或拖拽) 
  → 填写分类和标签信息 
  → 点击"开始上传" 
  → 显示上传进度 
  → 上传成功提示 
  → 自动跳转到资源详情页
```

**搜索流程**:
```
用户在搜索框输入关键词 
  → 显示搜索建议(可选) 
  → 点击搜索或按回车 
  → 显示搜索结果列表 
  → 用户可进一步筛选(学科、年级等) 
  → 点击资源卡片 
  → 进入资源详情页
```

**下载流程**:
```
用户浏览资源列表 
  → 点击资源卡片进入详情页 
  → 查看PPT预览和信息 
  → 点击"下载"按钮 
  → 系统记录下载次数 
  → 浏览器开始下载文件
```

### 3.4 待解决问题

1. **PPT内容提取技术方案**
   - 问题:如何在前端或后端高效提取PPT文件中的文本内容?
   - 选项:
     - 方案A:使用服务端Python库(如python-pptx)提取,需要额外的后端服务
     - 方案B:使用JavaScript库(如officegen、pptxgenjs)在前端提取,但功能有限
     - 方案C:使用Supabase Edge Functions部署轻量级提取服务
   - 建议:优先考虑方案C,利用Supabase Edge Functions实现无服务器的内容提取

2. **全文检索实现方式**
   - 问题:如何实现高效的全文检索功能?
   - 选项:
     - 方案A:使用Supabase内置的全文搜索(PostgreSQL的tsvector)
     - 方案B:集成第三方搜索服务(如Algolia、ElasticSearch)
     - 方案C:使用简单的SQL LIKE查询(性能较差)
   - 建议:优先使用方案A,Supabase的PostgreSQL全文搜索功能足够满足200人规模的需求

3. **文件预览功能实现**
   - 问题:如何实现PPT文件的在线预览?
   - 选项:
     - 方案A:将PPT转换为PDF后使用PDF.js预览
     - 方案B:将PPT转换为图片后逐页展示
     - 方案C:使用第三方预览服务(如Microsoft Office Online)
     - 方案D:仅显示缩略图,不提供完整预览
   - 建议:MVP阶段使用方案D,后续迭代考虑方案B

4. **文件大小和存储限制**
   - 问题:单个文件大小限制多少合适?总存储空间如何规划?
   - 当前设定:单文件50MB,需要根据实际情况调整
   - 待确认:学校群晖NAS的总存储容量和可分配给本系统的空间

5. **用户权限细化**
   - 问题:是否需要更细粒度的权限控制?
   - 待确认:
     - 是否需要"学科组长"角色,可以管理本学科的所有资源?
     - 是否需要资源审核机制,管理员审核后才能公开?
     - 是否允许教师设置资源为"私有"(仅自己可见)?

6. **与现有系统的集成**
   - 问题:是否需要与学校现有的教务系统、OA系统对接?
   - 待确认:
     - 用户信息是否需要从教务系统同步?
     - 是否需要单点登录(SSO)功能?

7. **数据备份和恢复策略**
   - 问题:如何保证数据安全,防止数据丢失?
   - 待确认:
     - 是否需要定期自动备份?
     - 备份数据存储在哪里?
     - 数据恢复流程如何设计?

---

## 四、数据库设计(基于Supabase)

### 4.1 数据表结构

#### 表1: users(用户表)
由Supabase Auth自动管理,扩展字段存储在user_profiles表

#### 表2: user_profiles(用户资料表)
```sql
CREATE TABLE user_profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  full_name VARCHAR(100) NOT NULL,
  subject VARCHAR(50), -- 任教学科
  role VARCHAR(20) DEFAULT 'teacher', -- 角色: teacher, admin
  avatar_url TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 表3: ppt_resources(PPT资源表)
```sql
CREATE TABLE ppt_resources (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  file_name VARCHAR(255) NOT NULL,
  file_path TEXT NOT NULL, -- Supabase Storage中的路径
  file_size BIGINT NOT NULL, -- 文件大小(字节)
  file_type VARCHAR(10) DEFAULT 'pptx', -- ppt或pptx
  uploader_id UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  subject VARCHAR(50) NOT NULL, -- 学科
  grade VARCHAR(20) NOT NULL, -- 年级
  semester VARCHAR(10) NOT NULL, -- 学期: 上学期/下学期
  textbook_version VARCHAR(50), -- 教材版本(可选)
  description TEXT, -- 资源描述
  extracted_text TEXT, -- 提取的文本内容(用于全文搜索)
  thumbnail_url TEXT, -- 缩略图URL
  download_count INTEGER DEFAULT 0,
  view_count INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  
  -- 全文搜索索引
  text_search_vector tsvector GENERATED ALWAYS AS (
    to_tsvector('chinese', coalesce(file_name, '') || ' ' || coalesce(description, '') || ' ' || coalesce(extracted_text, ''))
  ) STORED
);

-- 创建全文搜索索引
CREATE INDEX ppt_resources_text_search_idx ON ppt_resources USING GIN(text_search_vector);

-- 创建常用查询索引
CREATE INDEX ppt_resources_subject_idx ON ppt_resources(subject);
CREATE INDEX ppt_resources_grade_idx ON ppt_resources(grade);
CREATE INDEX ppt_resources_uploader_idx ON ppt_resources(uploader_id);
CREATE INDEX ppt_resources_created_at_idx ON ppt_resources(created_at DESC);
```

#### 表4: tags(标签表)
```sql
CREATE TABLE tags (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(50) NOT NULL UNIQUE,
  parent_id UUID REFERENCES tags(id) ON DELETE CASCADE, -- 支持标签层级
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX tags_parent_id_idx ON tags(parent_id);
```

#### 表5: resource_tags(资源标签关联表)
```sql
CREATE TABLE resource_tags (
  resource_id UUID REFERENCES ppt_resources(id) ON DELETE CASCADE,
  tag_id UUID REFERENCES tags(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  PRIMARY KEY (resource_id, tag_id)
);

CREATE INDEX resource_tags_resource_idx ON resource_tags(resource_id);
CREATE INDEX resource_tags_tag_idx ON resource_tags(tag_id);
```

#### 表6: favorites(收藏表)
```sql
CREATE TABLE favorites (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  resource_id UUID REFERENCES ppt_resources(id) ON DELETE CASCADE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(user_id, resource_id)
);

CREATE INDEX favorites_user_idx ON favorites(user_id);
CREATE INDEX favorites_resource_idx ON favorites(resource_id);
```

#### 表7: download_history(下载历史表)
```sql
CREATE TABLE download_history (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  resource_id UUID REFERENCES ppt_resources(id) ON DELETE CASCADE,
  downloaded_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX download_history_user_idx ON download_history(user_id);
CREATE INDEX download_history_resource_idx ON download_history(resource_id);
CREATE INDEX download_history_downloaded_at_idx ON download_history(downloaded_at DESC);
```

### 4.2 行级安全策略(RLS)

Supabase使用PostgreSQL的行级安全(Row Level Security)来控制数据访问权限。

#### user_profiles表策略
```sql
-- 用户可以查看所有用户资料
CREATE POLICY "Users can view all profiles"
  ON user_profiles FOR SELECT
  USING (true);

-- 用户只能更新自己的资料
CREATE POLICY "Users can update own profile"
  ON user_profiles FOR UPDATE
  USING (auth.uid() = id);
```

#### ppt_resources表策略
```sql
-- 所有认证用户可以查看所有资源
CREATE POLICY "Authenticated users can view all resources"
  ON ppt_resources FOR SELECT
  TO authenticated
  USING (true);

-- 认证用户可以上传资源
CREATE POLICY "Authenticated users can insert resources"
  ON ppt_resources FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = uploader_id);

-- 用户可以更新自己上传的资源
CREATE POLICY "Users can update own resources"
  ON ppt_resources FOR UPDATE
  TO authenticated
  USING (auth.uid() = uploader_id);

-- 用户可以删除自己上传的资源,或管理员可以删除任何资源
CREATE POLICY "Users can delete own resources or admins can delete any"
  ON ppt_resources FOR DELETE
  TO authenticated
  USING (
    auth.uid() = uploader_id 
    OR 
    EXISTS (
      SELECT 1 FROM user_profiles 
      WHERE id = auth.uid() AND role = 'admin'
    )
  );
```

#### favorites表策略
```sql
-- 用户只能查看自己的收藏
CREATE POLICY "Users can view own favorites"
  ON favorites FOR SELECT
  TO authenticated
  USING (auth.uid() = user_id);

-- 用户可以添加收藏
CREATE POLICY "Users can insert own favorites"
  ON favorites FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = user_id);

-- 用户可以删除自己的收藏
CREATE POLICY "Users can delete own favorites"
  ON favorites FOR DELETE
  TO authenticated
  USING (auth.uid() = user_id);
```

#### download_history表策略
```sql
-- 用户只能查看自己的下载历史
CREATE POLICY "Users can view own download history"
  ON download_history FOR SELECT
  TO authenticated
  USING (auth.uid() = user_id);

-- 系统自动记录下载历史
CREATE POLICY "System can insert download history"
  ON download_history FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = user_id);
```

### 4.3 Supabase Storage配置

#### Bucket: ppt-files
- 用途:存储PPT文件
- 公开访问:否(需要认证)
- 文件大小限制:50MB
- 允许的文件类型:application/vnd.ms-powerpoint, application/vnd.openxmlformats-officedocument.presentationml.presentation

#### Bucket: thumbnails
- 用途:存储PPT缩略图
- 公开访问:是(优化加载速度)
- 文件大小限制:2MB
- 允许的文件类型:image/jpeg, image/png

#### Storage策略示例
```sql
-- 认证用户可以上传PPT文件
CREATE POLICY "Authenticated users can upload PPT files"
  ON storage.objects FOR INSERT
  TO authenticated
  WITH CHECK (
    bucket_id = 'ppt-files' 
    AND (storage.extension(name) = 'ppt' OR storage.extension(name) = 'pptx')
    AND octet_length(content) <= 52428800 -- 50MB
  );

-- 认证用户可以下载PPT文件
CREATE POLICY "Authenticated users can download PPT files"
  ON storage.objects FOR SELECT
  TO authenticated
  USING (bucket_id = 'ppt-files');

-- 用户可以删除自己上传的文件
CREATE POLICY "Users can delete own files"
  ON storage.objects FOR DELETE
  TO authenticated
  USING (
    bucket_id = 'ppt-files' 
    AND owner = auth.uid()
  );
```

---

## 五、技术架构

### 5.1 前端技术栈

- **框架**: React 18+ with TypeScript
- **UI组件库**: Shadcn-ui (基于Radix UI)
- **样式**: Tailwind CSS
- **状态管理**: React Context API + Hooks (或Zustand,根据复杂度)
- **路由**: React Router v6
- **表单处理**: React Hook Form + Zod(表单验证)
- **HTTP客户端**: Supabase JavaScript Client
- **文件上传**: Supabase Storage API
- **图标**: Lucide React
- **数据可视化**: Recharts(用于统计图表)

### 5.2 后端服务(Supabase)

- **认证**: Supabase Auth (支持邮箱密码登录)
- **数据库**: PostgreSQL (Supabase托管)
- **文件存储**: Supabase Storage
- **实时更新**: Supabase Realtime (可选,用于实时通知)
- **Edge Functions**: Deno运行时(用于PPT内容提取等服务端逻辑)

### 5.3 开发工具

- **包管理器**: npm或pnpm
- **构建工具**: Vite
- **代码规范**: ESLint + Prettier
- **版本控制**: Git
- **部署**: Vercel或Netlify(前端), Supabase(后端)

### 5.4 系统架构图

```
┌─────────────────────────────────────────────────────────┐
│                      用户浏览器                          │
│  ┌───────────────────────────────────────────────────┐  │
│  │           React + TypeScript 前端应用              │  │
│  │  (Shadcn-ui + Tailwind CSS)                       │  │
│  └───────────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS
                       ▼
┌─────────────────────────────────────────────────────────┐
│                   Supabase 平台                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │ Supabase    │  │ PostgreSQL  │  │  Supabase   │     │
│  │   Auth      │  │  Database   │  │   Storage   │     │
│  │ (用户认证)  │  │ (数据存储)  │  │ (文件存储)  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│         │                 │                 │            │
│         └─────────────────┴─────────────────┘            │
│                           │                              │
│                  ┌────────▼────────┐                     │
│                  │  Edge Functions │                     │
│                  │ (PPT内容提取)   │                     │
│                  └─────────────────┘                     │
└─────────────────────────────────────────────────────────┘
```

---

## 六、项目实施计划

### 6.1 开发阶段划分

#### 第一阶段:MVP开发(P0需求) - 预计4周

**目标**: 实现核心功能,满足基本使用需求

**主要任务**:
1. 项目初始化和环境搭建(3天)
   - 创建React + TypeScript + Vite项目
   - 配置Shadcn-ui和Tailwind CSS
   - 配置Supabase客户端
   - 设置代码规范(ESLint、Prettier)

2. 用户认证模块(3天)
   - 实现登录、注册、登出功能
   - 集成Supabase Auth
   - 创建用户资料表和基础数据

3. 文件上传模块(5天)
   - 实现PPT文件上传功能
   - 配置Supabase Storage
   - 创建上传表单(学科、年级、学期选择)
   - 实现上传进度显示

4. 资源浏览模块(5天)
   - 创建资源列表页面(网格/列表视图)
   - 实现基本搜索(按文件名)
   - 实现筛选功能(学科、年级、学期)
   - 实现分页功能

5. 资源详情和下载模块(3天)
   - 创建资源详情页面
   - 实现文件下载功能
   - 显示文件基本信息

6. 个人中心模块(3天)
   - 创建个人中心页面
   - 实现"我的上传"功能
   - 显示用户基本信息

7. 响应式设计和UI优化(3天)
   - 适配桌面和平板设备
   - 优化交互体验
   - 统一视觉风格

**里程碑**: MVP版本上线,支持基本的上传、浏览、搜索、下载功能

#### 第二阶段:功能增强(P1需求) - 预计5周

**目标**: 增强用户体验,提升系统实用性

**主要任务**:
1. PPT内容提取和全文检索(9天)
   - 开发Edge Function实现PPT文本提取
   - 配置PostgreSQL全文搜索
   - 实现全文检索功能
   - 优化搜索结果排序

2. 标签系统(3天)
   - 实现自定义标签功能
   - 创建标签管理界面
   - 支持标签筛选

3. 收藏功能(4天)
   - 实现资源收藏功能
   - 创建"我的收藏"页面
   - 显示收藏统计

4. 文件预览(4天)
   - 实现基础的PPT预览功能
   - 显示缩略图

5. 批量上传和进度优化(4天)
   - 实现批量上传(最多10个文件)
   - 优化上传进度显示
   - 添加上传错误处理

6. 权限管理(3天)
   - 实现角色权限控制
   - 区分教师和管理员权限
   - 实现资源编辑和删除功能

7. 密码找回(2天)
   - 实现密码重置功能
   - 邮件验证流程

8. 下载统计(2天)
   - 记录下载次数
   - 显示热门资源

**里程碑**: 功能完善的正式版本,支持全文搜索、收藏、批量上传等高级功能

#### 第三阶段:优化和扩展(P2需求) - 预计4周

**目标**: 提升系统性能,增加管理功能

**主要任务**:
1. 高级搜索和历史记录(6天)
   - 实现高级搜索功能
   - 添加搜索历史记录
   - 关键词高亮显示

2. 管理员后台(10天)
   - 创建管理员后台界面
   - 实现资源管理功能
   - 实现用户管理功能
   - 开发统计分析模块
   - 集成数据可视化图表

3. 缩略图生成(3天)
   - 实现PPT缩略图自动生成
   - 优化缩略图展示

4. 批量下载和下载历史(4天)
   - 实现批量下载功能
   - 创建下载历史页面

5. 拖拽上传和UI优化(3天)
   - 实现拖拽上传功能
   - 优化用户界面细节

6. 移动端适配(3天)
   - 优化移动端显示效果
   - 适配触摸操作

**里程碑**: 功能完整的企业级版本,支持管理后台和数据分析

### 6.2 测试和部署(1周)

1. 功能测试(2天)
   - 测试所有功能模块
   - 修复发现的Bug

2. 性能测试(2天)
   - 测试并发访问性能
   - 优化数据库查询
   - 优化文件加载速度

3. 安全测试(1天)
   - 检查权限控制
   - 测试数据安全性

4. 用户培训和文档(1天)
   - 编写用户使用手册
   - 制作操作视频教程

5. 正式部署(1天)
   - 部署到生产环境
   - 配置域名和SSL证书
   - 数据迁移和初始化

### 6.3 总体时间线

- **第一阶段(MVP)**: 第1-4周
- **第二阶段(功能增强)**: 第5-9周
- **第三阶段(优化扩展)**: 第10-13周
- **测试和部署**: 第14周

**总计**: 约14周(3.5个月)

---

## 七、风险评估与应对

### 7.1 技术风险

| 风险 | 影响 | 概率 | 应对措施 |
|------|------|------|---------|
| PPT内容提取技术实现困难 | 高 | 中 | 提前进行技术预研,准备备选方案(如仅支持文件名搜索) |
| Supabase服务稳定性问题 | 高 | 低 | 选择稳定的付费计划,准备数据备份方案 |
| 全文检索性能不足 | 中 | 中 | 优化数据库索引,必要时引入专业搜索引擎 |
| 文件上传速度慢 | 中 | 中 | 优化上传逻辑,使用分片上传技术 |
| 浏览器兼容性问题 | 低 | 低 | 使用成熟的UI组件库,进行跨浏览器测试 |

### 7.2 业务风险

| 风险 | 影响 | 概率 | 应对措施 |
|------|------|------|---------|
| 用户接受度低,使用率不高 | 高 | 中 | 加强用户培训,收集反馈持续优化 |
| 资源上传量不足 | 中 | 中 | 制定激励机制,鼓励教师上传和分享 |
| 资源质量参差不齐 | 中 | 中 | 建立资源审核机制,引入评分和评论功能 |
| 存储空间不足 | 中 | 低 | 提前规划存储容量,设置合理的文件大小限制 |

### 7.3 项目管理风险

| 风险 | 影响 | 概率 | 应对措施 |
|------|------|------|---------|
| 需求变更频繁 | 高 | 中 | 采用敏捷开发,保持需求文档更新 |
| 开发进度延期 | 中 | 中 | 合理评估工作量,预留缓冲时间 |
| 人员变动 | 中 | 低 | 做好文档和代码注释,便于交接 |
| 预算超支 | 低 | 低 | 控制第三方服务成本,优先使用开源方案 |

---

## 八、成功指标(KPI)

### 8.1 用户指标

- **注册用户数**: 目标达到180人以上(90%的教师注册)
- **活跃用户数**: 月活跃用户达到120人以上(60%的教师)
- **用户留存率**: 3个月留存率达到70%以上

### 8.2 资源指标

- **资源上传量**: 系统上线3个月内累计上传PPT达到500个以上
- **人均上传量**: 平均每位教师上传2.5个以上PPT
- **资源覆盖率**: 覆盖80%以上的学科和年级

### 8.3 使用指标

- **搜索使用率**: 80%的用户使用过搜索功能
- **下载量**: 月均下载量达到300次以上
- **资源复用率**: 每个PPT平均被下载3次以上
- **收藏率**: 20%的资源被至少一位教师收藏

### 8.4 效率指标

- **搜索响应时间**: 95%的搜索请求在2秒内返回结果
- **页面加载时间**: 首页加载时间在3秒以内
- **上传成功率**: 文件上传成功率达到98%以上

### 8.5 满意度指标

- **用户满意度**: 通过问卷调查,满意度达到4分以上(5分制)
- **NPS(净推荐值)**: 达到50以上
- **Bug反馈率**: 每月Bug反馈少于5个

---

## 九、后续迭代规划

### 9.1 短期优化(上线后3个月内)

1. **用户反馈收集**
   - 建立用户反馈渠道
   - 定期收集使用意见
   - 快速响应和修复问题

2. **性能优化**
   - 根据实际使用情况优化数据库查询
   - 优化大文件上传和下载速度
   - 减少页面加载时间

3. **功能微调**
   - 根据用户习惯调整界面布局
   - 优化搜索算法,提高准确度
   - 增加常用操作的快捷方式

### 9.2 中期扩展(上线后6个月内)

1. **协作功能**
   - 支持PPT在线编辑(集成第三方编辑器)
   - 支持资源评论和讨论
   - 支持资源版本管理

2. **智能推荐**
   - 基于用户行为的个性化推荐
   - 相关资源推荐
   - 热门资源推送

3. **移动应用**
   - 开发移动端App(React Native)
   - 支持移动端上传和浏览
   - 推送通知功能

### 9.3 长期愿景(1年后)

1. **AI增强**
   - 使用AI自动生成PPT摘要
   - 智能标签推荐
   - 内容质量评估

2. **跨校协作**
   - 支持多校资源共享
   - 建立区域教育资源联盟
   - 优质资源交易平台

3. **多媒体支持**
   - 支持视频课件管理
   - 支持Word、PDF等多种格式
   - 支持教学素材库(图片、音频等)

---

## 十、附录

### 10.1 参考资料

1. 教育部关于数字教育资源建设的相关政策文件
2. Supabase官方文档: https://supabase.com/docs
3. Shadcn-ui组件库文档: https://ui.shadcn.com/
4. React官方文档: https://react.dev/
5. PostgreSQL全文搜索文档: https://www.postgresql.org/docs/current/textsearch.html

### 10.2 术语表

- **PPT**: PowerPoint演示文稿
- **PRD**: Product Requirements Document,产品需求文档
- **MVP**: Minimum Viable Product,最小可行产品
- **RLS**: Row Level Security,行级安全
- **NAS**: Network Attached Storage,网络附加存储
- **Supabase**: 开源的Firebase替代方案,提供后端即服务(BaaS)
- **Edge Functions**: 边缘计算函数,在靠近用户的位置运行代码

### 10.3 联系方式

- **产品经理**: Emma
- **项目负责人**: [待定]
- **技术负责人**: [待定]

---

## 十一、文档变更记录

| 版本 | 日期 | 修改人 | 修改内容 |
|------|------|--------|---------|
| v1.0 | 2025-11-11 | Emma | 初始版本创建 |

---

**文档结束**
# PPT资源管理系统 - 系统设计文档

## 1. 实现方案

本系统采用现代化的前后端分离架构，基于Supabase提供的BaaS（Backend as a Service）服务构建，实现快速开发和部署。

### 1.1 核心技术选型

**前端技术栈：**
- **React 18+** - 现代化UI框架
- **TypeScript** - 类型安全的JavaScript超集
- **Shadcn-ui** - 基于Radix UI的高质量组件库
- **Tailwind CSS** - 实用优先的CSS框架
- **React Query** - 数据获取和状态管理
- **React Router** - 客户端路由
- **Zustand** - 轻量级状态管理

**后端服务（Supabase）：**
- **PostgreSQL 15+** - 关系型数据库
- **Supabase Auth** - 用户认证服务
- **Supabase Storage** - 对象存储服务
- **PostgREST** - 自动生成RESTful API
- **Realtime** - 实时数据订阅
- **pgroonga扩展** - 中文全文检索

**文件处理：**
- **Apache Tika** - PPT内容提取（通过Edge Function调用）
- **pdf.js** - PDF预览
- **Office Online/LibreOffice** - PPT在线预览

### 1.2 关键技术挑战与解决方案

**挑战1：PPT内容提取**
- **解决方案**：使用Supabase Edge Functions部署Apache Tika服务，支持PPTX格式的文本、图片、元数据提取
- **备选方案**：前端使用PptxGenJS库进行基础内容提取

**挑战2：中文全文检索**
- **解决方案**：启用PostgreSQL的pgroonga扩展，支持中文分词和全文检索
- **优化**：创建GIN索引，提升检索性能

**挑战3：大文件上传**
- **解决方案**：使用分片上传技术，支持断点续传
- **限制**：单文件最大100MB，超大文件提示压缩

**挑战4：权限控制**
- **解决方案**：使用Supabase Row Level Security (RLS)策略，在数据库层面实现细粒度权限控制

## 2. 主要用户-UI交互模式

### 2.1 教师用户交互流程

**场景1：上传PPT资源**
1. 用户点击"上传资源"按钮
2. 选择本地PPT文件（支持拖拽上传）
3. 填写资源元数据（标题、学科、年级、标签等）
4. 系统自动提取PPT内容并生成缩略图
5. 提交审核或直接发布（根据权限）
6. 显示上传成功提示和资源详情页

**场景2：搜索PPT资源**
1. 用户在搜索框输入关键词
2. 系统实时显示搜索建议（自动补全）
3. 用户选择筛选条件（学科、年级、标签、上传时间等）
4. 系统返回匹配的资源列表，高亮显示关键词
5. 用户点击资源卡片查看详情
6. 在线预览或下载PPT文件

**场景3：浏览资源库**
1. 用户进入资源库首页
2. 查看推荐资源、热门资源、最新资源
3. 通过分类导航（学科→年级→章节）逐级浏览
4. 点击资源卡片进入详情页
5. 查看资源信息、预览内容、下载文件

### 2.2 管理员交互流程

**场景4：审核资源**
1. 管理员进入"待审核"列表
2. 查看资源详情和提取的内容
3. 在线预览PPT文件
4. 选择"通过"或"驳回"（填写原因）
5. 系统发送通知给上传者

**场景5：管理分类和标签**
1. 管理员进入"系统设置"
2. 添加/编辑/删除学科分类
3. 添加/编辑/删除标签
4. 设置标签的层级关系
5. 保存并生效

## 3. 系统架构

```plantuml
@startuml
!define RECTANGLE class

package "前端层 (Frontend)" {
    [React App] as frontend
    [Shadcn-ui组件] as ui
    [状态管理] as state
    [路由管理] as router
}

package "BaaS层 (Supabase)" {
    [Auth服务] as auth
    [PostgreSQL数据库] as db
    [Storage存储] as storage
    [Edge Functions] as functions
    [Realtime实时服务] as realtime
}

package "扩展服务" {
    [pgroonga全文检索] as search
    [Apache Tika内容提取] as tika
}

package "外部服务" {
    [邮件服务] as email
    [CDN加速] as cdn
}

frontend --> ui
frontend --> state
frontend --> router

frontend --> auth : 用户认证
frontend --> db : 数据CRUD
frontend --> storage : 文件上传/下载
frontend --> functions : 内容提取
frontend --> realtime : 实时通知

db --> search : 全文检索
functions --> tika : PPT解析

storage --> cdn : 文件加速
auth --> email : 邮件验证

note right of frontend
  前端技术栈:
  - React 18+
  - TypeScript
  - Shadcn-ui
  - Tailwind CSS
  - React Query
end note

note right of db
  数据库特性:
  - PostgreSQL 15+
  - Row Level Security
  - pgroonga扩展
  - 自动生成API
end note

@enduml
```

## 4. UI导航流程

```plantuml
@startuml

state "登录页" as Login {
    [*] --> Login
}

state "首页" as Home {
    state "推荐资源" as Recommend
    state "热门资源" as Hot
    state "最新资源" as Latest
}

state "资源库" as Library {
    state "分类浏览" as Category
    state "搜索结果" as SearchResult
}

state "资源详情" as Detail {
    state "在线预览" as Preview
    state "下载" as Download
}

state "我的资源" as MyResources {
    state "已上传" as Uploaded
    state "收藏夹" as Favorites
}

state "上传资源" as Upload {
    state "选择文件" as SelectFile
    state "填写信息" as FillInfo
    state "提交审核" as Submit
}

state "个人中心" as Profile {
    state "个人信息" as UserInfo
    state "修改密码" as ChangePassword
}

state "管理后台" as Admin {
    state "资源审核" as Review
    state "用户管理" as UserManagement
    state "系统设置" as Settings
}

[*] --> Login
Login --> Home : 登录成功

Home --> Library : 点击分类/搜索
Home --> Detail : 点击资源卡片
Home --> Upload : 点击上传按钮
Home --> MyResources : 点击我的资源
Home --> Profile : 点击头像
Home --> Admin : 管理员入口

Library --> Detail : 点击资源
Library --> Home : 返回首页

Detail --> Preview : 点击预览
Detail --> Download : 点击下载
Detail --> Library : 返回列表
Detail --> Home : 返回首页

MyResources --> Detail : 点击资源
MyResources --> Home : 返回首页

Upload --> Home : 提交成功
Upload --> MyResources : 查看我的上传

Profile --> Home : 返回首页

Admin --> Home : 返回首页

note right of Home
  首页是核心枢纽
  导航深度不超过3层
  提供明确的返回路径
end note

@enduml
```

## 5. 数据结构与接口

### 5.1 数据库表设计

```plantuml
@startuml

entity "users" as users {
    * id : uuid <<PK>>
    --
    * email : varchar(255)
    * role : varchar(20)
    * name : varchar(100)
    * avatar_url : text
    department : varchar(100)
    phone : varchar(20)
    * created_at : timestamp
    * updated_at : timestamp
}

entity "ppt_resources" as resources {
    * id : uuid <<PK>>
    --
    * title : varchar(255)
    * file_name : varchar(255)
    * file_path : text
    * file_size : bigint
    * file_hash : varchar(64)
    thumbnail_url : text
    * uploader_id : uuid <<FK>>
    * subject_id : uuid <<FK>>
    * grade_id : uuid <<FK>>
    description : text
    extracted_content : text
    page_count : integer
    * status : varchar(20)
    view_count : integer
    download_count : integer
    * is_public : boolean
    * created_at : timestamp
    * updated_at : timestamp
    reviewed_at : timestamp
    reviewed_by : uuid <<FK>>
    review_comment : text
}

entity "subjects" as subjects {
    * id : uuid <<PK>>
    --
    * name : varchar(50)
    * code : varchar(20)
    description : text
    * sort_order : integer
    * is_active : boolean
    * created_at : timestamp
}

entity "grades" as grades {
    * id : uuid <<PK>>
    --
    * name : varchar(50)
    * code : varchar(20)
    * level : integer
    * sort_order : integer
    * is_active : boolean
    * created_at : timestamp
}

entity "tags" as tags {
    * id : uuid <<PK>>
    --
    * name : varchar(50)
    * category : varchar(50)
    description : text
    * usage_count : integer
    * created_at : timestamp
}

entity "resource_tags" as resource_tags {
    * id : uuid <<PK>>
    --
    * resource_id : uuid <<FK>>
    * tag_id : uuid <<FK>>
    * created_at : timestamp
}

entity "favorites" as favorites {
    * id : uuid <<PK>>
    --
    * user_id : uuid <<FK>>
    * resource_id : uuid <<FK>>
    * created_at : timestamp
}

entity "download_logs" as download_logs {
    * id : uuid <<PK>>
    --
    * user_id : uuid <<FK>>
    * resource_id : uuid <<FK>>
    * ip_address : varchar(45)
    * user_agent : text
    * created_at : timestamp
}

entity "audit_logs" as audit_logs {
    * id : uuid <<PK>>
    --
    * user_id : uuid <<FK>>
    * action : varchar(50)
    * resource_type : varchar(50)
    * resource_id : uuid
    details : jsonb
    * ip_address : varchar(45)
    * created_at : timestamp
}

users ||--o{ resources : "上传"
users ||--o{ favorites : "收藏"
users ||--o{ download_logs : "下载"
users ||--o{ audit_logs : "操作"

resources }o--|| subjects : "属于"
resources }o--|| grades : "属于"
resources ||--o{ resource_tags : "标记"
resources ||--o{ favorites : "被收藏"
resources ||--o{ download_logs : "被下载"

tags ||--o{ resource_tags : "标记"

note right of resources
  核心资源表
  - 支持全文检索
  - 记录审核状态
  - 统计浏览下载
end note

note right of users
  用户角色:
  - teacher: 教师
  - admin: 管理员
  - super_admin: 超级管理员
end note

@enduml
```

### 5.2 核心接口定义

```typescript
// ============ 用户认证接口 ============

interface IAuthService {
  // 用户注册
  signUp(email: string, password: string, name: string): Promise<AuthResponse>
  
  // 用户登录
  signIn(email: string, password: string): Promise<AuthResponse>
  
  // 退出登录
  signOut(): Promise<void>
  
  // 获取当前用户
  getCurrentUser(): Promise<User | null>
  
  // 重置密码
  resetPassword(email: string): Promise<void>
  
  // 更新密码
  updatePassword(newPassword: string): Promise<void>
}

// ============ 资源管理接口 ============

interface IResourceService {
  // 上传资源
  uploadResource(
    file: File,
    metadata: ResourceMetadata
  ): Promise<ResourceUploadResponse>
  
  // 获取资源列表
  getResources(
    filters: ResourceFilters,
    pagination: Pagination
  ): Promise<ResourceListResponse>
  
  // 获取资源详情
  getResourceById(id: string): Promise<Resource>
  
  // 更新资源信息
  updateResource(
    id: string,
    updates: Partial<ResourceMetadata>
  ): Promise<Resource>
  
  // 删除资源
  deleteResource(id: string): Promise<void>
  
  // 下载资源
  downloadResource(id: string): Promise<DownloadResponse>
  
  // 收藏资源
  favoriteResource(resourceId: string): Promise<void>
  
  // 取消收藏
  unfavoriteResource(resourceId: string): Promise<void>
}

// ============ 搜索接口 ============

interface ISearchService {
  // 全文搜索
  searchResources(
    query: string,
    filters: SearchFilters,
    pagination: Pagination
  ): Promise<SearchResponse>
  
  // 搜索建议
  getSuggestions(query: string): Promise<string[]>
  
  // 高级搜索
  advancedSearch(
    criteria: AdvancedSearchCriteria
  ): Promise<SearchResponse>
}

// ============ 分类标签接口 ============

interface ICategoryService {
  // 获取学科列表
  getSubjects(): Promise<Subject[]>
  
  // 获取年级列表
  getGrades(): Promise<Grade[]>
  
  // 获取标签列表
  getTags(category?: string): Promise<Tag[]>
  
  // 创建标签
  createTag(name: string, category: string): Promise<Tag>
  
  // 为资源添加标签
  addTagToResource(resourceId: string, tagId: string): Promise<void>
  
  // 移除资源标签
  removeTagFromResource(resourceId: string, tagId: string): Promise<void>
}

// ============ 管理接口 ============

interface IAdminService {
  // 获取待审核资源
  getPendingResources(pagination: Pagination): Promise<ResourceListResponse>
  
  // 审核资源
  reviewResource(
    resourceId: string,
    action: 'approve' | 'reject',
    comment?: string
  ): Promise<void>
  
  // 获取用户列表
  getUsers(
    filters: UserFilters,
    pagination: Pagination
  ): Promise<UserListResponse>
  
  // 更新用户角色
  updateUserRole(userId: string, role: string): Promise<void>
  
  // 获取系统统计
  getSystemStats(): Promise<SystemStats>
  
  // 获取审计日志
  getAuditLogs(
    filters: AuditLogFilters,
    pagination: Pagination
  ): Promise<AuditLogListResponse>
}

// ============ 数据类型定义 ============

interface User {
  id: string
  email: string
  name: string
  role: 'teacher' | 'admin' | 'super_admin'
  avatar_url?: string
  department?: string
  phone?: string
  created_at: string
  updated_at: string
}

interface Resource {
  id: string
  title: string
  file_name: string
  file_path: string
  file_size: number
  file_hash: string
  thumbnail_url?: string
  uploader_id: string
  uploader?: User
  subject_id: string
  subject?: Subject
  grade_id: string
  grade?: Grade
  description?: string
  extracted_content?: string
  page_count?: number
  status: 'pending' | 'approved' | 'rejected'
  view_count: number
  download_count: number
  is_public: boolean
  tags?: Tag[]
  created_at: string
  updated_at: string
  reviewed_at?: string
  reviewed_by?: string
  review_comment?: string
}

interface ResourceMetadata {
  title: string
  subject_id: string
  grade_id: string
  description?: string
  tag_ids?: string[]
  is_public?: boolean
}

interface Subject {
  id: string
  name: string
  code: string
  description?: string
  sort_order: number
  is_active: boolean
  created_at: string
}

interface Grade {
  id: string
  name: string
  code: string
  level: number
  sort_order: number
  is_active: boolean
  created_at: string
}

interface Tag {
  id: string
  name: string
  category: string
  description?: string
  usage_count: number
  created_at: string
}

interface ResourceFilters {
  subject_id?: string
  grade_id?: string
  tag_ids?: string[]
  status?: string
  uploader_id?: string
  is_public?: boolean
  date_from?: string
  date_to?: string
}

interface SearchFilters extends ResourceFilters {
  sort_by?: 'relevance' | 'created_at' | 'view_count' | 'download_count'
  sort_order?: 'asc' | 'desc'
}

interface Pagination {
  page: number
  page_size: number
}

interface ResourceListResponse {
  data: Resource[]
  total: number
  page: number
  page_size: number
  total_pages: number
}

interface SearchResponse extends ResourceListResponse {
  query: string
  took: number // 搜索耗时（毫秒）
}

interface SystemStats {
  total_users: number
  total_resources: number
  total_downloads: number
  pending_reviews: number
  storage_used: number
  storage_limit: number
}
```

## 6. 程序调用流程

### 6.1 用户注册登录流程

```plantuml
@startuml

actor 用户 as User
participant "前端应用" as Frontend
participant "Supabase Auth" as Auth
participant "PostgreSQL" as DB
participant "邮件服务" as Email

== 用户注册 ==

User -> Frontend: 填写注册表单
note right
    输入: {
        "email": "teacher@school.edu",
        "password": "SecurePass123",
        "name": "张老师"
    }
end note

Frontend -> Frontend: 表单验证
Frontend -> Auth: POST /auth/signup
note right
    请求体: {
        "email": "teacher@school.edu",
        "password": "SecurePass123",
        "options": {
            "data": {
                "name": "张老师",
                "role": "teacher"
            }
        }
    }
end note

Auth -> DB: 创建用户记录
Auth -> Email: 发送验证邮件
Auth --> Frontend: 返回用户信息
note right
    响应: {
        "user": {
            "id": "uuid",
            "email": "teacher@school.edu",
            "user_metadata": {
                "name": "张老师",
                "role": "teacher"
            }
        },
        "session": null
    }
end note

Frontend --> User: 显示"请查收验证邮件"

== 邮箱验证 ==

User -> Email: 点击验证链接
Email -> Auth: 验证令牌
Auth -> DB: 更新email_confirmed_at
Auth --> User: 跳转到登录页

== 用户登录 ==

User -> Frontend: 输入邮箱密码
Frontend -> Auth: POST /auth/signin
note right
    请求体: {
        "email": "teacher@school.edu",
        "password": "SecurePass123"
    }
end note

Auth -> DB: 验证凭据
Auth --> Frontend: 返回会话信息
note right
    响应: {
        "user": {
            "id": "uuid",
            "email": "teacher@school.edu",
            "role": "teacher"
        },
        "session": {
            "access_token": "jwt_token",
            "refresh_token": "refresh_token",
            "expires_at": 1234567890
        }
    }
end note

Frontend -> Frontend: 存储会话令牌
Frontend -> DB: 获取用户详细信息
DB --> Frontend: 返回用户资料
Frontend --> User: 跳转到首页

@enduml
```

### 6.2 资源上传流程

```plantuml
@startuml

actor 教师 as Teacher
participant "前端应用" as Frontend
participant "Supabase Storage" as Storage
participant "Edge Function" as EdgeFunc
participant "PostgreSQL" as DB
participant "Apache Tika" as Tika

== 文件上传 ==

Teacher -> Frontend: 选择PPT文件
Frontend -> Frontend: 文件验证（大小、格式）
Frontend -> Storage: 上传文件（分片上传）
note right
    路径: ppt-files/{user_id}/{timestamp}_{filename}
    元数据: {
        "content-type": "application/vnd.openxmlformats-officedocument.presentationml.presentation",
        "cache-control": "3600"
    }
end note

Storage --> Frontend: 返回文件路径和URL
note right
    响应: {
        "path": "ppt-files/uuid/1234567890_课件.pptx",
        "url": "https://storage.supabase.co/..."
    }
end note

== 内容提取 ==

Frontend -> EdgeFunc: POST /extract-ppt-content
note right
    请求体: {
        "file_path": "ppt-files/uuid/1234567890_课件.pptx"
    }
end note

EdgeFunc -> Storage: 下载PPT文件
EdgeFunc -> Tika: 解析PPT内容
Tika --> EdgeFunc: 返回提取结果
note right
    响应: {
        "text": "提取的文本内容...",
        "metadata": {
            "page_count": 25,
            "author": "张老师",
            "created": "2024-01-01"
        },
        "images": ["image1.png", "image2.png"]
    }
end note

EdgeFunc --> Frontend: 返回提取内容

== 生成缩略图 ==

Frontend -> EdgeFunc: POST /generate-thumbnail
EdgeFunc -> Storage: 获取第一页
EdgeFunc --> Frontend: 返回缩略图URL

== 保存资源记录 ==

Frontend -> DB: INSERT INTO ppt_resources
note right
    数据: {
        "title": "第一章 力学基础",
        "file_name": "课件.pptx",
        "file_path": "ppt-files/uuid/1234567890_课件.pptx",
        "file_size": 5242880,
        "file_hash": "sha256_hash",
        "thumbnail_url": "thumbnails/uuid_thumb.png",
        "uploader_id": "user_uuid",
        "subject_id": "physics_uuid",
        "grade_id": "grade9_uuid",
        "description": "物理第一章课件",
        "extracted_content": "提取的文本...",
        "page_count": 25,
        "status": "pending",
        "is_public": true
    }
end note

DB --> Frontend: 返回资源ID
note right
    响应: {
        "id": "resource_uuid",
        "created_at": "2024-01-01T10:00:00Z"
    }
end note

== 添加标签 ==

Frontend -> DB: INSERT INTO resource_tags
note right
    批量插入: [
        {"resource_id": "resource_uuid", "tag_id": "tag1_uuid"},
        {"resource_id": "resource_uuid", "tag_id": "tag2_uuid"}
    ]
end note

DB --> Frontend: 插入成功

Frontend --> Teacher: 显示上传成功
note right
    提示: "资源已提交，等待审核"
end note

@enduml
```

### 6.3 资源搜索流程

```plantuml
@startuml

actor 教师 as Teacher
participant "前端应用" as Frontend
participant "PostgreSQL" as DB
participant "pgroonga" as Search

== 搜索请求 ==

Teacher -> Frontend: 输入搜索关键词"力学"
Frontend -> Frontend: 防抖处理（300ms）

== 搜索建议 ==

Frontend -> DB: 获取搜索建议
note right
    SQL: 
    SELECT DISTINCT title
    FROM ppt_resources
    WHERE title LIKE '%力学%'
    LIMIT 5
end note

DB --> Frontend: 返回建议列表
Frontend --> Teacher: 显示下拉建议

== 全文搜索 ==

Teacher -> Frontend: 点击搜索按钮
Frontend -> DB: 调用搜索函数
note right
    RPC调用: search_resources
    参数: {
        "query_text": "力学",
        "subject_filter": "physics_uuid",
        "grade_filter": "grade9_uuid",
        "tag_filters": ["基础", "实验"],
        "status_filter": "approved",
        "page": 1,
        "page_size": 20
    }
end note

DB -> Search: 执行pgroonga全文检索
note right
    SQL:
    SELECT r.*, 
           pgroonga_score(r.tableoid, r.ctid) as score,
           ts_headline('chinese', r.extracted_content, 
                       plainto_tsquery('chinese', '力学')) as highlight
    FROM ppt_resources r
    WHERE r.extracted_content &@~ '力学'
      AND r.subject_id = 'physics_uuid'
      AND r.grade_id = 'grade9_uuid'
      AND r.status = 'approved'
      AND EXISTS (
          SELECT 1 FROM resource_tags rt
          WHERE rt.resource_id = r.id
            AND rt.tag_id IN ('tag1_uuid', 'tag2_uuid')
      )
    ORDER BY pgroonga_score(r.tableoid, r.ctid) DESC
    LIMIT 20 OFFSET 0
end note

Search --> DB: 返回匹配结果
DB -> DB: 关联查询（用户、学科、年级、标签）
DB --> Frontend: 返回搜索结果
note right
    响应: {
        "data": [
            {
                "id": "resource_uuid",
                "title": "第一章 力学基础",
                "description": "...",
                "thumbnail_url": "...",
                "uploader": {"name": "张老师"},
                "subject": {"name": "物理"},
                "grade": {"name": "九年级"},
                "tags": [{"name": "基础"}, {"name": "实验"}],
                "view_count": 150,
                "download_count": 45,
                "score": 0.95,
                "highlight": "...力学...基础..."
            }
        ],
        "total": 35,
        "page": 1,
        "page_size": 20,
        "total_pages": 2,
        "took": 45
    }
end note

Frontend --> Teacher: 渲染搜索结果列表

== 查看详情 ==

Teacher -> Frontend: 点击资源卡片
Frontend -> DB: 获取资源详情
note right
    SQL:
    SELECT r.*, u.name as uploader_name, 
           s.name as subject_name, g.name as grade_name
    FROM ppt_resources r
    LEFT JOIN users u ON r.uploader_id = u.id
    LEFT JOIN subjects s ON r.subject_id = s.id
    LEFT JOIN grades g ON r.grade_id = g.id
    WHERE r.id = 'resource_uuid'
end note

DB -> DB: 更新浏览次数
note right
    SQL:
    UPDATE ppt_resources
    SET view_count = view_count + 1
    WHERE id = 'resource_uuid'
end note

DB --> Frontend: 返回详情数据
Frontend --> Teacher: 显示资源详情页

@enduml
```

### 6.4 资源审核流程

```plantuml
@startuml

actor 管理员 as Admin
participant "前端应用" as Frontend
participant "PostgreSQL" as DB
participant "Realtime" as Realtime
participant "邮件服务" as Email

== 获取待审核列表 ==

Admin -> Frontend: 进入审核页面
Frontend -> DB: 查询待审核资源
note right
    SQL:
    SELECT r.*, u.name as uploader_name
    FROM ppt_resources r
    LEFT JOIN users u ON r.uploader_id = u.id
    WHERE r.status = 'pending'
    ORDER BY r.created_at ASC
    LIMIT 20
end note

DB --> Frontend: 返回待审核列表
Frontend --> Admin: 显示资源列表

== 查看资源详情 ==

Admin -> Frontend: 点击资源
Frontend -> DB: 获取完整信息
DB --> Frontend: 返回资源数据
Frontend --> Admin: 显示详情和预览

== 审核操作 ==

Admin -> Frontend: 点击"通过"按钮
Frontend -> DB: 更新资源状态
note right
    SQL:
    UPDATE ppt_resources
    SET status = 'approved',
        reviewed_at = NOW(),
        reviewed_by = 'admin_uuid',
        review_comment = '内容质量优秀'
    WHERE id = 'resource_uuid'
    RETURNING *
end note

DB --> Frontend: 返回更新结果
note right
    响应: {
        "id": "resource_uuid",
        "status": "approved",
        "reviewed_at": "2024-01-01T14:30:00Z",
        "reviewed_by": "admin_uuid"
    }
end note

== 记录审计日志 ==

Frontend -> DB: 插入审计日志
note right
    SQL:
    INSERT INTO audit_logs (
        user_id, action, resource_type, 
        resource_id, details, ip_address
    ) VALUES (
        'admin_uuid', 'approve_resource', 'ppt_resource',
        'resource_uuid', '{"comment": "内容质量优秀"}', '192.168.1.100'
    )
end note

== 实时通知 ==

DB -> Realtime: 触发通知事件
Realtime --> Frontend: 推送给上传者
note right
    WebSocket消息: {
        "type": "resource_approved",
        "resource_id": "resource_uuid",
        "title": "第一章 力学基础",
        "message": "您的资源已通过审核"
    }
end note

Frontend --> Admin: 显示"审核成功"

== 邮件通知 ==

DB -> Email: 发送邮件
note right
    收件人: teacher@school.edu
    主题: 资源审核通过通知
    内容: 您上传的资源"第一章 力学基础"已通过审核
end note

@enduml
```

## 7. 数据库ER图

```plantuml
@startuml

!define table(x) entity x << (T,#FFAAAA) >>
!define view(x) entity x << (V,#AAFFAA) >>

table(users) {
    * id : uuid <<PK>>
    --
    * email : varchar(255) <<UK>>
    * role : varchar(20)
    * name : varchar(100)
    avatar_url : text
    department : varchar(100)
    phone : varchar(20)
    * created_at : timestamp
    * updated_at : timestamp
}

table(ppt_resources) {
    * id : uuid <<PK>>
    --
    * title : varchar(255)
    * file_name : varchar(255)
    * file_path : text <<UK>>
    * file_size : bigint
    * file_hash : varchar(64) <<IDX>>
    thumbnail_url : text
    * uploader_id : uuid <<FK>>
    * subject_id : uuid <<FK>>
    * grade_id : uuid <<FK>>
    description : text
    extracted_content : text <<pgroonga_idx>>
    page_count : integer
    * status : varchar(20) <<IDX>>
    view_count : integer
    download_count : integer
    * is_public : boolean
    * created_at : timestamp <<IDX>>
    * updated_at : timestamp
    reviewed_at : timestamp
    reviewed_by : uuid <<FK>>
    review_comment : text
}

table(subjects) {
    * id : uuid <<PK>>
    --
    * name : varchar(50) <<UK>>
    * code : varchar(20) <<UK>>
    description : text
    * sort_order : integer
    * is_active : boolean
    * created_at : timestamp
}

table(grades) {
    * id : uuid <<PK>>
    --
    * name : varchar(50) <<UK>>
    * code : varchar(20) <<UK>>
    * level : integer <<UK>>
    * sort_order : integer
    * is_active : boolean
    * created_at : timestamp
}

table(tags) {
    * id : uuid <<PK>>
    --
    * name : varchar(50) <<UK>>
    * category : varchar(50) <<IDX>>
    description : text
    * usage_count : integer
    * created_at : timestamp
}

table(resource_tags) {
    * id : uuid <<PK>>
    --
    * resource_id : uuid <<FK>>
    * tag_id : uuid <<FK>>
    * created_at : timestamp
    --
    <<UK>> (resource_id, tag_id)
}

table(favorites) {
    * id : uuid <<PK>>
    --
    * user_id : uuid <<FK>>
    * resource_id : uuid <<FK>>
    * created_at : timestamp
    --
    <<UK>> (user_id, resource_id)
}

table(download_logs) {
    * id : uuid <<PK>>
    --
    * user_id : uuid <<FK>>
    * resource_id : uuid <<FK>>
    * ip_address : varchar(45)
    * user_agent : text
    * created_at : timestamp <<IDX>>
}

table(audit_logs) {
    * id : uuid <<PK>>
    --
    * user_id : uuid <<FK>>
    * action : varchar(50) <<IDX>>
    * resource_type : varchar(50)
    * resource_id : uuid <<IDX>>
    details : jsonb
    * ip_address : varchar(45)
    * created_at : timestamp <<IDX>>
}

users ||--o{ ppt_resources : "上传"
users ||--o{ favorites : "收藏"
users ||--o{ download_logs : "下载"
users ||--o{ audit_logs : "操作"
users ||--o{ ppt_resources : "审核"

ppt_resources }o--|| subjects : "属于"
ppt_resources }o--|| grades : "属于"
ppt_resources ||--o{ resource_tags : "标记"
ppt_resources ||--o{ favorites : "被收藏"
ppt_resources ||--o{ download_logs : "被下载"

tags ||--o{ resource_tags : "标记"

note right of ppt_resources
    索引策略:
    - file_hash: 防重复上传
    - status: 审核状态查询
    - created_at: 时间排序
    - extracted_content: pgroonga全文检索
    
    约束:
    - file_path唯一
    - status枚举: pending/approved/rejected
end note

note right of resource_tags
    复合唯一索引:
    - (resource_id, tag_id)
    防止重复标记
end note

note right of favorites
    复合唯一索引:
    - (user_id, resource_id)
    防止重复收藏
end note

@enduml
```

## 8. 文件存储方案

### 8.1 Supabase Storage 存储桶设计

```typescript
// 存储桶配置
const STORAGE_BUCKETS = {
  // PPT文件存储桶
  PPT_FILES: {
    name: 'ppt-files',
    public: false, // 私有存储，需要认证访问
    fileSizeLimit: 100 * 1024 * 1024, // 100MB
    allowedMimeTypes: [
      'application/vnd.ms-powerpoint', // .ppt
      'application/vnd.openxmlformats-officedocument.presentationml.presentation', // .pptx
    ],
  },
  
  // 缩略图存储桶
  THUMBNAILS: {
    name: 'thumbnails',
    public: true, // 公开访问，加速加载
    fileSizeLimit: 2 * 1024 * 1024, // 2MB
    allowedMimeTypes: [
      'image/jpeg',
      'image/png',
      'image/webp',
    ],
  },
  
  // 用户头像存储桶
  AVATARS: {
    name: 'avatars',
    public: true,
    fileSizeLimit: 5 * 1024 * 1024, // 5MB
    allowedMimeTypes: [
      'image/jpeg',
      'image/png',
      'image/webp',
    ],
  },
}
```

### 8.2 文件命名规则

```typescript
// 文件命名工具函数
class StorageNamingService {
  /**
   * 生成PPT文件路径
   * 格式: ppt-files/{user_id}/{timestamp}_{sanitized_filename}
   */
  generatePPTFilePath(userId: string, originalFilename: string): string {
    const timestamp = Date.now()
    const sanitized = this.sanitizeFilename(originalFilename)
    const extension = path.extname(sanitized)
    const basename = path.basename(sanitized, extension)
    
    return `${userId}/${timestamp}_${basename}${extension}`
  }
  
  /**
   * 生成缩略图路径
   * 格式: thumbnails/{resource_id}_thumb.webp
   */
  generateThumbnailPath(resourceId: string): string {
    return `${resourceId}_thumb.webp`
  }
  
  /**
   * 生成用户头像路径
   * 格式: avatars/{user_id}_{timestamp}.webp
   */
  generateAvatarPath(userId: string): string {
    const timestamp = Date.now()
    return `${userId}_${timestamp}.webp`
  }
  
  /**
   * 清理文件名（移除特殊字符）
   */
  private sanitizeFilename(filename: string): string {
    return filename
      .replace(/[^a-zA-Z0-9\u4e00-\u9fa5._-]/g, '_') // 保留中文、字母、数字、点、下划线、横线
      .replace(/_{2,}/g, '_') // 多个下划线合并为一个
      .substring(0, 200) // 限制长度
  }
  
  /**
   * 生成文件哈希（用于去重）
   */
  async generateFileHash(file: File): Promise<string> {
    const buffer = await file.arrayBuffer()
    const hashBuffer = await crypto.subtle.digest('SHA-256', buffer)
    const hashArray = Array.from(new Uint8Array(hashBuffer))
    return hashArray.map(b => b.toString(16).padStart(2, '0')).join('')
  }
}
```

### 8.3 访问权限控制（RLS策略）

```sql
-- ============ PPT文件存储桶权限策略 ============

-- 允许认证用户上传文件到自己的目录
CREATE POLICY "Users can upload PPT files to their own folder"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (
    bucket_id = 'ppt-files' AND
    (storage.foldername(name))[1] = auth.uid()::text
);

-- 允许用户读取已审核通过的公开资源
CREATE POLICY "Users can read approved public PPT files"
ON storage.objects FOR SELECT
TO authenticated
USING (
    bucket_id = 'ppt-files' AND
    EXISTS (
        SELECT 1 FROM ppt_resources
        WHERE file_path = storage.objects.name
          AND status = 'approved'
          AND is_public = true
    )
);

-- 允许用户读取自己上传的文件
CREATE POLICY "Users can read their own PPT files"
ON storage.objects FOR SELECT
TO authenticated
USING (
    bucket_id = 'ppt-files' AND
    (storage.foldername(name))[1] = auth.uid()::text
);

-- 允许管理员读取所有文件
CREATE POLICY "Admins can read all PPT files"
ON storage.objects FOR SELECT
TO authenticated
USING (
    bucket_id = 'ppt-files' AND
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- 允许用户删除自己上传的文件
CREATE POLICY "Users can delete their own PPT files"
ON storage.objects FOR DELETE
TO authenticated
USING (
    bucket_id = 'ppt-files' AND
    (storage.foldername(name))[1] = auth.uid()::text
);

-- 允许管理员删除任何文件
CREATE POLICY "Admins can delete any PPT files"
ON storage.objects FOR DELETE
TO authenticated
USING (
    bucket_id = 'ppt-files' AND
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- ============ 缩略图存储桶权限策略 ============

-- 允许认证用户上传缩略图
CREATE POLICY "Authenticated users can upload thumbnails"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (bucket_id = 'thumbnails');

-- 允许所有人读取缩略图（公开访问）
CREATE POLICY "Anyone can read thumbnails"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'thumbnails');

-- 允许用户删除自己资源的缩略图
CREATE POLICY "Users can delete their resource thumbnails"
ON storage.objects FOR DELETE
TO authenticated
USING (
    bucket_id = 'thumbnails' AND
    EXISTS (
        SELECT 1 FROM ppt_resources
        WHERE thumbnail_url LIKE '%' || storage.objects.name
          AND uploader_id = auth.uid()
    )
);

-- ============ 头像存储桶权限策略 ============

-- 允许用户上传自己的头像
CREATE POLICY "Users can upload their own avatar"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (
    bucket_id = 'avatars' AND
    name LIKE auth.uid()::text || '%'
);

-- 允许所有人读取头像
CREATE POLICY "Anyone can read avatars"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'avatars');

-- 允许用户删除自己的头像
CREATE POLICY "Users can delete their own avatar"
ON storage.objects FOR DELETE
TO authenticated
USING (
    bucket_id = 'avatars' AND
    name LIKE auth.uid()::text || '%'
);
```

### 8.4 文件上传实现

```typescript
// 文件上传服务
class FileUploadService {
  private supabase: SupabaseClient
  private namingService: StorageNamingService
  
  /**
   * 上传PPT文件（支持分片上传）
   */
  async uploadPPTFile(
    file: File,
    onProgress?: (progress: number) => void
  ): Promise<UploadResult> {
    // 1. 验证文件
    this.validateFile(file)
    
    // 2. 生成文件哈希（检查是否已存在）
    const fileHash = await this.namingService.generateFileHash(file)
    const existingResource = await this.checkDuplicateFile(fileHash)
    
    if (existingResource) {
      throw new Error('该文件已存在，请勿重复上传')
    }
    
    // 3. 获取当前用户ID
    const { data: { user } } = await this.supabase.auth.getUser()
    if (!user) throw new Error('未登录')
    
    // 4. 生成文件路径
    const filePath = this.namingService.generatePPTFilePath(
      user.id,
      file.name
    )
    
    // 5. 上传文件
    const { data, error } = await this.supabase.storage
      .from('ppt-files')
      .upload(filePath, file, {
        cacheControl: '3600',
        upsert: false,
        onUploadProgress: (progress) => {
          const percent = (progress.loaded / progress.total) * 100
          onProgress?.(percent)
        },
      })
    
    if (error) throw error
    
    // 6. 获取文件URL
    const { data: urlData } = this.supabase.storage
      .from('ppt-files')
      .getPublicUrl(filePath)
    
    return {
      path: filePath,
      url: urlData.publicUrl,
      size: file.size,
      hash: fileHash,
    }
  }
  
  /**
   * 生成缩略图并上传
   */
  async generateAndUploadThumbnail(
    resourceId: string,
    pptFilePath: string
  ): Promise<string> {
    // 调用Edge Function生成缩略图
    const { data, error } = await this.supabase.functions.invoke(
      'generate-thumbnail',
      {
        body: { file_path: pptFilePath },
      }
    )
    
    if (error) throw error
    
    // 上传缩略图
    const thumbnailPath = this.namingService.generateThumbnailPath(resourceId)
    const thumbnailBlob = this.base64ToBlob(data.thumbnail)
    
    const { error: uploadError } = await this.supabase.storage
      .from('thumbnails')
      .upload(thumbnailPath, thumbnailBlob, {
        contentType: 'image/webp',
        cacheControl: '86400', // 缓存1天
      })
    
    if (uploadError) throw uploadError
    
    // 返回缩略图URL
    const { data: urlData } = this.supabase.storage
      .from('thumbnails')
      .getPublicUrl(thumbnailPath)
    
    return urlData.publicUrl
  }
  
  /**
   * 验证文件
   */
  private validateFile(file: File): void {
    const maxSize = 100 * 1024 * 1024 // 100MB
    const allowedTypes = [
      'application/vnd.ms-powerpoint',
      'application/vnd.openxmlformats-officedocument.presentationml.presentation',
    ]
    
    if (file.size > maxSize) {
      throw new Error('文件大小不能超过100MB')
    }
    
    if (!allowedTypes.includes(file.type)) {
      throw new Error('只支持PPT和PPTX格式')
    }
  }
  
  /**
   * 检查重复文件
   */
  private async checkDuplicateFile(fileHash: string): Promise<any> {
    const { data } = await this.supabase
      .from('ppt_resources')
      .select('id, title')
      .eq('file_hash', fileHash)
      .single()
    
    return data
  }
  
  /**
   * Base64转Blob
   */
  private base64ToBlob(base64: string): Blob {
    const byteString = atob(base64.split(',')[1])
    const mimeString = base64.split(',')[0].split(':')[1].split(';')[0]
    const ab = new ArrayBuffer(byteString.length)
    const ia = new Uint8Array(ab)
    
    for (let i = 0; i < byteString.length; i++) {
      ia[i] = byteString.charCodeAt(i)
    }
    
    return new Blob([ab], { type: mimeString })
  }
}

interface UploadResult {
  path: string
  url: string
  size: number
  hash: string
}
```

## 9. 用户认证流程

### 9.1 Supabase Auth 配置

```typescript
// Supabase客户端配置
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: true,
    storage: window.localStorage,
    flowType: 'pkce', // 使用PKCE流程增强安全性
  },
})

// 认证配置
export const AUTH_CONFIG = {
  // 邮箱验证
  emailVerification: true,
  
  // 密码强度要求
  passwordRequirements: {
    minLength: 8,
    requireUppercase: true,
    requireLowercase: true,
    requireNumbers: true,
    requireSpecialChars: false,
  },
  
  // 会话配置
  session: {
    expiresIn: 3600, // 1小时
    refreshTokenRotation: true,
  },
  
  // 重定向URL
  redirectUrls: {
    signIn: '/dashboard',
    signOut: '/login',
    emailVerification: '/verify-email',
    passwordReset: '/reset-password',
  },
}
```

### 9.2 用户注册流程实现

```typescript
// 注册服务
class AuthService {
  private supabase: SupabaseClient
  
  /**
   * 用户注册
   */
  async signUp(
    email: string,
    password: string,
    name: string,
    department?: string
  ): Promise<AuthResponse> {
    // 1. 验证输入
    this.validateEmail(email)
    this.validatePassword(password)
    
    // 2. 调用Supabase注册API
    const { data, error } = await this.supabase.auth.signUp({
      email,
      password,
      options: {
        data: {
          name,
          role: 'teacher', // 默认角色
          department,
        },
        emailRedirectTo: `${window.location.origin}/verify-email`,
      },
    })
    
    if (error) throw error
    
    // 3. 创建用户资料（通过数据库触发器自动创建）
    // 触发器会在auth.users插入时自动在public.users创建记录
    
    return {
      user: data.user,
      session: data.session,
      message: '注册成功！请查收验证邮件。',
    }
  }
  
  /**
   * 用户登录
   */
  async signIn(email: string, password: string): Promise<AuthResponse> {
    const { data, error } = await this.supabase.auth.signInWithPassword({
      email,
      password,
    })
    
    if (error) throw error
    
    // 检查邮箱是否已验证
    if (!data.user?.email_confirmed_at) {
      throw new Error('请先验证邮箱后再登录')
    }
    
    // 获取用户详细信息
    const userProfile = await this.getUserProfile(data.user.id)
    
    return {
      user: data.user,
      session: data.session,
      profile: userProfile,
    }
  }
  
  /**
   * 退出登录
   */
  async signOut(): Promise<void> {
    const { error } = await this.supabase.auth.signOut()
    if (error) throw error
  }
  
  /**
   * 获取当前用户
   */
  async getCurrentUser(): Promise<User | null> {
    const { data: { user } } = await this.supabase.auth.getUser()
    
    if (!user) return null
    
    const profile = await this.getUserProfile(user.id)
    
    return {
      ...user,
      ...profile,
    }
  }
  
  /**
   * 重置密码（发送邮件）
   */
  async resetPassword(email: string): Promise<void> {
    const { error } = await this.supabase.auth.resetPasswordForEmail(email, {
      redirectTo: `${window.location.origin}/reset-password`,
    })
    
    if (error) throw error
  }
  
  /**
   * 更新密码
   */
  async updatePassword(newPassword: string): Promise<void> {
    this.validatePassword(newPassword)
    
    const { error } = await this.supabase.auth.updateUser({
      password: newPassword,
    })
    
    if (error) throw error
  }
  
  /**
   * 更新用户资料
   */
  async updateProfile(updates: Partial<UserProfile>): Promise<UserProfile> {
    const { data: { user } } = await this.supabase.auth.getUser()
    if (!user) throw new Error('未登录')
    
    const { data, error } = await this.supabase
      .from('users')
      .update(updates)
      .eq('id', user.id)
      .select()
      .single()
    
    if (error) throw error
    
    return data
  }
  
  /**
   * 获取用户资料
   */
  private async getUserProfile(userId: string): Promise<UserProfile> {
    const { data, error } = await this.supabase
      .from('users')
      .select('*')
      .eq('id', userId)
      .single()
    
    if (error) throw error
    
    return data
  }
  
  /**
   * 验证邮箱格式
   */
  private validateEmail(email: string): void {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    if (!emailRegex.test(email)) {
      throw new Error('邮箱格式不正确')
    }
  }
  
  /**
   * 验证密码强度
   */
  private validatePassword(password: string): void {
    const { passwordRequirements } = AUTH_CONFIG
    
    if (password.length < passwordRequirements.minLength) {
      throw new Error(`密码长度至少${passwordRequirements.minLength}位`)
    }
    
    if (passwordRequirements.requireUppercase && !/[A-Z]/.test(password)) {
      throw new Error('密码必须包含大写字母')
    }
    
    if (passwordRequirements.requireLowercase && !/[a-z]/.test(password)) {
      throw new Error('密码必须包含小写字母')
    }
    
    if (passwordRequirements.requireNumbers && !/\d/.test(password)) {
      throw new Error('密码必须包含数字')
    }
  }
}

interface AuthResponse {
  user: any
  session: any
  profile?: UserProfile
  message?: string
}

interface UserProfile {
  id: string
  email: string
  name: string
  role: string
  avatar_url?: string
  department?: string
  phone?: string
  created_at: string
  updated_at: string
}
```

### 9.3 权限验证中间件

```typescript
// 权限验证Hook
export function useAuth() {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)
  
  useEffect(() => {
    // 获取当前会话
    supabase.auth.getSession().then(({ data: { session } }) => {
      setUser(session?.user ?? null)
      setLoading(false)
    })
    
    // 监听认证状态变化
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      (_event, session) => {
        setUser(session?.user ?? null)
      }
    )
    
    return () => subscription.unsubscribe()
  }, [])
  
  return { user, loading }
}

// 权限检查Hook
export function usePermission() {
  const { user } = useAuth()
  
  const hasRole = (roles: string[]): boolean => {
    if (!user) return false
    const userRole = user.user_metadata?.role
    return roles.includes(userRole)
  }
  
  const isAdmin = (): boolean => {
    return hasRole(['admin', 'super_admin'])
  }
  
  const isSuperAdmin = (): boolean => {
    return hasRole(['super_admin'])
  }
  
  const canUpload = (): boolean => {
    return hasRole(['teacher', 'admin', 'super_admin'])
  }
  
  const canReview = (): boolean => {
    return hasRole(['admin', 'super_admin'])
  }
  
  const canManageUsers = (): boolean => {
    return hasRole(['super_admin'])
  }
  
  return {
    hasRole,
    isAdmin,
    isSuperAdmin,
    canUpload,
    canReview,
    canManageUsers,
  }
}

// 路由保护组件
export function ProtectedRoute({
  children,
  requiredRoles,
}: {
  children: React.ReactNode
  requiredRoles?: string[]
}) {
  const { user, loading } = useAuth()
  const { hasRole } = usePermission()
  const router = useRouter()
  
  useEffect(() => {
    if (!loading) {
      if (!user) {
        router.push('/login')
      } else if (requiredRoles && !hasRole(requiredRoles)) {
        router.push('/unauthorized')
      }
    }
  }, [user, loading, requiredRoles])
  
  if (loading) {
    return <LoadingSpinner />
  }
  
  if (!user || (requiredRoles && !hasRole(requiredRoles))) {
    return null
  }
  
  return <>{children}</>
}
```

### 9.4 数据库触发器（自动创建用户资料）

```sql
-- 创建触发器函数：当auth.users插入时自动创建public.users记录
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO public.users (id, email, name, role, avatar_url, department)
    VALUES (
        NEW.id,
        NEW.email,
        COALESCE(NEW.raw_user_meta_data->>'name', ''),
        COALESCE(NEW.raw_user_meta_data->>'role', 'teacher'),
        NEW.raw_user_meta_data->>'avatar_url',
        NEW.raw_user_meta_data->>'department'
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- 创建触发器
CREATE TRIGGER on_auth_user_created
    AFTER INSERT ON auth.users
    FOR EACH ROW
    EXECUTE FUNCTION public.handle_new_user();

-- 创建触发器函数：当auth.users更新时同步更新public.users
CREATE OR REPLACE FUNCTION public.handle_user_update()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE public.users
    SET
        email = NEW.email,
        updated_at = NOW()
    WHERE id = NEW.id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- 创建触发器
CREATE TRIGGER on_auth_user_updated
    AFTER UPDATE ON auth.users
    FOR EACH ROW
    EXECUTE FUNCTION public.handle_user_update();
```

## 10. 搜索功能实现方案

### 10.1 PPT内容提取方案

```typescript
// Edge Function: extract-ppt-content
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  try {
    const { file_path } = await req.json()
    
    // 1. 从Storage下载文件
    const supabase = createClient(
      Deno.env.get('SUPABASE_URL') ?? '',
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') ?? ''
    )
    
    const { data: fileData, error: downloadError } = await supabase.storage
      .from('ppt-files')
      .download(file_path)
    
    if (downloadError) throw downloadError
    
    // 2. 调用Apache Tika进行内容提取
    const formData = new FormData()
    formData.append('file', fileData)
    
    const tikaResponse = await fetch('http://tika-server:9998/tika', {
      method: 'PUT',
      headers: {
        'Accept': 'application/json',
      },
      body: fileData,
    })
    
    if (!tikaResponse.ok) {
      throw new Error('Tika extraction failed')
    }
    
    const extractedData = await tikaResponse.json()
    
    // 3. 提取元数据
    const metadataResponse = await fetch('http://tika-server:9998/meta', {
      method: 'PUT',
      body: fileData,
    })
    
    const metadata = await metadataResponse.json()
    
    // 4. 返回提取结果
    return new Response(
      JSON.stringify({
        text: extractedData.text || '',
        metadata: {
          page_count: parseInt(metadata['slide-count'] || '0'),
          author: metadata['meta:author'] || '',
          title: metadata['dc:title'] || '',
          created: metadata['meta:creation-date'] || '',
          modified: metadata['meta:save-date'] || '',
        },
        success: true,
      }),
      {
        headers: { 'Content-Type': 'application/json' },
      }
    )
  } catch (error) {
    return new Response(
      JSON.stringify({
        error: error.message,
        success: false,
      }),
      {
        status: 500,
        headers: { 'Content-Type': 'application/json' },
      }
    )
  }
})
```

### 10.2 全文检索实现（pgroonga）

```sql
-- ============ 启用pgroonga扩展 ============

CREATE EXTENSION IF NOT EXISTS pgroonga;

-- ============ 创建全文检索索引 ============

-- 为extracted_content字段创建pgroonga索引（支持中文分词）
CREATE INDEX idx_ppt_resources_content_pgroonga
ON ppt_resources
USING pgroonga (extracted_content pgroonga_text_full_text_search_ops_v2);

-- 为title字段创建pgroonga索引
CREATE INDEX idx_ppt_resources_title_pgroonga
ON ppt_resources
USING pgroonga (title pgroonga_text_full_text_search_ops_v2);

-- 创建复合索引（title + description + extracted_content）
CREATE INDEX idx_ppt_resources_full_text_pgroonga
ON ppt_resources
USING pgroonga ((ARRAY[title, description, extracted_content]));

-- ============ 创建搜索函数 ============

/**
 * 全文搜索函数
 * 支持中文分词、多字段搜索、相关度排序
 */
CREATE OR REPLACE FUNCTION search_resources(
    query_text TEXT,
    subject_filter UUID DEFAULT NULL,
    grade_filter UUID DEFAULT NULL,
    tag_filters UUID[] DEFAULT NULL,
    status_filter TEXT DEFAULT 'approved',
    uploader_filter UUID DEFAULT NULL,
    date_from TIMESTAMP DEFAULT NULL,
    date_to TIMESTAMP DEFAULT NULL,
    sort_by TEXT DEFAULT 'relevance',
    sort_order TEXT DEFAULT 'desc',
    page_num INTEGER DEFAULT 1,
    page_size INTEGER DEFAULT 20
)
RETURNS TABLE (
    id UUID,
    title VARCHAR,
    description TEXT,
    file_name VARCHAR,
    thumbnail_url TEXT,
    uploader_id UUID,
    uploader_name VARCHAR,
    subject_id UUID,
    subject_name VARCHAR,
    grade_id UUID,
    grade_name VARCHAR,
    page_count INTEGER,
    view_count INTEGER,
    download_count INTEGER,
    created_at TIMESTAMP,
    relevance_score FLOAT,
    highlight TEXT,
    total_count BIGINT
)
LANGUAGE plpgsql
AS $$
DECLARE
    offset_val INTEGER;
    total_records BIGINT;
BEGIN
    offset_val := (page_num - 1) * page_size;
    
    -- 计算总记录数
    SELECT COUNT(*) INTO total_records
    FROM ppt_resources r
    WHERE
        -- 全文搜索条件
        (query_text IS NULL OR query_text = '' OR
         r.extracted_content &@~ query_text OR
         r.title &@~ query_text OR
         r.description &@~ query_text)
        -- 学科筛选
        AND (subject_filter IS NULL OR r.subject_id = subject_filter)
        -- 年级筛选
        AND (grade_filter IS NULL OR r.grade_id = grade_filter)
        -- 状态筛选
        AND (status_filter IS NULL OR r.status = status_filter)
        -- 上传者筛选
        AND (uploader_filter IS NULL OR r.uploader_id = uploader_filter)
        -- 日期范围筛选
        AND (date_from IS NULL OR r.created_at >= date_from)
        AND (date_to IS NULL OR r.created_at <= date_to)
        -- 标签筛选
        AND (tag_filters IS NULL OR tag_filters = '{}' OR
             EXISTS (
                 SELECT 1 FROM resource_tags rt
                 WHERE rt.resource_id = r.id
                   AND rt.tag_id = ANY(tag_filters)
             ));
    
    -- 返回搜索结果
    RETURN QUERY
    SELECT
        r.id,
        r.title,
        r.description,
        r.file_name,
        r.thumbnail_url,
        r.uploader_id,
        u.name AS uploader_name,
        r.subject_id,
        s.name AS subject_name,
        r.grade_id,
        g.name AS grade_name,
        r.page_count,
        r.view_count,
        r.download_count,
        r.created_at,
        -- 计算相关度分数
        CASE
            WHEN query_text IS NULL OR query_text = '' THEN 0
            ELSE pgroonga_score(r.tableoid, r.ctid)
        END AS relevance_score,
        -- 生成高亮摘要
        CASE
            WHEN query_text IS NOT NULL AND query_text != '' THEN
                pgroonga_highlight_html(
                    r.extracted_content,
                    pgroonga_query_extract_keywords(query_text),
                    'html'
                )
            ELSE NULL
        END AS highlight,
        total_records AS total_count
    FROM ppt_resources r
    LEFT JOIN users u ON r.uploader_id = u.id
    LEFT JOIN subjects s ON r.subject_id = s.id
    LEFT JOIN grades g ON r.grade_id = g.id
    WHERE
        -- 全文搜索条件
        (query_text IS NULL OR query_text = '' OR
         r.extracted_content &@~ query_text OR
         r.title &@~ query_text OR
         r.description &@~ query_text)
        -- 学科筛选
        AND (subject_filter IS NULL OR r.subject_id = subject_filter)
        -- 年级筛选
        AND (grade_filter IS NULL OR r.grade_id = grade_filter)
        -- 状态筛选
        AND (status_filter IS NULL OR r.status = status_filter)
        -- 上传者筛选
        AND (uploader_filter IS NULL OR r.uploader_id = uploader_filter)
        -- 日期范围筛选
        AND (date_from IS NULL OR r.created_at >= date_from)
        AND (date_to IS NULL OR r.created_at <= date_to)
        -- 标签筛选
        AND (tag_filters IS NULL OR tag_filters = '{}' OR
             EXISTS (
                 SELECT 1 FROM resource_tags rt
                 WHERE rt.resource_id = r.id
                   AND rt.tag_id = ANY(tag_filters)
             ))
    ORDER BY
        CASE
            WHEN sort_by = 'relevance' THEN pgroonga_score(r.tableoid, r.ctid)
            WHEN sort_by = 'created_at' THEN EXTRACT(EPOCH FROM r.created_at)
            WHEN sort_by = 'view_count' THEN r.view_count::FLOAT
            WHEN sort_by = 'download_count' THEN r.download_count::FLOAT
            ELSE pgroonga_score(r.tableoid, r.ctid)
        END DESC
    LIMIT page_size
    OFFSET offset_val;
END;
$$;

-- ============ 创建搜索建议函数 ============

/**
 * 搜索建议函数
 * 基于历史搜索和资源标题提供自动补全
 */
CREATE OR REPLACE FUNCTION get_search_suggestions(
    query_text TEXT,
    max_results INTEGER DEFAULT 5
)
RETURNS TABLE (
    suggestion TEXT,
    type TEXT,
    count INTEGER
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    -- 从资源标题中获取建议
    SELECT DISTINCT
        r.title AS suggestion,
        'resource'::TEXT AS type,
        COUNT(*)::INTEGER AS count
    FROM ppt_resources r
    WHERE
        r.title &@~ query_text
        AND r.status = 'approved'
    GROUP BY r.title
    ORDER BY count DESC
    LIMIT max_results;
END;
$$;

-- ============ 创建热门搜索统计函数 ============

/**
 * 获取热门搜索关键词
 */
CREATE OR REPLACE FUNCTION get_popular_searches(
    days INTEGER DEFAULT 7,
    max_results INTEGER DEFAULT 10
)
RETURNS TABLE (
    keyword TEXT,
    search_count BIGINT
)
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY
    SELECT
        details->>'query' AS keyword,
        COUNT(*) AS search_count
    FROM audit_logs
    WHERE
        action = 'search_resources'
        AND created_at >= NOW() - INTERVAL '1 day' * days
        AND details->>'query' IS NOT NULL
        AND details->>'query' != ''
    GROUP BY details->>'query'
    ORDER BY search_count DESC
    LIMIT max_results;
END;
$$;
```

### 10.3 前端搜索实现

```typescript
// 搜索服务
class SearchService {
  private supabase: SupabaseClient
  
  /**
   * 全文搜索
   */
  async searchResources(
    query: string,
    filters: SearchFilters = {},
    pagination: Pagination = { page: 1, page_size: 20 }
  ): Promise<SearchResponse> {
    const startTime = Date.now()
    
    const { data, error } = await this.supabase.rpc('search_resources', {
      query_text: query,
      subject_filter: filters.subject_id || null,
      grade_filter: filters.grade_id || null,
      tag_filters: filters.tag_ids || null,
      status_filter: filters.status || 'approved',
      uploader_filter: filters.uploader_id || null,
      date_from: filters.date_from || null,
      date_to: filters.date_to || null,
      sort_by: filters.sort_by || 'relevance',
      sort_order: filters.sort_order || 'desc',
      page_num: pagination.page,
      page_size: pagination.page_size,
    })
    
    if (error) throw error
    
    const took = Date.now() - startTime
    const total = data[0]?.total_count || 0
    const totalPages = Math.ceil(total / pagination.page_size)
    
    // 记录搜索日志
    await this.logSearch(query, filters, total)
    
    return {
      data: data.map((item: any) => ({
        ...item,
        total_count: undefined, // 移除total_count字段
      })),
      total,
      page: pagination.page,
      page_size: pagination.page_size,
      total_pages: totalPages,
      query,
      took,
    }
  }
  
  /**
   * 获取搜索建议
   */
  async getSuggestions(query: string): Promise<string[]> {
    if (query.length < 2) return []
    
    const { data, error } = await this.supabase.rpc('get_search_suggestions', {
      query_text: query,
      max_results: 5,
    })
    
    if (error) throw error
    
    return data.map((item: any) => item.suggestion)
  }
  
  /**
   * 获取热门搜索
   */
  async getPopularSearches(days: number = 7): Promise<PopularSearch[]> {
    const { data, error } = await this.supabase.rpc('get_popular_searches', {
      days,
      max_results: 10,
    })
    
    if (error) throw error
    
    return data
  }
  
  /**
   * 记录搜索日志
   */
  private async logSearch(
    query: string,
    filters: SearchFilters,
    resultCount: number
  ): Promise<void> {
    const { data: { user } } = await this.supabase.auth.getUser()
    
    await this.supabase.from('audit_logs').insert({
      user_id: user?.id || null,
      action: 'search_resources',
      resource_type: 'search',
      details: {
        query,
        filters,
        result_count: resultCount,
      },
    })
  }
}

// React搜索组件
export function SearchBar() {
  const [query, setQuery] = useState('')
  const [suggestions, setSuggestions] = useState<string[]>([])
  const [isLoading, setIsLoading] = useState(false)
  const searchService = new SearchService()
  
  // 防抖处理
  const debouncedQuery = useDebounce(query, 300)
  
  // 获取搜索建议
  useEffect(() => {
    if (debouncedQuery) {
      searchService.getSuggestions(debouncedQuery).then(setSuggestions)
    } else {
      setSuggestions([])
    }
  }, [debouncedQuery])
  
  // 执行搜索
  const handleSearch = async () => {
    if (!query.trim()) return
    
    setIsLoading(true)
    try {
      const results = await searchService.searchResources(query)
      // 处理搜索结果...
    } finally {
      setIsLoading(false)
    }
  }
  
  return (
    <div className="relative">
      <Input
        type="text"
        placeholder="搜索PPT资源..."
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        onKeyPress={(e) => e.key === 'Enter' && handleSearch()}
      />
      
      {suggestions.length > 0 && (
        <div className="absolute top-full left-0 right-0 bg-white border rounded-md shadow-lg mt-1 z-10">
          {suggestions.map((suggestion, index) => (
            <div
              key={index}
              className="px-4 py-2 hover:bg-gray-100 cursor-pointer"
              onClick={() => {
                setQuery(suggestion)
                handleSearch()
              }}
            >
              {suggestion}
            </div>
          ))}
        </div>
      )}
      
      <Button onClick={handleSearch} disabled={isLoading}>
        {isLoading ? '搜索中...' : '搜索'}
      </Button>
    </div>
  )
}
```

## 11. 安全性和权限控制设计

### 11.1 Row Level Security (RLS) 策略

```sql
-- ============ 启用RLS ============

ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE ppt_resources ENABLE ROW LEVEL SECURITY;
ALTER TABLE subjects ENABLE ROW LEVEL SECURITY;
ALTER TABLE grades ENABLE ROW LEVEL SECURITY;
ALTER TABLE tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE resource_tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE favorites ENABLE ROW LEVEL SECURITY;
ALTER TABLE download_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_logs ENABLE ROW LEVEL SECURITY;

-- ============ users表RLS策略 ============

-- 用户可以查看所有用户的基本信息
CREATE POLICY "Users can view all users"
ON users FOR SELECT
TO authenticated
USING (true);

-- 用户只能更新自己的信息
CREATE POLICY "Users can update their own profile"
ON users FOR UPDATE
TO authenticated
USING (id = auth.uid())
WITH CHECK (id = auth.uid());

-- 管理员可以更新所有用户信息
CREATE POLICY "Admins can update all users"
ON users FOR UPDATE
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- 超级管理员可以删除用户
CREATE POLICY "Super admins can delete users"
ON users FOR DELETE
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role = 'super_admin'
    )
);

-- ============ ppt_resources表RLS策略 ============

-- 所有认证用户可以查看已审核通过的公开资源
CREATE POLICY "Users can view approved public resources"
ON ppt_resources FOR SELECT
TO authenticated
USING (
    status = 'approved' AND is_public = true
);

-- 用户可以查看自己上传的所有资源
CREATE POLICY "Users can view their own resources"
ON ppt_resources FOR SELECT
TO authenticated
USING (uploader_id = auth.uid());

-- 管理员可以查看所有资源
CREATE POLICY "Admins can view all resources"
ON ppt_resources FOR SELECT
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- 认证用户可以插入资源
CREATE POLICY "Authenticated users can insert resources"
ON ppt_resources FOR INSERT
TO authenticated
WITH CHECK (
    uploader_id = auth.uid()
);

-- 用户可以更新自己上传的待审核资源
CREATE POLICY "Users can update their own pending resources"
ON ppt_resources FOR UPDATE
TO authenticated
USING (
    uploader_id = auth.uid() AND status = 'pending'
)
WITH CHECK (
    uploader_id = auth.uid() AND status = 'pending'
);

-- 管理员可以更新所有资源（用于审核）
CREATE POLICY "Admins can update all resources"
ON ppt_resources FOR UPDATE
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- 用户可以删除自己上传的待审核资源
CREATE POLICY "Users can delete their own pending resources"
ON ppt_resources FOR DELETE
TO authenticated
USING (
    uploader_id = auth.uid() AND status = 'pending'
);

-- 管理员可以删除任何资源
CREATE POLICY "Admins can delete any resources"
ON ppt_resources FOR DELETE
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- ============ favorites表RLS策略 ============

-- 用户只能查看自己的收藏
CREATE POLICY "Users can view their own favorites"
ON favorites FOR SELECT
TO authenticated
USING (user_id = auth.uid());

-- 用户可以添加收藏
CREATE POLICY "Users can insert favorites"
ON favorites FOR INSERT
TO authenticated
WITH CHECK (user_id = auth.uid());

-- 用户可以删除自己的收藏
CREATE POLICY "Users can delete their own favorites"
ON favorites FOR DELETE
TO authenticated
USING (user_id = auth.uid());

-- ============ download_logs表RLS策略 ============

-- 用户可以查看自己的下载记录
CREATE POLICY "Users can view their own download logs"
ON download_logs FOR SELECT
TO authenticated
USING (user_id = auth.uid());

-- 管理员可以查看所有下载记录
CREATE POLICY "Admins can view all download logs"
ON download_logs FOR SELECT
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- 系统可以插入下载记录
CREATE POLICY "System can insert download logs"
ON download_logs FOR INSERT
TO authenticated
WITH CHECK (user_id = auth.uid());

-- ============ audit_logs表RLS策略 ============

-- 用户可以查看自己的操作日志
CREATE POLICY "Users can view their own audit logs"
ON audit_logs FOR SELECT
TO authenticated
USING (user_id = auth.uid());

-- 管理员可以查看所有审计日志
CREATE POLICY "Admins can view all audit logs"
ON audit_logs FOR SELECT
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- 系统可以插入审计日志
CREATE POLICY "System can insert audit logs"
ON audit_logs FOR INSERT
TO authenticated
WITH CHECK (true);

-- ============ subjects、grades、tags表RLS策略 ============

-- 所有认证用户可以查看
CREATE POLICY "Users can view subjects"
ON subjects FOR SELECT
TO authenticated
USING (is_active = true);

CREATE POLICY "Users can view grades"
ON grades FOR SELECT
TO authenticated
USING (is_active = true);

CREATE POLICY "Users can view tags"
ON tags FOR SELECT
TO authenticated
USING (true);

-- 管理员可以管理
CREATE POLICY "Admins can manage subjects"
ON subjects FOR ALL
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
)
WITH CHECK (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

CREATE POLICY "Admins can manage grades"
ON grades FOR ALL
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
)
WITH CHECK (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

CREATE POLICY "Admins can manage tags"
ON tags FOR ALL
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
)
WITH CHECK (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);

-- ============ resource_tags表RLS策略 ============

-- 所有认证用户可以查看资源标签
CREATE POLICY "Users can view resource tags"
ON resource_tags FOR SELECT
TO authenticated
USING (true);

-- 用户可以为自己的资源添加标签
CREATE POLICY "Users can add tags to their resources"
ON resource_tags FOR INSERT
TO authenticated
WITH CHECK (
    EXISTS (
        SELECT 1 FROM ppt_resources
        WHERE id = resource_id
          AND uploader_id = auth.uid()
    )
);

-- 用户可以删除自己资源的标签
CREATE POLICY "Users can remove tags from their resources"
ON resource_tags FOR DELETE
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM ppt_resources
        WHERE id = resource_id
          AND uploader_id = auth.uid()
    )
);

-- 管理员可以管理所有资源标签
CREATE POLICY "Admins can manage all resource tags"
ON resource_tags FOR ALL
TO authenticated
USING (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
)
WITH CHECK (
    EXISTS (
        SELECT 1 FROM users
        WHERE id = auth.uid()
          AND role IN ('admin', 'super_admin')
    )
);
```

### 11.2 数据加密方案

```sql
-- ============ 敏感数据加密 ============

-- 创建加密扩展
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- 加密函数（用于敏感字段）
CREATE OR REPLACE FUNCTION encrypt_sensitive_data(data TEXT)
RETURNS TEXT
LANGUAGE plpgsql
AS $$
DECLARE
    encryption_key TEXT;
BEGIN
    -- 从环境变量获取加密密钥
    encryption_key := current_setting('app.encryption_key', true);
    
    IF encryption_key IS NULL THEN
        RAISE EXCEPTION 'Encryption key not configured';
    END IF;
    
    RETURN encode(
        pgp_sym_encrypt(data, encryption_key),
        'base64'
    );
END;
$$;

-- 解密函数
CREATE OR REPLACE FUNCTION decrypt_sensitive_data(encrypted_data TEXT)
RETURNS TEXT
LANGUAGE plpgsql
AS $$
DECLARE
    encryption_key TEXT;
BEGIN
    encryption_key := current_setting('app.encryption_key', true);
    
    IF encryption_key IS NULL THEN
        RAISE EXCEPTION 'Encryption key not configured';
    END IF;
    
    RETURN pgp_sym_decrypt(
        decode(encrypted_data, 'base64'),
        encryption_key
    );
END;
$$;

-- ============ 密码哈希（已由Supabase Auth处理） ============

-- ============ 文件完整性校验 ============

-- 创建触发器：上传文件时自动计算哈希
CREATE OR REPLACE FUNCTION calculate_file_hash()
RETURNS TRIGGER AS $$
BEGIN
    -- file_hash在前端上传时已计算，这里只做验证
    IF NEW.file_hash IS NULL OR NEW.file_hash = '' THEN
        RAISE EXCEPTION 'File hash is required';
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_ppt_resource
    BEFORE INSERT ON ppt_resources
    FOR EACH ROW
    EXECUTE FUNCTION calculate_file_hash();

-- ============ 防止SQL注入 ============
-- 使用参数化查询（由Supabase客户端自动处理）
-- 所有用户输入都通过prepared statements传递

-- ============ XSS防护 ============
-- 前端使用React自动转义
-- 后端存储原始数据，前端渲染时转义
```

### 11.3 API速率限制

```typescript
// Edge Function: rate-limiter
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

// 速率限制配置
const RATE_LIMITS = {
  // 搜索API：每分钟30次
  search: {
    window: 60, // 秒
    max: 30,
  },
  // 上传API：每小时10次
  upload: {
    window: 3600,
    max: 10,
  },
  // 下载API：每小时50次
  download: {
    window: 3600,
    max: 50,
  },
  // 通用API：每分钟100次
  general: {
    window: 60,
    max: 100,
  },
}

async function checkRateLimit(
  userId: string,
  action: string,
  supabase: any
): Promise<{ allowed: boolean; remaining: number; resetAt: number }> {
  const limit = RATE_LIMITS[action] || RATE_LIMITS.general
  const now = Math.floor(Date.now() / 1000)
  const windowStart = now - limit.window
  
  // 查询时间窗口内的请求次数
  const { data, error } = await supabase
    .from('rate_limit_logs')
    .select('count')
    .eq('user_id', userId)
    .eq('action', action)
    .gte('created_at', new Date(windowStart * 1000).toISOString())
  
  const currentCount = data?.length || 0
  const allowed = currentCount < limit.max
  const remaining = Math.max(0, limit.max - currentCount - 1)
  const resetAt = now + limit.window
  
  if (allowed) {
    // 记录请求
    await supabase.from('rate_limit_logs').insert({
      user_id: userId,
      action,
      created_at: new Date().toISOString(),
    })
  }
  
  return { allowed, remaining, resetAt }
}

// 在前端请求拦截器中使用
export async function rateLimitMiddleware(
  request: Request,
  action: string
): Promise<Response | null> {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL') ?? '',
    Deno.env.get('SUPABASE_ANON_KEY') ?? ''
  )
  
  const authHeader = request.headers.get('Authorization')
  if (!authHeader) {
    return new Response('Unauthorized', { status: 401 })
  }
  
  const { data: { user } } = await supabase.auth.getUser(
    authHeader.replace('Bearer ', '')
  )
  
  if (!user) {
    return new Response('Unauthorized', { status: 401 })
  }
  
  const rateLimit = await checkRateLimit(user.id, action, supabase)
  
  if (!rateLimit.allowed) {
    return new Response(
      JSON.stringify({
        error: 'Rate limit exceeded',
        retry_after: rateLimit.resetAt,
      }),
      {
        status: 429,
        headers: {
          'Content-Type': 'application/json',
          'X-RateLimit-Limit': RATE_LIMITS[action].max.toString(),
          'X-RateLimit-Remaining': '0',
          'X-RateLimit-Reset': rateLimit.resetAt.toString(),
        },
      }
    )
  }
  
  // 添加速率限制头
  request.headers.set('X-RateLimit-Limit', RATE_LIMITS[action].max.toString())
  request.headers.set('X-RateLimit-Remaining', rateLimit.remaining.toString())
  request.headers.set('X-RateLimit-Reset', rateLimit.resetAt.toString())
  
  return null // 允许请求继续
}
```

### 11.4 审计日志系统

```typescript
// 审计日志服务
class AuditLogService {
  private supabase: SupabaseClient
  
  /**
   * 记录审计日志
   */
  async log(
    action: string,
    resourceType: string,
    resourceId?: string,
    details?: any
  ): Promise<void> {
    const { data: { user } } = await this.supabase.auth.getUser()
    
    // 获取客户端IP（在Edge Function中）
    const ipAddress = this.getClientIP()
    
    await this.supabase.from('audit_logs').insert({
      user_id: user?.id || null,
      action,
      resource_type: resourceType,
      resource_id: resourceId || null,
      details: details || {},
      ip_address: ipAddress,
    })
  }
  
  /**
   * 查询审计日志
   */
  async query(
    filters: AuditLogFilters,
    pagination: Pagination
  ): Promise<AuditLogListResponse> {
    let query = this.supabase
      .from('audit_logs')
      .select('*, users(name, email)', { count: 'exact' })
    
    // 应用筛选条件
    if (filters.user_id) {
      query = query.eq('user_id', filters.user_id)
    }
    
    if (filters.action) {
      query = query.eq('action', filters.action)
    }
    
    if (filters.resource_type) {
      query = query.eq('resource_type', filters.resource_type)
    }
    
    if (filters.date_from) {
      query = query.gte('created_at', filters.date_from)
    }
    
    if (filters.date_to) {
      query = query.lte('created_at', filters.date_to)
    }
    
    // 分页
    const offset = (pagination.page - 1) * pagination.page_size
    query = query
      .order('created_at', { ascending: false })
      .range(offset, offset + pagination.page_size - 1)
    
    const { data, error, count } = await query
    
    if (error) throw error
    
    return {
      data: data || [],
      total: count || 0,
      page: pagination.page,
      page_size: pagination.page_size,
      total_pages: Math.ceil((count || 0) / pagination.page_size),
    }
  }
  
  /**
   * 获取客户端IP
   */
  private getClientIP(): string {
    // 在Edge Function中从请求头获取
    // 在浏览器中无法直接获取，需要通过服务器
    return 'unknown'
  }
}

// 审计日志操作类型
export enum AuditAction {
  // 用户操作
  USER_LOGIN = 'user_login',
  USER_LOGOUT = 'user_logout',
  USER_REGISTER = 'user_register',
  USER_UPDATE_PROFILE = 'user_update_profile',
  USER_CHANGE_PASSWORD = 'user_change_password',
  
  // 资源操作
  RESOURCE_UPLOAD = 'resource_upload',
  RESOURCE_UPDATE = 'resource_update',
  RESOURCE_DELETE = 'resource_delete',
  RESOURCE_VIEW = 'resource_view',
  RESOURCE_DOWNLOAD = 'resource_download',
  RESOURCE_FAVORITE = 'resource_favorite',
  RESOURCE_UNFAVORITE = 'resource_unfavorite',
  
  // 审核操作
  RESOURCE_APPROVE = 'resource_approve',
  RESOURCE_REJECT = 'resource_reject',
  
  // 搜索操作
  SEARCH_RESOURCES = 'search_resources',
  
  // 管理操作
  USER_ROLE_UPDATE = 'user_role_update',
  CATEGORY_CREATE = 'category_create',
  CATEGORY_UPDATE = 'category_update',
  CATEGORY_DELETE = 'category_delete',
  TAG_CREATE = 'tag_create',
  TAG_UPDATE = 'tag_update',
  TAG_DELETE = 'tag_delete',
}
```

## 12. 不明确的方面

### 12.1 技术实现方面

1. **PPT内容提取精度**
   - Apache Tika对复杂PPT格式的支持程度需要实际测试
   - 图表、公式等特殊内容的提取效果待验证
   - 建议：先实现基础文本提取，后续迭代优化

2. **全文检索性能**
   - pgroonga在大数据量（10万+资源）下的性能表现需要压测
   - 中文分词质量和搜索相关度需要调优
   - 建议：初期数据量较小时先使用，后续考虑引入Elasticsearch

3. **文件预览方案**
   - PPT在线预览的技术方案需要确认：
     * 方案A：转换为PDF后使用pdf.js预览
     * 方案B：使用Office Online或LibreOffice Online
     * 方案C：转换为图片序列预览
   - 建议：优先使用方案A（成本低、易实现）

### 12.2 业务需求方面

1. **资源审核流程**
   - 是否需要多级审核（学科组长→教务主任）？
   - 审核不通过的资源是否允许修改后重新提交？
   - 建议：初期采用单级审核，后续根据需求扩展

2. **权限管理粒度**
   - 是否需要按学科、年级设置不同的管理员？
   - 是否需要"资源协作者"角色（多人共同编辑资源信息）？
   - 建议：先实现基础的三级权限（教师、管理员、超级管理员）

3. **资源版本管理**
   - 是否需要保留资源的历史版本？
   - 更新资源时是否需要重新审核？
   - 建议：初期不支持版本管理，更新需重新审核

4. **资源评价机制**
   - 是否需要教师对资源进行评分、评论？
   - 是否需要"推荐资源"功能？
   - 建议：后续迭代添加，初期专注核心功能

### 12.3 部署运维方面

1. **数据备份策略**
   - Supabase自动备份是否满足需求？
   - 是否需要额外的本地备份方案？
   - 建议：使用Supabase的自动备份，定期导出重要数据

2. **存储容量规划**
   - 预估200名教师每年上传多少PPT资源？
   - Supabase免费版8GB存储是否够用？
   - 建议：初期使用免费版，根据实际使用情况升级

3. **监控告警**
   - 是否需要系统监控和告警机制？
   - 关键指标：存储使用率、API调用量、错误率等
   - 建议：使用Supabase内置的监控面板，配置关键告警

### 12.4 合规性方面

1. **数据隐私保护**
   - 是否需要符合《个人信息保护法》要求？
   - 用户数据的存储位置（境内/境外）是否有限制？
   - 建议：咨询学校法务部门，确保合规

2. **知识产权保护**
   - 如何防止PPT资源被非法传播？
   - 是否需要添加水印功能？
   - 建议：实施访问控制、下载记录、文件水印等措施

3. **内容安全审查**
   - 是否需要对上传内容进行敏感词过滤？
   - 是否需要接入第三方内容审核服务？
   - 建议：初期依赖人工审核，后续考虑引入自动审核

## 13. 总结

本系统设计采用现代化的前后端分离架构，充分利用Supabase提供的BaaS服务，实现了：

1. **完整的用户认证体系**：基于Supabase Auth的安全认证和权限管理
2. **强大的搜索功能**：基于pgroonga的中文全文检索
3. **灵活的文件存储**：基于Supabase Storage的对象存储和权限控制
4. **细粒度的权限控制**：基于RLS的数据安全策略
5. **完善的审计日志**：记录所有关键操作，满足合规要求

系统设计遵循MVP原则，优先实现核心功能，为后续迭代预留扩展空间。通过合理的技术选型和架构设计，确保系统的可维护性、可扩展性和安全性。
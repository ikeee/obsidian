# PPT资源管理系统 - 项目文件结构

## 整体目录结构

```
ppt-resource-management-system/
├── frontend/                          # 前端应用
│   ├── public/                        # 静态资源
│   │   ├── favicon.ico
│   │   └── index.html
│   ├── src/
│   │   ├── assets/                    # 资源文件
│   │   │   ├── images/
│   │   │   └── styles/
│   │   ├── components/                # 可复用组件
│   │   │   ├── ui/                    # Shadcn-ui组件
│   │   │   │   ├── button.tsx
│   │   │   │   ├── card.tsx
│   │   │   │   ├── dialog.tsx
│   │   │   │   ├── dropdown-menu.tsx
│   │   │   │   ├── form.tsx
│   │   │   │   ├── input.tsx
│   │   │   │   ├── select.tsx
│   │   │   │   ├── table.tsx
│   │   │   │   ├── tabs.tsx
│   │   │   │   └── toast.tsx
│   │   │   ├── layout/                # 布局组件
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   └── MainLayout.tsx
│   │   │   ├── auth/                  # 认证相关组件
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   ├── RegisterForm.tsx
│   │   │   │   ├── PasswordResetForm.tsx
│   │   │   │   └── ProtectedRoute.tsx
│   │   │   ├── resource/              # 资源相关组件
│   │   │   │   ├── ResourceCard.tsx
│   │   │   │   ├── ResourceList.tsx
│   │   │   │   ├── ResourceDetail.tsx
│   │   │   │   ├── ResourceUpload.tsx
│   │   │   │   ├── ResourceFilter.tsx
│   │   │   │   └── ResourcePreview.tsx
│   │   │   ├── search/                # 搜索相关组件
│   │   │   │   ├── SearchBar.tsx
│   │   │   │   ├── SearchSuggestions.tsx
│   │   │   │   └── SearchResults.tsx
│   │   │   └── common/                # 通用组件
│   │   │       ├── Loading.tsx
│   │   │       ├── ErrorBoundary.tsx
│   │   │       ├── Pagination.tsx
│   │   │       └── EmptyState.tsx
│   │   ├── pages/                     # 页面组件
│   │   │   ├── auth/
│   │   │   │   ├── LoginPage.tsx
│   │   │   │   ├── RegisterPage.tsx
│   │   │   │   └── PasswordResetPage.tsx
│   │   │   ├── home/
│   │   │   │   └── HomePage.tsx
│   │   │   ├── resources/
│   │   │   │   ├── ResourceListPage.tsx
│   │   │   │   ├── ResourceDetailPage.tsx
│   │   │   │   └── ResourceUploadPage.tsx
│   │   │   ├── profile/
│   │   │   │   ├── ProfilePage.tsx
│   │   │   │   ├── MyResourcesPage.tsx
│   │   │   │   ├── MyFavoritesPage.tsx
│   │   │   │   └── DownloadHistoryPage.tsx
│   │   │   ├── admin/
│   │   │   │   ├── AdminDashboard.tsx
│   │   │   │   ├── ResourceReviewPage.tsx
│   │   │   │   ├── UserManagementPage.tsx
│   │   │   │   └── SystemStatsPage.tsx
│   │   │   └── error/
│   │   │       ├── NotFoundPage.tsx
│   │   │       └── UnauthorizedPage.tsx
│   │   ├── services/                  # 服务层
│   │   │   ├── api/
│   │   │   │   ├── supabase.ts        # Supabase客户端配置
│   │   │   │   ├── auth.service.ts    # 认证服务
│   │   │   │   ├── resource.service.ts # 资源服务
│   │   │   │   ├── search.service.ts  # 搜索服务
│   │   │   │   ├── category.service.ts # 分类服务
│   │   │   │   ├── admin.service.ts   # 管理服务
│   │   │   │   └── upload.service.ts  # 上传服务
│   │   │   └── storage/
│   │   │       └── naming.service.ts  # 文件命名服务
│   │   ├── hooks/                     # 自定义Hooks
│   │   │   ├── useAuth.ts
│   │   │   ├── usePermission.ts
│   │   │   ├── useResources.ts
│   │   │   ├── useSearch.ts
│   │   │   ├── useUpload.ts
│   │   │   └── useDebounce.ts
│   │   ├── store/                     # 状态管理
│   │   │   ├── authStore.ts
│   │   │   ├── resourceStore.ts
│   │   │   └── uiStore.ts
│   │   ├── types/                     # TypeScript类型定义
│   │   │   ├── auth.types.ts
│   │   │   ├── resource.types.ts
│   │   │   ├── user.types.ts
│   │   │   ├── category.types.ts
│   │   │   └── common.types.ts
│   │   ├── utils/                     # 工具函数
│   │   │   ├── format.ts
│   │   │   ├── validation.ts
│   │   │   ├── date.ts
│   │   │   └── file.ts
│   │   ├── constants/                 # 常量定义
│   │   │   ├── routes.ts
│   │   │   ├── config.ts
│   │   │   └── messages.ts
│   │   ├── lib/                       # 第三方库配置
│   │   │   └── utils.ts               # cn()等工具函数
│   │   ├── App.tsx                    # 应用主组件
│   │   ├── main.tsx                   # 应用入口
│   │   └── vite-env.d.ts
│   ├── .env.example                   # 环境变量示例
│   ├── .eslintrc.json                 # ESLint配置
│   ├── .prettierrc                    # Prettier配置
│   ├── components.json                # Shadcn-ui配置
│   ├── index.html
│   ├── package.json
│   ├── postcss.config.js
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   └── vite.config.ts
│
├── supabase/                          # Supabase配置
│   ├── functions/                     # Edge Functions
│   │   ├── extract-ppt-content/       # PPT内容提取
│   │   │   └── index.ts
│   │   ├── generate-thumbnail/        # 缩略图生成
│   │   │   └── index.ts
│   │   └── rate-limiter/              # 速率限制
│   │       └── index.ts
│   ├── migrations/                    # 数据库迁移
│   │   ├── 20240101000000_create_users_table.sql
│   │   ├── 20240101000001_create_subjects_table.sql
│   │   ├── 20240101000002_create_grades_table.sql
│   │   ├── 20240101000003_create_tags_table.sql
│   │   ├── 20240101000004_create_ppt_resources_table.sql
│   │   ├── 20240101000005_create_resource_tags_table.sql
│   │   ├── 20240101000006_create_favorites_table.sql
│   │   ├── 20240101000007_create_download_logs_table.sql
│   │   ├── 20240101000008_create_audit_logs_table.sql
│   │   ├── 20240101000009_create_rls_policies.sql
│   │   ├── 20240101000010_create_triggers.sql
│   │   ├── 20240101000011_enable_pgroonga.sql
│   │   ├── 20240101000012_create_search_functions.sql
│   │   └── 20240101000013_insert_seed_data.sql
│   ├── seed.sql                       # 初始数据
│   └── config.toml                    # Supabase配置
│
├── docs/                              # 文档
│   ├── prd/
│   │   └── ppt_management_system_prd.md
│   ├── design/
│   │   ├── system_design.md
│   │   ├── architecture.plantuml
│   │   ├── class_diagram.plantuml
│   │   ├── sequence_diagram.plantuml
│   │   ├── er_diagram.plantuml
│   │   └── file_tree.md
│   ├── api/
│   │   └── api_documentation.md
│   └── deployment/
│       └── deployment_guide.md
│
├── scripts/                           # 脚本
│   ├── setup.sh                       # 项目初始化脚本
│   ├── deploy.sh                      # 部署脚本
│   └── backup.sh                      # 备份脚本
│
├── .gitignore
├── README.md
└── LICENSE
```

## 关键文件说明

### 前端核心文件

#### 1. 配置文件
- **vite.config.ts**: Vite构建配置
- **tailwind.config.js**: Tailwind CSS配置
- **components.json**: Shadcn-ui组件配置
- **.env.example**: 环境变量模板

#### 2. 服务层文件
- **supabase.ts**: Supabase客户端初始化和配置
- **auth.service.ts**: 用户认证相关API调用
- **resource.service.ts**: 资源CRUD操作
- **search.service.ts**: 搜索和筛选功能
- **upload.service.ts**: 文件上传处理

#### 3. 状态管理
- **authStore.ts**: 用户认证状态（Zustand）
- **resourceStore.ts**: 资源数据缓存
- **uiStore.ts**: UI状态（加载、错误等）

#### 4. 类型定义
- **auth.types.ts**: 认证相关类型
- **resource.types.ts**: 资源数据类型
- **user.types.ts**: 用户数据类型
- **category.types.ts**: 分类和标签类型

### Supabase相关文件

#### 1. Edge Functions
- **extract-ppt-content/**: PPT文本提取服务
- **generate-thumbnail/**: 缩略图生成服务
- **rate-limiter/**: API速率限制中间件

#### 2. 数据库迁移
- 按时间顺序的SQL迁移文件
- 包含表结构、索引、RLS策略、触发器等

#### 3. 配置文件
- **config.toml**: Supabase项目配置
- **seed.sql**: 初始数据（学科、年级等）

### 文档文件

#### 1. 设计文档
- **system_design.md**: 系统设计详细说明
- **architecture.plantuml**: 系统架构图
- **class_diagram.plantuml**: 类图
- **sequence_diagram.plantuml**: 序列图
- **er_diagram.plantuml**: 数据库ER图
- **file_tree.md**: 文件结构说明（本文件）

#### 2. API文档
- **api_documentation.md**: RESTful API接口文档

#### 3. 部署文档
- **deployment_guide.md**: 部署指南

## 开发流程

### 1. 项目初始化
```bash
# 克隆项目
git clone <repository-url>
cd ppt-resource-management-system

# 安装前端依赖
cd frontend
npm install

# 配置环境变量
cp .env.example .env
# 编辑.env文件，填入Supabase配置

# 启动开发服务器
npm run dev
```

### 2. Supabase设置
```bash
# 安装Supabase CLI
npm install -g supabase

# 登录Supabase
supabase login

# 初始化项目
supabase init

# 链接到远程项目
supabase link --project-ref <project-id>

# 运行数据库迁移
supabase db push

# 部署Edge Functions
supabase functions deploy extract-ppt-content
supabase functions deploy generate-thumbnail
```

### 3. 开发规范

#### 命名规范
- **组件文件**: PascalCase (例如: `ResourceCard.tsx`)
- **工具函数**: camelCase (例如: `formatDate.ts`)
- **常量**: UPPER_SNAKE_CASE (例如: `MAX_FILE_SIZE`)
- **类型/接口**: PascalCase with I prefix for interfaces (例如: `IAuthService`)

#### 目录规范
- 每个功能模块独立目录
- 相关文件就近放置
- 公共组件放在`components/`
- 页面组件放在`pages/`
- 业务逻辑放在`services/`

#### 代码规范
- 使用ESLint和Prettier保持代码风格一致
- 使用TypeScript严格模式
- 组件使用函数式组件和Hooks
- 避免深层嵌套，提取子组件

## 部署结构

### 前端部署（Vercel/Netlify）
```
frontend/
└── dist/                # 构建产物
    ├── index.html
    ├── assets/
    │   ├── index-[hash].js
    │   └── index-[hash].css
    └── ...
```

### 后端部署（Supabase）
- 数据库: PostgreSQL (Supabase托管)
- 存储: Supabase Storage
- 函数: Edge Functions (Deno运行时)
- 认证: Supabase Auth

## 环境变量

### 前端 (.env)
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_APP_NAME=PPT资源管理系统
VITE_MAX_FILE_SIZE=104857600  # 100MB
```

### Supabase Functions
```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
TIKA_SERVER_URL=http://tika-server:9998
```

## 注意事项

1. **安全性**
   - 不要提交`.env`文件到版本控制
   - 使用环境变量存储敏感信息
   - 启用RLS策略保护数据

2. **性能优化**
   - 使用React.lazy()进行代码分割
   - 图片使用WebP格式
   - 启用Gzip压缩

3. **可维护性**
   - 保持组件单一职责
   - 编写清晰的注释
   - 定期更新依赖

4. **测试**
   - 单元测试: Vitest
   - 集成测试: Playwright
   - E2E测试: Cypress
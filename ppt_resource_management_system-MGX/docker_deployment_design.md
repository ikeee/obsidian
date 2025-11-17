# PPT资源管理系统 - Docker自托管部署设计文档

## 1. 部署架构概述

本文档描述如何在群晖NAS的Docker环境中完全自托管部署PPT资源管理系统，替代原有的Supabase云服务方案。

### 1.1 架构变更说明

**原架构（Supabase云服务）:**
- 前端 → Supabase Cloud (Auth + Database + Storage + Edge Functions)

**新架构（完全自托管）:**
- 前端 → Kong API网关 → 各个后端服务（PostgreSQL + PostgREST + GoTrue + Storage + Realtime）

### 1.2 核心服务组件

```
┌─────────────────────────────────────────────────────────────┐
│                      群晖NAS Docker环境                      │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐         ┌──────────────────────────┐      │
│  │   前端应用    │         │     Kong API网关         │      │
│  │   (Nginx)    │◄────────│   (端口: 8000/443)       │      │
│  │  端口: 3000  │         │                          │      │
│  └──────────────┘         └───────────┬──────────────┘      │
│                                        │                      │
│         ┌──────────────────────────────┼──────────────┐      │
│         │                              │              │      │
│  ┌──────▼──────┐  ┌───────▼──────┐  ┌─▼─────────┐  ┌▼────┐ │
│  │   GoTrue    │  │   PostgREST  │  │  Storage  │  │Real │ │
│  │  (认证服务)  │  │  (REST API)  │  │ (文件存储) │  │time │ │
│  │  端口: 9999 │  │  端口: 3000  │  │ 端口: 5000│  │5432 │ │
│  └──────┬──────┘  └───────┬──────┘  └─────┬─────┘  └──┬──┘ │
│         │                 │                │            │    │
│         └─────────────────┴────────────────┴────────────┘    │
│                           │                                   │
│                    ┌──────▼──────┐                           │
│                    │  PostgreSQL │                           │
│                    │   (数据库)   │                           │
│                    │  端口: 5432 │                           │
│                    └─────────────┘                           │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## 2. Supabase自托管服务详解

### 2.1 服务清单

| 服务名称 | 作用 | 端口 | 依赖 |
|---------|------|------|------|
| PostgreSQL | 核心数据库 | 5432 | - |
| PostgREST | 自动生成REST API | 3000 | PostgreSQL |
| GoTrue | 用户认证服务 | 9999 | PostgreSQL |
| Kong | API网关和路由 | 8000, 8443 | PostgreSQL, PostgREST, GoTrue |
| Storage | 文件存储服务 | 5000 | PostgreSQL |
| Realtime | 实时通信服务 | 4000 | PostgreSQL |
| pgAdmin | 数据库管理界面(可选) | 5050 | PostgreSQL |
| Frontend | React前端应用 | 3000 | Kong |

### 2.2 服务通信关系

```plantuml
@startuml

package "外部访问" {
    [浏览器] as Browser
}

package "Docker Network: supabase_network" {
    [Kong API网关] as Kong
    [GoTrue认证] as GoTrue
    [PostgREST API] as PostgREST
    [Storage存储] as Storage
    [Realtime实时] as Realtime
    [PostgreSQL数据库] as DB
    [前端Nginx] as Frontend
}

Browser --> Frontend : HTTPS (443)
Browser --> Kong : HTTPS (8443)

Frontend --> Kong : API请求

Kong --> GoTrue : /auth/*
Kong --> PostgREST : /rest/*
Kong --> Storage : /storage/*
Kong --> Realtime : /realtime/*

GoTrue --> DB : 用户数据
PostgREST --> DB : 业务数据
Storage --> DB : 文件元数据
Realtime --> DB : 订阅数据

note right of Kong
  Kong作为统一入口
  处理路由、认证、限流
end note

note right of DB
  PostgreSQL存储所有数据
  包括用户、资源、文件元数据
end note

@enduml
```

## 3. Docker Compose配置

### 3.1 完整的docker-compose.yml

```yaml
version: '3.8'

services:
  # ============================================
  # PostgreSQL 数据库
  # ============================================
  db:
    container_name: supabase-db
    image: supabase/postgres:15.1.0.117
    restart: unless-stopped
    ports:
      - "5432:5432"
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: postgres
      POSTGRES_USER: postgres
      POSTGRES_HOST: /var/run/postgresql
    volumes:
      - ./volumes/db/data:/var/lib/postgresql/data
      - ./volumes/db/init:/docker-entrypoint-initdb.d
    networks:
      - supabase_network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    command:
      - postgres
      - -c
      - wal_level=logical
      - -c
      - max_replication_slots=10
      - -c
      - max_wal_senders=10

  # ============================================
  # Kong API网关
  # ============================================
  kong:
    container_name: supabase-kong
    image: kong:2.8.1
    restart: unless-stopped
    ports:
      - "8000:8000"   # HTTP
      - "8443:8443"   # HTTPS
    environment:
      KONG_DATABASE: "off"
      KONG_DECLARATIVE_CONFIG: /var/lib/kong/kong.yml
      KONG_DNS_ORDER: LAST,A,CNAME
      KONG_PLUGINS: request-transformer,cors,key-auth,acl
      KONG_NGINX_PROXY_PROXY_BUFFER_SIZE: 160k
      KONG_NGINX_PROXY_PROXY_BUFFERS: 64 160k
    volumes:
      - ./volumes/kong/kong.yml:/var/lib/kong/kong.yml:ro
    networks:
      - supabase_network
    depends_on:
      db:
        condition: service_healthy

  # ============================================
  # GoTrue 认证服务
  # ============================================
  auth:
    container_name: supabase-auth
    image: supabase/gotrue:v2.99.0
    restart: unless-stopped
    environment:
      GOTRUE_API_HOST: 0.0.0.0
      GOTRUE_API_PORT: 9999
      API_EXTERNAL_URL: ${API_EXTERNAL_URL}
      
      GOTRUE_DB_DRIVER: postgres
      GOTRUE_DB_DATABASE_URL: postgres://postgres:${POSTGRES_PASSWORD}@db:5432/postgres?search_path=auth
      
      GOTRUE_SITE_URL: ${SITE_URL}
      GOTRUE_URI_ALLOW_LIST: ${ADDITIONAL_REDIRECT_URLS}
      GOTRUE_DISABLE_SIGNUP: ${DISABLE_SIGNUP}
      
      GOTRUE_JWT_ADMIN_ROLES: service_role
      GOTRUE_JWT_AUD: authenticated
      GOTRUE_JWT_DEFAULT_GROUP_NAME: authenticated
      GOTRUE_JWT_EXP: ${JWT_EXPIRY}
      GOTRUE_JWT_SECRET: ${JWT_SECRET}
      
      GOTRUE_EXTERNAL_EMAIL_ENABLED: ${ENABLE_EMAIL_SIGNUP}
      GOTRUE_MAILER_AUTOCONFIRM: ${ENABLE_EMAIL_AUTOCONFIRM}
      GOTRUE_SMTP_ADMIN_EMAIL: ${SMTP_ADMIN_EMAIL}
      GOTRUE_SMTP_HOST: ${SMTP_HOST}
      GOTRUE_SMTP_PORT: ${SMTP_PORT}
      GOTRUE_SMTP_USER: ${SMTP_USER}
      GOTRUE_SMTP_PASS: ${SMTP_PASS}
      GOTRUE_SMTP_SENDER_NAME: ${SMTP_SENDER_NAME}
      GOTRUE_MAILER_URLPATHS_INVITE: ${MAILER_URLPATHS_INVITE}
      GOTRUE_MAILER_URLPATHS_CONFIRMATION: ${MAILER_URLPATHS_CONFIRMATION}
      GOTRUE_MAILER_URLPATHS_RECOVERY: ${MAILER_URLPATHS_RECOVERY}
      GOTRUE_MAILER_URLPATHS_EMAIL_CHANGE: ${MAILER_URLPATHS_EMAIL_CHANGE}
      
      GOTRUE_EXTERNAL_PHONE_ENABLED: ${ENABLE_PHONE_SIGNUP}
      GOTRUE_SMS_AUTOCONFIRM: ${ENABLE_PHONE_AUTOCONFIRM}
    networks:
      - supabase_network
    depends_on:
      db:
        condition: service_healthy

  # ============================================
  # PostgREST API服务
  # ============================================
  rest:
    container_name: supabase-rest
    image: postgrest/postgrest:v11.2.0
    restart: unless-stopped
    environment:
      PGRST_DB_URI: postgres://authenticator:${POSTGRES_PASSWORD}@db:5432/postgres
      PGRST_DB_SCHEMAS: ${PGRST_DB_SCHEMAS}
      PGRST_DB_ANON_ROLE: anon
      PGRST_JWT_SECRET: ${JWT_SECRET}
      PGRST_DB_USE_LEGACY_GUCS: "false"
      PGRST_APP_SETTINGS_JWT_SECRET: ${JWT_SECRET}
      PGRST_APP_SETTINGS_JWT_EXP: ${JWT_EXPIRY}
    networks:
      - supabase_network
    depends_on:
      db:
        condition: service_healthy

  # ============================================
  # Realtime 实时通信服务
  # ============================================
  realtime:
    container_name: supabase-realtime
    image: supabase/realtime:v2.25.35
    restart: unless-stopped
    environment:
      PORT: 4000
      DB_HOST: db
      DB_PORT: 5432
      DB_USER: postgres
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      DB_NAME: postgres
      DB_AFTER_CONNECT_QUERY: 'SET search_path TO _realtime'
      DB_ENC_KEY: supabaserealtime
      API_JWT_SECRET: ${JWT_SECRET}
      FLY_ALLOC_ID: fly123
      FLY_APP_NAME: realtime
      SECRET_KEY_BASE: ${SECRET_KEY_BASE}
      ERL_AFLAGS: -proto_dist inet_tcp
      ENABLE_TAILSCALE: "false"
      DNS_NODES: "''"
    networks:
      - supabase_network
    depends_on:
      db:
        condition: service_healthy
    command: >
      sh -c "/app/bin/migrate && /app/bin/realtime eval 'Realtime.Release.seeds(Realtime.Repo)' && /app/bin/server"

  # ============================================
  # Storage 文件存储服务
  # ============================================
  storage:
    container_name: supabase-storage
    image: supabase/storage-api:v0.43.11
    restart: unless-stopped
    environment:
      ANON_KEY: ${ANON_KEY}
      SERVICE_KEY: ${SERVICE_ROLE_KEY}
      POSTGREST_URL: http://rest:3000
      PGRST_JWT_SECRET: ${JWT_SECRET}
      DATABASE_URL: postgres://postgres:${POSTGRES_PASSWORD}@db:5432/postgres
      FILE_SIZE_LIMIT: 104857600  # 100MB
      STORAGE_BACKEND: file
      FILE_STORAGE_BACKEND_PATH: /var/lib/storage
      TENANT_ID: stub
      REGION: stub
      GLOBAL_S3_BUCKET: stub
      ENABLE_IMAGE_TRANSFORMATION: "true"
      IMGPROXY_URL: http://imgproxy:5001
    volumes:
      - ./volumes/storage:/var/lib/storage:z
    networks:
      - supabase_network
    depends_on:
      db:
        condition: service_healthy
      rest:
        condition: service_started

  # ============================================
  # ImgProxy 图片处理服务
  # ============================================
  imgproxy:
    container_name: supabase-imgproxy
    image: darthsim/imgproxy:v3.8.0
    restart: unless-stopped
    environment:
      IMGPROXY_BIND: ":5001"
      IMGPROXY_LOCAL_FILESYSTEM_ROOT: /
      IMGPROXY_USE_ETAG: "true"
      IMGPROXY_ENABLE_WEBP_DETECTION: ${IMGPROXY_ENABLE_WEBP_DETECTION}
    volumes:
      - ./volumes/storage:/var/lib/storage:z
    networks:
      - supabase_network

  # ============================================
  # Meta (可选 - API文档和管理界面)
  # ============================================
  meta:
    container_name: supabase-meta
    image: supabase/postgres-meta:v0.68.0
    restart: unless-stopped
    environment:
      PG_META_PORT: 8080
      PG_META_DB_HOST: db
      PG_META_DB_PORT: 5432
      PG_META_DB_NAME: postgres
      PG_META_DB_USER: postgres
      PG_META_DB_PASSWORD: ${POSTGRES_PASSWORD}
    networks:
      - supabase_network
    depends_on:
      db:
        condition: service_healthy

  # ============================================
  # Studio (可选 - Supabase管理界面)
  # ============================================
  studio:
    container_name: supabase-studio
    image: supabase/studio:20231123-64a766a
    restart: unless-stopped
    ports:
      - "3001:3000"
    environment:
      STUDIO_PG_META_URL: http://meta:8080
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      
      DEFAULT_ORGANIZATION_NAME: ${STUDIO_DEFAULT_ORGANIZATION}
      DEFAULT_PROJECT_NAME: ${STUDIO_DEFAULT_PROJECT}
      
      SUPABASE_URL: http://kong:8000
      SUPABASE_PUBLIC_URL: ${API_EXTERNAL_URL}
      SUPABASE_ANON_KEY: ${ANON_KEY}
      SUPABASE_SERVICE_KEY: ${SERVICE_ROLE_KEY}
    networks:
      - supabase_network
    depends_on:
      - kong

  # ============================================
  # 前端应用 (React + Nginx)
  # ============================================
  frontend:
    container_name: ppt-frontend
    build:
      context: ./frontend
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    environment:
      VITE_SUPABASE_URL: ${API_EXTERNAL_URL}
      VITE_SUPABASE_ANON_KEY: ${ANON_KEY}
    volumes:
      - ./volumes/nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./volumes/nginx/ssl:/etc/nginx/ssl:ro
    networks:
      - supabase_network
    depends_on:
      - kong

# ============================================
# 网络配置
# ============================================
networks:
  supabase_network:
    driver: bridge

# ============================================
# 持久化存储卷
# ============================================
volumes:
  db-data:
  storage-data:
```

### 3.2 Kong网关配置 (kong.yml)

```yaml
_format_version: "2.1"

services:
  # ============================================
  # Auth服务路由
  # ============================================
  - name: auth-v1-open
    url: http://auth:9999/verify
    routes:
      - name: auth-v1-open
        strip_path: true
        paths:
          - /auth/v1/verify
    plugins:
      - name: cors
  
  - name: auth-v1-open-callback
    url: http://auth:9999/callback
    routes:
      - name: auth-v1-open-callback
        strip_path: true
        paths:
          - /auth/v1/callback
    plugins:
      - name: cors
  
  - name: auth-v1-open-authorize
    url: http://auth:9999/authorize
    routes:
      - name: auth-v1-open-authorize
        strip_path: true
        paths:
          - /auth/v1/authorize
    plugins:
      - name: cors

  - name: auth-v1
    _comment: "GoTrue: /auth/v1/* -> http://auth:9999/*"
    url: http://auth:9999/
    routes:
      - name: auth-v1-all
        strip_path: true
        paths:
          - /auth/v1/
    plugins:
      - name: cors
      - name: key-auth
        config:
          hide_credentials: false

  # ============================================
  # REST API服务路由
  # ============================================
  - name: rest-v1
    _comment: "PostgREST: /rest/v1/* -> http://rest:3000/*"
    url: http://rest:3000/
    routes:
      - name: rest-v1-all
        strip_path: true
        paths:
          - /rest/v1/
    plugins:
      - name: cors
      - name: key-auth
        config:
          hide_credentials: true

  # ============================================
  # Realtime服务路由
  # ============================================
  - name: realtime-v1
    _comment: "Realtime: /realtime/v1/* -> ws://realtime:4000/socket/*"
    url: http://realtime:4000/socket
    routes:
      - name: realtime-v1-all
        strip_path: true
        paths:
          - /realtime/v1/
    plugins:
      - name: cors
      - name: key-auth
        config:
          hide_credentials: false

  # ============================================
  # Storage服务路由
  # ============================================
  - name: storage-v1
    _comment: "Storage: /storage/v1/* -> http://storage:5000/*"
    url: http://storage:5000/
    routes:
      - name: storage-v1-all
        strip_path: true
        paths:
          - /storage/v1/
    plugins:
      - name: cors

  # ============================================
  # Meta服务路由 (可选)
  # ============================================
  - name: meta
    _comment: "Postgres Meta: /pg/* -> http://meta:8080/*"
    url: http://meta:8080/
    routes:
      - name: meta-all
        strip_path: true
        paths:
          - /pg/

# ============================================
# 消费者配置 (API密钥)
# ============================================
consumers:
  - username: anon
    keyauth_credentials:
      - key: ${ANON_KEY}
  
  - username: service_role
    keyauth_credentials:
      - key: ${SERVICE_ROLE_KEY}

# ============================================
# 插件配置
# ============================================
plugins:
  - name: cors
    config:
      origins:
        - "*"
      methods:
        - GET
        - HEAD
        - PUT
        - PATCH
        - POST
        - DELETE
        - OPTIONS
      headers:
        - Accept
        - Accept-Version
        - Content-Length
        - Content-MD5
        - Content-Type
        - Date
        - X-Auth-Token
        - Authorization
        - X-Client-Info
        - apikey
        - X-Requested-With
      exposed_headers:
        - X-Auth-Token
      credentials: true
      max_age: 3600
```

## 4. 群晖NAS Docker部署配置

### 4.1 系统要求

**硬件要求:**
- CPU: 4核心以上 (推荐Intel或AMD x86_64)
- 内存: 8GB以上 (推荐16GB)
- 存储: 至少50GB可用空间 (推荐SSD)
- 网络: 千兆网卡

**软件要求:**
- 群晖DSM 7.0或更高版本
- Docker套件已安装
- Container Manager (原Docker套件)

### 4.2 目录结构规划

```
/volume1/docker/ppt-system/
├── docker-compose.yml           # Docker编排配置
├── .env                         # 环境变量配置
├── volumes/                     # 持久化数据目录
│   ├── db/                      # 数据库数据
│   │   ├── data/               # PostgreSQL数据文件
│   │   └── init/               # 初始化SQL脚本
│   ├── storage/                # 文件存储
│   │   ├── ppt-files/         # PPT文件
│   │   ├── thumbnails/        # 缩略图
│   │   └── avatars/           # 用户头像
│   ├── kong/                   # Kong配置
│   │   └── kong.yml
│   └── nginx/                  # Nginx配置
│       ├── nginx.conf
│       └── ssl/               # SSL证书
├── frontend/                   # 前端应用代码
│   ├── Dockerfile
│   ├── nginx.conf
│   └── dist/                  # 构建产物
├── scripts/                    # 运维脚本
│   ├── backup.sh              # 备份脚本
│   ├── restore.sh             # 恢复脚本
│   └── init-db.sh             # 数据库初始化
└── logs/                       # 日志目录
    ├── kong/
    ├── nginx/
    └── postgres/
```

### 4.3 端口映射方案

| 服务 | 容器端口 | 宿主机端口 | 用途 | 外部访问 |
|-----|---------|-----------|------|---------|
| Frontend (Nginx) | 80 | 80 | HTTP访问 | 是 |
| Frontend (Nginx) | 443 | 443 | HTTPS访问 | 是 |
| Kong HTTP | 8000 | 8000 | API网关HTTP | 是 |
| Kong HTTPS | 8443 | 8443 | API网关HTTPS | 是 |
| PostgreSQL | 5432 | 5432 | 数据库 | 否* |
| Studio | 3000 | 3001 | 管理界面 | 否* |
| Auth (GoTrue) | 9999 | - | 认证服务 | 否 |
| REST (PostgREST) | 3000 | - | REST API | 否 |
| Storage | 5000 | - | 文件存储 | 否 |
| Realtime | 4000 | - | 实时通信 | 否 |

*注: PostgreSQL和Studio端口建议仅在内网访问，或通过VPN访问

### 4.4 资源限制建议

```yaml
# 在docker-compose.yml中为每个服务添加资源限制

services:
  db:
    # ... 其他配置
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 4G
        reservations:
          cpus: '1.0'
          memory: 2G

  kong:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  auth:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  rest:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  storage:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  realtime:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  frontend:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
```

**总资源需求:**
- CPU: 6.5核心 (峰值), 3.25核心 (保留)
- 内存: 8.5GB (峰值), 4.25GB (保留)
- 存储: 至少50GB (取决于上传的PPT数量)

## 5. 环境变量和配置管理

### 5.1 .env配置文件

```bash
############################################
# 基础配置
############################################

# 项目名称
COMPOSE_PROJECT_NAME=ppt-system

# 外部访问URL (修改为你的域名或IP)
SITE_URL=http://your-nas-ip
API_EXTERNAL_URL=http://your-nas-ip:8000

############################################
# 数据库配置
############################################

# PostgreSQL密码 (请修改为强密码)
POSTGRES_PASSWORD=your-super-secret-password

# PostgREST配置
PGRST_DB_SCHEMAS=public,storage,auth

############################################
# JWT配置
############################################

# JWT密钥 (至少32字符的随机字符串)
# 生成方法: openssl rand -base64 32
JWT_SECRET=your-super-secret-jwt-token-with-at-least-32-characters-long
JWT_EXPIRY=3600

# Anon Key (公开密钥，用于前端)
# 生成方法: 使用JWT密钥和以下payload生成
# {"role": "anon", "iss": "supabase", "iat": 1234567890, "exp": 2234567890}
ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InlvdXItcHJvamVjdC1yZWYiLCJyb2xlIjoiYW5vbiIsImlhdCI6MTYxNDIxMTIwMCwiZXhwIjoxOTI5Nzg3MjAwfQ.signature

# Service Role Key (服务端密钥，拥有完全权限)
# {"role": "service_role", "iss": "supabase", "iat": 1234567890, "exp": 2234567890}
SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InlvdXItcHJvamVjdC1yZWYiLCJyb2xlIjoic2VydmljZV9yb2xlIiwiaWF0IjoxNjE0MjExMjAwLCJleHAiOjE5Mjk3ODcyMDB9.signature

############################################
# 邮件配置 (用于用户注册验证)
############################################

# 是否启用邮箱注册
ENABLE_EMAIL_SIGNUP=true
ENABLE_EMAIL_AUTOCONFIRM=false

# SMTP配置
SMTP_ADMIN_EMAIL=admin@yourdomain.com
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-email-password
SMTP_SENDER_NAME=PPT资源管理系统

# 邮件模板URL路径
MAILER_URLPATHS_INVITE=/auth/v1/verify
MAILER_URLPATHS_CONFIRMATION=/auth/v1/verify
MAILER_URLPATHS_RECOVERY=/auth/v1/verify
MAILER_URLPATHS_EMAIL_CHANGE=/auth/v1/verify

############################################
# 手机号配置 (可选)
############################################

ENABLE_PHONE_SIGNUP=false
ENABLE_PHONE_AUTOCONFIRM=false

############################################
# 注册控制
############################################

# 是否禁用新用户注册 (true=仅管理员可创建用户)
DISABLE_SIGNUP=false

# 允许的重定向URL (多个URL用逗号分隔)
ADDITIONAL_REDIRECT_URLS=http://localhost:3000,http://your-nas-ip

############################################
# Realtime配置
############################################

# Realtime密钥 (至少64字符)
SECRET_KEY_BASE=your-super-secret-and-long-secret-key-base-with-at-least-64-characters

############################################
# Studio配置 (管理界面)
############################################

STUDIO_DEFAULT_ORGANIZATION=PPT资源管理系统
STUDIO_DEFAULT_PROJECT=生产环境

############################################
# 图片处理配置
############################################

IMGPROXY_ENABLE_WEBP_DETECTION=true
```

### 5.2 生成JWT密钥的方法

**方法1: 使用OpenSSL生成随机密钥**
```bash
# 生成JWT_SECRET (32字节)
openssl rand -base64 32

# 生成SECRET_KEY_BASE (64字节)
openssl rand -base64 64
```

**方法2: 使用在线工具生成JWT Token**
访问 https://jwt.io/ 生成ANON_KEY和SERVICE_ROLE_KEY

Payload示例:
```json
{
  "role": "anon",
  "iss": "supabase",
  "iat": 1614211200,
  "exp": 1929787200
}
```

使用你的JWT_SECRET作为密钥进行签名。

### 5.3 安全配置建议

1. **修改所有默认密码**
   - POSTGRES_PASSWORD
   - JWT_SECRET
   - SERVICE_ROLE_KEY

2. **限制外部访问**
   - PostgreSQL端口(5432)不要暴露到公网
   - Studio端口(3001)仅在内网或VPN访问
   - 使用防火墙规则限制访问

3. **启用HTTPS**
   - 为前端和Kong配置SSL证书
   - 使用Let's Encrypt免费证书
   - 强制HTTPS访问

4. **定期备份**
   - 每天自动备份数据库
   - 备份文件存储到异地
   - 定期测试恢复流程

## 6. 数据备份和恢复方案

### 6.1 PostgreSQL数据备份

**自动备份脚本 (scripts/backup.sh)**

```bash
#!/bin/bash

# 配置
BACKUP_DIR="/volume1/docker/ppt-system/backups"
CONTAINER_NAME="supabase-db"
DB_NAME="postgres"
DB_USER="postgres"
RETENTION_DAYS=30

# 创建备份目录
mkdir -p $BACKUP_DIR

# 生成备份文件名
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/db_backup_$TIMESTAMP.sql.gz"

# 执行备份
echo "开始备份数据库..."
docker exec $CONTAINER_NAME pg_dump -U $DB_USER $DB_NAME | gzip > $BACKUP_FILE

# 检查备份是否成功
if [ $? -eq 0 ]; then
    echo "备份成功: $BACKUP_FILE"
    
    # 删除旧备份
    find $BACKUP_DIR -name "db_backup_*.sql.gz" -mtime +$RETENTION_DAYS -delete
    echo "已删除 $RETENTION_DAYS 天前的旧备份"
else
    echo "备份失败!"
    exit 1
fi

# 备份文件存储数据
echo "开始备份文件存储..."
STORAGE_BACKUP="$BACKUP_DIR/storage_backup_$TIMESTAMP.tar.gz"
tar -czf $STORAGE_BACKUP -C /volume1/docker/ppt-system/volumes storage/

if [ $? -eq 0 ]; then
    echo "文件存储备份成功: $STORAGE_BACKUP"
else
    echo "文件存储备份失败!"
    exit 1
fi

echo "所有备份完成!"
```

**设置定时任务 (群晖任务计划器)**

1. 打开"控制面板" → "任务计划"
2. 新增 → "计划的任务" → "用户定义的脚本"
3. 配置:
   - 任务名称: PPT系统每日备份
   - 用户: root
   - 计划: 每天凌晨2:00
   - 脚本: `/volume1/docker/ppt-system/scripts/backup.sh`

### 6.2 数据恢复流程

**恢复脚本 (scripts/restore.sh)**

```bash
#!/bin/bash

# 检查参数
if [ $# -ne 1 ]; then
    echo "用法: $0 <备份文件路径>"
    echo "示例: $0 /volume1/docker/ppt-system/backups/db_backup_20240101_020000.sql.gz"
    exit 1
fi

BACKUP_FILE=$1
CONTAINER_NAME="supabase-db"
DB_NAME="postgres"
DB_USER="postgres"

# 检查备份文件是否存在
if [ ! -f "$BACKUP_FILE" ]; then
    echo "错误: 备份文件不存在: $BACKUP_FILE"
    exit 1
fi

# 确认恢复操作
echo "警告: 此操作将覆盖当前数据库!"
echo "备份文件: $BACKUP_FILE"
read -p "确认继续? (yes/no): " CONFIRM

if [ "$CONFIRM" != "yes" ]; then
    echo "操作已取消"
    exit 0
fi

# 停止依赖数据库的服务
echo "停止相关服务..."
docker-compose stop auth rest storage realtime

# 执行恢复
echo "开始恢复数据库..."
gunzip -c $BACKUP_FILE | docker exec -i $CONTAINER_NAME psql -U $DB_USER -d $DB_NAME

if [ $? -eq 0 ]; then
    echo "数据库恢复成功!"
    
    # 重启服务
    echo "重启服务..."
    docker-compose up -d
    
    echo "恢复完成!"
else
    echo "数据库恢复失败!"
    exit 1
fi
```

**使用方法:**
```bash
cd /volume1/docker/ppt-system
chmod +x scripts/restore.sh
./scripts/restore.sh backups/db_backup_20240101_020000.sql.gz
```

### 6.3 灾难恢复流程

**完整恢复步骤:**

1. **准备新环境**
   ```bash
   # 在新的群晖NAS上创建目录
   mkdir -p /volume1/docker/ppt-system
   cd /volume1/docker/ppt-system
   ```

2. **恢复配置文件**
   ```bash
   # 从备份恢复docker-compose.yml和.env
   cp /path/to/backup/docker-compose.yml .
   cp /path/to/backup/.env .
   cp -r /path/to/backup/volumes/kong volumes/
   cp -r /path/to/backup/volumes/nginx volumes/
   ```

3. **启动基础服务**
   ```bash
   # 仅启动数据库
   docker-compose up -d db
   
   # 等待数据库就绪
   sleep 30
   ```

4. **恢复数据库**
   ```bash
   # 恢复数据库备份
   gunzip -c /path/to/backup/db_backup_YYYYMMDD_HHMMSS.sql.gz | \
     docker exec -i supabase-db psql -U postgres -d postgres
   ```

5. **恢复文件存储**
   ```bash
   # 解压文件存储备份
   tar -xzf /path/to/backup/storage_backup_YYYYMMDD_HHMMSS.tar.gz -C volumes/
   ```

6. **启动所有服务**
   ```bash
   # 启动完整系统
   docker-compose up -d
   
   # 检查服务状态
   docker-compose ps
   docker-compose logs -f
   ```

7. **验证恢复**
   - 访问前端页面: http://your-nas-ip
   - 登录测试用户账号
   - 检查资源列表和文件下载
   - 验证搜索功能

### 6.4 备份到远程存储

**使用rsync同步到远程服务器:**

```bash
#!/bin/bash
# scripts/remote-backup.sh

BACKUP_DIR="/volume1/docker/ppt-system/backups"
REMOTE_USER="backup"
REMOTE_HOST="backup-server.example.com"
REMOTE_DIR="/backups/ppt-system"

# 同步到远程服务器
rsync -avz --delete \
  -e "ssh -i /root/.ssh/backup_key" \
  $BACKUP_DIR/ \
  $REMOTE_USER@$REMOTE_HOST:$REMOTE_DIR/

if [ $? -eq 0 ]; then
    echo "远程备份成功"
else
    echo "远程备份失败"
    exit 1
fi
```

**使用rclone同步到云存储:**

```bash
#!/bin/bash
# scripts/cloud-backup.sh

BACKUP_DIR="/volume1/docker/ppt-system/backups"
CLOUD_REMOTE="onedrive:PPT-System-Backups"

# 安装rclone (首次运行)
# curl https://rclone.org/install.sh | sudo bash
# rclone config

# 同步到云存储
rclone sync $BACKUP_DIR $CLOUD_REMOTE \
  --progress \
  --transfers 4 \
  --checkers 8

if [ $? -eq 0 ]; then
    echo "云备份成功"
else
    echo "云备份失败"
    exit 1
fi
```

## 7. 前端应用Docker化

### 7.1 前端Dockerfile

```dockerfile
# 多阶段构建
# 阶段1: 构建
FROM node:18-alpine AS builder

WORKDIR /app

# 复制package文件
COPY package*.json ./

# 安装依赖
RUN npm ci

# 复制源代码
COPY . .

# 构建应用
RUN npm run build

# 阶段2: 运行
FROM nginx:alpine

# 复制构建产物
COPY --from=builder /app/dist /usr/share/nginx/html

# 复制Nginx配置
COPY nginx.conf /etc/nginx/nginx.conf

# 暴露端口
EXPOSE 80 443

# 启动Nginx
CMD ["nginx", "-g", "daemon off;"]
```

### 7.2 Nginx配置

**nginx.conf**

```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    client_max_body_size 100M;

    # Gzip压缩
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript 
               application/json application/javascript application/xml+rss 
               application/rss+xml font/truetype font/opentype 
               application/vnd.ms-fontobject image/svg+xml;

    # 上游服务器
    upstream kong_backend {
        server kong:8000;
    }

    # HTTP服务器
    server {
        listen 80;
        server_name _;

        # 重定向到HTTPS (可选)
        # return 301 https://$server_name$request_uri;

        root /usr/share/nginx/html;
        index index.html;

        # 前端路由支持
        location / {
            try_files $uri $uri/ /index.html;
        }

        # API代理到Kong
        location /api/ {
            proxy_pass http://kong_backend/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_cache_bypass $http_upgrade;
            
            # 超时设置
            proxy_connect_timeout 60s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
        }

        # WebSocket支持 (Realtime)
        location /api/realtime/ {
            proxy_pass http://kong_backend/realtime/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            # WebSocket超时设置
            proxy_connect_timeout 7d;
            proxy_send_timeout 7d;
            proxy_read_timeout 7d;
        }

        # 静态资源缓存
        location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }

        # 健康检查
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
    }

    # HTTPS服务器 (可选)
    # server {
    #     listen 443 ssl http2;
    #     server_name your-domain.com;
    #
    #     ssl_certificate /etc/nginx/ssl/cert.pem;
    #     ssl_certificate_key /etc/nginx/ssl/key.pem;
    #     ssl_protocols TLSv1.2 TLSv1.3;
    #     ssl_ciphers HIGH:!aNULL:!MD5;
    #
    #     # ... 其他配置与HTTP相同
    # }
}
```

### 7.3 前端环境变量配置

**在构建时注入环境变量:**

```typescript
// src/lib/config.ts
export const config = {
  supabaseUrl: import.meta.env.VITE_SUPABASE_URL || 'http://localhost:8000',
  supabaseAnonKey: import.meta.env.VITE_SUPABASE_ANON_KEY || '',
  apiUrl: import.meta.env.VITE_API_URL || 'http://localhost:8000',
}
```

**构建时传递环境变量:**

```bash
# 在docker-compose.yml中
frontend:
  build:
    context: ./frontend
    args:
      - VITE_SUPABASE_URL=${API_EXTERNAL_URL}
      - VITE_SUPABASE_ANON_KEY=${ANON_KEY}
```

**或使用运行时配置:**

```javascript
// public/config.js
window.ENV = {
  SUPABASE_URL: 'http://your-nas-ip:8000',
  SUPABASE_ANON_KEY: 'your-anon-key',
}
```

```html
<!-- index.html -->
<script src="/config.js"></script>
```

```typescript
// src/lib/config.ts
export const config = {
  supabaseUrl: (window as any).ENV?.SUPABASE_URL || 'http://localhost:8000',
  supabaseAnonKey: (window as any).ENV?.SUPABASE_ANON_KEY || '',
}
```

## 8. 部署流程

### 8.1 初始部署步骤

**步骤1: 准备环境**

```bash
# SSH登录到群晖NAS
ssh admin@your-nas-ip

# 切换到root用户
sudo -i

# 创建项目目录
mkdir -p /volume1/docker/ppt-system
cd /volume1/docker/ppt-system

# 创建必要的子目录
mkdir -p volumes/db/{data,init}
mkdir -p volumes/storage/{ppt-files,thumbnails,avatars}
mkdir -p volumes/kong
mkdir -p volumes/nginx/ssl
mkdir -p scripts
mkdir -p backups
mkdir -p logs
```

**步骤2: 上传配置文件**

```bash
# 上传以下文件到 /volume1/docker/ppt-system/
# - docker-compose.yml
# - .env
# - volumes/kong/kong.yml
# - volumes/nginx/nginx.conf
# - scripts/backup.sh
# - scripts/restore.sh

# 设置脚本执行权限
chmod +x scripts/*.sh
```

**步骤3: 生成JWT密钥**

```bash
# 生成JWT_SECRET
JWT_SECRET=$(openssl rand -base64 32)
echo "JWT_SECRET=$JWT_SECRET"

# 生成SECRET_KEY_BASE
SECRET_KEY_BASE=$(openssl rand -base64 64)
echo "SECRET_KEY_BASE=$SECRET_KEY_BASE"

# 手动编辑.env文件，填入生成的密钥
vi .env
```

**步骤4: 初始化数据库**

创建数据库初始化脚本 `volumes/db/init/01-init.sql`:

```sql
-- 创建扩展
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "pgroonga";

-- 创建schema
CREATE SCHEMA IF NOT EXISTS auth;
CREATE SCHEMA IF NOT EXISTS storage;
CREATE SCHEMA IF NOT EXISTS realtime;

-- 创建角色
CREATE ROLE anon NOLOGIN NOINHERIT;
CREATE ROLE authenticated NOLOGIN NOINHERIT;
CREATE ROLE service_role NOLOGIN NOINHERIT BYPASSRLS;
CREATE ROLE authenticator NOINHERIT LOGIN PASSWORD 'your-authenticator-password';

GRANT anon TO authenticator;
GRANT authenticated TO authenticator;
GRANT service_role TO authenticator;

-- 授权
GRANT USAGE ON SCHEMA public TO anon, authenticated, service_role;
GRANT ALL ON ALL TABLES IN SCHEMA public TO anon, authenticated, service_role;
GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO anon, authenticated, service_role;
GRANT ALL ON ALL ROUTINES IN SCHEMA public TO anon, authenticated, service_role;

ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO anon, authenticated, service_role;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO anon, authenticated, service_role;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON ROUTINES TO anon, authenticated, service_role;
```

**步骤5: 启动服务**

```bash
# 拉取镜像
docker-compose pull

# 启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f

# 检查服务状态
docker-compose ps
```

**步骤6: 初始化数据**

```bash
# 等待所有服务启动完成 (约1-2分钟)
sleep 120

# 执行数据库迁移脚本
# 将之前设计的SQL脚本复制到volumes/db/init/目录
# 或手动执行

docker exec -i supabase-db psql -U postgres -d postgres < /path/to/migration.sql
```

**步骤7: 验证部署**

```bash
# 测试Kong API网关
curl http://localhost:8000

# 测试认证服务
curl http://localhost:8000/auth/v1/health

# 测试REST API
curl http://localhost:8000/rest/v1/

# 访问Studio管理界面
# 浏览器打开: http://your-nas-ip:3001
```

**步骤8: 部署前端应用**

```bash
# 构建前端应用
cd frontend
docker build -t ppt-frontend .

# 或使用docker-compose构建
cd ..
docker-compose build frontend

# 启动前端
docker-compose up -d frontend

# 访问应用
# 浏览器打开: http://your-nas-ip
```

### 8.2 更新部署流程

**更新后端服务:**

```bash
cd /volume1/docker/ppt-system

# 备份当前数据
./scripts/backup.sh

# 拉取最新镜像
docker-compose pull

# 重启服务
docker-compose up -d

# 查看日志确认正常
docker-compose logs -f
```

**更新前端应用:**

```bash
# 重新构建前端
cd frontend
docker build -t ppt-frontend .

# 重启前端容器
docker-compose up -d frontend

# 或使用滚动更新
docker-compose up -d --no-deps --build frontend
```

### 8.3 故障排查

**常见问题及解决方法:**

1. **服务无法启动**
   ```bash
   # 查看详细日志
   docker-compose logs <service-name>
   
   # 检查端口占用
   netstat -tlnp | grep <port>
   
   # 检查磁盘空间
   df -h
   ```

2. **数据库连接失败**
   ```bash
   # 检查数据库是否就绪
   docker exec supabase-db pg_isready -U postgres
   
   # 检查数据库日志
   docker-compose logs db
   
   # 手动连接测试
   docker exec -it supabase-db psql -U postgres
   ```

3. **Kong网关错误**
   ```bash
   # 检查Kong配置
   docker exec supabase-kong kong config parse /var/lib/kong/kong.yml
   
   # 重新加载配置
   docker-compose restart kong
   ```

4. **文件上传失败**
   ```bash
   # 检查Storage服务日志
   docker-compose logs storage
   
   # 检查存储目录权限
   ls -la volumes/storage/
   
   # 修复权限
   chmod -R 755 volumes/storage/
   ```

5. **前端无法访问API**
   ```bash
   # 检查Nginx配置
   docker exec ppt-frontend nginx -t
   
   # 查看Nginx日志
   docker-compose logs frontend
   
   # 检查CORS配置
   curl -I http://localhost:8000/rest/v1/
   ```

### 8.4 性能优化

**数据库优化:**

```sql
-- 调整PostgreSQL配置
-- 编辑 volumes/db/postgresql.conf

# 内存设置 (根据可用内存调整)
shared_buffers = 2GB
effective_cache_size = 6GB
maintenance_work_mem = 512MB
work_mem = 32MB

# 连接设置
max_connections = 200

# 日志设置
logging_collector = on
log_directory = '/var/log/postgresql'
log_filename = 'postgresql-%Y-%m-%d.log'
log_rotation_age = 1d
log_min_duration_statement = 1000  # 记录慢查询

# 性能优化
random_page_cost = 1.1  # SSD优化
effective_io_concurrency = 200
```

**Kong网关优化:**

```yaml
# 在kong.yml中添加性能配置
_format_version: "2.1"

# 全局插件
plugins:
  - name: rate-limiting
    config:
      minute: 100
      hour: 10000
      policy: local
  
  - name: request-size-limiting
    config:
      allowed_payload_size: 100  # 100MB
```

**Nginx优化:**

```nginx
# 在nginx.conf中添加
worker_processes auto;
worker_rlimit_nofile 65535;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    # 缓冲区优化
    client_body_buffer_size 128k;
    client_max_body_size 100m;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 4k;
    output_buffers 1 32k;
    postpone_output 1460;
    
    # 超时优化
    client_header_timeout 3m;
    client_body_timeout 3m;
    send_timeout 3m;
    
    # 连接优化
    keepalive_timeout 65;
    keepalive_requests 100;
    
    # 开启文件缓存
    open_file_cache max=1000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
}
```

## 9. 监控和日志

### 9.1 日志收集

**配置日志驱动:**

```yaml
# 在docker-compose.yml中为每个服务添加
services:
  db:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

**集中日志查看:**

```bash
# 查看所有服务日志
docker-compose logs -f

# 查看特定服务日志
docker-compose logs -f db

# 查看最近100行日志
docker-compose logs --tail=100 kong

# 保存日志到文件
docker-compose logs > logs/system-$(date +%Y%m%d).log
```

### 9.2 健康检查

**添加健康检查到docker-compose.yml:**

```yaml
services:
  db:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
  
  kong:
    healthcheck:
      test: ["CMD", "kong", "health"]
      interval: 30s
      timeout: 10s
      retries: 3
  
  auth:
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:9999/health"]
      interval: 30s
      timeout: 10s
      retries: 3
  
  rest:
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3000/"]
      interval: 30s
      timeout: 10s
      retries: 3
  
  storage:
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:5000/status"]
      interval: 30s
      timeout: 10s
      retries: 3
```

**健康检查脚本:**

```bash
#!/bin/bash
# scripts/health-check.sh

echo "=== PPT系统健康检查 ==="
echo ""

# 检查容器状态
echo "1. 容器状态:"
docker-compose ps

echo ""
echo "2. 服务健康状态:"

# 检查Kong
if curl -s http://localhost:8000 > /dev/null; then
    echo "✓ Kong API网关: 正常"
else
    echo "✗ Kong API网关: 异常"
fi

# 检查认证服务
if curl -s http://localhost:8000/auth/v1/health > /dev/null; then
    echo "✓ 认证服务: 正常"
else
    echo "✗ 认证服务: 异常"
fi

# 检查REST API
if curl -s http://localhost:8000/rest/v1/ > /dev/null; then
    echo "✓ REST API: 正常"
else
    echo "✗ REST API: 异常"
fi

# 检查前端
if curl -s http://localhost > /dev/null; then
    echo "✓ 前端应用: 正常"
else
    echo "✗ 前端应用: 异常"
fi

echo ""
echo "3. 资源使用情况:"
docker stats --no-stream --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"

echo ""
echo "4. 磁盘使用:"
df -h /volume1/docker/ppt-system/volumes
```

### 9.3 性能监控

**使用Prometheus和Grafana (可选):**

```yaml
# 添加到docker-compose.yml

  prometheus:
    container_name: prometheus
    image: prom/prometheus:latest
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./volumes/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./volumes/prometheus/data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    networks:
      - supabase_network

  grafana:
    container_name: grafana
    image: grafana/grafana:latest
    restart: unless-stopped
    ports:
      - "3002:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - ./volumes/grafana/data:/var/lib/grafana
    networks:
      - supabase_network
    depends_on:
      - prometheus
```

**Prometheus配置 (volumes/prometheus/prometheus.yml):**

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'kong'
    static_configs:
      - targets: ['kong:8001']
  
  - job_name: 'postgres'
    static_configs:
      - targets: ['db:5432']
  
  - job_name: 'docker'
    static_configs:
      - targets: ['host.docker.internal:9323']
```

## 10. 安全加固

### 10.1 网络安全

**防火墙规则 (群晖防火墙):**

1. 打开"控制面板" → "安全性" → "防火墙"
2. 启用防火墙
3. 创建规则:

```
允许规则:
- 端口 80 (HTTP) - 来自所有IP
- 端口 443 (HTTPS) - 来自所有IP
- 端口 8000 (Kong HTTP) - 来自内网IP
- 端口 8443 (Kong HTTPS) - 来自内网IP

拒绝规则:
- 端口 5432 (PostgreSQL) - 来自外网
- 端口 3001 (Studio) - 来自外网
- 所有其他端口 - 默认拒绝
```

### 10.2 SSL/TLS配置

**使用Let's Encrypt免费证书:**

```bash
# 安装certbot
docker run -it --rm \
  -v /volume1/docker/ppt-system/volumes/nginx/ssl:/etc/letsencrypt \
  certbot/certbot certonly \
  --standalone \
  -d your-domain.com \
  --email your-email@example.com \
  --agree-tos

# 配置自动续期
# 在群晖任务计划中添加每月执行:
docker run -it --rm \
  -v /volume1/docker/ppt-system/volumes/nginx/ssl:/etc/letsencrypt \
  certbot/certbot renew \
  --quiet
```

**更新Nginx配置使用SSL:**

```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;
    
    ssl_certificate /etc/nginx/ssl/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/live/your-domain.com/privkey.pem;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;
    
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    
    # ... 其他配置
}

# HTTP重定向到HTTPS
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}
```

### 10.3 定期安全更新

**更新Docker镜像:**

```bash
#!/bin/bash
# scripts/update-images.sh

echo "开始更新Docker镜像..."

# 备份当前数据
./scripts/backup.sh

# 拉取最新镜像
docker-compose pull

# 重启服务
docker-compose up -d

# 清理旧镜像
docker image prune -f

echo "更新完成!"
```

**设置定期更新任务:**
- 在群晖任务计划中设置每周执行
- 建议在低峰时段(如周日凌晨)执行

## 11. 总结

本文档详细描述了如何在群晖NAS的Docker环境中完全自托管部署PPT资源管理系统。

### 11.1 架构优势

1. **完全自主可控**: 所有数据和服务都在本地运行
2. **高性能**: 内网访问速度快，无外部网络依赖
3. **数据安全**: 敏感数据不出本地网络
4. **成本优化**: 无需支付云服务费用
5. **易于维护**: 使用Docker容器化，便于管理和更新

### 11.2 关键配置清单

- [x] Docker Compose服务编排
- [x] Kong API网关配置
- [x] PostgreSQL数据库配置
- [x] 认证服务(GoTrue)配置
- [x] REST API(PostgREST)配置
- [x] 文件存储(Storage)配置
- [x] 实时通信(Realtime)配置
- [x] 前端Nginx配置
- [x] 环境变量配置
- [x] 数据备份方案
- [x] 监控和日志方案
- [x] 安全加固措施

### 11.3 下一步行动

1. **准备群晖NAS环境**
   - 确认硬件配置满足要求
   - 安装Docker套件
   - 创建项目目录结构

2. **配置环境变量**
   - 生成JWT密钥
   - 配置SMTP邮件服务
   - 设置外部访问URL

3. **部署服务**
   - 上传配置文件
   - 启动Docker Compose
   - 初始化数据库

4. **测试验证**
   - 测试用户注册登录
   - 测试文件上传下载
   - 测试搜索功能

5. **生产准备**
   - 配置SSL证书
   - 设置定时备份
   - 配置监控告警

### 11.4 技术支持

如遇到部署问题,可以:
1. 查看Docker容器日志: `docker-compose logs -f`
2. 检查服务健康状态: `./scripts/health-check.sh`
3. 参考Supabase官方文档: https://supabase.com/docs/guides/self-hosting
4. 查看群晖Docker日志: DSM控制面板 → Docker → 容器

---

**文档版本**: v1.0  
**最后更新**: 2024-01-11  
**适用版本**: Supabase v2.x, 群晖DSM 7.x
---
title: Django
date: 2026-07-18 18:30:15
tags: [Python, Django]
category: Python
category_bar: true
archive: true
description: 从零搭建一个 YouTube Clone 项目，逐行解析 Django 的 MTV 架构、模型、视图、模板、路由等核心概念。
---

### 前言

之前这篇博客写的是 Django 官方教程的 Polls 笔记，但感觉就是文档搬运，整个页面也比较简单，很难建全对整个Django项目架构的理解，因而还是找到了我们的老朋友 [Tech With Tim](https://www.youtube.com/@TechWithTim)，参考里面 [Django FULL Project Build - YouTube Clone](https://www.youtube.com/watch?v=_SgRXhguJRM) 的项目，复刻一个Youtube的基本功能！

这个项目功能完整、代码量适中（核心代码约 500 行），覆盖了 Django 几乎所有核心知识点，还是比较适合入门的！

### 一、项目是什么

一个仿 YouTube 的视频平台，核心功能：

| 功能 | 说明 |
|:--:|:--:|
| 用户注册/登录 | 自定义注册表单，注册后自动登录 |
| 视频上传 | 支持 MP4/WebM/MOV/AVI，最大 100MB |
| HLS 流式播放 | 通过 hls.js 实现 240p~1080p 多清晰度自适应 |
| 点赞/踩 | 切换式投票系统 |
| 观看计数 | 每次查看自动 +1 |
| 频道页 | 查看某用户的所有视频 |
| 删除视频 | 只能删除自己的视频 |
| 暗色 UI | 纯 CSS 实现的暗色主题 |

**技术栈**：Python 3.13 + Django 6.0 + SQLite + ImageKit.io（云端视频存储/HLS 转码）+ hls.js（前端播放）

**项目结构**：

```
Django-YouTube-Clone/
├── pyproject.toml              # 依赖配置
├── .python-version             # Python 版本锁定
├── youtube/                    # Django 项目根目录
│   ├── manage.py               # 命令行工具入口
│   ├── .env                    # 环境变量（ImageKit 密钥）
│   ├── db.sqlite3              # SQLite 数据库文件
│   ├── youtube/                # 项目配置包（同名）
│   │   ├── settings.py         # 全局配置
│   │   ├── urls.py             # 根 URL 路由
│   │   ├── wsgi.py             # WSGI 部署入口
│   │   └── asgi.py             # ASGI 异步部署入口
│   ├── accounts/               # 用户认证 app
│   │   ├── models.py           # （空，用 Django 内置 User）
│   │   ├── views.py            # 注册视图
│   │   ├── forms.py            # 自定义注册表单
│   │   ├── urls.py             # 认证相关路由
│   │   └── templates/accounts/ # 登录/注册页面
│   ├── videos/                 # 核心视频 app
│   │   ├── models.py           # Video、VideoLike 模型
│   │   ├── views.py            # 视频相关视图
│   │   ├── forms.py            # 上传表单
│   │   ├── urls.py             # 视频相关路由
│   │   ├── imagekit_client.py # ImageKit 云服务封装
│   │   ├── admin.py            # （空，可自行注册）
│   │   └── templates/videos/   # 视频相关页面
│   ├── templates/              # 全局模板
│   │   └── base.html           # 基础模板（所有页面继承）
│   └── static/css/             # CSS 静态文件
```

{%note info%}
**核心理解**：Django 项目 = 一个「项目配置」+ 多个「应用（app）」。每个 app 是一个独立的功能模块。这个项目有两个 app：`accounts`（用户认证）和 `videos`（视频功能）。
{%endnote%}

---

### 二、从零搭建项目

#### 1. 创建虚拟环境与安装依赖

用 [uv](https://github.com/astral-sh/uv)（目前最喜欢、最常使用的Python包管理工具）来管理依赖：

```bash
# 创建项目目录
mkdir Django-YouTube-Clone
cd Django-YouTube-Clone

# 初始化项目（会自动创建 .python-version 和 pyproject.toml）
uv init
```

然后编辑 `pyproject.toml`，写入依赖：
```toml
[project]
name = "youtube-clone"
version = "0.1.0"
description = "A YouTube clone built with Django"
readme = "README.md"
requires-python = ">=3.13"
dependencies = [
    "django>=6.0",         # Django Web 框架
    "imagekitio>=5.0.0",    # ImageKit SDK（视频云存储）
    "python-dotenv>=1.2.1", # 从 .env 文件加载环境变量
]
```

安装依赖：

```bash
uv sync
```

`uv sync` 会读取 `pyproject.toml`，自动创建虚拟环境 `.venv/`，并安装所有依赖。

当然也可以直接添加：
```bash
uv add django imagekitio python-dotenv
```
这样依赖会自动写入`pyproject.toml`的文件中（如果是第一次初始化项目，还是比较推荐这个方式的）
#### 2. 创建 Django 项目和应用

```bash
# 创建 Django 项目（末尾的 . 表示在当前目录创建，不会多套一层文件夹）
uv run django-admin startproject youtube .

# 创建两个应用
uv run python manage.py startapp accounts    # 用户认证
uv run python manage.py startapp videos        # 视频功能
```

{%note info%}
**`django-admin startproject youtube .`**：项目名叫 `youtube`，`.` 表示在当前目录创建。如果不加 `.`，会多套一层 `youtube/` 目录，结构变成 `youtube/youtube/`，比较烦。
{%endnote%}

创建完后，**必须在 `settings.py` 中注册 app**：

```python
INSTALLED_APPS = [
    # ... Django 内置的 app ...
    "accounts",     # 我们写的用户认证 app
    "videos",       # 我们写的视频功能 app
]
```

不注册的话 Django 不会加载这些 app 的模型、模板、路由等。

#### 3. 配置外部服务（ImageKit.io）

本项目使用 [ImageKit.io](https://imagekit.io) （免费）做视频存储和 HLS 转码，所有视频文件存在云端，Django 数据库里只存元数据（URL、文件 ID）。在 Dashboard → Developer Options 里拿到密钥，然后创建 `.env` 文件：

```bash
IMAGEKIT_PUBLIC_KEY=public_你的公钥
IMAGEKIT_PRIVATE_KEY=private_你的私钥
```

在 `settings.py` 顶部加载：

```python
from dotenv import load_dotenv
load_dotenv()  # 把 .env 里的键值对读成环境变量
```

#### 4. 数据库迁移

`makemigrations` 和 `migrate` 是 Django 的**数据库版本控制系统**：

```bash
# 检测 models.py 的变更，生成迁移文件
uv run python manage.py makemigrations

# 执行迁移文件，实际修改数据库
uv run python manage.py migrate
```

```bash
# 输出示例：
# Migrations for 'videos':
#   videos/migrations/0001_initial.py
#     - Create model Video
# Running migrations:
#   Applying contenttypes.0001_initial... OK
#   Applying auth.0001_initial... OK
#   Applying videos.0001_initial... OK
```

{%fold into@迁移文件长什么样？%}

`videos/migrations/0001_initial.py` 是 Django 根据你的 `Video` 模型自动生成的，内容大致如下：

```python
class Migration(migrations.Migration):
    initial = True              # 标记这是第一次迁移

    dependencies = [
        migrations.swappable_dependency(settings.AUTH_USER_MODEL),  # 依赖 User 模型
    ]

    operations = [
        migrations.CreateModel(
            name='Video',       # 要创建的模型名
            fields=[            # 每个字段及其配置
                ('id', models.BigAutoField(auto_created=True, primary_key=True)),
                ('title', models.CharField(max_length=120)),
                ('user', models.ForeignKey(on_delete=models.CASCADE, to=settings.AUTH_USER_MODEL)),
                # ... 其他字段
            ],
            options={
                'ordering': ['-created_at'],  # Meta 选项
            },
        ),
    ]
```

迁移文件是 Python 代码，记录了数据库 schema 的变更历史。你可以随时回滚：`python manage.py migrate videos 0001`。
{%endfold%}

#### 5. 启动项目

```bash
uv run python manage.py runserver
```

打开浏览器访问 `http://127.0.0.1:8000/`，就能看到你的项目了。

---

### 三、项目骨架 — settings.py 逐行解读

`settings.py` 是 Django 的「总控制面板」，决定了项目怎么运行。

```python
# ==================== 路径与密钥 ====================

from pathlib import Path
from dotenv import load_dotenv     # 导入 dotenv 库，用于读取 .env 文件
load_dotenv()                       # 执行加载：.env 里的键值对变成环境变量

BASE_DIR = Path(__file__).resolve().parent.parent
# 拆解：
#   __file__     → settings.py 文件路径（如 E:\...\youtube\youtube\settings.py）
#   .resolve()   → 解析成绝对路径
#   .parent      → 往上一层（youtube\youtube\）
#   .parent      → 再往上一层（youtube\）← 这就是 BASE_DIR
# 后面配置数据库、静态文件路径都要用到它

SECRET_KEY = 'django-insecure-o#i20czo5...'
# Django 的安全密钥，用于加密 Session、签名 Cookie、生成 CSRF Token
# 前缀 django-insecure- 表示这是开发用的不安全密钥，生产环境必须换

DEBUG = True
# True：出错页面显示详细错误信息 + 调用栈（方便开发调试）
# 生产环境必须设为 False，否则暴露代码细节

ALLOWED_HOSTS = []
# 允许哪些域名/IP 访问站点。DEBUG=True 时不生效，开发时留空就行
# 生产环境示例：ALLOWED_HOSTS = ['example.com', 'www.example.com']
```
- `Path`的用法：
```python
from pathlib import Path

print(Path(__file__))
print(Path(__file__).resolve().parent)
print(Path(__file__).resolve().parent.parent)
```
```python
(base) PS E:\TEM\1\my_project> uv run main.py
E:\TEM\1\my_project\main.py
E:\TEM\1\my_project
E:\TEM\1
```

```python
# ==================== 应用注册 ====================

INSTALLED_APPS = [
    'django.contrib.admin',          # 🔧 内置后台管理界面（/admin/）
    'django.contrib.auth',           # 🔐 用户认证系统（登录、注册、权限）
    'django.contrib.contenttypes',   # 📋 内容类型框架（记录有哪些模型）
    'django.contrib.sessions',       # 🍪 Session 管理（记住登录状态）
    'django.contrib.messages',       # 💬 一次性消息提示（如"操作成功"）
    'django.contrib.staticfiles',    # 📁 静态文件管理（CSS/JS/图片）
    "accounts",                      # ✅ 我们的 app：用户注册/登录
    "videos",                        # ✅ 我们的 app：视频功能
]
```

{%note info%}
**INSTALLED_APPS 的作用**：告诉 Django 加载哪些 app。每个 app 必须在这里注册，否则它的模型、路由、模板都不会被加载。这就好比手机安装 App 后需要在桌面上「添加」才能看到图标。
{%endnote%}

```python
# ==================== 中间件 ====================

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',            # 🔒 HTTPS 安全相关
    'django.contrib.sessions.middleware.SessionMiddleware',     # 🍪 每次 HTTP 请求时读写 session
    'django.middleware.common.CommonMiddleware',                 # 📌 URL 末尾斜杠规范化等
    'django.middleware.csrf.CsrfViewMiddleware',                # 🛡️ CSRF 防护
    'django.contrib.auth.middleware.AuthenticationMiddleware',   # 🔐 把 request.user 附加到请求上
    'django.contrib.messages.middleware.MessageMiddleware',      # 💬 一次性消息的存取
    'django.middleware.clickjacking.XFrameOptionsMiddleware',    # 🖼️ 防止页面被 iframe 嵌入
]
```

{%note info%}
**中间件是什么？** 它是请求/响应的「拦截器链」。每个 HTTP 请求进来时从上到下依次经过这些中间件，响应返回时从下到上经过。

```
请求进来 → Security → Session → Common → CSRF → Auth → Message → XFrame → 你的视图
响应出去 ← Security ← Session ← Common ← CSRF ← Auth ← Message ← XFrame ← 你的视图
```

**最关键的两个**：
- **CsrfViewMiddleware**：POST 表单必须写 csrf_token 标签，否则会报 403
- **AuthenticationMiddleware**：让 `request.user` 在所有视图里可用，没有它就无法判断用户是否登录
{%endnote%}

{%fold into@其他不太重要的配置%}

```python
ROOT_URLCONF = 'youtube.urls'     # 根路由文件位置

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / "templates"],    # 全局模板目录（base.html 放这里）
        'APP_DIRS': True,                     # 自动搜索各 app 的 templates/ 目录
        'OPTIONS': {
            'context_processors': [
                # 这些处理器会自动把变量注入到每个模板中：
                'django.template.context_processors.request',         # → request
                'django.contrib.auth.context_processors.auth',         # → user
                'django.contrib.messages.context_processors.messages', # → messages
            ],
        },
    },
]
```

#### 数据库配置

```python
# ===== 默认：SQLite（零配置，开发首选） =====
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',  # SQLite 数据库（文件型，无需额外安装）
        'NAME': BASE_DIR / 'db.sqlite3',         # 数据库文件路径
    }
}
```

{%note info%}
**为什么 Django 默认用 SQLite？** 

SQLite 是一个「嵌入式数据库」，整个数据库就是一个文件，不需要单独安装数据库服务。开发阶段用它就够了，但 SQLite 不支持高并发写入，生产环境通常切换到 PostgreSQL 或 MySQL。
{%endnote%}

```python
# ===== 切换到 MySQL =====
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',     # MySQL 后端
        'NAME': 'youtube_clone',                   # 数据库名（需提前创建）
        'USER': 'root',                           # MySQL 用户名
        'PASSWORD': 'your_password',               # MySQL 密码
        'HOST': '127.0.0.1',                      # 数据库主机（本机就用 127.0.0.1）
        'PORT': '3306',                           # MySQL 默认端口
        'OPTIONS': {
            'charset': 'utf8mb4',                  # 支持 emoji 和中文（utf8mb4 = 真正的 UTF-8）
        },
    }
}
# 依赖安装：uv add mysqlclient（注意是 mysqlclient 不是 mysql-connector-python）
```

```python
# ===== 切换到 PostgreSQL（Django 官方推荐的生产数据库） =====
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'youtube_clone',
        'USER': 'postgres',
        'PASSWORD': 'your_password',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
# 依赖安装：uv add psycopg2-binary
```

{%note info%}
**切换数据库时注意**：
1. 安装对应的 Python 驱动（`mysqlclient` / `psycopg2-binary`）
2. 在 MySQL/PostgreSQL 中手动创建数据库：`CREATE DATABASE youtube_clone;`
3. 重新执行 `makemigrations` 和 `migrate`（迁移文件可以复用，不需要修改）
4. 三种数据库的 ORM 代码完全一致，Django 帮你屏蔽了 SQL 差异
{%endnote%}

```python
AUTH_PASSWORD_VALIDATORS = [
    {'NAME': 'UserAttributeSimilarityValidator'},  # 密码不能太像用户名
    {'NAME': 'MinimumLengthValidator'},             # 最短 8 位
    {'NAME': 'CommonPasswordValidator'},           # 不能是 123456 这种常见密码
    {'NAME': 'NumericPasswordValidator'},          # 不能全是数字
]
```

#### 国际化与时区

```python
LANGUAGE_CODE = 'en-us'    # 界面语言（改 'zh-hans' 可切换为中文）
TIME_ZONE = 'UTC'           # 时区（国内项目常改为 'Asia/Shanghai'）
USE_I18N = True             # 国际化（True → Django 的翻译系统生效）
USE_TZ = True               # 启用时区（True → 数据库存 UTC，显示时自动转换）
```

{%note info%}
**`USE_TZ = True` 的影响**：
- `auto_now_add` 和 `auto_now` 字段存入数据库时都是 UTC 时间
- 如果改成 `USE_TZ = False`，时间直接以 `TIME_ZONE` 为准存入数据库（不推荐，会丢失时区信息）
{%endnote%}

#### 静态文件配置

```python
STATIC_URL = '/static/'           # 静态文件 URL 前缀（浏览器访问路径）
STATICFILES_DIRS = [              # 额外的静态文件目录（项目级的 CSS/JS/图片）
    BASE_DIR / "static"
]
# 生产环境还需要配置：
# STATIC_ROOT = BASE_DIR / "staticfiles"  # collectstatic 命令的输出目录
```

{%note info%}
**`STATIC_URL` vs `STATICFILES_DIRS` vs `STATIC_ROOT`**：
- **`STATIC_URL`**：浏览器端访问静态文件的 URL 前缀（如 `/static/css/base.css`）
- **`STATICFILES_DIRS`**：告诉 Django 去哪些目录找静态文件（开发时用）
- **`STATIC_ROOT`**：`python manage.py collectstatic` 会把所有静态文件收集到这个目录（生产部署时用，配合 Nginx/Apache 托管）
{%endnote%}

#### 认证相关配置

```python
LOGIN_REDIRECT_URL = "/"              # 登录成功 → 跳转首页
LOGOUT_REDIRECT_URL = "/"             # 登出 → 跳转首页
LOGIN_URL = "/accounts/login/"        # @login_required 未登录时的跳转目标

# ===== 可选的进阶认证配置 =====
AUTH_USER_MODEL = 'auth.User'         # 用户模型（自定义用户模型时改为 'accounts.User'）
SESSION_ENGINE = 'django.contrib.sessions.backends.db'  # Session 存储方式
SESSION_COOKIE_AGE = 1209600          # Session 过期时间（秒，1209600 = 2 周）
SESSION_SAVE_EVERY_REQUEST = False    # 是否每次请求都更新 Session（True → 滑动过期）
SESSION_COOKIE_SECURE = True          # 生产环境建议 True（仅 HTTPS 传输 Cookie）
CSRF_COOKIE_SECURE = True             # 生产环境建议 True（仅 HTTPS 传输 CSRF Token）
```

{%note info%}
**自定义用户模型**：如果项目需要额外的用户字段（如头像、手机号、简介），不要直接修改 Django 内置的 `User` 模型，而是在项目创建**最开始**就定义自己的用户模型：
```python
# 在 models.py 或专门的 users app 中
from django.contrib.auth.models import AbstractUser

class CustomUser(AbstractUser):
    avatar = models.ImageField(upload_to='avatars/', blank=True)
    bio = models.TextField(blank=True)
```
然后设置 `AUTH_USER_MODEL = 'users.CustomUser'`。
⚠️ **必须在第一次 migrate 之前设置**，否则后续改起来很麻烦。
{%endnote%}

#### 其他实用配置

```python
# ===== 邮件配置（用于发送密码重置邮件等） =====
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'       # SMTP 服务器（Gmail 示例）
EMAIL_PORT = 587                    # 端口（587 = TLS, 465 = SSL）
EMAIL_USE_TLS = True                # 启用 TLS 加密
EMAIL_HOST_USER = 'your@gmail.com' # 发件邮箱
EMAIL_HOST_PASSWORD = 'app-password'  # 邮箱应用专用密码（不是登录密码）

# ===== 安全头部（生产环境推荐） =====
SECURE_SSL_REDIRECT = True          # 强制 HTTPS（生产环境）
X_FRAME_OPTIONS = 'DENY'           # 防止页面被 iframe 嵌入（默认就是 DENY）
SECURE_BROWSER_XSS_FILTER = True    # 启用浏览器 XSS 过滤器
SECURE_CONTENT_TYPE_NOSNIFF = True  # 防止 MIME 类型嗅探

# ===== 日志配置（排查问题必备） =====
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': BASE_DIR / 'debug.log',
        },
    },
    'root': {
        'handlers': ['file'],
        'level': 'DEBUG',
    },
}

# ===== Django Admin（后台管理） =====
# 默认就是英文，改为中文：
# LANGUAGE_CODE = 'zh-hans'

# ===== 允许的主机（DEBUG=False 时必须配置） =====
# ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']
```
{%endfold%}

---

### 四、项目骨架 — 根 urls.py 逐行解读

`urls.py` 是所有 HTTP 请求的**入口**，决定每个 URL 交给哪个 app 的哪个视图处理。

```python
# youtube/urls.py（根路由）

from django.contrib import admin          # Django 内置后台管理
from django.urls import path, include     # path = 定义单条路由，include = 包含子路由

urlpatterns = [
    path('admin/', admin.site.urls),           # /admin/ → Django 后台管理
    path("accounts/", include("accounts.urls")), # /accounts/xxx → 交给 accounts app 处理
    path("", include("videos.urls")),             # /xxx → 交给 videos app 处理
]
```

{%note info%}
**`include()` 的作用**：把 URL 前缀「截掉」后，剩余路径交给子 app 的 `urls.py` 继续匹配。

举例：用户访问 `http://127.0.0.1:8000/accounts/login/`

```
第1步：Django 来到根 urls.py
       匹配 path("accounts/", include("accounts.urls"))
       截掉 "accounts/" 前缀，剩余: login/

第2步：Django 来到 accounts/urls.py
       匹配 path("login/", LoginView.as_view())

第3步：调用 LoginView 处理登录请求
```

再举例：用户访问 `http://127.0.0.1:8000/video/3/`

```
第1步：根 urls.py → 匹配 path("", include("videos.urls"))，剩余: video/3/
第2步：videos/urls.py → 匹配 path("<int:video_id>", views.video_detail)，video_id = 3
第3步：调用 views.video_detail(request, video_id=3)
```
{%endnote%}

---

### 五、数据层 — models.py 逐行解读

Django 用 **ORM**（Object-Relational Mapping，对象关系映射）把 Python 类映射成数据库表。使用 Python 代码操作数据库，Django 自动转换生成 SQL 语句。

这个项目有两个模型：`Video` 和 `VideoLike`，完整的 `models.py` 源码如下：

```python
# videos/models.py

from django.db import models
from django.contrib.auth.models import User   # Django 内置的用户模型
from .imagekit_client import (               # 导入 ImageKit 工具函数
    get_optimized_video_url, get_streaming_url,
    get_thumbnail_url, add_image_watermark
)


class Video(models.Model):
    # ForeignKey = 外键，一个 User 可以有多个 Video（一对多关系）
    # on_delete=CASCADE：用户被删除时，他的视频也全部删除（级联删除）
    # related_name="videos"：反向查询时用 user.videos.all() 获取该用户的所有视频
    user = models.ForeignKey(User, on_delete=models.CASCADE, related_name="videos")

    title = models.CharField(max_length=120)           # 标题，最长 120 字符
    description = models.TextField(blank=True)        # 描述，可为空（blank=True）

    # 以下三个字段是 ImageKit 相关的：不存视频文件本身，只存云端引用
    file_id = models.CharField(max_length=200)          # ImageKit 的文件 ID（删除视频时需要）
    video_url = models.URLField(max_length=500)        # 视频的基础 URL
    thumbnail_url = models.URLField(max_length=500, blank=True)  # 自定义缩略图 URL（可选）

    views = models.PositiveIntegerField(default=0)      # 观看次数，正整数，默认 0
    likes = models.PositiveIntegerField(default=0)      # 点赞数
    dislikes = models.PositiveIntegerField(default=0)   # 踩数

    created_at = models.DateTimeField(auto_now_add=True)  # 创建时间，只在创建时设
    updated_at = models.DateTimeField(auto_now=True)      # 更新时间，每次保存自动更新

    class Meta:
        ordering = ["-created_at"]  # 默认按创建时间倒序排列（最新的在前）
        # "-created_at" 的负号表示倒序，"created_at" 表示正序

    def __str__(self):
        return self.title  # 在 Django Admin 和调试时显示视频标题

    # ===== @property：把方法伪装成属性 =====
    # 在模板里可以用 {{ video.streaming_url }} 直接访问，不需要加括号

    @property
    def display_thumbnail_url(self):
        # 如果有自定义缩略图且在 thumbnails 文件夹里，加水印后返回
        if self.thumbnail_url and "/thumbnails/" in self.thumbnail_url:
            return add_image_watermark(self.thumbnail_url, self.user.username)
        # 否则用视频自动生成的缩略图（ImageKit 通过 URL 参数实时生成）
        return self.generated_thumbnail_url

    @property
    def generated_thumbnail_url(self):
        if not self.video_url:
            return ""
        return get_thumbnail_url(self.video_url, self.user.username)

    @property
    def streaming_url(self):
        if not self.video_url:
            return ""
        # 在视频 URL 后加 /ik-master.m3u8?tr=sr-240_360_480_720_1080
        # ImageKit 自动生成 HLS 多清晰度播放列表
        return get_streaming_url(self.video_url)

    @property
    def optimized_url(self):
        if not self.video_url:
            return ""
        return get_optimized_video_url(self.video_url)


class VideoLike(models.Model):
    LIKE = 1        # 常量：点赞
    DISLIKE = -1    # 常量：踩
    LIKE_CHOICES = [    # 给 value 字段的选项（用于 Django Admin 显示）
        (LIKE, "Like"),
        (DISLIKE, "Dislike")
    ]

    # 谁投的票（外键指向 User）
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    # 投给了哪个视频（外键指向 Video）
    video = models.ForeignKey(Video, on_delete=models.CASCADE, related_name="user_likes")
    value = models.SmallIntegerField(choices=LIKE_CHOICES)  # 1 = 赞，-1 = 踩
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        unique_together = ["user", "video"]
        # 复合唯一约束：一个用户对一个视频只能有一条投票记录

    def __str__(self):
        action = "liked" if self.value == self.LIKE else "disliked"
        return f"{self.user.username} {action} {self.video.title}"
```

{%note info%}
**`class Video(models.Model):` 是什么意思？**

拆开来看：`class Video` 定义一个 Python 类，`(models.Model)` 表示继承 Django 的 `models.Model` 基类。

**`models.Model` 就是 Django 的"数据库驱动基类"**，继承它之后 Django 会做两件事：

**1️⃣ 自动映射成数据库表** — 不需要写 SQL，Django 根据类自动创建表：

```
┌──────────────────────────────────────────────────┐
│  Python 类          →    数据库表                │
│─────────────────────────────────────────────────│
│  class Video         →    videos_video 表        │
│  title = CharField   →    title VARCHAR(120) 列 │
│  views = PositiveInt →    views INTEGER 列      │
│  ...                 →    ...                    │
└──────────────────────────────────────────────────┘
```

**2️⃣ 获得数据库操作能力** — 继承后自动拥有一整套 CRUD 方法，不需要写任何 SQL：

```python
# 查询 — 自动生成 SELECT
Video.objects.all()                          # SELECT * FROM videos_video
Video.objects.filter(views__gte=100)         # SELECT ... WHERE views >= 100

# 创建 — 自动生成 INSERT
Video.objects.create(title="My Video")       # INSERT INTO videos_video ...

# 更新 — 自动生成 UPDATE
video.views += 1; video.save()               # UPDATE videos_video SET views = ...

# 删除 — 自动生成 DELETE
video.delete()                              # DELETE FROM videos_video WHERE id = ...
```

可以类比理解：

```python
# Django 的做法（用 Python 类定义表结构）
class Video(models.Model):
    title = models.CharField(max_length=120)

# 等价于手写 SQL
# CREATE TABLE videos_video (
#     id INTEGER PRIMARY KEY AUTOINCREMENT,
#     title VARCHAR(120) NOT NULL
# );
```

**总结**：`class Video(models.Model)` 就是在用 Python 代码定义一张数据库表，类属性 = 表字段，类的实例 = 表的一行数据。`Video` 和 `VideoLike` 就是这个项目里的两张表。
{%endnote%}

#### Video 模型说明

**字段类型速查**：

| 字段类型 | 说明 | 对应 SQL | 本项目用在哪 |
|:--:|:--|:--|:--|
| `CharField(max_length=N)` | 短文本字符串 | `VARCHAR(N)` | title, file_id |
| `TextField` | 长文本，无长度限制 | `TEXT` | description |
| `URLField` | 带 URL 格式验证的字符串 | `VARCHAR(N)` | video_url, thumbnail_url |
| `PositiveIntegerField` | 非负整数 | `INTEGER UNSIGNED` | views, likes, dislikes |
| `DateTimeField` | 日期时间 | `DATETIME` | created_at, updated_at |
| `ForeignKey` | 外键（一对多关系） | `FOREIGN KEY` | user → User |
| `SmallIntegerField` | 小范围整数（-32768~32767） | `SMALLINT` | VideoLike.value |

**`ForeignKey` 外键**是关联两张表的核心字段。`user = models.ForeignKey(User, ...)` 表示每个视频属于一个用户，Django 自动在数据库创建 `user_id` 列：

```
videos_video 表                    auth_user 表
┌────┬──────┬─────────┐          ┌────┬──────────┐
│ id │ title│ user_id │─────────→│ id │ username │
├────┼──────┼─────────┤          ├────┼──────────┤
│  1 │ V1   │    1    │          │  1 │  john    │
│  2 │ V2   │    1    │          │  2 │  jane    │
│  3 │ V3   │    2    │          └────┴──────────┘
└────┴──────┴─────────┘
```

**`blank` vs `null`**（两个字段参数容易混淆）：

| 参数 | 作用 | 适用场景 |
|:--:|:--|:--|
| `blank=True` | 表单验证时允许为空（用户可以不填） | CharField, TextField 等字符串字段 |
| `null=True` | 数据库层面允许存 NULL 值 | IntegerField, DateTimeField 等非字符串字段 |

字符串字段一般只用 `blank=True`（空字符串 `""` 比 `NULL` 更好处理），数字/日期字段如果可选则需要 `null=True, blank=True`。

{%note info%}
**`auto_now_add` vs `auto_now`**：
- `auto_now_add=True`：只在对象**第一次创建**时自动设为当前时间，之后不会再变（适合 created_at）
- `auto_now=True`：每次调用 `save()` 时都自动更新为当前时间（适合 updated_at）

你**不能**手动修改这两个字段的值，Django 会自动处理。
{%endnote%}

{%note info%}
**为什么要把 `streaming_url` 这些放在 Model 的 `@property` 里？**

因为这样在视图和模板里都能直接用 `video.streaming_url`，逻辑集中在模型层。如果将来换一个视频服务商，只需要改 `imagekit_client.py`，视图和模板完全不用动。这就是**关注点分离**。
{%endnote%}

#### VideoLike 模型说明

{%note info%}
**为什么要有 VideoLike 模型？**

`Video` 模型上的 `likes`/`dislikes` 只是计数器。要判断**当前用户**是否已经点过赞，需要查 `VideoLike` 表。这种设计叫**反规范化**（denormalization）——计数冗余存储在 Video 上（读得快），具体投票记录存在 VideoLike 上（能判断状态）。

类似的例子：B站的视频播放量也存在视频表上（读得快），但你点赞的记录单独存（能判断你是否点过赞）。
{%endnote%}

**`unique_together = ["user", "video"]`** 是复合唯一约束，数据库层面保证一个用户对一个视频只能有一条投票记录。等价于 SQL：

```sql
UNIQUE(user_id, video_id)
```

**`choices` 参数**：`SmallIntegerField(choices=LIKE_CHOICES)` 让 Django Admin 中该字段自动显示为下拉选择框，而不是手动输入数字。`LIKE = 1` 和 `DISLIKE = -1` 是类级常量，在视图代码中用 `VideoLike.LIKE` 引用，避免魔法数字。

---

### 六、路由层 — videos/urls.py 逐行解读

```python
# videos/urls.py

from django.urls import path
from . import views

app_name = "videos"   # URL 命名空间，防止多个 app 的同名 URL 冲突

urlpatterns = [
    path("", views.video_list, name="list"),
    # URL: / → 视图: video_list → 名称: videos:list

    path("upload/", views.video_upload_page, name="upload"),
    # URL: /upload/ → 显示上传表单页面

    path("upload/submit/", views.video_upload, name="upload_submit"),
    # URL: /upload/submit/ → 处理上传请求（AJAX POST）

    path("<int:video_id>", views.video_detail, name="detail"),
    # <int:video_id> = 路径转换器，捕获 URL 中的整数
    # 访问 /5 时，调用 video_detail(request, video_id=5)

    path("channel/<str:username>/", views.channel_videos, name="channel"),
    # <str:username> 捕获字符串作为 username 参数

    path("<int:video_id>/delete/", views.delete_video, name="delete"),
    path("<int:video_id>/vote/", views.video_vote, name="vote"),
]
```

{%note info%}
**`name` 的作用 — URL 反向解析**：

在模板里用 Django 的 url 标签配合 app:name 格式来生成 URL，而不是硬编码 `/5/`。好处是：将来改了 URL 结构（比如 `/video/5/` → `/watch/5/`），只需要改 urls.py 一处，所有模板自动更新。

**路径转换器**：

| 转换器 | 匹配规则 | 示例 |
|:--:|:--|:--|
| `<int:pk>` | 只匹配整数 | `/5/` → pk=5 |
| `<str:username>` | 匹配非空字符串（不含 `/`） | `/john/` → username="john" |
| `<slug:title>` | 匹配 slug 格式（字母、数字、-、_） | `/my-video/` → title="my-video" |
| `<path:filepath>` | 匹配任意字符串（含 `/`） | `/a/b/c/` → filepath="a/b/c" |
{%endnote%}

#### 完整请求链路图

```
浏览器: GET /video/5/
         │
         ▼
   wsgi.py（接收请求）
         │
         ▼
   中间件层（Session → CSRF → Auth → Message）
         │
         ▼
   根 urls.py → 匹配 path("", include("videos.urls"))
         │          截掉 "" 前缀，剩余: video/5/
         ▼
   videos/urls.py → 匹配 path("<int:video_id>", ...) → video_id=5
         │
         ▼
   views.video_detail(request, video_id=5)
         ├── Video.objects.get(id=5)      ← ORM 查数据库
         ├── video.views += 1; video.save()← 更新观看数
         │
         ▼
   render(request, 'videos/detail.html', {'video': video})
         │
         ▼
   HTTP 响应返回浏览器
```

---

### 七、视图层 — views.py 逐行解读

视图是 Django 的**核心**，负责接收请求、处理业务逻辑、返回响应。

这个项目主要用**函数视图（FBV）**，`accounts` 用了**类视图（CBV）**。完整的 `videos/views.py` 源码如下：

```python
# videos/views.py

from django.shortcuts import render, get_object_or_404
from django.contrib.auth.decorators import login_required   # 登录保护装饰器
from django.http import JsonResponse                       # 返回 JSON 数据
from django.views.decorators.http import require_POST       # 限制 HTTP 方法

from .models import Video, VideoLike
from .forms import VideoUploadForm
from .imagekit_client import upload_video, upload_thumbnail, delete_video


def video_detail(request, video_id):
    # get_object_or_404：查到就返回对象，查不到就返回 404 页面（而不是报错）
    video = get_object_or_404(Video.objects, id=video_id)

    # 观看计数 +1
    video.views += 1
    video.save(update_fields=["views"])
    # update_fields=["views"]：只更新 views 字段，不加的话 Django 会 UPDATE 所有字段

    # 判断当前用户是否投过票
    user_vote = None
    if request.user.is_authenticated:     # request.user 是中间件注入的当前用户
        like = VideoLike.objects.filter(user=request.user, video=video).first()
        if like:
            user_vote = like.value       # 1 = 点赞，-1 = 踩

    return render(request, "videos/detail.html", {
        "video": video,        # 传视频对象给模板
        "user_vote": user_vote # 传投票状态（用于高亮按钮）
    })


def video_list(request):
    # 从数据库查询所有视频
    # Video.objects 是模型管理器（Manager），提供数据库操作方法
    # .all() 返回 QuerySet（类似列表，支持链式调用）
    # 因为 Meta.ordering = ["-created_at"]，默认按时间倒序
    videos = Video.objects.all()

    # render() 做三件事：
    # 1. 加载 'videos/list.html' 模板
    # 2. 把 {'videos': videos} 注入模板上下文
    # 3. 渲染成 HTML 字符串，返回 HttpResponse
    return render(request, 'videos/list.html', {"videos": videos})


def channel_videos(request, username):
    # user__username：双下划线跨表查询（Video → User → username 字段）
    videos = Video.objects.filter(user__username=username)
    return render(request, "videos/channel.html", {
        "videos": videos,
        "channel_name": username
    })


@login_required    # 装饰器：未登录用户访问时重定向到 LOGIN_URL
@require_POST       # 装饰器：只接受 POST 请求，GET 会返回 405
def video_upload(request):
    # 把 POST 数据和 FILES（上传的文件）一起传给表单
    form = VideoUploadForm(request.POST, request.FILES)

    if form.is_valid():    # Django 自动校验：字段是否为空、文件大小、类型等
        video_file = form.cleaned_data['video_file']  # 校验通过后的干净数据
        custom_thumbnail = request.POST.get("thumbnail_data", "")  # 前端传来的缩略图

        try:
            # 上传视频到 ImageKit 云端
            result = upload_video(
                file_data=video_file.read(),    # 读取文件的二进制数据
                file_name=video_file.name       # 原始文件名（如 "my_video.mp4"）
            )
            # result = {"file_id": "abc123", "url": "https://ik.imagekit.io/..."}

            # 如果用户选了自定义缩略图，也上传到 ImageKit
            thumbnail_url = ""
            if custom_thumbnail and custom_thumbnail.startswith("data:image"):
                try:
                    base_name = video_file.name.rsplit(".", 1)[0]
                    thumb_result = upload_thumbnail(
                        file_data=custom_thumbnail,
                        file_name=base_name + "_thumb.jpg"
                    )
                    thumbnail_url = thumb_result["url"]
                except Exception as e:
                    print(e)   # 缩略图上传失败不影响视频上传
                    pass

            # 在数据库创建 Video 记录（只存元数据，不存视频文件本身）
            video = Video.objects.create(
                user=request.user,
                title=form.cleaned_data['title'],
                description=form.cleaned_data['description'],
                file_id=result["file_id"],       # ImageKit 文件 ID（删除时需要）
                video_url=result["url"],          # 视频基础 URL
                thumbnail_url=thumbnail_url,
            )

            # 返回 JSON 响应（因为前端用 fetch 发 AJAX 请求）
            return JsonResponse({
                "success": True,
                "video_id": video.id,
                "message": "Video uploaded successfully"
            })
        except Exception as e:
            return JsonResponse({"success": False, "error": str(e)})

    # 表单校验失败的错误处理
    errors = []
    for field, field_errors in form.errors.items():
        for error in field_errors:
            errors.append(f"{field}: {error}" if field != "__all__" else error)
    return JsonResponse({"success": False, "errors": ";".join(errors)})


@login_required
def video_upload_page(request):
    return render(request, "videos/upload.html", {"form": VideoUploadForm()})


@login_required
@require_POST
def delete_video(request, video_id):
    # 关键：get_object_or_404 的 user=request.user 参数
    # 不仅查找视频，还验证视频的主人必须是当前用户（权限控制）
    video = get_object_or_404(Video, id=video_id, user=request.user)

    try:
        delete_video(video.file_id)    # 从 ImageKit 云端删除视频文件
    except Exception as e:
        print(e)
        pass

    video.delete()    # 从数据库删除（CASCADE 自动删除关联的 VideoLike）

    return JsonResponse({"success": True, "message": "video deleted"})


@login_required
@require_POST
def video_vote(request, video_id):
    video = get_object_or_404(Video, id=video_id)
    vote_type = request.POST.get("vote")    # 前端传来的 "like" 或 "dislike"

    if vote_type not in ["like", "dislike"]:
        return JsonResponse({"success": False, "error": "Invalid vote"}, status=400)

    value = VideoLike.LIKE if vote_type == "like" else VideoLike.DISLIKE
    existing_vote = VideoLike.objects.filter(user=request.user, video=video).first()

    if existing_vote:     # 已经投过票
        if existing_vote.value == value:
            # ── 情况1：点的是同一个按钮 → 取消投票 ──
            if value == VideoLike.LIKE:
                video.likes -= 1
            else:
                video.dislikes -= 1
            existing_vote.delete()
            user_vote = None
        else:
            # ── 情况2：点的是另一个按钮 → 切换投票 ──
            if value == VideoLike.LIKE:
                video.likes += 1
                video.dislikes -= 1
            else:
                video.likes -= 1
                video.dislikes += 1
            existing_vote.value = value
            existing_vote.save()
            user_vote = value
    else:                # 还没投过票
        # ── 情况3：首次投票 ──
        VideoLike.objects.create(user=request.user, video=video, value=value)
        if value == VideoLike.LIKE:
            video.likes += 1
        else:
            video.dislikes += 1
        user_vote = value

    video.save(update_fields=["likes", "dislikes"])

    return JsonResponse({
        "likes": video.likes,
        "dislikes": video.dislikes,
        "user_vote": user_vote
    })
```

#### 装饰器说明

```python
@login_required    # 未登录 → 重定向到 LOGIN_URL（settings.py 中配置）
@require_POST       # 非 POST 请求 → 返回 405 Method Not Allowed
```

这两个装饰器可以叠加使用，顺序是从下往上执行的：请求先经过 `@require_POST` 检查方法，再经过 `@login_required` 检查登录状态。

#### FBV 的核心模式

Django 函数视图的本质就是：**接收 `request` → 处理业务 → 返回 `HttpResponse`**。

```python
# 最简单：render() 返回 HTML 页面
return render(request, "template.html", {"key": value})

# AJAX 接口：JsonResponse 返回 JSON 数据
return JsonResponse({"success": True, "data": ...})

# 重定向：redirect() 跳转到另一个 URL
return redirect("/some/url/")
```

{%note info%}
**`render()` 做了什么？** 它是 Django 最常用的快捷函数，一步完成三件事：
1. 加载指定模板文件
2. 把字典数据注入模板上下文（模板里可以用 `{{ key }}` 访问）
3. 渲染成 HTML 字符串，包装成 `HttpResponse` 返回

等价于手写三行代码：
```python
from django.template.loader import get_template
from django.http import HttpResponse
t = get_template('videos/list.html')
html = t.render({"videos": videos})
return HttpResponse(html)
```
{%endnote%}

{%note info%}
**`get_object_or_404()` 的作用**：查询数据库，查到返回对象，查不到直接返回 404 页面（而不是抛 500 错误）。它还常用于**权限控制**：`get_object_or_404(Video, id=video_id, user=request.user)` — 既查视频又验证所有权，不是自己的视频就返回 404。
{%endnote%}

{%note info%}
**`update_fields` 优化**：`video.save(update_fields=["views"])` 只生成 `UPDATE ... SET views=? WHERE id=?`。如果不加 `update_fields`，Django 会 `UPDATE` 所有字段（包括没变的），在高并发下可能导致数据冲突。
{%endnote%}

#### AJAX 上传流程

{%note info%}
传统表单提交 → 浏览器刷新页面 → Django 返回新页面
AJAX 提交（fetch）→ 浏览器不刷新 → Django 返回 JSON → 前端 JS 处理结果

这就是为什么 `video_upload` 视图里用 `JsonResponse` 而不是 `render`。AJAX 请求需要 JSON 格式的响应。
{%endnote%}

#### 点赞/踩的切换逻辑

{%note info%}
`video_vote` 处理三种投票情况：

| 当前状态 | 用户操作 | 结果 |
|:--:|:--:|:--|
| 未投票 | 点赞 | 赞 +1 |
| 未投票 | 踩 | 踩 +1 |
| 已点赞 | 再点赞 | 赞 -1（取消） |
| 已点赞 | 点踩 | 赞 -1，踩 +1（切换） |
| 已踩 | 点赞 | 踩 -1，赞 +1（切换） |
| 已踩 | 再踩 | 踩 -1（取消） |

核心思路：`Video` 表存冗余计数（读得快），`VideoLike` 表存具体投票记录（能判断状态）。两者通过 `update_fields=["likes", "dislikes"]` 保证计数同步。
{%endnote%}

#### 双下划线跨表查询

{%note info%}
`channel_videos` 中的 `user__username` 用了 Django ORM 的**双下划线跨表查询**（`__` 语法）：

```python
Video.objects.filter(user__username="john")   # 查用户名为 john 的所有视频
Video.objects.filter(title__icontains="test")  # 标题包含 "test"（不区分大小写）
Video.objects.filter(views__gte=100)           # 观看数 >= 100
Video.objects.filter(created_at__year=2026)    # 2026 年创建的
```

`__` 前面是字段名，后面是查询条件。Django 自动生成对应的 SQL WHERE 子句。
{%endnote%}

---

### 八、视图层 — accounts/views.py 逐行解读

`accounts` app 用了**类视图（CBV）**，是 Django 内置的通用视图。

```python
# accounts/views.py

from django.shortcuts import redirect
from django.contrib.auth import login                     # 手动登录用户的函数
from django.views.generic import CreateView              # 通用"创建"视图
from django.urls import reverse_lazy                      # 反向解析（惰性，在类属性中使用）
from .forms import CustomUserCreationForm

class RegisterView(CreateView):
    form_class = CustomUserCreationForm           # 指定使用的表单
    success_url = reverse_lazy('accounts:login')  # 注册成功后的跳转 URL
    template_name = "accounts/register.html"       # 指定模板

    def dispatch(self, request, *args, **kwargs):
        # dispatch 是所有类视图的入口方法
        # 如果用户已登录，直接跳转首页（不需要再注册）
        if request.user.is_authenticated:
            return redirect("/")
        return super().dispatch(request, *args, **kwargs)

    def form_valid(self, form):
        # 表单验证通过后执行：
        response = super().form_valid(form)  # 调用 form.save() 创建用户
        login(self.request, self.object)      # 自动登录刚注册的用户
        return redirect("/")                   # 跳转到首页
```

{%note info%}
**FBV vs CBV 对比**：

```python
# 函数视图（FBV）：简单直接，适合自定义逻辑
def my_view(request):
    if request.method == 'POST':
        # 处理 POST
    else:
        # 处理 GET

# 类视图（CBV）：代码复用强，适合标准 CRUD
class MyView(CreateView):
    model = Video
    fields = ['title', 'description']
    template_name = 'videos/form.html'
```

CBV 适合标准的 CRUD 操作，Django 内置了 `CreateView`、`ListView`、`DetailView`、`UpdateView`、`DeleteView`。FBV 更灵活，适合自定义逻辑。

这个项目中，`videos` 用 FBV（因为逻辑复杂），`accounts` 用 CBV（因为注册就是标准的"创建用户"操作）。
{%endnote%}

---

### 九、表单层 — forms.py 逐行解读

Django 表单自动处理 **HTML 渲染、数据验证、错误提示**。

#### VideoUploadForm

```python
# videos/forms.py

from django import forms

class VideoUploadForm(forms.Form):
    # 普通表单（不绑定模型）
    # forms.Form → 自己定义字段，手动处理保存
    # forms.ModelForm → 自动根据模型生成字段，save() 直接写入数据库

    title = forms.CharField(
        max_length=200,
        widget=forms.TextInput(
            attrs={
                "class": "form-input",            # HTML class 属性
                "placeholder": "Enter video title"
            }
        )
    )
    # CharField → 渲染为 <input type="text">
    # widget → 自定义 HTML 控件
    # attrs → 直接映射为 HTML 属性

    description = forms.CharField(
        required=False,                            # 可为空
        widget=forms.Textarea(                     # 渲染为 <textarea>
            attrs={
                "class": "form-input",
                "placeholder": "Enter video description",
                "rows": 4
            }
        )
    )

    video_file = forms.FileField(
        widget=forms.FileInput(                    # 渲染为 <input type="file">
            attrs={
                "class": "form-input",
                "accept": "video/*"                # 限制文件选择器只显示视频
            }
        )
    )

    def clean_video_file(self):
        # 自定义验证方法：方法名必须以 clean_ 开头 + 字段名
        # Django 在调用 form.is_valid() 时自动执行
        video = self.cleaned_data.get("video_file")
        if video:
            if video.size > 100 * 1024 * 1024:    # 100MB
                raise forms.ValidationError("Video must be under 100mb")
            allowed_types = ["video/mp4", "video/webm", "video/quicktime", "video/x-msvideo"]
            if video.content_type not in allowed_types:
                raise forms.ValidationError("This video type is not allowed.")
        return video
```

{%note info%}
**Django 表单验证流程**：

```
form = VideoUploadForm(request.POST, request.FILES)  # 创建表单实例
form.is_valid()                                       # Django 自动执行：
    ├── 检查必填字段是否为空
    ├── 检查 max_length 等内置验证
    ├── 执行 clean_<field>() 方法（自定义验证）
    ├── 执行 clean() 方法（跨字段验证）
    └── 所有通过 → form.cleaned_data 可用
        任一失败 → form.errors 包含错误信息
```
{%endnote%}

#### CustomUserCreationForm

```python
# accounts/forms.py

from django.contrib.auth.forms import UserCreationForm  # Django 内置的注册表单
from django.contrib.auth.models import User

class CustomUserCreationForm(UserCreationForm):
    class Meta:
        model = User                              # 关联的模型（Django 内置 User）
        fields = ("username", "email", "password1", "password2")
        # password1 和 password2 是 UserCreationForm 自带的

    def save(self, commit=True):
        # 重写 save：Django 内置 UserCreationForm 默认不保存 email 字段
        user = super().save(commit=False)   # commit=False → 只创建对象不写入数据库
        user.email = self.cleaned_data["email"]  # 手动设置 email
        if commit:
            user.save()
        return user
```

---

### 十、模板层 — templates 逐行解读

#### 1. base.html — 模板继承机制

所有页面都继承 `base.html`，它定义了公共的导航栏、CSS 引入、消息提示等。下面是简化后的源码：


```django
{# youtube/templates/base.html #}

{% load static %}
{# 加载 static 标签库，才能用 {% static %} #}

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}YouTube Clone{% endblock %}</title>
    {# {% block title %} 定义"占位块"，子模板可以填充 #}

    {# 引入全局 CSS 文件 #}
    <link rel="stylesheet" href="{% static 'css/variables.css' %}">
    <link rel="stylesheet" href="{% static 'css/base.css' %}">
    <link rel="stylesheet" href="{% static 'css/navbar.css' %}">
    <link rel="stylesheet" href="{% static 'css/messages.css' %}">
    <link rel="stylesheet" href="{% static 'css/buttons.css' %}">
    <link rel="stylesheet" href="{% static 'css/forms.css' %}">

    {% block extra_css %}{% endblock %}
    {# 额外 CSS 块：子模板可以在这里插入页面专属的 CSS #}
</head>
<body>
    {# ===== 导航栏 ===== #}
    <nav class="navbar">
        <a href="/" class="navbar-brand">
            <span class="brand-icon">▶</span>
            YouTube Clone
        </a>
        <ul class="navbar-nav">
            {% if user.is_authenticated %}
                {# 已登录：显示上传按钮、用户名、登出 #}
                <li><a href="{% url 'videos:upload' %}" class="nav-link btn-upload">Upload</a></li>
                <li><span class="nav-username">{{ user.username }}</span></li>
                <li>
                    <form method="post" action="{% url 'accounts:logout' %}" class="logout-form">
                        csrf_token
                        {# POST 表单必须有 csrf_token，否则 Django 会返回 403 #}
                        <button type="submit" class="nav-link btn-outline logout-btn">Logout</button>
                    </form>
                </li>
            {% else %}
                {# 未登录：显示登录和注册链接 #}
                <li><a href="{% url 'accounts:login' %}" class="nav-link">Sign In</a></li>
                <li><a href="{% url 'accounts:register' %}" class="nav-link btn-primary">Sign Up</a></li>
            {% endif %}
        </ul>
    </nav>

    <main class="main-content">
        {# ===== 消息提示 ===== #}
        {% if messages %}
            <ul class="messages">
                {% for message in messages %}
                    <li class="message {{message.tags}}">{{ message }}</li>
                {% endfor %}
            </ul>
        {% endif %}

        {# ===== 页面内容占位块 ===== #}
        {% block content %}{% endblock %}
        {# 每个页面的主要内容都填在这里 #}
    </main>

    {% block extra_js %}{% endblock %}
    {# 额外 JS 块：子模板可以在这里插入页面专属的 JavaScript #}
</body>
</html>
```


{%note info%}
**模板继承机制**：

base.html 定义了多个 block 占位块，子模板通过 extends 标签继承 base.html 后，只覆盖自己需要的块：

```
base.html:          {% block title %} + {% block extra_css %} + {% block content %} + {% block extra_js %}
                    ↓
list.html:          {% extends 'base.html' %} → 填充 title、extra_css、content
detail.html:        {% extends 'base.html' %} → 填充 title、extra_css、extra_js、content
```

extends 标签必须在子模板的第一行。子模板只覆盖需要的 block，其他部分自动继承。
{%endnote%}

#### 2. list.html — 视频列表页

```django
{% extends 'base.html' %}
{% load static %}

{% block title %}
Videos - YouTube Clone
{% endblock %}

{% block extra_css %}
<link rel="stylesheet" href="{% static 'css/videos.css' %}">
{% endblock %}

{% block content %}
{% if videos %}
<div class="video-grid">
    {% for video in videos %}
    {# for 循环遍历视图传来的 videos 列表 #}
        <a href="{% url 'videos:detail' video.id %}" class="video-card">
        {# {% url %} 反向解析：生成 /5/ 这样的链接 #}
            <div class="video-thumbnail">
                <img src="{{ video.display_thumbnail_url }}" alt="{{ video.title }}" loading="lazy">
                {# {{ }} 输出变量值（自动 HTML 转义，防 XSS） #}
                {# loading="lazy" → 图片懒加载 #}
                <span class="play-icon">▶</span>
            </div>
            <div class="video-info">
                <h3 class="video-title">{{ video.title }}</h3>
                <p class="video-meta">{{ video.user.username }} | {{ video.views }} views</p>
                {# video.user → 通过 ForeignKey 反向访问关联的 User 对象 #}
            </div>
        </a>
    {% endfor %}
</div>
{% endif %}
{% endblock %}
```

{%note info%}
**Django 模板语法速查**：

| 语法 | 作用 | 说明 |
|:--|:--|:--|
| 双花括号 var | 输出变量值 | 自动 HTML 转义，防 XSS |
| if / endif | 条件判断 | 如判断用户是否登录 |
| for ... in ... / endfor | 循环遍历 | 如遍历视频列表 |
| url 标签 + app:name | URL 反向解析 | 传入参数生成链接 |
| static 标签 | 静态文件 URL | 生成 CSS/JS 文件路径 |
| csrf_token 标签 | CSRF Token | POST 表单必需，放在 form 内 |
| block / endblock | 定义/填充模板块 | 用于模板继承 |
| extends 标签 | 继承父模板 | 必须在子模板第一行 |
| load 标签 | 加载标签库 | 如加载 static 库 |
| 竖线过滤器 | 过滤器 | 如 title 加 upper 可转大写 |
{%endnote%}

#### 3. detail.html — 视频播放页

这个模板包含 HLS 视频播放、点赞投票、删除视频的 JavaScript。Django 模板部分如下：

```django
{% extends 'base.html' %}
{% load static %}

{% block title %}
{{ video.title }} - YouTube Clone
{% endblock %}

{% block content %}
<div class="video-player-container">
    {# 视频播放器 #}
    <video id="video-player" controls preload="none"
           poster="{{ video.display_thumbnail_url }}"></video>
    {# poster → 封面图，preload="none" → 不预加载 #}

    {# 视频信息 #}
    <h1>{{ video.title }}</h1>
    <span>{{ video.views }} views | {{ video.created_at|date:"M d, Y" }}</span>
    {# date 过滤器：格式化日期 #}

    {# 点赞/踩按钮：根据 user_vote 判断是否高亮 #}
    <button class="vote-btn {% if user_vote == 1 %}active{% endif %}"
            onclick="vote({{ video.id }}, 'like')">
        👍 <span id="like-count">{{ video.likes }}</span>
    </button>
    <button class="vote-btn {% if user_vote == -1 %}active{% endif %}"
            onclick="vote({{ video.id }}, 'dislike')">
        👎 <span id="dislike-count">{{ video.dislikes }}</span>
    </button>

    {# 频道信息 #}
    <div class="channel-avatar">{{ video.user.username|slice:":1"}}</div>
    {# slice:":1" → 取第一个字符作为头像 #}
    <a href="{% url 'videos:channel' video.user.username %}">{{ video.user.username }}</a>

    {# 删除按钮：只有视频主人能看到（模板层权限控制） #}
    {% if request.user == video.user %}
    <button onclick="deleteVideo({{ video.id }})">Delete</button>
    {% endif %}
</div>
{% endblock %}
```


JavaScript 部分（hls.js 播放 + AJAX 投票/删除）：

```javascript
{% block extra_js %}
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
<script>
// ===== HLS 视频播放 =====
const videoPlayer = document.getElementById("video-player")
const streamingUrl = '{{ video.streaming_url }}'  // 从 Django 模板获取变量

if (Hls.isSupported()) {
    const hls = new Hls({ startLevel: -1, capLevelToPlayerSize: true })
    hls.loadSource(streamingUrl)          // 加载 .m3u8 播放列表
    hls.attachMedia(videoPlayer)         // 绑定到 <video> 元素
    hls.on(Hls.Events.ERROR, (event, data) => {
        if (data.fatal) videoPlayer.src = '{{ video.optimized_url }}'  // 降级为 MP4
    })
} else if (videoPlayer.canPlayType("application/vnd.apple.mpegurl")) {
    videoPlayer.src = streamingUrl  // Safari 原生支持 HLS
} else {
    videoPlayer.src = '{{ video.optimized_url }}'
}

// ===== 点赞/踩的 AJAX 请求 =====
const csrf = '{{ csrf_token }}'  // 从 Django 模板获取 CSRF Token

function vote(videoId, voteType) {
    fetch(`/${videoId}/vote/`, {
        method: "POST",
        headers: {
            "Content-Type": "application/x-www-form-urlencoded",
            "X-CSRFToken": csrf   // AJAX 请求需要 CSRF Token 放在请求头里
        },
        body: `vote=${voteType}`
    })
    .then(r => r.json())
    .then(data => {
        document.getElementById("like-count").textContent = data.likes
        document.getElementById("dislike-count").textContent = data.dislikes
        // 切换按钮高亮状态
        document.querySelectorAll(".vote-btn").forEach(btn => btn.classList.remove("active"))
        if (data.user_vote === 1) document.querySelector('[data-vote="like"]').classList.add("active")
        else if (data.user_vote === -1) document.querySelector('[data-vote="dislike"]').classList.add("active")
    })
}

// ===== 删除视频的 AJAX 请求 =====
function deleteVideo(videoId) {
    if (!confirm("Are you sure you want to delete this?")) return
    fetch(`/${videoId}/delete/`, {
        method: "POST",
        headers: { "X-CSRFToken": csrf }
    })
    .then(r => r.json())
    .then(data => {
        if (data.success) window.location.href = '{% url "videos:list" %}'
    })
}
</script>
{% endblock %}
```

{%note info%}
**AJAX 请求中的 CSRF Token**：

传统表单在 `<form>` 里写 csrf_token 标签，Django 会自动插入一个隐藏的 `<input>`。

AJAX 请求没有 `<form>`，所以要把 CSRF Token 放在请求头 `X-CSRFToken` 里。csrf_token 标签 会输出一个随机字符串，前端 JS 在 fetch 请求时带上它，Django 的 `CsrfViewMiddleware` 就能验证请求合法。
{%endnote%}

#### 4. upload.html — 上传页

上传表单的 Django 模板部分：

```django
{% extends 'base.html' %}
{% load static %}

{% block content %}
<form method="post" enctype="multipart/form-data" class="upload-form" id="uploadForm">
    csrf_token
    {# enctype="multipart/form-data" 是上传文件必须的！没有它 request.FILES 会是空的 #}

    <input type="text" name="title" id="id_title"
           value="{{ form.title.value|default:'' }}" required/>
    {# form.title.value|default:'' → 表单提交失败时回显用户之前输入的值 #}

    <input type="file" name="video_file" id="id_video_file" accept="video/*" required/>
</form>
{% endblock %}
```


上传页的 JavaScript：

```javascript
// 用 fetch 发送 AJAX 上传请求
$("uploadForm").onsubmit = async e => {
    e.preventDefault()               // 阻止默认表单提交（不刷新页面）

    const res = await fetch("{% url 'videos:upload_submit' %}", {
        method: "POST",
        body: new FormData(e.target)   // 自动收集表单数据（包括文件）
        // 不需要手动设置 Content-Type，FormData 会自动设置正确的 boundary
    })
    const data = await res.json()

    if (data.success) {
        setTimeout(() => location.href = '{% url "videos:list" %}', 500)
        // 上传成功后跳转到首页
    }
}
```


#### 5. channel.html — 频道页

```django
{% extends 'base.html' %}
{% load static %}

{% block title %}
{{ channel_name }} - YouTube Clone
{% endblock %}

{% block content %}
<div class="channel-header">
    <div class="channel-header-avatar">{{ channel_name|slice:":1" }}</div>
    <h1>{{ channel_name }}</h1>
</div>
{% if videos %}
<div class="video-grid">
    {% for video in videos %}
        <a href="{% url 'videos:detail' video.id %}" class="video-card">
            <div class="video-thumbnail">
                <img src="{{ video.display_thumbnail_url }}" alt="{{ video.title }}" loading="lazy">
                <span class="play-icon">▶</span>
            </div>
            <div class="video-info">
                <h3 class="video-title">{{ video.title }}</h3>
                <p class="video-meta">{{ video.views }} views</p>
            </div>
        </a>
    {% endfor %}
</div>
{% else %}
<div class="empty-state">
    <h2>No Videos Yet</h2>
    <p>This channel hasn't uploaded any videos yet.</p>
</div>
{% endif %}
{% endblock %}
```


---

### 十一、外部服务集成 — imagekit_client.py 逐行解读

这个文件是**纯 Python 的 SDK 封装**，把 ImageKit 的 SDK 调用包装成简洁的函数，供 views.py 调用。

```python
# videos/imagekit_client.py

import os
from imagekitio import ImageKit    # ImageKit 官方 Python SDK

def get_imagekit_client():
    # 创建 ImageKit 客户端实例
    # SDK 会自动从环境变量读取 IMAGEKIT_PUBLIC_KEY 和 IMAGEKIT_PRIVATE_KEY
    return ImageKit()

def _get_watermark_transformation(username: str):
    # 构建水印 URL 转换参数（ImageKit 的 URL 语法）
    return (
        "l-text,",                    # layer = text（文字图层）
        f"i-{username},",             # text content = 用户名
        "lfo-bottom_left,",           # position = 左下角
        "lx-10,ly-10,",              # offset = 距边缘 10 像素
        "fs-32,",                     # font size = 32
        "co-FFFFFF,",                 # color = 白色
        "bg-00000060,",               # background = 黑色半透明
        "pa-4_8,",                   # padding = 上下4 左右8
        "l-end"                       # end layer
    )

def get_optimized_video_url(base_url: str) -> str:
    # 优化视频 URL：降低码率 + 自动格式
    # tr=q-50 → quality 50%；f-auto → 自动选择格式
    if "?" in base_url:
        return f"{base_url}&tr=q-50,f-auto"
    return f"{base_url}?tr=q-50,f-auto"

def get_streaming_url(base_url: str) -> str:
    # 生成 HLS 流式播放地址
    # /ik-master.m3u8 → ImageKit 自动生成 HLS 主播放列表
    # tr=sr-240_360_480_720_1080 → 转码为 5 种分辨率
    return f"{base_url}/ik-master.m3u8?tr=sr-240_360_480_720_1080"

def get_thumbnail_url(base_url: str, username: str = None) -> str:
    # 生成缩略图 URL + 水印
    # /ik-thumbnail.jpg → ImageKit 自动从视频截取一帧
    transformations = "".join(_get_watermark_transformation(username))
    return f"{base_url}/ik-thumbnail.jpg?tr={transformations}"

def add_image_watermark(base_url: str, username: str = None) -> str:
    # 给已有图片加水印（用于自定义缩略图）
    transformations = "".join(_get_watermark_transformation(username))
    return f"{base_url}?tr={transformations}"

def upload_video(file_data: bytes, file_name: str, folder: str = "videos") -> dict:
    public_key = os.environ.get("IMAGEKIT_PUBLIC_KEY")
    client = get_imagekit_client()
    response = client.files.upload(
        file=file_data,
        file_name=file_name,
        folder=folder,
        public_key=public_key
    )
    return {"file_id": response.file_id, "url": response.url}

def upload_thumbnail(file_data: bytes, file_name: str, folder: str = "thumbnails") -> dict:
    import base64
    public_key = os.environ.get("IMAGEKIT_PUBLIC_KEY")
    # 前端传来的可能是 data:image/png;base64,xxxx 格式
    if file_data.startswith("data:"):
        base64_data = file_data.split(",", 1)[1]
        image_bytes = base64.b64decode(base64_data)
    else:
        image_bytes = base64.b64decode(file_data)
    client = get_imagekit_client()
    response = client.files.upload(file=image_bytes, file_name=file_name,
                                    folder=folder, public_key=public_key)
    return {"file_id": response.file_id, "url": response.url}

def delete_video(file_id: str) -> bool:
    client = get_imagekit_client()
    client.files.delete(file_id=file_id)
    return True
```

{%note info%}
**ImageKit 的 URL 转换语法**：不需要预先生成多清晰度视频或缩略图，只要在 URL 后面加参数，ImageKit **实时**处理并返回：

```
原始视频:     https://ik.imagekit.io/xxx/video.mp4
HLS 播放:     ...video.mp4/ik-master.m3u8?tr=sr-240_360_480_720_1080
优化视频:     ...video.mp4?tr=q-50,f-auto
自动缩略图:   ...video.mp4/ik-thumbnail.jpg?tr=水印参数
```

这种「通过 URL 参数实时转换」的方式叫 **URL-based transformations**。
{%endnote%}

---

### 十二、Django 核心知识总结

#### MTV 架构

```
┌─────────┐    ┌──────────┐    ┌────────────┐
│  Model  │◄──►│  View    │◄──►│  Template  │
│ models.py│   │ views.py │    │ templates/ │
│         │    │          │    │            │
│ 数据层  │    │ 业务逻辑  │    │ 展示层     │
│ ORM操作 │    │ 处理请求  │    │ HTML渲染   │
└─────────┘    └──────────┘    └────────────┘
      ▲              ▲               ▲
      │              │               │
   SQLite/MySQL   urls.py路由     静态CSS/JS
   数据库        请求分发          hls.js等
```

#### 常用 ORM 操作速查

| 操作 | 代码 | SQL 等价 |
|:--|:--|:--|
| 查全部 | `Video.objects.all()` | `SELECT * FROM videos_video` |
| 按条件查 | `Video.objects.filter(user=request.user)` | `WHERE user_id = x` |
| 查一条 | `Video.objects.filter(id=5).first()` | `LIMIT 1` |
| 查不到就 404 | `get_object_or_404(Video, id=5)` | `WHERE id=5` |
| 创建 | `Video.objects.create(title="x", ...)` | `INSERT INTO ...` |
| 更新 | `video.views += 1; video.save()` | `UPDATE ... SET views=...` |
| 删除 | `video.delete()` | `DELETE FROM ...` |
| 排序 | `Video.objects.order_by("-created_at")` | `ORDER BY created_at DESC` |
| 跨表查询 | `Video.objects.filter(user__username="john")` | `JOIN ... WHERE username='john'` |
| 模糊搜索 | `Video.objects.filter(title__icontains="test")` | `WHERE title LIKE '%test%'` |
| 计数 | `Video.objects.count()` | `SELECT COUNT(*)` |
| 切片 | `Video.objects.all()[:10]` | `LIMIT 10` |

#### manage.py 常用命令速查

```bash
python manage.py runserver              # 启动开发服务器
python manage.py migrate                # 执行数据库迁移
python manage.py makemigrations         # 生成迁移文件
python manage.py createsuperuser        # 创建管理员账户
python manage.py startapp <name>        # 创建新 app
python manage.py shell                  # 进入 Django shell（可操作 ORM）
python manage.py test                   # 运行测试
python manage.py check                  # 检查项目配置是否有问题
```

#### 请求处理完整流程

```
浏览器请求 GET /video/5/
    │
    ▼
wsgi.py（接收 HTTP 请求）
    │
    ▼
中间件层（从上到下）
    ├── SecurityMiddleware
    ├── SessionMiddleware（读/写 session cookie）
    ├── CommonMiddleware
    ├── CsrfViewMiddleware（验证 CSRF Token）
    ├── AuthenticationMiddleware（设置 request.user）
    ├── MessageMiddleware
    └── XFrameOptionsMiddleware
    │
    ▼
根 urls.py（路由分发）
    │
    ▼
videos/urls.py（匹配 path("<int:video_id>", ...) → video_id=5）
    │
    ▼
views.video_detail(request, video_id=5)
    ├── Video.objects.get(id=5)        → ORM 查数据库
    ├── video.views += 1; video.save() → 更新计数
    └── render(request, template, ctx)  → 渲染模板
        │
        ▼
    detail.html（模板渲染）
        ├── 替换 {{ video.title }} 等变量
        ├── 执行 {% for %}、{% if %} 等标签
        └── 生成完整 HTML 字符串
            │
            ▼
    中间件层（从下到上）
        │
        ▼
    HTTP 响应返回浏览器
```

---

### 十三、后续练习方向

以这个项目为基础，可以按难度逐步扩展：

| 难度 | 功能 | 学到什么 |
|:--:|:--|:--|
| 🟢 | 搜索视频 | `filter(title__icontains=q)` + GET 参数 |
| 🟢 | 分页 | Django Paginator，每页 12 个 |
| 🟢 | Admin 后台 | admin.site.register()，在线管理视频 |
| 🟡 | 评论系统 | 新建 Comment 模型，CRUD 视图 |
| 🟡 | 视频分类/标签 | ManyToManyField，按分类筛选 |
| 🟡 | 用户资料编辑 | 扩展 User 模型（头像、简介） |
| 🔴 | 订阅频道 | Subscription 模型，关注动态 |
| 🔴 | REST API | Django REST Framework |
| 🔴 | 全文搜索 | Elasticsearch / PostgreSQL 全文搜索 |

{%note info%}
这个项目代码简洁、功能完整、覆盖面广，是 Django 入门的理想实战项目。理解了它的每个部分，你就掌握了 Django 的核心知识。
{%endnote%}

---

### 参考

- [Django 官方文档（中文）](https://docs.djangoproject.com/zh-hans/5.2/)
- [ImageKit.io 文档](https://docs.imagekit.io/)
- [hls.js GitHub](https://github.com/video-dev/hls.js/)

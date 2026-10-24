---
title: Bug Journal
date: 2026-03-08 11:35:14
category: Tutorial
category_bar: true
archive: true
tags:
  - Debug
  - Bug Journal
---

### 速查清单

{% note info %}
-  `Cmd+Shift+F`（Mac），调出全局搜索面板。
- wps顽固的空白页：鼠标点击空白页，右键段落将行间距修改`固定值`为`1`
- wps中照片显示不完全：`ctrl`+`1`
- 切换源代码和可显示的模式：`ctrl`+`/`
- mac显示无法安全下载：按住control键右键打开点击保留
{% endnote %}

### 科学上网 && Tiktok登录
1. 注册美区账号,[【别再当“国区受害者”了！手机搞定美区 Apple ID，从注册到畅玩App一篇通！-哔哩哔哩】](https://b23.tv/9AzX9Cx)
2. 在App Store登录这个美区账号（icloud不需要，可以仍然使用原来国区的）
3. 购买VPN服务，推荐一波[花云 flowercloud](https://api-flowercloud.com/aff.php?aff=14113)，价格适中、连接稳定，下载小火箭可能需要收费，这里可以使用代理商提供的已经购买过小火箭的美区账号进行下载（其他的正常用自己的美区id，否则会导致后续App无法更新）
4. [在小火箭配置中填入购买的URL](https://help.huacloud.dev/shadowrocket)，就能正常访问Tiktok了
5. 注册一个Google账号，当注册gmail邮箱提示输入手机号时点击跳过，[【如何在注册Google账号时跳过手机验证码这个步骤，从而成功注册Google账号】](https://www.bilibili.com/video/BV1ugjizgEbX/?share_source=copy_web&vd_source=1858c9cc373046257df65828948ed553)  
6. 用前面没有中国手机号注册的gmail邮箱登录就能正常访问Tiktok了。注意在主页将语言改为English或者你想要看得的地方的语言，并且注意刷到中文的视频及时跳过，否则系统的偏好设置会不停给你推中文视频，导致你的Tiktok变得和国区抖音一毛一样。


### Mac 上把 Claude Code 默认模型切到 GLM

编辑配置文件：
```bash
vim ~/.claude/settings.json
```
填入以下内容（按 Haiku / Sonnet / Opus 三档分别映射到对应的 GLM 模型）：
```json
{
  "env": {
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "glm-4.5-air",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "glm-5-turbo",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "glm-5.1"
  }
}
```

### ShopXO 部署排错合集(2026-07-25)

{% note info %}
**环境信息**
- 系统/面板:1Panel + Docker PHP-FPM 8.2 / Debian 13
- 站点:`fuyangjia.top`
- 容器名:`shopxo-php82`,镜像 `1panel-php-fpm:8.2.31`
- 服务器:`101.35.232.52`(腾讯云)
{% endnote %}

#### 问题 A:接口报 `think\route\Domain not found`

**遇到的问题**

{% note danger %}
小程序/网页请求接口时,PHP 抛出 `Class not found` 错误,提示 `think\route\Domain` 类找不到,整个接口直接挂掉。
{% endnote %}

**为什么会出现**

{% note default %}
ThinkPHP 8.1 的 `Route.php` 第 19 行 `use think\route\Domain;` 并在多处 `new Domain($this)` 实例化它。但 `vendor/topthink/framework/src/think/route/Domain.php` 这个文件在服务器上**根本不存在**。
{% endnote %}

**知识点盲点**
- **vendor 完整性 ≠ 代码上传成功**:zip 包解压不完整是常见坑,常见诱因有杀毒软件拦截、中文路径编码错误、zip 截断、FTP/SCP 传输中断。
- **PHP autoload 的脆弱性**:Composer 的 autoload 是按需加载,文件不存在时只有真正调用到才会报错,容易在测试阶段漏过去。

**如何解决**
```bash
# 从官方 v8.1.1 补回这一个文件
vendor/topthink/framework/src/think/route/Domain.php
```
本地校验过的内容来自 `https://raw.githubusercontent.com/top-think/framework/v8.1.1/src/think/route/Domain.php`(1285 字节)。

---

#### 问题 B:接口报 `file_put_contents(...): Failed to open stream`

**遇到的问题**

{% note danger %}
错误路径指向容器内 `/www/sites/fuyangjia.top/index/runtime/session/shopxo/sess_xxxxx`,经历两个阶段:
1. `No such file or directory` → 目录不存在
2. `Permission denied` → 目录存在但 PHP 写不进去
{% endnote %}

**为什么会出现**

{% note default %}
**关键背景:** 1Panel 用 Docker 跑 PHP-FPM,同一个物理目录有两个视角:

| 视角 | 路径 |
|---|---|
| 宿主机(SSH 直接看到) | `/opt/1panel/www/sites/fuyangjia.top/index/` |
| 容器内(PHP-FPM 看到的) | `/www/sites/fuyangjia.top/index/` |

挂载点把这两个路径映射到同一个物理目录。但 UID 不匹配:

| 位置 | `www-data` 的 UID |
|---|---|
| 宿主机 `/etc/passwd` | **33** |
| 容器内 `/etc/passwd` | **1000** |

PHP-FPM pool 配置写的是 `user = www-data`,意思是「以容器内的 www-data 跑」→ 实际是 UID 1000。而此前 `chown www-data:www-data` 给的是宿主机的 www-data → UID 33。**同名不同 ID**,所以 PHP-FPM 在 UID 1000 下无法写入属于 UID 33 的目录。
{% endnote %}

**知识点盲点**
- **Linux UID/GID 是数字,名字只是 `/etc/passwd` 的映射**:容器和宿主机各自有独立的 `/etc/passwd`,同一个名字 `www-data` 可以映射到不同的 UID。
- **`chown www-data:www-data` 在容器化场景下是危险的**:因为它取的是**当前 shell 所在视角**的 passwd 文件。在宿主机执行就拿到宿主机的 UID 33。
- **`docker exec php -r 'echo posix_geteuid();'` 不能反映 FPM worker 的真实用户**:因为 `docker exec` 默认以 root 跑,得到 `uid=0` 会误导。FPM worker 的身份只看 pool 配置(`/usr/local/etc/php-fpm.d/` 里的 `user` / `group`)。

**如何解决**
```bash
# 步骤 1:确认 PHP 容器名
docker ps --format '{{.Names}}\t{{.Image}}' | grep -i php

# 步骤 2:确认 PHP-FPM 实际跑的 UID
docker exec shopxo-php82 sh -lc 'grep -rE "^user|^group" /usr/local/etc/php-fpm.d/'
docker exec shopxo-php82 sh -lc 'cat /etc/passwd | grep -E "www|nginx|nobody"'

# 步骤 3:对照宿主机上同一目录的 owner
ls -la /opt/1panel/www/sites/fuyangjia.top/index/runtime/

# 步骤 4:用数字 UID 修正(不能用名字)
chown -R 1000:1000 /opt/1panel/www/sites/fuyangjia.top/index/runtime
chmod -R 0755      /opt/1panel/www/sites/fuyangjia.top/index/runtime
```

---

#### 问题 C:点击支付报「支付方式有误」

**遇到的问题**

{% note danger %}
小程序点击支付时,接口返回 `payment_method_error_tips` → "支付方式有误",根本走不到微信收银台。
{% endnote %}

**为什么会出现**

{% note default %}
`app/service/PaymentService.php` 的 `PaymentData` 方法里有一段针对微信小程序环境的过滤逻辑**放错了位置**:

```php
public static function PaymentData($params = [])
{
    $res = self::PaymentList($params);
    $data = empty($res) || empty($res[0]) ? [] : $res[0];  // ← $data 是一维数组(单条支付方式)
    // ❌ 这段把 $data 当成列表来过滤,但 $data 是一维数组
    if(defined('APPLICATION_CLIENT_TYPE') && APPLICATION_CLIENT_TYPE == 'weixin')
    {
        $data = array_values(array_filter($data, function($item)
        {
            return isset($item['payment']) && $item['payment'] == 'Weixin';
        }));
    }
    return $data;
}
```

`PaymentData` 按 ID 查**单个**支付方式(返回一维数组),`array_filter` 在一维数组上遍历每个字段值,`isset($item['payment'])` 永远 false,**过滤后 `$data` 变成空数组 `[]`**。后续 `OrderService::Pay` 判空就直接报「支付方式有误」。
{% endnote %}

**知识点盲点**
- **PHP `array_filter` 在一维关联数组上的行为**:`array_filter` 会遍历数组的每个 value(此处是字符串、数字等标量字段值),而不是当成「一条记录」。把一维关联数组当成二维列表去 filter,结果是「过滤掉所有不符合结构的字段」,几乎一定会得到空数组。
- **看函数返回结构再写过滤逻辑**:`PaymentList` 返回二维,`PaymentData` 返回一维(取 `[0]`),两者结构不同,过滤策略不能照搬。
- **重复过滤的代码味道**:微信端支付方式筛选已经由 `BuyPaymentList` 基于 `apply_terminal` 字段正确处理了,`PaymentData` 再过滤一次属于职责越界。

**如何解决**
删除 `PaymentData` 中(原第 289-297 行)那段错误的 `array_filter` 过滤。微信端的支付方式筛选已由 `BuyPaymentList` 处理。

---

#### 问题 D:点击支付报「目录没有操作权限 [.../public/]」

**遇到的问题**

{% note danger %}
修完问题 C 后再点支付,接口返回:
```
目录没有操作权限 [/www/sites/fuyangjia.top/index/public/]
```
授权 `public/` 后又出现:
```
目录没有操作权限 [/www/sites/fuyangjia.top/index/extend/payment/]
```
{% endnote %}

**为什么会出现**

{% note default %}
`app/service/PaymentService.php::PowerCheck()` 有**两道**校验,都需要 PHP-FPM(UID 1000)可写:
1. `dir_root_path`(API 模式下 = `public/`) — 用于写入支付入口文件 `payment_default_order_weixin_notify.php` / `_respond.php`
2. `payment_dir` = `extend/payment/` — 支付插件目录

之前的修复(问题 B)只覆盖了 `runtime/`,所以 `public/` 和 `extend/payment/` 仍是宿主机默认 owner(UID 33 或 root),容器内 UID 1000 写不进去。
{% endnote %}

**知识点盲点**
- **PHP 应用写盘目录不止 `runtime/`**:缓存、日志、session 是显性的,但支付插件入口文件、上传目录、模板编译目录都需要写权限。**只授权一部分目录,后续会持续踩坑**。
- **「修一次解决一类」比「修一次解决一个」更省心**:与其逐目录 chown,不如整站根目录一次性 chown 给容器内 PHP 用户。
- **`sh -lc` 不支持 brace expansion**:`docker exec shopxo-php82 sh -lc '...{a,b,c}...'` 不会展开,要么用 `bash -lc`,要么写成普通 `for` 循环。

**如何解决**
```bash
SITE_ROOT=/opt/1panel/www/sites/fuyangjia.top/index

# 整站一次性授权
chown -R 1000:1000 $SITE_ROOT
chmod -R 0755      $SITE_ROOT

# 验证关键目录
docker exec shopxo-php82 sh -lc '
  for d in public extend/payment runtime app config; do
    p=/www/sites/fuyangjia.top/index/$d
    test -w "$p" && echo "OK  $p" || echo "NO  $p"
  done
'
```

---

#### 问题 E:体验版 wx.requestPayment 报 access denied

**遇到的问题**

{% note danger %}
- 微信开发者工具 → 点支付 → 弹二维码 → 扫码支付 ✅
- 体验版小程序 → 点支付 → `requestPayment:fail access denied` ❌
{% endnote %}

**为什么会出现**

{% note default %}
这是**微信侧限制,和服务器代码无关**。

| 场景 | trade_type | 是否依赖小程序主体能力 | 是否受备案影响 |
|---|---|---|---|
| 开发工具「扫码支付」 | NATIVE | 否(等同于网页扫码支付) | 否 |
| 体验版 `wx.requestPayment` | JSAPI | **是** | **是** |

**该小程序尚未完成工信部备案**,微信官方从 2024 年起对未备案小程序限制核心接口,包括微信支付、获取手机号等。所以 JSAPI 调起被微信侧直接拦截,前端表现为 `access denied`。
{% endnote %}

**知识点盲点**
- **微信小程序备案是硬性门槛**:2024 年起工信部要求所有小程序备案,未备案的小程序无法使用微信支付、获取手机号等核心接口。这是合规问题,不是代码问题。
- **NATIVE 与 JSAPI 的本质区别**:NATIVE 是网页扫码支付逻辑,不依赖小程序主体能力;JSAPI 必须通过小程序主体调起,受备案约束。
- **「在开发者工具能用 ≠ 在真机能用」**:开发者工具是开发环境,很多限制会被放宽,必须在体验版/正式版回归测试。

**如何解决**
1. 等管局备案通过(通常 1–20 个工作日)
2. 备案通过后,再到 pay.weixin.qq.com →`产品中心`→`AppID 账号管理`,关联小程序 AppID 与商户号
3. 然后到小程序管理后台 →`微信支付`,确认绑定
4. 备案期间如要内部测试,**继续使用扫码支付路径**(开发者工具或 PC 端)

---

#### ShopXO 部署后标准检查清单(覆盖 2026-07-25 全部问题)

每次覆盖代码或重新部署,**必须**走以下命令:

```bash
SITE_ROOT=/opt/1panel/www/sites/fuyangjia.top/index

# 1. 目录授权(容器内 PHP-FPM = UID 1000)
chown -R 1000:1000 $SITE_ROOT
chmod -R 0755      $SITE_ROOT

# 2. runtime 子目录确保存在
mkdir -p $SITE_ROOT/runtime/session/shopxo \
         $SITE_ROOT/runtime/cache \
         $SITE_ROOT/runtime/log \
         $SITE_ROOT/runtime/temp

# 3. vendor 完整性检查
ls $SITE_ROOT/vendor/topthink/framework/src/think/route/Domain.php \
  && echo "OK Domain.php" || echo "MISSING Domain.php"

# 4. 验证容器内关键目录可写
docker exec shopxo-php82 sh -lc '
  for d in public extend/payment runtime app config; do
    p=/www/sites/fuyangjia.top/index/$d
    test -w "$p" && echo "OK  $p" || echo "NO  $p"
  done
'
```

**问题处理时序速查:**

{% note primary %}
| # | 现象 | 根因 | 修复位置 |
|---|---|---|---|
| 1 | `think\route\Domain not found` | vendor 部署时丢文件 | `vendor/.../route/Domain.php` |
| 2 | `Failed to open stream: sess_xxx` | runtime owner UID 33,容器要 1000 | `chown -R 1000:1000 runtime` |
| 3 | `payment_method_error_tips` | `PaymentData` 一维数组被错当列表过滤 | `PaymentService.php` 删除 array_filter |
| 4 | `dir_no_power_tips [/www/.../public/]` | public/ owner 不是 1000 | 整站 `chown -R 1000:1000` |
| 5 | `dir_no_power_tips [/www/.../extend/payment/]` | 同上,PowerCheck 第二道校验 | 同上 |
| 6 | `requestPayment:fail access denied` | 小程序未备案,微信侧限制 JSAPI | 等管局备案通过 |
{% endnote %}

---

### Navicat 远程连接 MySQL 排查实录

{% note info %}
**环境信息**
- 服务器:`101.35.232.52`(腾讯云 Debian 13)
- 目标:本地 Navicat 连接服务器上的 MySQL
{% endnote %}

#### 问题:Navicat 连接服务器 MySQL 完全失败

**遇到的问题**

{% note danger %}
Navicat 连接失败,完全没头绪,无法判断是端口不对、防火墙拦截、还是账号权限问题。
{% endnote %}

**为什么会出现**

{% note default %}
服务器上的 MySQL 跑在 Docker 容器中,通过 `docker-proxy` 绑定到 `127.0.0.1:3306`,**只对本机开放,不对公网监听**。1Panel 出于安全考虑,把端口映射配置成 `127.0.0.1:3306:3306`,这是非常合理的安全默认值 —— 数据库不应该直接暴露在公网。
{% endnote %}

**知识点盲点**

1. **端口探测是排查第一步** — `Test-NetConnection` / `telnet` 能秒级定位「网络问题还是服务问题」,不要盲目改配置。
2. **`ss -tlnp` / `netstat -tlnp` 是核心诊断命令** — 一次看到所有监听端口、监听 IP、对应进程,MySQL 真实端口和绑定地址一目了然。
3. **看进程名比看端口号更可靠** — 这次差点把 `13757`(1Panel)误认为 MySQL 端口,通过进程名 `1panel-core` 立刻识破。
4. **Docker 监听地址的三种含义**:

| 监听地址 | 含义 | 外部能否连接 |
|---------|------|-------------|
| `127.0.0.1:3306` | 只监听宿主机本地回环 | ❌ 不能 |
| `0.0.0.0:3306` | 监听宿主机所有网卡(含公网 IP) | ✅ 能(若防火墙也放行) |
| `192.168.x.x:3306` | 只监听内网网卡 | ⚠️ 仅内网可连 |

5. **完整连接链路上的多重关卡**:即使把 Docker 改成 `0.0.0.0:3306`,外部要连上 MySQL 还得过以下所有关卡:

```
Navicat 客户端
    ↓ ① 腾讯云安全组(入站规则)
    ↓ ② 服务器防火墙(iptables / ufw / firewalld)
    ↓ ③ Docker 端口映射(127.0.0.1 还是 0.0.0.0)
    ↓ ④ MySQL 用户授权(user 表的 host 字段)
    ↓ ⑤ MySQL 密码验证
MySQL 服务
```

任意一关失败都会「连不上」,这就是为什么直接暴露公网连接 MySQL **既不安全、调试又麻烦**。

**如何解决**

##### Step 1:本地端口连通性测试

```powershell
Test-NetConnection -ComputerName 101.35.232.52 -Port 3306  # ❌ 不通
Test-NetConnection -ComputerName 101.35.232.52 -Port 22     # ✅ 通
```

→ SSH 可用,通过 SSH 进入服务器继续排查。

##### Step 2:SSH 登录服务器,看 MySQL 真实监听情况

```bash
ss -tlnp
# LISTEN 127.0.0.1:3306 docker-proxy ← MySQL 在 Docker,只监听本机
```

##### Step 3:对比方案,选 SSH 隧道

| 方案 | 优点 | 缺点 | 安全性 | 评价 |
|------|------|------|--------|------|
| 用 1Panel 面板 Web 操作 | 简单,一键备份 | 面板暴露公网有风险 | ⚠️ | ⭐⭐⭐ |
| **Navicat SSH 隧道** | **零配置改动,加密传输** | 每次要 SSH 认证 | ✅ 高 | ⭐⭐⭐⭐⭐ **采用** |
| 改 Docker 绑定 0.0.0.0 | 直连方便 | MySQL 暴露公网,易被爆破 | ❌ 低 | 不推荐 |

**SSH 隧道原理:**

```
┌─────────────┐         ┌─────────────┐         ┌──────────────┐
│  Navicat    │         │  服务器      │         │  Docker 中   │
│  (本机)     │         │  SSH 服务   │         │  MySQL       │
│ 数据 → 加密 ──── 22端口 ────→ 解密 ──── 3306 ────→ 数据库      │
└─────────────┘         └─────────────┘         └──────────────┘
       │                       │
       └─── SSH 加密通道 ──────┘
```

##### Step 4:Navicat 配置

「常规」标签页(填服务器内 MySQL 信息):

| 项 | 值 |
|----|----|
| 主机 | `127.0.0.1` |
| 端口 | `3306` |
| 用户名 | 数据库账号(如 root) |
| 密码 | 对应密码 |

{% note warning %}
⚠️ 这里的 `127.0.0.1` 是**服务器视角下的本机**,不是你客户端本机。
{% endnote %}

「SSH」标签页(勾选「使用 SSH 隧道」):

| 项 | 值 |
|----|----|
| 主机 | `101.35.232.52` |
| 端口 | `22` |
| 用户名 | `root` |
| 验证方法 | 密码 或 公钥 |

✅ **连接成功。**

**经验总结**

{% note primary %}
1. 生产数据库绝不应直接暴露公网端口,推荐 SSH 隧道或 VPN 方案。
2. SSH 隧道不仅适用于 MySQL,Redis、ES、Kafka、内网 Web 服务都可以这么连。
3. 安全组和服务器内部 iptables/uFW 是两层独立防火墙,**两层都要放行**。
{% endnote %}

#### 附录:常用诊断命令速查

##### 本地(Windows)

```powershell
# 测试 TCP 端口连通性
Test-NetConnection -ComputerName IP -Port 端口

# Telnet 测试
telnet IP 端口
```

##### 服务器(Linux)

```bash
# 查看监听端口(推荐)
ss -tlnp

# 查看监听端口(老命令)
netstat -tlnp

# 查看防火墙规则
sudo iptables -L -n
sudo ufw status
sudo firewall-cmd --list-all

# MySQL 配置位置
cat /etc/my.cnf
cat /etc/mysql/my.cnf
cat /etc/mysql/mariadb.conf.d/50-server.cnf

# Docker 容器端口映射
docker ps --format "table {{.Names}}\t{{.Ports}}"

# MySQL 用户授权
mysql -uroot -p
> SELECT user, host FROM mysql.user;
> SHOW VARIABLES LIKE 'bind_address';
> SHOW VARIABLES LIKE 'port';
```

##### 腾讯云安全组(必须单独配置)

{% note warning %}
安全组是云厂商层面的防火墙,**独立于服务器内部的 iptables/uFW,两层都要放行才行**。
{% endnote %}

操作路径:腾讯云控制台 → 云服务器 → 实例 → 安全组 → 入站规则 → 添加规则

---

### 首页「共创专享」楼层商品顺序调整

#### 问题:商品顺序与设计稿不一致,且 `sort_level` 改了不生效

**遇到的问题**

{% note danger %}
需要把首页「共创专享」楼层内 3 个商品的第 1 个(共创专享)与第 3 个(家庭健康套餐)位置互换。

| 修改前                       | 修改后                       |
| ---------------------------- | ---------------------------- |
| ① 共创专享(id=3)            | ① 家庭健康套餐(id=1)        |
| ② 熔融盐草本漱口水(id=2)     | ② 熔融盐草本漱口水(id=2)     |
| ③ 家庭健康套餐(id=1)         | ③ 共创专享(id=3)             |

直觉做法是去后台改 `sort_level`,但**改了不生效**。
{% endnote %}

**为什么会出现**

{% note default %}
前端 `pages/index/index.vue` 仅渲染后端返回的 `data_list[*].goods`,**顺序完全由后端决定**。后端排序逻辑在 `app/service/GoodsService.php` 的 `HomeFloorList` 方法:

- 排序字段由后台配置 `home_index_floor_goods_order_by_type` 决定(当前是「最新」,即 `g.id DESC`),**不读 `sort_level`**。
- 商品表 `sxo_goods` 中三个商品 id=1/2/3,按 `id DESC` 排出来就是 `[3, 2, 1]`,正好是修改前的顺序。
{% endnote %}

**知识点盲点**
- **「前端只渲染」 ≠ 「前端能控制顺序」**:小程序前端的列表渲染顺序 = 后端给什么顺序就显示什么顺序,改前端没有任何意义。
- **后台「排序字段」配置决定 SQL order by**:看到 `order by type` 这种配置项,要先去代码里看它实际映射到哪个字段,不要凭字段名猜。
- **`sort_level` 是商品级配置,但只有当 order by 选了它时才生效**:很多 CMS / 电商系统都有这种「字段存在但默认不启用」的坑。
- **改全局配置会牵一发动全身**:改后台 `rule` 会同时反转其他 5 个楼层,**最小爆炸半径**的做法是在 PHP 层加定向特判。

**如何解决**

**唯一改动点**:`app/service/GoodsService.php` 的 `HomeFloorList` 方法内,第二次循环给 `$cv['goods']` 赋值之后(原文件 L247 后):

```php
$cv['goods'] = $temp;

// 共创专享楼层(id=1):反转默认排序,使「家庭健康套餐」展示在「共创专享」前面
if(($cv['id'] ?? 0) == 1 && count($cv['goods']) >= 3)
{
    $cv['goods'] = array_values(array_reverse($cv['goods']));
}
```

**说明:**
- `$cv['id'] == 1` — 只对「共创专享」楼层生效,其他楼层不受影响。
- `count($cv['goods']) >= 3` — 守卫条件,商品数少于 3 时不处理(避免未来商品下架后出现意外)。
- `array_reverse` + `array_values` — 反转顺序并重建索引。

**缓存与生效**

{% note default %}
`HomeFloorList` 内部带 180 秒缓存(`MyCache($key, $data, 180)`),`Index` 接口层还有一层缓存。改完代码部署后,最长 3 分钟内自动生效;若需要立即生效,可在 1Panel 后台清理 ShopXO 缓存或重启 PHP 容器。
{% endnote %}

**回滚**

{% note default %}
删除上述 5 行新增代码即可恢复原状。
{% endnote %}

- 使用外接显示屏后桌面软件窗口跑到屏幕外无法拉回：
  - win+方向键即可将窗口拉回
  - 打开设置-显示设置，改变现有分辨率为一个较小的分辨率，点击应用。这样所有移到外面的窗口就回来了。之后再设置为原来的分辨率就好。

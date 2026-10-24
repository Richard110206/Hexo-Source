---
title: Wechat miniprogram
date: 2026-03-27 17:05:55
tags:
  - Wechat
  - Miniprogram
archive: true
categories:
  - Tutorial
---

微信小程序实际上和网页差不了太多，会前端三件套HTML、CSS、Javascript基本上小程序就可以写个七七八八了，会Vue就更好了，我们写小程序主要使用的是两个软件：[HBuilder X](https://dcloud.io/hbuilderx.html) 和 [微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)，前者是相当于小程序编辑器，后者相当于是小程序运行的模拟器。

之前一直使用 claude code 辅助开发，对代码结果并不很理解，后来要在 windows 和 mac 上切换开发才成功慢慢明白，小程序的文件夹一般是这样组织的：
```bash
.
├── App.vue
├── components
│   └── custom-tabbar
│       └── custom-tabbar.vue
├── index.html
├── main.js
├── manifest.json
├── pages
│   ├── about
│   │   └── about.vue
│   └── ai
│       └── ai.vue
├── pages.json
├── project.config.json
├── project.private.config.json
├── static
├── store
├── uni.promisify.adaptor.js
├── uni.scss
├── unpackage
│   └── dist
│       └── dev
│           └── mp-weixin
└── utils
```
- `Pages`页面中，每个文件夹 = 一个独立页面，页面必须在 `pages.json` 里注册才能访问

当我们在HBuilder X 中将代码编写完成后，点击上面的`运行`:arrow_right:`运行到小程序模拟器`:arrow_right:`微信开发者工具`，后面应该会自动跳转到微信开发者工具并打开。如果在 mac 上可能需要手动配置一下，但是注意我们在微信开发者工具中进入的文件夹不是我们编写的`uni-app` 源码目录，而是编译后生成的`unpackage/dist/dev/mp-weixin`，因此我们后续只需修改「源代码」，不要碰 `unpackage`，如果我们修改`unpackage/` 里的任何文件，后面重新编译生成后也会被重新覆盖而无效！当我们改完代码后`保存`:arrow_right: `自动编译` :arrow_right: `自动刷新小程序`，不用手动刷新运行！

## 小程序订单推送方案（商家端通知）

### 背景

客户在小程序下单并支付成功后，商家需要第一时间知道「有新订单要发货」。这个需求看起来很简单其实坑不少——因为商家（接收方）和客户（付款方）不是同一个人，不能用客户授权的小程序订阅消息去通知商家，所以推送通道得**另起炉灶**。

### 企业微信群机器人 Webhook

免费、零门槛、稳定，5 分钟就能接入。

#### 原理

整个机制的核心其实就是**一个 HTTP POST 请求**：

```
客户支付成功
   ↓
后端在「支付成功」的钩子里构造消息文本
   ↓
HTTP POST  →  企业微信群机器人 Webhook URL
   ↓
商家企业微信群里实时弹出推送
```

{% note default %}
Webhook 本质上就是企业微信给每个群机器人分配的一个 URL（带一个 key 参数）。任何程序只要向这个 URL 发一个 JSON 格式的 POST 请求，请求体里 `text.content` 字段的内容就会被群机器人原样发到群里。**和发邮件、调任意 REST API 没有任何区别**，所以用什么后端语言都能实现。
{% endnote %}

#### 配置步骤

1. **企业微信建群**（≥2 人），群设置 :arrow_right: 群机器人 :arrow_right: 添加机器人 :arrow_right: 复制 Webhook URL，形如：
   ```
   https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxxxxxxx-xxxx-xxxx
   ```
2. **Webhook URL 放环境变量**（不要硬编码进代码、不要提交到 git）
3. **在支付成功的回调里发一次 HTTP POST** 就完事了

{% note warning %}
Webhook URL 等同于密钥——一旦泄露，任何人都能用它往你群里发垃圾消息。务必放服务器环境变量里，权限收紧，也不要打印到日志。
{% endnote %}

#### Python 示例代码

项目后端本身是 PHP 写的，但我不熟 PHP，下面用 Python 演示原理（PHP 逻辑完全一样，把 `requests.post` 换成 `curl_exec` / `file_get_contents` 配 stream context 即可）：

```python
import os
import requests

WEBHOOK_URL = os.getenv("MERCHANT_NOTIFY_WEBHOOK")

def push_order_notify(order):
    """订单支付成功后推送到企业微信群"""
    content = f"""[新订单待发货]
订单号：{order['id']}
订单金额：￥{order['total']:.2f}
实付金额：￥{order['paid']:.2f}
商品数量：{len(order['items'])}
商品：{'、'.join(i['name'] for i in order['items'])}
收件人：{order['receiver']}
联系电话：{order['phone']}
收货地址：{order['address']}
支付时间：{order['paid_at']}
后台处理：https://example.com/admin"""

    resp = requests.post(
        WEBHOOK_URL,
        json={
            "msgtype": "text",
            "text": {"content": content},
        },
        timeout=5,
    )
    # 企业微信返回 {"errcode":0,"errmsg":"ok"} 才算成功
    if resp.json().get("errcode") != 0:
        print(f"[notify fail] {resp.text}")
```

调用点就是「支付成功」的回调：

```python
def on_pay_success(order_ids):
    orders = db.query_orders(order_ids)
    for order in orders:
        push_order_notify(order)
```

#### 进阶：Markdown 格式

群机器人除了 `text` 纯文本，还支持 `markdown`，可以加粗、用颜色标签：

```python
payload = {
    "msgtype": "markdown",
    "markdown": {
        "content": (
            f"**新订单** <font color=\"info\">待发货</font>\n"
            f"> 订单号：{order['id']}\n"
            f"> 实付：**￥{order['paid']:.2f}**"
        )
    }
}
```

#### 排查方法

{% note info %}
支付成功了群里却没收到消息，按这个顺序查：

1. **环境变量是否真的读到了**：`echo $MERCHANT_NOTIFY_WEBHOOK` 看一下值对不对
2. **直接 curl 测 webhook 本身**：
   ```bash
   curl -X POST 'https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxx' \
     -H 'Content-Type: application/json' \
     -d '{"msgtype":"text","text":{"content":"测试消息"}}'
   ```
   返回 `{"errcode":0,"errmsg":"ok"}` 就说明 webhook 没问题，问题在后端代码
3. **在调用 webhook 之前加一行日志**，确认支付成功的钩子确实被触发了
4. **网络问题**：服务器要能访问 `qyapi.weixin.qq.com`，国内服务器一般没事
{% endnote %}

### 其他方案总结

- **微信服务号订阅通知**：要在下单/发货/退款多个节点都推送、希望消息更"显眼"（公众号红点）时用。需要单独的服务号，开发量稍大。
- **钉钉 / 飞书群机器人**：和企业微信群机器人原理完全一样，只是把 URL 换一下，商家公司本来就用钉钉/飞书的话更合适。
- **邮件通知**：作为兜底留底用，实时性差但零成本，适合给财务/运营抄送一份。
- **短信通知**：100% 触达但每条 4–5 分钱，单量很少或者大额订单单独兜底时才划算。
- **自建 WebSocket**：开发量大、商家必须开着网页才能收，除非要做「商家接单工作台」否则没必要。

### 总结

{% note primary %}
「小程序下单 :arrow_right: 商家收通知」这个场景，**企业微信群机器人 Webhook 是最优解**——免费、稳定、5 分钟接入，本质就是一个 HTTP POST。等后续要在多个业务节点（发货、退款、客服消息…）都推送时，再升级到服务号订阅通知也不迟，没必要一上来就过度设计。
{% endnote %}

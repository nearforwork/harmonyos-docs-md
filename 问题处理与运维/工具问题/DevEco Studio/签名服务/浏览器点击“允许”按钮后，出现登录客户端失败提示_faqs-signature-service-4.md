# 浏览器点击"允许"按钮后，出现登录客户端失败提示

**问题现象**

使用实名认证的华为账号登录后，点击"允许"按钮进行授权。如果浏览器提示"登录HUAWEI DevEco Studio客户端失败"，请检查网络连接或重新尝试登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/ebV6HF7NQzOLeOS7zEreUw/zh-cn_image_0000002624478732.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=54619DCCE622D27BC88FE3DA168995D4E0C2F98ACF3F70D6B82A26C3EDB62C80 "点击放大")

**解决措施**

该问题由DevEco Studio的HTTP代理问题引起。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/kU_CkVEbSLOHWeyuU02AaQ/zh-cn_image_0000002654798093.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=12A3A58EB7CF2DC5A43CD46F7A5186BCE0F317A31298FEC5E3D2E4B7AB317CBD "点击放大")

1. 检查HTTP Proxy设置。

   * 如果网络无需代理即可访问Internet，设置代理会影响模拟器的登录授权。请检查并确保HTTP Proxy设置为"No proxy"。
   * 如果您的网络需要代理访问Internet，未设置代理会影响模拟器的登录授权，请检查并将HTTP Proxy设置为"Manual proxy configuration"，设置方法可参考[配置Proxy代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section10369436568)。

2. 在DevEco Studio界面，点击**Cancel**按钮，重新登录授权。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/EhJojmJLRg-sbK9XlCujLQ/zh-cn_image_0000002624638642.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=752F012644EB4F7E93795B0F5A92437FD0C40670D86CD80B0F6DA8E13A13E96F)


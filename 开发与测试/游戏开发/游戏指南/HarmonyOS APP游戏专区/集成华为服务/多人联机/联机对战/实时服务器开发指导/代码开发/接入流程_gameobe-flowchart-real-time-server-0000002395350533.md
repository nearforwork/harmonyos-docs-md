# 接入流程

联机对战实时服务器与客户端的交互主要是以"发消息-监听消息"的方式进行，您需要在实时服务器上实现您自定义的业务逻辑，然后将相关代码托管到实时服务器。当客户端SDK发起相关操作时，联机对战服务器会广播到实时服务器，并可在相关监听中执行您的拓展逻辑（如游戏仲裁、存储数据至缓存中），建议您在实现拓展逻辑的同时进行相应的异常捕获。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/GE9BI1KhTvSSIK-yJi9G5g/zh-cn_image_0000002395350833.png?HW-CC-KV=V1&HW-CC-Date=20261112T012633Z&HW-CC-Expire=31536000000&HW-CC-Sign=E487995CA48E99A57C4F276F804B48109597939EFE76A39A921369B86A68B116)


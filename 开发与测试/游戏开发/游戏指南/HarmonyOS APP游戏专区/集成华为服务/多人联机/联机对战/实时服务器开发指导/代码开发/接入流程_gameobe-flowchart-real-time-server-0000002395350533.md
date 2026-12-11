# 接入流程

联机对战实时服务器与客户端的交互主要是以"发消息-监听消息"的方式进行，您需要在实时服务器上实现您自定义的业务逻辑，然后将相关代码托管到实时服务器。当客户端SDK发起相关操作时，联机对战服务器会广播到实时服务器，并可在相关监听中执行您的拓展逻辑（如游戏仲裁、存储数据至缓存中），建议您在实现拓展逻辑的同时进行相应的异常捕获。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/GE9BI1KhTvSSIK-yJi9G5g/zh-cn_image_0000002395350833.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=50B6F8C55F6045B4C11E7DE0B8FFB4AC19B77690883CACE42D9C410D99BDAA71)


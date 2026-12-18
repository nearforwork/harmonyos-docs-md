# DevEco如何配置不响应raise捕获到的assert信号

在DevEco Studio RUN/Debug Configurations中的Edit Configurations > Debugger > LLDB Post Attach Commands，添加配置：process handle -p false -s false -n false signal。其中，signal为assert发送的信号。详细步骤如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/6MbzHc5NSJ6t1wNpYgkhpA/zh-cn_image_0000002654838123.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B054D226FAFEF63ACFDF4785C0DE566951ED1954CD3AB54020D1B598310E37F3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/F8TSXNe9T2G3ygkmP_bZTg/zh-cn_image_0000002624478804.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC779E704BC52DD1951F03B9682BC94EE162508C29F5429EC0B0C9F067A8B9AB "点击放大")


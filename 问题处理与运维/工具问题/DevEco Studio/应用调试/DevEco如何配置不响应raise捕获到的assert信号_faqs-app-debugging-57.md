# DevEco如何配置不响应raise捕获到的assert信号

在DevEco Studio RUN/Debug Configurations中的Edit Configurations > Debugger > LLDB Post Attach Commands，添加配置：process handle -p false -s false -n false signal。其中，signal为assert发送的信号。详细步骤如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/6MbzHc5NSJ6t1wNpYgkhpA/zh-cn_image_0000002654838123.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A663BF401A35314D62F1EC89CA58FB606EAE0C53B8939512E02272F9B0DBB16)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/F8TSXNe9T2G3ygkmP_bZTg/zh-cn_image_0000002624478804.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B75490F058702CFA93E7FBBD1DD827E730E1E33242F94941737CEEC27F0AA6A "点击放大")


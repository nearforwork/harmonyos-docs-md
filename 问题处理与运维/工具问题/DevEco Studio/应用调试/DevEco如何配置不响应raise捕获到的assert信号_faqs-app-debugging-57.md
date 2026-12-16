# DevEco如何配置不响应raise捕获到的assert信号

在DevEco Studio RUN/Debug Configurations中的Edit Configurations > Debugger > LLDB Post Attach Commands，添加配置：process handle -p false -s false -n false signal。其中，signal为assert发送的信号。详细步骤如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/6MbzHc5NSJ6t1wNpYgkhpA/zh-cn_image_0000002654838123.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C825F5C488AB11B5DB97F3DDF704B2BA6B4DFCAFFFBBD55E658F7F05AB95C65)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/F8TSXNe9T2G3ygkmP_bZTg/zh-cn_image_0000002624478804.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=051E5B1F0588466F422717C3D636746E8064DB0E53CCA51DF5FE34A2122F6934 "点击放大")


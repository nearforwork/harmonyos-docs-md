# DevEco如何配置不响应raise捕获到的assert信号

在DevEco Studio RUN/Debug Configurations中的Edit Configurations > Debugger > LLDB Post Attach Commands，添加配置：process handle -p false -s false -n false signal。其中，signal为assert发送的信号。详细步骤如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/6MbzHc5NSJ6t1wNpYgkhpA/zh-cn_image_0000002654838123.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D011A3A4755EDCFBDD5EE8B4FE19FE7AC9341618732B91FF19E2F83D2A71AAB)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/F8TSXNe9T2G3ygkmP_bZTg/zh-cn_image_0000002624478804.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D54145181118588858E144950969A5BD1A3E0633F3D9A7D1980339602D66B5E "点击放大")


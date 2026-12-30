# 如何保证代码修改后每次Run之后Preferences存储的用户信息不会被清除

如果需要在运行后保留存储在Preferences中的用户信息，可以在DevEco Studio中进行如下设置：点击"Run"->"Edit Configurations..."，进入"Debug Configurations"->"General"->"Installation Options"，勾选"Keep Application Data"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/8ZSgYmhXRg6MASZzTdzDGQ/zh-cn_image_0000002654798171.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E2FFCB963B246BE14312E7941A3AD2AE4612AF964527FBD990CC2935856065A)


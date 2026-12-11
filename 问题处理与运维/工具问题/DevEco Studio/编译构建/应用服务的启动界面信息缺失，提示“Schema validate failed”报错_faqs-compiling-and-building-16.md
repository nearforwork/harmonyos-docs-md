# 应用/服务的启动界面信息缺失，提示"Schema validate failed"报错

**问题现象**

在工程同步或编译构建时，出现"Schema validate failed"的错误提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/AoxDriVkRg-9VVoYWIuxEA/zh-cn_image_0000002654837795.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F666FA24936C9F05085C6715DBF7D0635E25E11358788C8DF896AA362B469AA)

**解决措施**

在开发应用/服务时，创建工程后，默认设置了启动界面信息。如果开发者误删其中某个字段，将导致报错。下面以重新设置启动界面信息为例，为提高冷启动性能，可以通过以下方式设置启动界面的图标和背景颜色。

1. 在模块的**resources > base > element** 目录下，右键点击并选择**New > Element Resource File**来创建资源文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/BHl-EnW1Q-ubLntW2m3gdA/zh-cn_image_0000002624478484.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=6616BA10E8EB0C605DCB1973F5CFAF8DB2091FD6D806A49D355BDDDC047AC553)

2. 在弹出的对话框中，开发者可以自定义"File name"，例如 color；"Root element"请选择 **color**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/qML8wroZRcqMyl9jhbofug/zh-cn_image_0000002654797845.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CDF05FF08B405F698CBCCBA272AB7F7A8011B55569032D6688A391444847199)

   创建完成后，color.json文件如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Nlu2p0RUR8-2TQE96wKgkQ/zh-cn_image_0000002624638390.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=335CBA0410167394B4CA163B43B6FEE5E6539C820D633360CF4BD5144B8D5358)

3. 将[2](#zh-cn_topic_0000001233028585_li124901748185712)创建的color.json文件拷贝至模块的**ohosTest > resources > base > element**目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/_zU0Sn8gTCaBKGmOpldgvA/zh-cn_image_0000002654837797.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A0D521958583B7ABB39E2A7C4FEAE236D3081E757F09C32A476C65E9E2EAA55)

4. 在模块的**src > main > module.json5** 文件的abilities数组中，添加startWindowIcon和startWindowBackground字段。若缺少任一字段，将出现ERROR: Schema validate failed报错。startWindowIcon字段索引模块下**resources > base > media** 中的图标资源，startWindowBackground字段索引**resources > base > element > color.json**中的颜色。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/dlVlcoQkTia7YT8XDzKavQ/zh-cn_image_0000002624478486.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9441F37AC9D7A43B3A569554D4BF64B5779A80E19B26BFD20238CBC15513022)

5. 在**src > ohosTest > module.json5** 文件的abilities数组中，添加startWindowIcon和startWindowBackground字段。其中，startWindowIcon字段引用模块ohosTest下 **resources > base > media** 中的图标资源，startWindowBackground字段引用 **resources > base > element > color.json**中的颜色。


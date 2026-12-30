# 调试过程中无法添加断点

**问题现象**

调试过程中无法添加断点，提示"Can't set breakpoint to remote debug server"，如图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/YzXvO8xhQZSM7IGDb8AMlA/zh-cn_image_0000002654798139.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EC2A67946506F34F31FBC9204EB96676F9CDF0705CE793FB7520DC83D59CB50)

**解决措施**

请使用以下方法排查原因：

1. 检查是否存在xx.map文件。如果不存在，则需重新编译构建生成map文件，然后进行断点调试。

   * 对于stage模型工程，需检查sourceMaps.map文件是否存在。该文件由编译构建生成，位于模块的"entry\build\default\intermediates\loader_out\default"目录下，如下图所示：

     **图1**stage模型工程中sourceMaps.map文件目录   
     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/nVgkzRDNSPKp5gyKoGlzGQ/zh-cn_image_0000002624638682.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=61E8B33A781988E9196B03BDB6F25B3D3F94C68309779A6CF9C930303CF15A21)
   * 对于FA模型工程，需检查断点所在文件对应的map文件是否存在。该文件由编译构建生成，位于模块的"entry\build\default\intermediates\loader_out\default"目录下，如下图所示：

     **图2**FA模型工程中map文件目录   
     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/veK_5r9_Raa9vXsOieSaKw/zh-cn_image_0000002654838091.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF98884D7F90F5CBC9813A296577878C46679E3329CA000CC88899A0BD0A0554)


2. 检查代码文件是否已加载。启动调试后，如果断点所在代码文件未加载（已加载的代码文件会显示在下方**Console** 中），则断点将无法添加。程序运行并加载代码文件后，断点即可正常添加。代码文件未加载的原因是未被入口模块直接或间接引入。

   **图3**断点所在代码文件未加载   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/7Hec5dsPTKWn14ug_QkEsg/zh-cn_image_0000002624478774.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E8FBEFE10033C283A6337B65EDDDB392F6BFC70C99217401572480884D73298 "点击放大")
3. 断点添加位置无效。ArkTS不支持在方法的右括号单独所在行添加断点。

   **图4**断点位置无效   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/R0K_iJZMR-GYVnlO1Mf3zg/zh-cn_image_0000002654798141.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DA3C40E418FCBE15A2261B73D4B4E8689C879B7F1BF4BBE7E66693CAA347B38 "点击放大")


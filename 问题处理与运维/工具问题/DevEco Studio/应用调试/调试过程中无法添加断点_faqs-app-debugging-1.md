# 调试过程中无法添加断点

**问题现象**

调试过程中无法添加断点，提示"Can't set breakpoint to remote debug server"，如图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/YzXvO8xhQZSM7IGDb8AMlA/zh-cn_image_0000002654798139.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=808A34FCB1A89DD1FA109C5A310D632BBC6DAEA5D246C1BC8EE652213354CF32)

**解决措施**

请使用以下方法排查原因：

1. 检查是否存在xx.map文件。如果不存在，则需重新编译构建生成map文件，然后进行断点调试。

   * 对于stage模型工程，需检查sourceMaps.map文件是否存在。该文件由编译构建生成，位于模块的"entry\build\default\intermediates\loader_out\default"目录下，如下图所示：

     **图1**stage模型工程中sourceMaps.map文件目录   
     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/nVgkzRDNSPKp5gyKoGlzGQ/zh-cn_image_0000002624638682.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8405D6813909780108D588A9F5860D6931C08FB868D29FA57CAC6D7E92BFE8C)
   * 对于FA模型工程，需检查断点所在文件对应的map文件是否存在。该文件由编译构建生成，位于模块的"entry\build\default\intermediates\loader_out\default"目录下，如下图所示：

     **图2**FA模型工程中map文件目录   
     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/veK_5r9_Raa9vXsOieSaKw/zh-cn_image_0000002654838091.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA01DD2A15D37690E2A5A728866FA54BCDB3EB4DAC8435BAC4388699DCC6A5F0)


2. 检查代码文件是否已加载。启动调试后，如果断点所在代码文件未加载（已加载的代码文件会显示在下方**Console** 中），则断点将无法添加。程序运行并加载代码文件后，断点即可正常添加。代码文件未加载的原因是未被入口模块直接或间接引入。

   **图3**断点所在代码文件未加载   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/7Hec5dsPTKWn14ug_QkEsg/zh-cn_image_0000002624478774.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EF0147C696FE7C471DABEA3837C2383AB56C1CA7F8BD2EF6294090C8ACC2B66 "点击放大")
3. 断点添加位置无效。ArkTS不支持在方法的右括号单独所在行添加断点。

   **图4**断点位置无效   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/R0K_iJZMR-GYVnlO1Mf3zg/zh-cn_image_0000002654798141.png?HW-CC-KV=V1&HW-CC-Date=20261218T061636Z&HW-CC-Expire=31536000000&HW-CC-Sign=D71A952FE08A00ABEB86BCC0223F7367B6E263439ACBD107233C80B1AF80FF84 "点击放大")


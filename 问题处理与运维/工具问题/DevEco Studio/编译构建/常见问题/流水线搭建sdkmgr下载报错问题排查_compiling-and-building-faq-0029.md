# 流水线搭建sdkmgr下载报错问题排查

**Q：如何解决搭建流水线时commandline-tools-linux中sdkmgr下载开发包报错？**

**A**：使用 commandline-tools 工具在 Linux 上时，如果提示Failed to request URL https://devecostudio-dre.op.hicloud.com/sdkmanager/v5/hos/getSdkList，请检查网络连接是否正常，确保可以访问该 URL。如果网络无问题，尝试更新 commandline-tools到最新版本。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/2H6UpXzKT7qUtm2LKjWrHA/zh-cn_image_0000002772920648.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D84C6F2E0DCD98297B4A4348DC56713C6EA5F10B932F479088D1EF88D98670B "点击放大")

该问题通常是因为Linux的国家码未设置为中国区所致。

请参考以下方法解决：

1. 进入sdkmgr脚本所在的文件夹：${命令行工具根目录}/sdkmanager/bin。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/XgSWXG3-TjCOM2PXLvUOVQ/zh-cn_image_0000002773080608.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=084362F5F4D64D22B1C60D08B302D0CA593AC60E16B160732A2A390094D9C8EE "点击放大")

2. 打开sdkmgr文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/Ae2Ta7NmSUWHIs0nSzsLJA/zh-cn_image_0000002772920650.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=7973C523C757A68914836DE7D35321E6DFE090836CAE1BB0E6AED25ECE55E631 "点击放大")

3. 在文件的最后一行，-Dfile.encoding=UTF-8 后面添加 -Duser.country=CN。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/nqjcBvqITiGyi9Jn9Zm9KQ/zh-cn_image_0000002772920654.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DF6B9048122BA37B9B76E18BC41A20F5F182E2662E9D330DC8D341AF31184FD "点击放大")

4. 保存修改，再次执行sdkmgr相关命令即可。


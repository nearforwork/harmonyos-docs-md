# 启动和关闭模拟器

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/iyT_6WpSSQWNz1VcZ7ig4g/zh-cn_image_0000002793022068.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=C173CF99B43D54BEBAD6AFE4D8203F8CBA3EBFC2606AD9F9A7DE647995C61CCE)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/jnKtLWJISNClBSmiW9H_Yw/zh-cn_image_0000002821741961.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=10EC8DC89CA561D04AD498B6B6E2E8808CE7F2B47EC132A6A65CB722542318F7)**> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/2eHJGPQ8Q2icpo23SDS4RQ/zh-cn_image_0000002821741971.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3952B8C1B5AA2E107A963288D19AE2ADC5BBDF40E22CBAEFDEB4B996400A991 "单击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/ROpk9STJR6mPh0jdwAPHNw/zh-cn_image_0000002792862060.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED4DCC7BF324232B538C7336B55C2EA7BA99A36E3FC4E2D8E61CE971B6004500)**> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/HECgzAx0QsSsb85XC7NEMA/zh-cn_image_0000002821741993.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=2266E84A27943E978876749DF4FC77FB001CBE87E342EF277A4BC069DDFE633E "单击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/NKatxiFVR-uLwdkbWmif-g/zh-cn_image_0000002793022030.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=116FFD674A1DEB187F8FA20A8A5FFD4783458E619348D1072F14CB87C16A663E)**> Show on Disk** 显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ktqCi85jTHGwzUBo3GWUVQ/zh-cn_image_0000002821822015.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB3E822A7B8F72BA709465776420F77C19332686D859230DB61B49026568C3BD)**> Generate logs** 可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/3XD1DIXER324MTaiS2HUBw/zh-cn_image_0000002821742001.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=380B3563C5E7343D501832796055C782926006F41C2FE6A26EB990D7E4428CB9)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/JMmQKf3YRnepPQfSJ2KVgQ/zh-cn_image_0000002793022048.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD7A7B6FC176AF0149FD6F477FBA90641E2A619C1C0D9D6C8C5B03E20763A8F1)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/2JSQUlwWTaW10eX2YlAw6w/zh-cn_image_0000002792862098.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=6817E28DB3438CEB6CB933E7A6F3D4C25F30C5FF7A2FC05B4A2F5E68242E8AE0 "单击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/eixxJgV6RxWbPigyw0fhtg/zh-cn_image_0000002792862146.png?HW-CC-KV=V1&HW-CC-Date=20261208T063336Z&HW-CC-Expire=31536000000&HW-CC-Sign=305CE343EBEA478814CB96B3866DAE6ADC869E626B7CB8BE0B29CFC9BE0768D0)**> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。


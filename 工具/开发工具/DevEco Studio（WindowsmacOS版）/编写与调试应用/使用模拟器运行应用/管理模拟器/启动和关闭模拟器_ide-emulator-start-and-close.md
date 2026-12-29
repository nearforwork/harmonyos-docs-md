# 启动和关闭模拟器

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/uRw-BRnXQlKTFITliWenGw/zh-cn_image_0000002793022068.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5973993BE4FDB2427B1AF2D17DCD3D7788CA745100C74817507CFB757121E5EF)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/pD46QYAZT9Sncpo7-39yjQ/zh-cn_image_0000002821741961.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B112FF390F7831A560AD01A88D41F43A966729E03969BC964A3F0C7A48AAF692)**> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/gX5lPGA8RwOSmjazotIonA/zh-cn_image_0000002821741971.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=4169C24F1A4F2D123B0A1514E31BA6F9CEA0A512DBE20D9694F663D3ADD0DCF3 "单击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/KPv8SRHfQv-PZo2hY5AYwg/zh-cn_image_0000002792862060.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF936215B4C36312F5CFB7D615AEAE1BCC6EA106E53C040748015A54411200F3)**> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/hwBt2ma0TQSBoc6HchEJkw/zh-cn_image_0000002821741993.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFFBEE6C7EBB23D14502F79DB2567E5A7D4B7750601E968E7B6601237913F2D2 "单击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/y3FEWlwdQ6Ka4BKSjiq__A/zh-cn_image_0000002793022030.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BA2010EA1F1FAC394F35571312226E58274B142E6C56921BAFD3AA30B1AEA06)**> Show on Disk** 显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ifOj2KLTStKlTkjuTb3xFQ/zh-cn_image_0000002821822015.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=72B29423D7A34F9F06933721949CBCE0DCF1AFA86802F6B8483F153F38644F8F)**> Generate logs** 可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/LC2Al3NXS9eoIN3SZoPssg/zh-cn_image_0000002821742001.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5752852E42CB537D854940BBECE85AA0B4A13057989D1823DF43569E8CC0C3E0)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/BO2a-KIZS8SMY1oTBR26rQ/zh-cn_image_0000002793022048.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=42B997D255A631F4B6CEA708336CEC697D9A8F75C777FC1330F4035DA9898BD3)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/rkS-bZhpTtOFuZ59sYF60Q/zh-cn_image_0000002792862098.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=068D4CBD67CB39E828C1BCD50EDDBF38CB80D6263B5DBB1EA5A9751D6F3491CA "单击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/2w8aZ3gXTrqze2EliPgvEQ/zh-cn_image_0000002792862146.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=82EAB41A3D8EC2B4200540774BFE56DC4A360906A250CC536BCC7C2851C9449D)**> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。


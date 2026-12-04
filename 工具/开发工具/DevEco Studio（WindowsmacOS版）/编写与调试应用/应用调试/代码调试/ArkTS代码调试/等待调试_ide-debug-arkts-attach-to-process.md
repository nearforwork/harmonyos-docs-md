# 等待调试

开发者可以通过将某个应用设置为"等待调试模式"，需要调试时拉起应用，即可快速进入调试状态。
> 说明
>
> * 应用设置为"等待调试模式"后，此时如果启动debug调试，将会取消当前的等待调试模式。
> * 设置"等待调试模式"前，需要将应用安装到设备上。

## 操作步骤

1. 在设备选择框中选择调试的设备，并点击**Run > Attach to Process by Name**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/bDIZcuN1QDiEjgT43R7i2w/zh-cn_image_0000002821743883.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD2BFA8830D388E3C887E6E68D2FC0A07D063DC9658327A6D956B3DB9B668647)

2. 选择需要设置为"等待调试模式"的应用（默认为当前工程），选择调试类型，点击**Attach**，即可将该应用设置为"等待调试模式"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/pdWp03ASQka11igoqDImKw/zh-cn_image_0000002821823887.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDB956341A3D19E047B72CA1FFBC54B9AB3B6ABFCDA3A594EF80D2C9CCD5106A)

   此时DevEco Studio底部会显示一个等待进度条，在应用被拉起之前，一直处于等待状态。可通过进度条右侧的取消按钮进行取消。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/zf-zQ-ulSpK74YiA16nwxA/zh-cn_image_0000002792863980.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8365C129CFF3D8AA03EF51056994B605822B53546DDE33C294A6D84708943B8)

3. 拉起设备端应用，此时将会进入调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/oq1ku8tfSRKTP5mQA4k5Eg/zh-cn_image_0000002793023942.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=889EDF23846282EF570122AAEC5D456D28F8C1AC98186A5B9EC337C595CC7740)


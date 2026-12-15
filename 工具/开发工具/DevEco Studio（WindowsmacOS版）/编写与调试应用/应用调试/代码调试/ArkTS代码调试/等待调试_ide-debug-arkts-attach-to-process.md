# 等待调试

开发者可以通过将某个应用设置为"等待调试模式"，需要调试时拉起应用，即可快速进入调试状态。
> 说明
>
> * 应用设置为"等待调试模式"后，此时如果启动debug调试，将会取消当前的等待调试模式。
> * 设置"等待调试模式"前，需要将应用安装到设备上。

## 操作步骤

1. 在设备选择框中选择调试的设备，并点击**Run > Attach to Process by Name**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/U0aCJcXgRj-xYKBov2_X_w/zh-cn_image_0000002821743883.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=61D5C867D590AC1B7CF4971F80E12FB577E699E321221C814EFE08D2A825FE35)

2. 选择需要设置为"等待调试模式"的应用（默认为当前工程），选择调试类型，点击**Attach**，即可将该应用设置为"等待调试模式"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/h5Lp_43kSKezf-Qt-HhE4A/zh-cn_image_0000002821823887.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=01F34C145EB494FFCDF167A5D028B4165D8D61C753703C8ADA8B3CCEC1D9B8CF)

   此时DevEco Studio底部会显示一个等待进度条，在应用被拉起之前，一直处于等待状态。可通过进度条右侧的取消按钮进行取消。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/LIw4nx2FTUS_2Re6gZjWTQ/zh-cn_image_0000002792863980.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1509AEECDC7C90B57ED2ED3F5A612CE2B5C528DCF5B4D11440CAA1E1D88BBA4)

3. 拉起设备端应用，此时将会进入调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/2vOJHnk4Qlq5BmzSMGrVdg/zh-cn_image_0000002793023942.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=7239774818AD697B64CD5CAEC33E463D752B0000D9DAE34B0001D8EDF4421653)


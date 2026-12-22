# 等待调试

开发者可以通过将某个应用设置为"等待调试模式"，需要调试时拉起应用，即可快速进入调试状态。
> 说明
>
> * 应用设置为"等待调试模式"后，此时如果启动debug调试，将会取消当前的等待调试模式。
> * 设置"等待调试模式"前，需要将应用安装到设备上。

## 操作步骤

1. 在设备选择框中选择调试的设备，并点击**Run > Attach to Process by Name**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/5g-VaaBfTX6umOu4XY-9gA/zh-cn_image_0000002838592017.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=756375B0FFEEB078814BEE6BDBD1E3ED13A27F811366636EB024B1966A715818)

2. 选择需要设置为"等待调试模式"的应用（默认为当前工程），选择调试类型，点击**Attach**，即可将该应用设置为"等待调试模式"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/OyrE0AmURoeEGK0cTYpm_g/zh-cn_image_0000002838592019.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=B05BB1D1A21C5C0360E19F345735A53F111C71604FBD900A175EFAFFC9C64CB0)

   此时DevEco Studio底部会显示一个等待进度条，在应用被拉起之前，一直处于等待状态。可通过进度条右侧的取消按钮进行取消。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/o2SuSY9aTS-gLt721zTC9w/zh-cn_image_0000002810592102.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FBB902129B2D725E52F7EE8E5D09A113E92D71C0FA38BEBDA0722973B6E6AB8)

3. 拉起设备端应用，此时将会进入调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/Hbgqm9KoT2Csh1_eXRgxFQ/zh-cn_image_0000002810432106.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFEA304B74A1A9E0D1AC21ECC1FF064E0247A21626FA82C88FC42FC6DE51B84B)


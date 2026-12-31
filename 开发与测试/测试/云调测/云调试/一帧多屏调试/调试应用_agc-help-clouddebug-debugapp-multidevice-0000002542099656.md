# 调试应用

> 说明
>
> 在本场景下，如无特殊说明，"应用"所指代的对象包括HarmonyOS 5及以上应用和元服务。

## 前提条件

* 调试应用前必须先[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-multidevice-0000002578270131)。
* 请准备好已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)的debug或release版本应用包，且应用包大小不可超过4GB。

## 上传应用

1. 设备初始化成功后，系统将自动进入"一帧多屏"控制台页面，点击右上角的"安装应用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/-Sp7H2GwRbu74_QsLnRXdQ/zh-cn_image_0000002748529557.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=950F57B28FB19516939D5B8C1CB84D428640640C51481A2C3CAA52767E666BBC "点击放大")

2. 页面右侧弹出"应用列表"窗口。点击"本地上传"，上传本地待调试的应用包。上传完成后，应用将自动安装。 此外，您也可以在调试前进入"我的信息"页签上传应用，具体操作方法请参见[管理应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-manageapp-multidevice-0000002578350145)。这样，应用列表中将可看到之前已上传的应用，鼠标悬停在应用图框上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Yp9DC7GdRnmgfBDLcshFvA/zh-cn_image_0000002718929690.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1617CFDFE61358193D607F29A7BFCC8806AF62041EE36D063A386B75C0317E01)即可安装应用。

   > 说明
   > * 当前支持上传和安装已配置签名信息的debug和release版本应用包，暂不支持In-house应用。若应用包未配置签名信息，将被系统拦截，无法上传。
   > * 上传应用包时，系统会对包名、版本和SHA256进行重复性校验。允许上传具有相同包名和版本但SHA256不同的应用包。如果待上传应用包的包名、版本和SHA256与已成功上传的应用包完全一致，则无法上传并弹框提示您。
   > * HAP和APP格式的HarmonyOS应用在真机设备上安装完成后均会自动打开，无需您手动操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/1kDOAbEuSpKIJcQslV_m-g/zh-cn_image_0000002719089644.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=712B077118237E33B6A6B903B7A22A3857696532A78DB0C49C3C73F9B6C45A31 "点击放大")
3. 在应用安装过程中或安装完成后，设备顶部会显示提示信息，以便您了解应用的安装状态及结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/GjEMPBgkRIG8N3s1iFqgbA/zh-cn_image_0000002719089664.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D00775012BA0C147C165CF4AD7922D995858134FA3B7233B69F25EEE84457932 "点击放大")

## 调试说明

应用安装完成后，点击应用列表窗口任意位置将其收起，返回"一帧多屏"控制台页面。

在调试界面，蓝色图框框选的设备为系统首次初始化的主机，其余设备为从机。在主机上进行点击、鼠标滑动等远程操作时，其余从机设备会同步联动，您即可直观了解应用在不同设备上的运行和使用情况。如需单独调试某台从机设备，直接在从机设备上操作即可。

调试过程中，如需更换主机，可以点击某一台从机设备名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/WRCuA-n9QFWuDT284Vdy3A/zh-cn_image_0000002748529555.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=96EA2A1BC442220B8ABFF2145FDE786A586F4F18939105E5FBC0EFED4732CC62)将其切换为主机。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/2ChNsKisQFiknDxf1I02mg/zh-cn_image_0000002718929710.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA1D0046AB8F1BDCB35A08747AA26404660BF603AFAC5FE6DE405A83F3BD4151 "点击放大")

如果需要手动安装或删除您上传的其他应用，可点击页面右上角的"安装应用"，在右侧弹出的"应用列表"窗口进行操作：鼠标悬停在应用图框上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/juh9AwUrSNCypjC7I8sp1Q/zh-cn_image_0000002718929712.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E883A4037B1F04D453BE7D2BC39E1116B1A72B0EEB2B4A446F2D1CD8EA5C874)安装应用，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/T7Pplh9FSayYAfmhox8_OA/zh-cn_image_0000002748609625.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C02C786A81F90B02C4D4839DE441659F0EB01F3AFFCB77EE8FBC5FE2306D11B6)删除应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/kKL2GQeYS42ARZp8yIXEYg/zh-cn_image_0000002718929728.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E0D5E16A1FF587C4233B06D6D85EB3B9BD30FE7E143928695D95168FF151034 "点击放大")

**界面按钮说明**

|按钮位置|样式|功能名称|功能介绍||
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-|-|
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/K0izusE3QYeDqi2PbdkhmA/zh-cn_image_0000002718929732.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DD16EE9C8987800D5971D40A9AB7973A4BB94E078B65880EE5C31B6BCD3A469 "点击放大")|截图|对当前设备页面进行截图。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/QIpbZXuRQv2MjoJQVm5MUw/zh-cn_image_0000002748529519.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=303FCFBD2FF7EC612FD67D1FE7DF04146A8FE7A12663A98677EFE921638F96FD)|获取控件树|由于隐私安全的限制，登录界面不会显示屏幕内容。您可以通过点击该按钮启动辅助控件绘制功能，系统将自动绘制与登录相关的控件，以帮助您完成账号登录。详情请参见[使用获取控件树按钮完成登录](#section1851413117162)。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/uqbVG7YITre_H8QoQerV0w/zh-cn_image_0000002718929752.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F61904DABBD2851D38F7713AE9B8E54E1E3204E4CD1F96D6479D35DCAEB51EB4 "点击放大")|双指展开|在某些特殊场景下，例如地图或图片处理类应用，当需要在屏幕上模拟双指展开功能时，请点击此按钮。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/qN41IofBSrOemsHZ03wkcg/zh-cn_image_0000002748609661.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0BC786C66F80BAF4EC30D46B71A6EBC6EC232B15A7F3AD6007173502E20758B "点击放大")|双指捏合|在某些特殊场景下，例如地图或图片处理类应用，当需要在屏幕上模拟双指捏合功能时，请点击此按钮。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/OH--fb0sQ7O_gNm3eKPvVw/zh-cn_image_0000002748529545.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=81EF9E5ADC1F7D21B1C55DDF3B577DCBB05D8218B5FA38ADC23BF610755802EE)|设置该设备为主机|设置当前设备为主机，其余设备则变更为从机。 > 说明 > * 设置主机后，主机作为主控操作设备联动其余从机设备，同时仍可独立操作从机。 > * 一帧多屏模式下，因设备类型、设备型号、系统版本、分辨率及应用界面控件等因素存在差异，部分设备界面可能出现联动失败的情况，属于正常现象。您可以单独操作不同步的设备，以恢复界面联动。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/MsR33D2fTAWVR59Y_XRKvQ/zh-cn_image_0000002748529583.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E554E008B1F94890521422016C334C8D73A08AB62F0551AF17B4EED1912006DE)|切换该设备为主机|将当前从机切换为主机，原主机则变更为从机。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/I1bWW9reSAirp8lk9qRgmA/zh-cn_image_0000002748529537.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FB5F97B5934AC47286DF6EFF740102CED0E6E2877DED47CC8F55AB1F89D8F6C)|切换设备分辨率|根据需要选择设备分辨率，分辨率选项包括：流畅、标清和高清。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/pHNFRg1oTq6ep5Gmn7L1Lw/zh-cn_image_0000002718929694.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=97FA8D8CA7BD5843417C49E2C5962636506CBC052FBB1F4283B9E27525655609)|切换设备展开状态|仅折叠屏手机设备支持，包括展开态和折叠态。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/GfOhw4uPSPeiH_Cf68p_5w/zh-cn_image_0000002748529515.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD6D18F4326E2BDED223061D2CB7DA4C5E81462B8C79ED693C9C9EEC887DEB22)|设备详情|展示当前设备的主机名、系统版本、API Level和分辨率信息。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/ieoKxOKsREWe1aUhzABehg/zh-cn_image_0000002748529547.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DEDCC1429DC68760F649A7930913C0C86F1BC12283E0C297EE6958AE28C9DBA)|释放设备|单独释放该台设备。仅允许释放单台从机设备，如果当前设备为主机，则不允许释放。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/P9D4d851QMedxHXaTfB2rQ/zh-cn_image_0000002748609635.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=218E2728F56BC46361AD32F9DEF4202DCD009950125651112B060C90ACB72AAB)|安装应用|点击后页面右侧弹出"应用列表"窗口，您可以上传、安装或删除应用。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/t_VdeIt3T36DV9g9k6SQsg/zh-cn_image_0000002748609643.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A464C6DB3EC17F246402B98C0C226F8B1FED3AE764660F48CECD7FF8FA5093BE)|调试面板|点击后页面右侧将弹出调试面板窗口，包含以下页签： * 控制参数：可与调试设备进行剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等交互操作。 * 截屏：可查看、下载或删除历史截图。 * Hilog：在线查看和导出设备运行期间的系统日志、应用日志，以便定位问题。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/gtF93tWeRIeeFoLPT42Qfg/zh-cn_image_0000002748529539.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=46EF89D8E8ABBC5013F639E6B43D94DF989306D6F80ED6CE701F0B09DB61B2C7)|锁屏|锁定设备界面，使设备立即进入黑屏状态或是从黑屏状态唤醒。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/mV1HOaduT-ukhaHIk0utPA/zh-cn_image_0000002719089690.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B5AF248FF67D59E27C6D5ED2ED3EC1FBD59EBB51BF83C8F86B61454901FBFE5)|返回主页|使设备从当前操作界面返回主页。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/d_9y7ugzQQ6k_epHiGMI5A/zh-cn_image_0000002719089678.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA7901D0C98E54848BC4EB0174E33DF3810A080457B7647E17B2607458B99082)|菜单|进入最近打开的应用列表。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/mI2VZNUAQ82MtKCE7Khkfg/zh-cn_image_0000002719089684.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E32D53FC2B0805E7903155EFB430F2AF0A47A686AC9725BBC15417E9C934A0D)|返回|返回上级界面。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C5F65DFC7D3F8FF75912F95C6B3D3334553148319BFDE2EB4431969E335D3EF)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/34mH4FT5QxGR4cdlsajx1g/zh-cn_image_0000002718929692.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB7F6C021E927FF0E7F9C6E174E20012F3DCCF5820A7B930991332D2C7C0B4A6)|安装|手动安装已上传的HAP/APP应用。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C5F65DFC7D3F8FF75912F95C6B3D3334553148319BFDE2EB4431969E335D3EF)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/F39kblDRQPC49AOc_Om0rQ/zh-cn_image_0000002748529585.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=02CCFE0305EB02799938183F5AEBEF1418CA2F7C149B5B86EE6A2EFF3B3BE211)|删除|删除已上传的应用文件。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C5F65DFC7D3F8FF75912F95C6B3D3334553148319BFDE2EB4431969E335D3EF)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/EceraqdUT1-LHNiSWdvWfw/zh-cn_image_0000002764986965.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF44A32185936FA655748E8B408C9D1D25AE68D3E2BE56E7F655A1535973A7F3)|更多|显示已上传应用的基本信息，包括文件大小、上传时间和API Level信息。||

## 使用获取控件树按钮完成登录

在应用调试过程中，由于隐私安全的限制，当系统检测到进入登录界面时，会显示黑屏以避免展示屏幕内容。您可以按照以下步骤完成登录：

1. 当进入登录界面出现黑屏时，调试界面会弹出提示框，请点击"启动"。若未自动弹出提示框，是由于不同设备存在差异所致，请点击左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/LnpRIhnaTBiMX75F8XbDOA/zh-cn_image_0000002719089688.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E6B0BC318296BDC4469F70DE9CFEA81DA7641F618D9FDB2D444FCA6569DB8BA)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/HXD7IuhhQMO7DHYQPFu1AA/zh-cn_image_0000002748529531.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=96E739265FCBA0786D06BBD44FDEF985C7FD8C59A21A94FF7D9F3704F1ABEC1B "点击放大")
2. 系统将启动辅助控件绘制功能，设备界面会绘制出账号、密码/验证码等控件，展示效果类似如下图。此时，您可以输入账号相关信息进行登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/OrAAXgLETmmWSb2arZFtJA/zh-cn_image_0000002748609639.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=77D72B06B3D33C3FB38AB792A2444DB846D15DAAA7470869E1A33BFA388316B7 "点击放大")

3. 登录成功后，设备调试界面会自动完成刷新，界面显示将恢复正常。此时点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/10r2-Wm2RL-h7d-V7TyKeA/zh-cn_image_0000002748609597.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1F7FCB04C95C99BD3BC7A8E00856A1D51C9AA3A0D9462952B584C64EB17EF75)按钮可以去除设备界面的绘制控件。

## 使用调试面板调试

当前调试面板窗口包含以下页签：

* [控制参数](#section3837959183319)：可与调试设备进行剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等交互操作。
* [截屏](#section1520653317105)：可查看、下载或删除历史截图。
* [Hilog](#section1590075862118)：在线查看和导出设备运行期间的系统日志、应用日志，以便定位问题。

### 控制参数

1. 在调试页面中，点击页面右上角的"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/f6AyZSttSNuL68Hf5lI-dQ/zh-cn_image_0000002748529535.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF141D37E2D9B882D206D4C58C4F9716ED53046A93AF225FC88D826B65CAF782)调试面板"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/hsmAaV9vQDGncvsQpL8FXA/zh-cn_image_0000002719089656.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EBF29ADF3D265F92B5B8FF5DB6179A735B0F25C3F4BD1CC4D686A8F484B0701 "点击放大")
2. 页面右侧弹出调试面板窗口，默认进入"控制参数"页签，您可根据需要在该页面的不同列表页进行调试。
   * **剪贴板同步**

     点击"剪贴板同步"列表页，通过"推送至远程真机"或"从远程真机获取"按钮，可实现本地PC与远程真机之间的剪贴板文本数据同步。
     * 推送至远程真机 在应用登录、搜索、发送聊天信息或评论等场景下，手动在调试设备输入效率低。您可先在本地复制账号密码、搜索关键词、评论文案等信息，然后在输入框内粘贴，也可以直接在输入框中输入文本，点击"推送至远程真机"，即可将文本同步至调试设备的剪贴板。随后在调试设备的目标文本框中粘贴即可。

     * 从远程真机获取 调试过程中若遇到调试设备报错，您可复制报错日志，然后点击"从远程真机获取"，可将调试设备剪贴板中的内容同步至文本框内，本地PC复制后进行问题定位。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/d_hIlqTHQrCvxYP4KCMMhQ/zh-cn_image_0000002718929756.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=16E72F4D6D6B5FD02CDD92A7CBE577B2637D0D2708A919913B93E13C1476DDAB "点击放大")
   * **打开网页**

     H5链接、深度链接、App Linking等长链接字符较多，在调试设备手动输入效率低且易出错，您可以通过"打开网页"功能来提升输入效率。

     点击"打开网页"列表页，本地复制URL后，在网址输入框内粘贴，然后点击"打开网页"，系统将使用调试设备的默认浏览器打开该网址。

     **系统不会校验网址合法性，请确保输入正确的网址。**

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/4yfFy9f1RYuScK5D0QWxeQ/zh-cn_image_0000002719089668.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D16D508281ECF8258D040D2F3D2E924E27467288BA3F0DA354CEA24B7C230E10 "点击放大")
   * **推送图片**

     点击"推送图片"列表页，您可以将本地图片文件上传至调试设备，以测试应用的扫码直达、图片扫描以及相册图片读取等功能。
     1. 在图框内任意位置点击，选择本地图片（支持png、jpg和jpeg格式，单个图片大小不可超过2MB），系统将自动上传。 每次只能上传一张图片，每个账号每日最多可上传100张图片。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/cCpUUbeTRgiwlLeexSGQxw/zh-cn_image_0000002748529533.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E59EC84F49675181877975FAE7FD0DA01CC18E380D3B703796C15686DDF7667)
     2. 点击已上传图片右上角的叉号，可以继续上传其他图片。上传成功的图片将暂存于调试设备的"图库"中，您可以在图库中查看并管理已上传的所有图片。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Yfv-lzzeSvqqHyRXjSQabw/zh-cn_image_0000002718929746.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED25DC6CD78C5160BEDBDAF2EA944410634682369F55C511F98020C60891682C "点击放大")

   * **Shell脚本**

     点击"Shell脚本"列表页，选择"执行设备"，在"执行命令"输入框中输入hdc shell命令，点击"执行"即可发送命令。 说明
     > * 由于安全限制，当前hdc调试不支持reboot、reboot recovery等命令。
     > * 输入命令时，可不携带"hdc shell"前缀，当携带前缀时，系统会自动过滤前缀后再执行命令。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Bvju5fooSli4rM9QErAgCA/zh-cn_image_0000002718929720.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6999F29859F35CCFB98B6791BADAAD2BD633BB0E2576108177D7B4F1E273E04 "点击放大")

     此外，云调试已支持识别持续打印输出的shell命令（如hilog），并新增了停止操作。当系统识别出您输入的为持续打印日志的hdc shell命令时，命令执行一段时间后，"执行"按钮将自动变更为"停止"，如下图所示，您可根据需要随时点击"停止"以暂停命令执行。点击"停止"后，按钮将恢复为"执行"，您可以继续执行当前命令，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/DYkOkea8ThiV13XdgFOpUA/zh-cn_image_0000002719089610.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A035269A458077CD67908603DB71D04DB6D7BF6596C3AE0545E83FA35F53BBC8)清除按钮后执行其他hdc shell命令。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/5B6aSS2zTGC1Q2PkEnykVw/zh-cn_image_0000002719089674.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=03D90330C99E2A37A74B743BF3546373BC389EC9CB408BDF509E6517F6738BE1)
   * 模拟定位 您可以通过设置调试设备的地理位置信息，以模拟应用在特定位置的使用情况。

     点击"模拟定位"列表页，填写目标位置的城市、经度、纬度和海拔高度信息。填写完成后，点击"确定"，当页面提示设置成功时，即表示地理位置设置完成。

     如需测试其他位置，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/8XN1W2jOT1GtVLz7Am6fGQ/zh-cn_image_0000002748529565.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=30C6BA12E68ABBF483F2E57802B460E929B99C626010F6A86DC3F5FB5533281F)清空各项配置，重新输入其他位置信息进行测试即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/XctcRD0yQB-hQ0eBNXPIdA/zh-cn_image_0000002719089618.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=4415304733B6960C18D7620848810A6DFA56525C8C62BA3F354BEE50FE91BD29 "点击放大")

### 截屏

云调试服务支持在调试过程中实时对设备进行截屏。当您在调试应用过程中需要保存特殊场景的信息时，可以通过截屏功能保存场景界面，以便您定位问题。操作方法如下：

* 截图：在"一帧多屏"控制台页面，点击左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/aAqkFBMJQ5mAjLsu-6F1Zw/zh-cn_image_0000002748529579.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E97C94DCCB4D9A3684AFA354869D1615D17F00C6A1DF9C792959CD254FA56DD3)，即可对调试中的多台设备操作界面进行截屏。
* 查看截图：在"一帧多屏"控制台页面，点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/KL_6RVinQA29mgwfV_EH7Q/zh-cn_image_0000002748529525.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F46AA23D56FC7A9B4A076745E2CD4DB2E7C1C1B45B261068632EA588AEE4F99B)，页面右侧滑出调试面板窗口。点击"截屏"页签即可查看截图，如下图所示，系统会按照截图时的时间戳分组展示每次的设备截图。


* 下载截图：进入调试面板窗口的"截屏"页签，可点击分组右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/f_XdO75SSiuGXrCKaVle3g/zh-cn_image_0000002748609649.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC4716FC74481994DBB1EB405B1DE428DED716A858DD671119A5C550E428657C)图标下载整个分组截图，也可点击单张截图图框右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/6On8tJMgQp6kXhjf0U-Zlg/zh-cn_image_0000002748609667.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=519E86B6727E347A1E93EBFEAE566D4C8AD9E1F8E4D84F68093012571937A275)图标下载单张截图。点击"全部下载"可下载所有分组截图。
* 删除截图：进入调试面板窗口的"截屏"页签，可点击分组右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/gW9AaBdWSUe9YBag19Oh3Q/zh-cn_image_0000002718929700.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5F168469B728FBD9AFE90F110956F91DAD9912DB021897FDB9DE8A02C4C3229)图标删除整个分组截图，也可将鼠标悬停在单张截图图框上，点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/6-ovilm-RdW1XEwVL2NKqQ/zh-cn_image_0000002718929758.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A2F3A815C324B0CB18805FA0A9098E7C0FC1101DD86AB3CCA54034A91451065)图标删除单张截图。点击"全部删除"可删除所有分组截图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/gf5mxQsCSKaiFKejNdpORg/zh-cn_image_0000002748609659.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=100B2D9C7621B3BAC5FDA812CA0D0C436D7A4ECBC308ECD173F54DA06736A301 "点击放大")

### Hilog

1. 在调试面板窗口，点击"HiLog"页签。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Gu7HlygxQ5mXZONXCSpuoQ/zh-cn_image_0000002719089662.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F56F43BFD7B2E068B339DF4D2CECBEB1D05D1B1BC7A52070ABDEE77E00987D3D "点击放大")

2. 下拉框中选择目标设备和日志类型（目前支持的日志类型有verbose、debug、info、warn、error和assert），并可根据需要在输入框输入日志关键字，然后点击"获取日志"。 说明
   >
   > 日志可实时展示500条，下载25000条。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/3CJTxBLhSD2QftbeogvSmg/zh-cn_image_0000002718929762.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7B8910F9C4E2EFFA62DAEBA7632BCA25728599EB4DED3FC561E9B2C6457D232 "点击放大")
3. （可选）获取到相关日志信息后，您可点击"停止"终止日志获取，或点击"导出日志"将获取的日志保存至本地。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/NLlEfeB4Rb6VUw4eW8KEpA/zh-cn_image_0000002718929734.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=51D02F4B37402C9CBDA32ED512C5DFED584395AF3C39BDA6AA16053531CBA006)

## 释放设备

当您申请的调试设备的使用额度未用完时，您可手动释放设备。设备提前释放后，系统会按照实际使用额度进行结算。

### 释放单一设备

当调试中的设备数量大于2台，且您不再需要对其中某一台设备进行调试时，您可手动释放该设备。
> 说明
>
> * 一帧多屏调试场景下，至少需保留2台设备进行调试。
> * 不允许删除主机设备。如需删除主机，可先将某台从机设备切换为主机，再进行删除操作。

1. 在调试界面，点击待释放的设备图框上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/2x9_ZQ5oRCuG3jWmtkRXzQ/zh-cn_image_0000002718929730.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A0BE240680E9DC184AF1BFEB2811BED8D327364AB3659A632FBC23A1E82BFCB)图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/3sHj58NjT5OcDGUC5_64BQ/zh-cn_image_0000002748529529.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6B67D963BD8D09455B669CC17088A33AE8E4D8C2BD755C29D30D98B031DCA36 "点击放大")
2. 在弹出框中点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/oo9J1NsCQs6D-Vm93L6E2w/zh-cn_image_0000002719089676.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA8270CA944D141260F007DBDF33BE62AB3444612C03698C63FF8AD4ABE89689)，即可释放该设备，您可看到释放的设备将从调试界面中移除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/9blSF63uRlOl4-GoXEB-yA/zh-cn_image_0000002719089646.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=E20421C481893BCE66A816BC19B85ECBD77D8787058BC45B7A6230A03D1762EF)

### 释放所有设备

1. 在调试界面中，点击右上角"停止测试"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/mq0sd-_7QbGuDJhcujdaIQ/zh-cn_image_0000002748529527.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B4463078CE9C0ED214D12E070ACEEDFBA96355A76F0125809394DDF5638F81 "点击放大")

2. 在弹出的提示框中点击"确定"，即可结束调试并释放所有设备，页面随即跳转回云调试主界面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/e4OH7og7QCq9l2KmDGvU5A/zh-cn_image_0000002748609621.png?HW-CC-KV=V1&HW-CC-Date=20261231T040030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA252E03677F5038B5063C1FADE1F41CFF8253BA3C709282B782533BFF6078F1)


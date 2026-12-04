# 调试应用

> 说明
>
> 在本场景下，如无特殊说明，"应用"所指代的对象包括HarmonyOS 5及以上应用和元服务。

## 前提条件

* 调试应用前必须先[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-multidevice-0000002578270131)。
* 请准备好已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)的debug或release版本应用包，且应用包大小不可超过4GB。

## 上传应用

1. 设备初始化成功后，系统将自动进入"一帧多屏"控制台页面，点击右上角的"安装应用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/-Sp7H2GwRbu74_QsLnRXdQ/zh-cn_image_0000002748529557.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D563A9FFF9298D3C69DE8EBC38F9C78201CC990C23CCB4C96BA307C052C963D "点击放大")

2. 页面右侧弹出"应用列表"窗口。点击"本地上传"，上传本地待调试的应用包。上传完成后，应用将自动安装。 此外，您也可以在调试前进入"我的信息"页签上传应用，具体操作方法请参见[管理应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-manageapp-multidevice-0000002578350145)。这样，应用列表中将可看到之前已上传的应用，鼠标悬停在应用图框上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Yp9DC7GdRnmgfBDLcshFvA/zh-cn_image_0000002718929690.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2251840D5A6916047AD7F44779C588F8DF16C7D6456BDE3F3B80A5A8D526A87A)即可安装应用。

   > 说明
   > * 当前支持上传和安装已配置签名信息的debug和release版本应用包，暂不支持In-house应用。若应用包未配置签名信息，将被系统拦截，无法上传。
   > * 上传应用包时，系统会对包名、版本和SHA256进行重复性校验。允许上传具有相同包名和版本但SHA256不同的应用包。如果待上传应用包的包名、版本和SHA256与已成功上传的应用包完全一致，则无法上传并弹框提示您。
   > * HAP和APP格式的HarmonyOS应用在真机设备上安装完成后均会自动打开，无需您手动操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/1kDOAbEuSpKIJcQslV_m-g/zh-cn_image_0000002719089644.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD89469316F1BC8534D39EBA0634044CBB79202D372E5F423EC3D7EBCADA0CEF "点击放大")
3. 在应用安装过程中或安装完成后，设备顶部会显示提示信息，以便您了解应用的安装状态及结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/GjEMPBgkRIG8N3s1iFqgbA/zh-cn_image_0000002719089664.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=84A859B1794E6AE5DE539D419C2338A61FF1F79249FD1DF3966BD2E72D9E71B7 "点击放大")

## 调试说明

应用安装完成后，点击应用列表窗口任意位置将其收起，返回"一帧多屏"控制台页面。

在调试界面，蓝色图框框选的设备为系统首次初始化的主机，其余设备为从机。在主机上进行点击、鼠标滑动等远程操作时，其余从机设备会同步联动，您即可直观了解应用在不同设备上的运行和使用情况。如需单独调试某台从机设备，直接在从机设备上操作即可。

调试过程中，如需更换主机，可以点击某一台从机设备名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/WRCuA-n9QFWuDT284Vdy3A/zh-cn_image_0000002748529555.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E34A08930F2B2CDB4AE14229F2961642590DFA3809B6E1B868A546F79BC57E7)将其切换为主机。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/2ChNsKisQFiknDxf1I02mg/zh-cn_image_0000002718929710.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA77C9A664CB45DDEFCC010EF3B2D76EC3A247090B50673F77C6BBEED5F0F527 "点击放大")

如果需要手动安装或删除您上传的其他应用，可点击页面右上角的"安装应用"，在右侧弹出的"应用列表"窗口进行操作：鼠标悬停在应用图框上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/juh9AwUrSNCypjC7I8sp1Q/zh-cn_image_0000002718929712.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=226669D15097C021010B18EA47C051A9EF43590A8984EB74BC2CF2D64367AF57)安装应用，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/T7Pplh9FSayYAfmhox8_OA/zh-cn_image_0000002748609625.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6089667F3DCA1DD661C6DB52F3A573B3D979FAA64C9B3A0F739C70CF39C9978E)删除应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/kKL2GQeYS42ARZp8yIXEYg/zh-cn_image_0000002718929728.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAE3B170EDD2581C36D91FFFFF908981C2EE10E19DF8AA3FA72E2D0C70EA0C3A "点击放大")

**界面按钮说明**

|按钮位置|样式|功能名称|功能介绍||
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-|-|
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/K0izusE3QYeDqi2PbdkhmA/zh-cn_image_0000002718929732.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C270CA0689A329BD1A3E09B3659B1499890AC0D1B8EA56B1D69161BC0AFBAA8 "点击放大")|截图|对当前设备页面进行截图。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/QIpbZXuRQv2MjoJQVm5MUw/zh-cn_image_0000002748529519.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=30C05150D0FBA00CBC232B79E9992495B1FF00E6DF0E8403DB5E160EF1D71285)|获取控件树|由于隐私安全的限制，登录界面不会显示屏幕内容。您可以通过点击该按钮启动辅助控件绘制功能，系统将自动绘制与登录相关的控件，以帮助您完成账号登录。详情请参见[使用获取控件树按钮完成登录](#section1851413117162)。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/uqbVG7YITre_H8QoQerV0w/zh-cn_image_0000002718929752.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=767481E51E458D99A234E0AF94BEA3D967E0B840040FEBA0389C4977152C26B5 "点击放大")|双指展开|在某些特殊场景下，例如地图或图片处理类应用，当需要在屏幕上模拟双指展开功能时，请点击此按钮。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/qN41IofBSrOemsHZ03wkcg/zh-cn_image_0000002748609661.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C68343B9EB321300D0168E7B15B6535E3DF87A9FD7B2B641A62E47A37766E157 "点击放大")|双指捏合|在某些特殊场景下，例如地图或图片处理类应用，当需要在屏幕上模拟双指捏合功能时，请点击此按钮。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/OH--fb0sQ7O_gNm3eKPvVw/zh-cn_image_0000002748529545.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D755A8BF9D3867AF6F04338CBB64AC66FDB3FA09E18C3E2675959E6DA7DE52E)|设置该设备为主机|设置当前设备为主机，其余设备则变更为从机。 > 说明 > * 设置主机后，主机作为主控操作设备联动其余从机设备，同时仍可独立操作从机。 > * 一帧多屏模式下，因设备类型、设备型号、系统版本、分辨率及应用界面控件等因素存在差异，部分设备界面可能出现联动失败的情况，属于正常现象。您可以单独操作不同步的设备，以恢复界面联动。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/MsR33D2fTAWVR59Y_XRKvQ/zh-cn_image_0000002748529583.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED406377C31EC44D7868A7B1B6985C15A65C7B62EDFDEA967C6E9740B31F17AA)|切换该设备为主机|将当前从机切换为主机，原主机则变更为从机。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/I1bWW9reSAirp8lk9qRgmA/zh-cn_image_0000002748529537.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=47B69AAFE6E2EF17C8517640F8EEBB40BAE41EA02347E9A13606320B6975C524)|切换设备分辨率|根据需要选择设备分辨率，分辨率选项包括：流畅、标清和高清。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/pHNFRg1oTq6ep5Gmn7L1Lw/zh-cn_image_0000002718929694.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=58884DE4E81D4C5C920D9609A5AE84071BF8B28C6B2BF0D4A0FF0A4C02AC7C6B)|切换设备展开状态|仅折叠屏手机设备支持，包括展开态和折叠态。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/GfOhw4uPSPeiH_Cf68p_5w/zh-cn_image_0000002748529515.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=053B54BD71CEB85EBDA8A3907B941B606EB9EA9B358BCDE3E0C4599D5A6610A0)|设备详情|展示当前设备的主机名、系统版本、API Level和分辨率信息。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/ieoKxOKsREWe1aUhzABehg/zh-cn_image_0000002748529547.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C66B744B199EF357A16F8826BC8919E03E928EA977098BA3863D10EB4764FD66)|释放设备|单独释放该台设备。仅允许释放单台从机设备，如果当前设备为主机，则不允许释放。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/P9D4d851QMedxHXaTfB2rQ/zh-cn_image_0000002748609635.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=85BF7FFD9CEB40EEC33B79F4F2D3E41FA627563D2692BC242715F52ECC448A4F)|安装应用|点击后页面右侧弹出"应用列表"窗口，您可以上传、安装或删除应用。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/t_VdeIt3T36DV9g9k6SQsg/zh-cn_image_0000002748609643.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=08FE4D7037CB17E113D5673AFBFF0862181F9BC2C35039A990DECEEB181D8851)|调试面板|点击后页面右侧将弹出调试面板窗口，包含以下页签： * 控制参数：可与调试设备进行剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等交互操作。 * 截屏：可查看、下载或删除历史截图。 * Hilog：在线查看和导出设备运行期间的系统日志、应用日志，以便定位问题。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/gtF93tWeRIeeFoLPT42Qfg/zh-cn_image_0000002748529539.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A14B06C5EF15C514551172814AB0E3FA0B54F19A009D620333909FF020159055)|锁屏|锁定设备界面，使设备立即进入黑屏状态或是从黑屏状态唤醒。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/mV1HOaduT-ukhaHIk0utPA/zh-cn_image_0000002719089690.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A1B26C7A6DFD1EBE92B0FA5748C71F2F2D2CCD927FF7C5BA830312861F3AB89)|返回主页|使设备从当前操作界面返回主页。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/d_9y7ugzQQ6k_epHiGMI5A/zh-cn_image_0000002719089678.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C64A64A11A63720471BB7E00A69DBC2324B79246F3F7BC0EE256735F8C6D9280)|菜单|进入最近打开的应用列表。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/mI2VZNUAQ82MtKCE7Khkfg/zh-cn_image_0000002719089684.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F03F56DE843CF81CB9C641695A478E583C3E3E559CA3A4F1DCB9EB1CC3FCE89)|返回|返回上级界面。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1DFF304F090A739DAC05307BC92BFA614F6403760EAF6421A3DCC49768E81B6)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/34mH4FT5QxGR4cdlsajx1g/zh-cn_image_0000002718929692.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C95919E27FE5DFD5134E0668336B53A4628DFD14AFF6CBDD744CC29D4A2A1AD)|安装|手动安装已上传的HAP/APP应用。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1DFF304F090A739DAC05307BC92BFA614F6403760EAF6421A3DCC49768E81B6)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/F39kblDRQPC49AOc_Om0rQ/zh-cn_image_0000002748529585.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8AE12C1FC9E34A6A8581BFB25955323B4900F3BC78F12FE46D4DA9326A25521)|删除|删除已上传的应用文件。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1DFF304F090A739DAC05307BC92BFA614F6403760EAF6421A3DCC49768E81B6)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/EceraqdUT1-LHNiSWdvWfw/zh-cn_image_0000002764986965.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C1EF8786840EAED62CDF1687F109E4BF20CE0942C7F4E01B51999B75F6DDEEE)|更多|显示已上传应用的基本信息，包括文件大小、上传时间和API Level信息。||

## 使用获取控件树按钮完成登录

在应用调试过程中，由于隐私安全的限制，当系统检测到进入登录界面时，会显示黑屏以避免展示屏幕内容。您可以按照以下步骤完成登录：

1. 当进入登录界面出现黑屏时，调试界面会弹出提示框，请点击"启动"。若未自动弹出提示框，是由于不同设备存在差异所致，请点击左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/LnpRIhnaTBiMX75F8XbDOA/zh-cn_image_0000002719089688.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8B8107BDD896B15E2704C74C3086EEFE4A08448B7B68468570158BD81DB07AA)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/HXD7IuhhQMO7DHYQPFu1AA/zh-cn_image_0000002748529531.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E5F576F4559B0A812564B8B4BB500AE570DEBCA2337C2F9ED4F0AFE5CDEBA3B "点击放大")
2. 系统将启动辅助控件绘制功能，设备界面会绘制出账号、密码/验证码等控件，展示效果类似如下图。此时，您可以输入账号相关信息进行登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/OrAAXgLETmmWSb2arZFtJA/zh-cn_image_0000002748609639.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E25378E09B0B4244CA5EB862A16A564A02BE975DE1F58646363704D029BDFB5B "点击放大")

3. 登录成功后，设备调试界面会自动完成刷新，界面显示将恢复正常。此时点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/10r2-Wm2RL-h7d-V7TyKeA/zh-cn_image_0000002748609597.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FCBA2DC800805A5EF7A4B1658411B3F470D12A26812CFA4DF01486EB062738F)按钮可以去除设备界面的绘制控件。

## 使用调试面板调试

当前调试面板窗口包含以下页签：

* [控制参数](#section3837959183319)：可与调试设备进行剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等交互操作。
* [截屏](#section1520653317105)：可查看、下载或删除历史截图。
* [Hilog](#section1590075862118)：在线查看和导出设备运行期间的系统日志、应用日志，以便定位问题。

### 控制参数

1. 在调试页面中，点击页面右上角的"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/f6AyZSttSNuL68Hf5lI-dQ/zh-cn_image_0000002748529535.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4833292923872400F083A0C64C06665334A8839B74D7EA1CCBECAF7389AF4C36)调试面板"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/hsmAaV9vQDGncvsQpL8FXA/zh-cn_image_0000002719089656.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C238BF45C01932AFCF326472AC24DE804245B267A9F98A5C036821DAB0B0829C "点击放大")
2. 页面右侧弹出调试面板窗口，默认进入"控制参数"页签，您可根据需要在该页面的不同列表页进行调试。
   * **剪贴板同步**

     点击"剪贴板同步"列表页，通过"推送至远程真机"或"从远程真机获取"按钮，可实现本地PC与远程真机之间的剪贴板文本数据同步。
     * 推送至远程真机 在应用登录、搜索、发送聊天信息或评论等场景下，手动在调试设备输入效率低。您可先在本地复制账号密码、搜索关键词、评论文案等信息，然后在输入框内粘贴，也可以直接在输入框中输入文本，点击"推送至远程真机"，即可将文本同步至调试设备的剪贴板。随后在调试设备的目标文本框中粘贴即可。

     * 从远程真机获取 调试过程中若遇到调试设备报错，您可复制报错日志，然后点击"从远程真机获取"，可将调试设备剪贴板中的内容同步至文本框内，本地PC复制后进行问题定位。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/d_hIlqTHQrCvxYP4KCMMhQ/zh-cn_image_0000002718929756.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D53F01746C1DFB3D3EA27AD4243B4CAE1B5AC0092022448257B5C2BA9682955B "点击放大")
   * **打开网页**

     H5链接、深度链接、App Linking等长链接字符较多，在调试设备手动输入效率低且易出错，您可以通过"打开网页"功能来提升输入效率。

     点击"打开网页"列表页，本地复制URL后，在网址输入框内粘贴，然后点击"打开网页"，系统将使用调试设备的默认浏览器打开该网址。

     **系统不会校验网址合法性，请确保输入正确的网址。**

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/4yfFy9f1RYuScK5D0QWxeQ/zh-cn_image_0000002719089668.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF45DE6850436EB09F1EF60374FA629E072FD82EA27DDE7255B5C8EBC7804372 "点击放大")
   * **推送图片**

     点击"推送图片"列表页，您可以将本地图片文件上传至调试设备，以测试应用的扫码直达、图片扫描以及相册图片读取等功能。
     1. 在图框内任意位置点击，选择本地图片（支持png、jpg和jpeg格式，单个图片大小不可超过2MB），系统将自动上传。 每次只能上传一张图片，每个账号每日最多可上传100张图片。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/cCpUUbeTRgiwlLeexSGQxw/zh-cn_image_0000002748529533.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCFF2B95817734F13E08849C2F72FA9C3ED270186DB9961CAAE819CD05CC055D)
     2. 点击已上传图片右上角的叉号，可以继续上传其他图片。上传成功的图片将暂存于调试设备的"图库"中，您可以在图库中查看并管理已上传的所有图片。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Yfv-lzzeSvqqHyRXjSQabw/zh-cn_image_0000002718929746.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCEAA42FA7787F6BB351B2D120035B491C7C92BF293641950602B2B008912348 "点击放大")

   * **Shell脚本**

     点击"Shell脚本"列表页，选择"执行设备"，在"执行命令"输入框中输入hdc shell命令，点击"执行"即可发送命令。 说明
     > * 由于安全限制，当前hdc调试不支持reboot、reboot recovery等命令。
     > * 输入命令时，可不携带"hdc shell"前缀，当携带前缀时，系统会自动过滤前缀后再执行命令。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Bvju5fooSli4rM9QErAgCA/zh-cn_image_0000002718929720.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE0964A3634B059566ED0AEA67A92743B124AAC99865E0130B5088772600E6A4 "点击放大")

     此外，云调试已支持识别持续打印输出的shell命令（如hilog），并新增了停止操作。当系统识别出您输入的为持续打印日志的hdc shell命令时，命令执行一段时间后，"执行"按钮将自动变更为"停止"，如下图所示，您可根据需要随时点击"停止"以暂停命令执行。点击"停止"后，按钮将恢复为"执行"，您可以继续执行当前命令，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/DYkOkea8ThiV13XdgFOpUA/zh-cn_image_0000002719089610.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=726F2C718F2AA3FAE16AF1A75E8EEC69A0E21DADFCF276001EE06765ABA495CC)清除按钮后执行其他hdc shell命令。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/5B6aSS2zTGC1Q2PkEnykVw/zh-cn_image_0000002719089674.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F238A86F9414C9D72EB004FAEF2683BE730AD0A76D35EE3EF2DE61E8DB348C)
   * 模拟定位 您可以通过设置调试设备的地理位置信息，以模拟应用在特定位置的使用情况。

     点击"模拟定位"列表页，填写目标位置的城市、经度、纬度和海拔高度信息。填写完成后，点击"确定"，当页面提示设置成功时，即表示地理位置设置完成。

     如需测试其他位置，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/8XN1W2jOT1GtVLz7Am6fGQ/zh-cn_image_0000002748529565.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D865343040DF491FBAF5469E243F34E33B43D5E1AAACF97B987CB46FFCCDF99)清空各项配置，重新输入其他位置信息进行测试即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/XctcRD0yQB-hQ0eBNXPIdA/zh-cn_image_0000002719089618.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F30B759FCB2F6B7B1B4BC84AE87699DF2B4D51095E94A04E15BF872FEE3DF555 "点击放大")

### 截屏

云调试服务支持在调试过程中实时对设备进行截屏。当您在调试应用过程中需要保存特殊场景的信息时，可以通过截屏功能保存场景界面，以便您定位问题。操作方法如下：

* 截图：在"一帧多屏"控制台页面，点击左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/aAqkFBMJQ5mAjLsu-6F1Zw/zh-cn_image_0000002748529579.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE4B348DEE4FEB59964FE21CEFDE7E7A9776CB156D9A9ECA213035DB4E04CA18)，即可对调试中的多台设备操作界面进行截屏。
* 查看截图：在"一帧多屏"控制台页面，点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/KL_6RVinQA29mgwfV_EH7Q/zh-cn_image_0000002748529525.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F96A554DAAC69CE69EDEC7D32E38AE8B4F35E31CC57BCE1DB8CCE202043F6B0)，页面右侧滑出调试面板窗口。点击"截屏"页签即可查看截图，如下图所示，系统会按照截图时的时间戳分组展示每次的设备截图。


* 下载截图：进入调试面板窗口的"截屏"页签，可点击分组右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/f_XdO75SSiuGXrCKaVle3g/zh-cn_image_0000002748609649.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=90C5CD2648E63AA19280CC1A5C137D461DE7CC17803A7C9CC58876226B59434D)图标下载整个分组截图，也可点击单张截图图框右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/6On8tJMgQp6kXhjf0U-Zlg/zh-cn_image_0000002748609667.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=60EF22EFE86534D8AEB9F5B6CC0EE88A04D81C238CA93B3E3B15EED20D911154)图标下载单张截图。点击"全部下载"可下载所有分组截图。
* 删除截图：进入调试面板窗口的"截屏"页签，可点击分组右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/gW9AaBdWSUe9YBag19Oh3Q/zh-cn_image_0000002718929700.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF0F42FED5B202F217D582B0250562AC8C5822C72525C0929A3FC2D6BB1A67D6)图标删除整个分组截图，也可将鼠标悬停在单张截图图框上，点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/6-ovilm-RdW1XEwVL2NKqQ/zh-cn_image_0000002718929758.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CBA14433EEEADA80DDD7B09D5AA1C12D975D795AB72961DFEC4714DDA47927C)图标删除单张截图。点击"全部删除"可删除所有分组截图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/gf5mxQsCSKaiFKejNdpORg/zh-cn_image_0000002748609659.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7EB3F5D976975784B57D62B8196B0471D204701510515AA9C1772B22200E283 "点击放大")

### Hilog

1. 在调试面板窗口，点击"HiLog"页签。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Gu7HlygxQ5mXZONXCSpuoQ/zh-cn_image_0000002719089662.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A46F5536F4582A2DD898C3C29F5C26BD2F290B3A325B6B10A5127D4CFF267F9 "点击放大")

2. 下拉框中选择目标设备和日志类型（目前支持的日志类型有verbose、debug、info、warn、error和assert），并可根据需要在输入框输入日志关键字，然后点击"获取日志"。 说明
   >
   > 日志可实时展示500条，下载25000条。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/3CJTxBLhSD2QftbeogvSmg/zh-cn_image_0000002718929762.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3515BA12A7FAEA5050498C865DE58CED9E3EAF00610BDDF6DEAAA216A55F141C "点击放大")
3. （可选）获取到相关日志信息后，您可点击"停止"终止日志获取，或点击"导出日志"将获取的日志保存至本地。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/NLlEfeB4Rb6VUw4eW8KEpA/zh-cn_image_0000002718929734.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6888E5C795CE3B9B3E71997CA7FDBEF705883FF3AEF4AE9D87FCFC04ED6DA4A3)

## 释放设备

当您申请的调试设备的使用额度未用完时，您可手动释放设备。设备提前释放后，系统会按照实际使用额度进行结算。

### 释放单一设备

当调试中的设备数量大于2台，且您不再需要对其中某一台设备进行调试时，您可手动释放该设备。
> 说明
>
> * 一帧多屏调试场景下，至少需保留2台设备进行调试。
> * 不允许删除主机设备。如需删除主机，可先将某台从机设备切换为主机，再进行删除操作。

1. 在调试界面，点击待释放的设备图框上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/2x9_ZQ5oRCuG3jWmtkRXzQ/zh-cn_image_0000002718929730.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B03D6AFCE50371B74014F00556E4FBC7D752ADFD4DFD821D4C2D57D74138C3E)图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/3sHj58NjT5OcDGUC5_64BQ/zh-cn_image_0000002748529529.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=55491BEECE41826EF92603252AD694F80DB08B70A65781730102967CD0E7A3EF "点击放大")
2. 在弹出框中点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/oo9J1NsCQs6D-Vm93L6E2w/zh-cn_image_0000002719089676.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=820AAE0BDF5B0FFDD87FC796556996DD6D695583F2C4B863209A2E0CC8BFA832)，即可释放该设备，您可看到释放的设备将从调试界面中移除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/9blSF63uRlOl4-GoXEB-yA/zh-cn_image_0000002719089646.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D936CF7CBE4DCC68B7DED8B7613D0BCBEC46F7F75B7B71DA07927C9AD88D917)

### 释放所有设备

1. 在调试界面中，点击右上角"停止测试"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/mq0sd-_7QbGuDJhcujdaIQ/zh-cn_image_0000002748529527.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF653227780B95F72F27AEA6F54E124B088FE11EA9F327513BA0016DAFE0F30E "点击放大")

2. 在弹出的提示框中点击"确定"，即可结束调试并释放所有设备，页面随即跳转回云调试主界面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/e4OH7og7QCq9l2KmDGvU5A/zh-cn_image_0000002748609621.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3F7C9AE6415CFC13BDE3664E392335B68ACEFC0D9B6C5A6FE38E33BAF089085)


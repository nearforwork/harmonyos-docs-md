# 调试应用

> 说明
>
> 在本场景下，如无特殊说明，"应用"所指代的对象包括HarmonyOS 5及以上应用和元服务。

## 前提条件

* 调试应用前必须先[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-multidevice-0000002578270131)。
* 请准备好已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)的debug或release版本应用包，且应用包大小不可超过4GB。

## 上传应用

1. 设备初始化成功后，系统将自动进入"一帧多屏"控制台页面，点击右上角的"安装应用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/-Sp7H2GwRbu74_QsLnRXdQ/zh-cn_image_0000002748529557.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1A8D157E145A0E47C622E5DF818E922D165159908777BF6D6105B3E43BE384E "点击放大")

2. 页面右侧弹出"应用列表"窗口。点击"本地上传"，上传本地待调试的应用包。上传完成后，应用将自动安装。 此外，您也可以在调试前进入"我的信息"页签上传应用，具体操作方法请参见[管理应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-manageapp-multidevice-0000002578350145)。这样，应用列表中将可看到之前已上传的应用，鼠标悬停在应用图框上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Yp9DC7GdRnmgfBDLcshFvA/zh-cn_image_0000002718929690.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=12F4292786F2EEE7D6F6F546C664821203D187E78B3F65DE479C412C8745C22C)即可安装应用。

   > 说明
   > * 当前支持上传和安装已配置签名信息的debug和release版本应用包，暂不支持In-house应用。若应用包未配置签名信息，将被系统拦截，无法上传。
   > * 上传应用包时，系统会对包名、版本和SHA256进行重复性校验。允许上传具有相同包名和版本但SHA256不同的应用包。如果待上传应用包的包名、版本和SHA256与已成功上传的应用包完全一致，则无法上传并弹框提示您。
   > * HAP和APP格式的HarmonyOS应用在真机设备上安装完成后均会自动打开，无需您手动操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/1kDOAbEuSpKIJcQslV_m-g/zh-cn_image_0000002719089644.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=411C614FE8A2DF12984AAD1B04721FEE2B7174A016F3940BFBA9FA8F65EEE04F "点击放大")
3. 在应用安装过程中或安装完成后，设备顶部会显示提示信息，以便您了解应用的安装状态及结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/GjEMPBgkRIG8N3s1iFqgbA/zh-cn_image_0000002719089664.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C3758765C1674551571874C13D8AD465D403178CCCE38BC557FC335459B7972 "点击放大")

## 调试说明

应用安装完成后，点击应用列表窗口任意位置将其收起，返回"一帧多屏"控制台页面。

在调试界面，蓝色图框框选的设备为系统首次初始化的主机，其余设备为从机。在主机上进行点击、鼠标滑动等远程操作时，其余从机设备会同步联动，您即可直观了解应用在不同设备上的运行和使用情况。如需单独调试某台从机设备，直接在从机设备上操作即可。

调试过程中，如需更换主机，可以点击某一台从机设备名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/WRCuA-n9QFWuDT284Vdy3A/zh-cn_image_0000002748529555.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E385CEE1372A853BCF5E8EB3E9776567D0B255098E8E01DE7C263B20C6A3CB81)将其切换为主机。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/2ChNsKisQFiknDxf1I02mg/zh-cn_image_0000002718929710.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=114DECDC2605E986BCC87D15A76CC43BFA530971E9D207306CA2C403F2CCA673 "点击放大")

如果需要手动安装或删除您上传的其他应用，可点击页面右上角的"安装应用"，在右侧弹出的"应用列表"窗口进行操作：鼠标悬停在应用图框上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/juh9AwUrSNCypjC7I8sp1Q/zh-cn_image_0000002718929712.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2992D17B64333800331EF94CFED8C7776552EA74EFCF0CDFCF960E25078C9B8C)安装应用，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/T7Pplh9FSayYAfmhox8_OA/zh-cn_image_0000002748609625.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D0DE83EF25EA38D8A00074BF179842E95BAB200E59ACAE8419FA97B892FC4C6)删除应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/kKL2GQeYS42ARZp8yIXEYg/zh-cn_image_0000002718929728.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=947449B776C182173FD11B724FA4167EF05731F28E8ECDA1EF2049523D47F610 "点击放大")

**界面按钮说明**

|按钮位置|样式|功能名称|功能介绍||
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-|-|
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/K0izusE3QYeDqi2PbdkhmA/zh-cn_image_0000002718929732.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=68A7E13F44C76FC112E2C572A58AE2EE84FE0C1A2CA4B1FB182B2296AFDA766B "点击放大")|截图|对当前设备页面进行截图。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/QIpbZXuRQv2MjoJQVm5MUw/zh-cn_image_0000002748529519.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=80B32F201607D1F9094C948377B893D79BCA11FD7A28D2B6A916FCD4DB7E5A26)|获取控件树|由于隐私安全的限制，登录界面不会显示屏幕内容。您可以通过点击该按钮启动辅助控件绘制功能，系统将自动绘制与登录相关的控件，以帮助您完成账号登录。详情请参见[使用获取控件树按钮完成登录](#section1851413117162)。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/uqbVG7YITre_H8QoQerV0w/zh-cn_image_0000002718929752.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=102F778E056CA64BA2D3CF16CE40F43E10A73D3380FAFD4BABADDE659A578F0C "点击放大")|双指展开|在某些特殊场景下，例如地图或图片处理类应用，当需要在屏幕上模拟双指展开功能时，请点击此按钮。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/qN41IofBSrOemsHZ03wkcg/zh-cn_image_0000002748609661.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A5CB45BC18E4916D99AB0FAC11EB0B5481981545700467FCEA05B522733CBF6 "点击放大")|双指捏合|在某些特殊场景下，例如地图或图片处理类应用，当需要在屏幕上模拟双指捏合功能时，请点击此按钮。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/OH--fb0sQ7O_gNm3eKPvVw/zh-cn_image_0000002748529545.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2008EA350EB5FB578FFF272AFF9BA12D65BAF3913029575AE1675687A93DCE4)|设置该设备为主机|设置当前设备为主机，其余设备则变更为从机。 > 说明 > * 设置主机后，主机作为主控操作设备联动其余从机设备，同时仍可独立操作从机。 > * 一帧多屏模式下，因设备类型、设备型号、系统版本、分辨率及应用界面控件等因素存在差异，部分设备界面可能出现联动失败的情况，属于正常现象。您可以单独操作不同步的设备，以恢复界面联动。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/MsR33D2fTAWVR59Y_XRKvQ/zh-cn_image_0000002748529583.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC3A0088EFE6CEF0913C17DEA28F3F8AD4012F9470057A3E99FBD92DDCB66CFA)|切换该设备为主机|将当前从机切换为主机，原主机则变更为从机。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/I1bWW9reSAirp8lk9qRgmA/zh-cn_image_0000002748529537.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A25193D713D6C117C72ADAC848D02CC47C95CFF17617096FEC3F1B388F67E30A)|切换设备分辨率|根据需要选择设备分辨率，分辨率选项包括：流畅、标清和高清。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/pHNFRg1oTq6ep5Gmn7L1Lw/zh-cn_image_0000002718929694.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D25D38AD1DECEA6309A39D9932F3DD94BF72B66DE6911B11143A40C6D10B107D)|切换设备展开状态|仅折叠屏手机设备支持，包括展开态和折叠态。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/GfOhw4uPSPeiH_Cf68p_5w/zh-cn_image_0000002748529515.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A4AC73DA98CECD15A2739ED5997DDDDBD0A6A508524BEE347379A495663DD72)|设备详情|展示当前设备的主机名、系统版本、API Level和分辨率信息。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/ieoKxOKsREWe1aUhzABehg/zh-cn_image_0000002748529547.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B889CED4585634B10C5914F4E379E9F5E32B348EDF08E74A837ED8CDD3AF9AA)|释放设备|单独释放该台设备。仅允许释放单台从机设备，如果当前设备为主机，则不允许释放。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/P9D4d851QMedxHXaTfB2rQ/zh-cn_image_0000002748609635.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=547DF38B8D81C0389187D35E1AD77C243D02DE8032BF2CE78EE83D9C1DA715D9)|安装应用|点击后页面右侧弹出"应用列表"窗口，您可以上传、安装或删除应用。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/t_VdeIt3T36DV9g9k6SQsg/zh-cn_image_0000002748609643.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=564420793E4813CBC7FAAAD5B227D73E62E9708108AB734323BA94D43610AC79)|调试面板|点击后页面右侧将弹出调试面板窗口，包含以下页签： * 控制参数：可与调试设备进行剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等交互操作。 * 截屏：可查看、下载或删除历史截图。 * Hilog：在线查看和导出设备运行期间的系统日志、应用日志，以便定位问题。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/gtF93tWeRIeeFoLPT42Qfg/zh-cn_image_0000002748529539.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CA644040AF6C2F4F4F9692573A02EC9D3ADE12F27F06CDF55F698A60D3EEC03)|锁屏|锁定设备界面，使设备立即进入黑屏状态或是从黑屏状态唤醒。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/mV1HOaduT-ukhaHIk0utPA/zh-cn_image_0000002719089690.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5DF84E4A9E37726DA683C6C57C65FFBFA45CFBD11F13ED7D8A7A62FC14191CB)|返回主页|使设备从当前操作界面返回主页。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/d_9y7ugzQQ6k_epHiGMI5A/zh-cn_image_0000002719089678.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=96F1F0E195952866A8D7165A9B38E5EA818FFF32127D10AE838EBB62518300C2)|菜单|进入最近打开的应用列表。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/mI2VZNUAQ82MtKCE7Khkfg/zh-cn_image_0000002719089684.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=57DF27E35BB7E8422C1C3E083627225B93F966D95EC9C69A823A3E610D302B1E)|返回|返回上级界面。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2861EDEEBB367A325B71FE006BBB4C2C46D20F3FA6818346F8D26D76819F726)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/34mH4FT5QxGR4cdlsajx1g/zh-cn_image_0000002718929692.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=390C32AB221EB7A1ACA4F716083D739C91326396540F07CCBD067968190A07CE)|安装|手动安装已上传的HAP/APP应用。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2861EDEEBB367A325B71FE006BBB4C2C46D20F3FA6818346F8D26D76819F726)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/F39kblDRQPC49AOc_Om0rQ/zh-cn_image_0000002748529585.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=08297E08FCE7273A36E639D403C48DF9529205673BB1FAABC3A5010B0773EE2D)|删除|删除已上传的应用文件。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2861EDEEBB367A325B71FE006BBB4C2C46D20F3FA6818346F8D26D76819F726)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/EceraqdUT1-LHNiSWdvWfw/zh-cn_image_0000002764986965.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B5E563CF976FF36B1B5FEBAB78CC9BDCBECCD1668359C0C81657C7118E0E02)|更多|显示已上传应用的基本信息，包括文件大小、上传时间和API Level信息。||

## 使用获取控件树按钮完成登录

在应用调试过程中，由于隐私安全的限制，当系统检测到进入登录界面时，会显示黑屏以避免展示屏幕内容。您可以按照以下步骤完成登录：

1. 当进入登录界面出现黑屏时，调试界面会弹出提示框，请点击"启动"。若未自动弹出提示框，是由于不同设备存在差异所致，请点击左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/LnpRIhnaTBiMX75F8XbDOA/zh-cn_image_0000002719089688.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=38185B0B33756893EA54185A8AA56BE1485EC7B39D843E907623AE7349803882)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/HXD7IuhhQMO7DHYQPFu1AA/zh-cn_image_0000002748529531.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA6397A3CBD0DF25D4D191CC48F0704DE0BC6F72C7924FC76888C3ED2C6E1C3C "点击放大")
2. 系统将启动辅助控件绘制功能，设备界面会绘制出账号、密码/验证码等控件，展示效果类似如下图。此时，您可以输入账号相关信息进行登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/OrAAXgLETmmWSb2arZFtJA/zh-cn_image_0000002748609639.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B6E0D67C013BF8519ABF7BEF17A35EA3121246DD0C8052B57CBA73CD4E40B1F "点击放大")

3. 登录成功后，设备调试界面会自动完成刷新，界面显示将恢复正常。此时点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/10r2-Wm2RL-h7d-V7TyKeA/zh-cn_image_0000002748609597.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CAE6C1B078A13E65A6591271532C8A267FA1C3671851CA18075175CC0066F35)按钮可以去除设备界面的绘制控件。

## 使用调试面板调试

当前调试面板窗口包含以下页签：

* [控制参数](#section3837959183319)：可与调试设备进行剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等交互操作。
* [截屏](#section1520653317105)：可查看、下载或删除历史截图。
* [Hilog](#section1590075862118)：在线查看和导出设备运行期间的系统日志、应用日志，以便定位问题。

### 控制参数

1. 在调试页面中，点击页面右上角的"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/f6AyZSttSNuL68Hf5lI-dQ/zh-cn_image_0000002748529535.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CAD9D86D7875342FA5C9100214226DF6B1CCFE3D077716CAA8D01CEFE0954F1)调试面板"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/hsmAaV9vQDGncvsQpL8FXA/zh-cn_image_0000002719089656.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF87598714B7B4E742C20E8ED37C21762B81F6C730BA510EB1D38480845E57EA "点击放大")
2. 页面右侧弹出调试面板窗口，默认进入"控制参数"页签，您可根据需要在该页面的不同列表页进行调试。
   * **剪贴板同步**

     点击"剪贴板同步"列表页，通过"推送至远程真机"或"从远程真机获取"按钮，可实现本地PC与远程真机之间的剪贴板文本数据同步。
     * 推送至远程真机 在应用登录、搜索、发送聊天信息或评论等场景下，手动在调试设备输入效率低。您可先在本地复制账号密码、搜索关键词、评论文案等信息，然后在输入框内粘贴，也可以直接在输入框中输入文本，点击"推送至远程真机"，即可将文本同步至调试设备的剪贴板。随后在调试设备的目标文本框中粘贴即可。

     * 从远程真机获取 调试过程中若遇到调试设备报错，您可复制报错日志，然后点击"从远程真机获取"，可将调试设备剪贴板中的内容同步至文本框内，本地PC复制后进行问题定位。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/d_hIlqTHQrCvxYP4KCMMhQ/zh-cn_image_0000002718929756.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF779598938ACB411C230CDE6C3EFEDC0EC3F3A59AFC66E88D5453FC2E479441 "点击放大")
   * **打开网页**

     H5链接、深度链接、App Linking等长链接字符较多，在调试设备手动输入效率低且易出错，您可以通过"打开网页"功能来提升输入效率。

     点击"打开网页"列表页，本地复制URL后，在网址输入框内粘贴，然后点击"打开网页"，系统将使用调试设备的默认浏览器打开该网址。

     **系统不会校验网址合法性，请确保输入正确的网址。**

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/4yfFy9f1RYuScK5D0QWxeQ/zh-cn_image_0000002719089668.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AC6A8161A4A283D429B985949F243ADD467DD6E5A19D5F3CCB45914B6183AF7 "点击放大")
   * **推送图片**

     点击"推送图片"列表页，您可以将本地图片文件上传至调试设备，以测试应用的扫码直达、图片扫描以及相册图片读取等功能。
     1. 在图框内任意位置点击，选择本地图片（支持png、jpg和jpeg格式，单个图片大小不可超过2MB），系统将自动上传。 每次只能上传一张图片，每个账号每日最多可上传100张图片。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/cCpUUbeTRgiwlLeexSGQxw/zh-cn_image_0000002748529533.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=904EFA8114C1F1428ED28F2C0DE9EA78938B950715AD0409CC0F4D97B7CD9999)
     2. 点击已上传图片右上角的叉号，可以继续上传其他图片。上传成功的图片将暂存于调试设备的"图库"中，您可以在图库中查看并管理已上传的所有图片。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Yfv-lzzeSvqqHyRXjSQabw/zh-cn_image_0000002718929746.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AF7901B9394FB05CC44D20795AF942593C32B78ACDE2CE00C582CBED692F8F0 "点击放大")

   * **Shell脚本**

     点击"Shell脚本"列表页，选择"执行设备"，在"执行命令"输入框中输入hdc shell命令，点击"执行"即可发送命令。 说明
     > * 由于安全限制，当前hdc调试不支持reboot、reboot recovery等命令。
     > * 输入命令时，可不携带"hdc shell"前缀，当携带前缀时，系统会自动过滤前缀后再执行命令。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Bvju5fooSli4rM9QErAgCA/zh-cn_image_0000002718929720.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5C4933952852CB65F1301530DA6039E10028E0D3C778768786D2DB79D4F19D3 "点击放大")

     此外，云调试已支持识别持续打印输出的shell命令（如hilog），并新增了停止操作。当系统识别出您输入的为持续打印日志的hdc shell命令时，命令执行一段时间后，"执行"按钮将自动变更为"停止"，如下图所示，您可根据需要随时点击"停止"以暂停命令执行。点击"停止"后，按钮将恢复为"执行"，您可以继续执行当前命令，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/DYkOkea8ThiV13XdgFOpUA/zh-cn_image_0000002719089610.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A55A5F2565B64EFC61AA0980EE508B675B209887D5B5F6C48169FB66F4B1EF8)清除按钮后执行其他hdc shell命令。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/5B6aSS2zTGC1Q2PkEnykVw/zh-cn_image_0000002719089674.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B575F1931E13AE94B0CA0E4A4D2EB29F13EDE12B37A7BD2FBE969E8EBB9E4853)
   * 模拟定位 您可以通过设置调试设备的地理位置信息，以模拟应用在特定位置的使用情况。

     点击"模拟定位"列表页，填写目标位置的城市、经度、纬度和海拔高度信息。填写完成后，点击"确定"，当页面提示设置成功时，即表示地理位置设置完成。

     如需测试其他位置，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/8XN1W2jOT1GtVLz7Am6fGQ/zh-cn_image_0000002748529565.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D954131E4E548D16B4A8ABC4347CB6BF283FE760E2B5B5936A4F86A710E39779)清空各项配置，重新输入其他位置信息进行测试即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/XctcRD0yQB-hQ0eBNXPIdA/zh-cn_image_0000002719089618.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B826B2E15CA5CA01D9CEA2F131069909445BC1E7CF8EF6ECFF75FE072E680BED "点击放大")

### 截屏

云调试服务支持在调试过程中实时对设备进行截屏。当您在调试应用过程中需要保存特殊场景的信息时，可以通过截屏功能保存场景界面，以便您定位问题。操作方法如下：

* 截图：在"一帧多屏"控制台页面，点击左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/aAqkFBMJQ5mAjLsu-6F1Zw/zh-cn_image_0000002748529579.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDFA9F59B8855604F00B04DB2DF2ED3494EF1DFB76BAA405CD03827B5D399654)，即可对调试中的多台设备操作界面进行截屏。
* 查看截图：在"一帧多屏"控制台页面，点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/KL_6RVinQA29mgwfV_EH7Q/zh-cn_image_0000002748529525.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=658694E4A314C64220C60F4D5C4213D0B59BFAC5794E65041AA65FE00518E28C)，页面右侧滑出调试面板窗口。点击"截屏"页签即可查看截图，如下图所示，系统会按照截图时的时间戳分组展示每次的设备截图。


* 下载截图：进入调试面板窗口的"截屏"页签，可点击分组右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/f_XdO75SSiuGXrCKaVle3g/zh-cn_image_0000002748609649.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=317D03518D7B7A98B5EF8FF82980BBA3F9C58592E193773CD73CAF74320198C4)图标下载整个分组截图，也可点击单张截图图框右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/6On8tJMgQp6kXhjf0U-Zlg/zh-cn_image_0000002748609667.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=385A2D64827BC4395C5D798DDF64635C18B797C2636EE45C305DB33DC11B2D10)图标下载单张截图。点击"全部下载"可下载所有分组截图。
* 删除截图：进入调试面板窗口的"截屏"页签，可点击分组右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/gW9AaBdWSUe9YBag19Oh3Q/zh-cn_image_0000002718929700.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0564ABF0491C0B75D4FDBAEF16D7BB5608015F4EEB48C97341DD727D167C258A)图标删除整个分组截图，也可将鼠标悬停在单张截图图框上，点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/6-ovilm-RdW1XEwVL2NKqQ/zh-cn_image_0000002718929758.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAAD3613C3A1099F80042550824BE04795938B81E986093A4C723D5A4623D0DE)图标删除单张截图。点击"全部删除"可删除所有分组截图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/gf5mxQsCSKaiFKejNdpORg/zh-cn_image_0000002748609659.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6575CFD4848C49EDB1811F7E66D4539A1F4E9376994101B4C46CE5E21AC3535 "点击放大")

### Hilog

1. 在调试面板窗口，点击"HiLog"页签。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Gu7HlygxQ5mXZONXCSpuoQ/zh-cn_image_0000002719089662.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEC3B6B4D2984C9B61053B21AC940030CA5BEF2127AEEBBDAAF04B2F38313404 "点击放大")

2. 下拉框中选择目标设备和日志类型（目前支持的日志类型有verbose、debug、info、warn、error和assert），并可根据需要在输入框输入日志关键字，然后点击"获取日志"。 说明
   >
   > 日志可实时展示500条，下载25000条。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/3CJTxBLhSD2QftbeogvSmg/zh-cn_image_0000002718929762.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=543D851B1D0427274B8A0CF7EEED48CFBB4E2718279CD991BBB40D2D1EA91CB2 "点击放大")
3. （可选）获取到相关日志信息后，您可点击"停止"终止日志获取，或点击"导出日志"将获取的日志保存至本地。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/NLlEfeB4Rb6VUw4eW8KEpA/zh-cn_image_0000002718929734.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B81491B55189F88F64D6034CA2CFCC3DE1B1C23A045CCA430939BBF87E21997)

## 释放设备

当您申请的调试设备的使用额度未用完时，您可手动释放设备。设备提前释放后，系统会按照实际使用额度进行结算。

### 释放单一设备

当调试中的设备数量大于2台，且您不再需要对其中某一台设备进行调试时，您可手动释放该设备。
> 说明
>
> * 一帧多屏调试场景下，至少需保留2台设备进行调试。
> * 不允许删除主机设备。如需删除主机，可先将某台从机设备切换为主机，再进行删除操作。

1. 在调试界面，点击待释放的设备图框上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/2x9_ZQ5oRCuG3jWmtkRXzQ/zh-cn_image_0000002718929730.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A06E833483BC1B2836ECEBF7507C6314F8A4043DBF3CFB0497A23D447E0AFFE0)图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/3sHj58NjT5OcDGUC5_64BQ/zh-cn_image_0000002748529529.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8410F18BC997905290D3ED78784930F7FBCE1A42ED51D981D6748181AE623D36 "点击放大")
2. 在弹出框中点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/oo9J1NsCQs6D-Vm93L6E2w/zh-cn_image_0000002719089676.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8E3784EE2BB476B81685AF5C69AED87FA3053732B82C93E6C0E80CA54B57E3E)，即可释放该设备，您可看到释放的设备将从调试界面中移除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/9blSF63uRlOl4-GoXEB-yA/zh-cn_image_0000002719089646.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9CBC6E870A4AA565E513C5FF30F4994E2397EA23DB9B8922F78E62340C6056B)

### 释放所有设备

1. 在调试界面中，点击右上角"停止测试"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/mq0sd-_7QbGuDJhcujdaIQ/zh-cn_image_0000002748529527.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=667A9D4DE8E137BFB92F4B03BFDC7153D8FC5256A04C7A2735E9E89B76F83569 "点击放大")

2. 在弹出的提示框中点击"确定"，即可结束调试并释放所有设备，页面随即跳转回云调试主界面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/e4OH7og7QCq9l2KmDGvU5A/zh-cn_image_0000002748609621.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F9C478C470732FF760E8EF9084C6E5865D9B539A5FE15636EDC0E8D9FDBE142)


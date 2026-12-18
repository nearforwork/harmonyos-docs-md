# 调试应用

> 说明
>
> 在本场景下，如无特殊说明，"应用"所指代的对象包括HarmonyOS 5及以上应用和元服务。

## 前提条件

* 调试应用前必须先[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-multidevice-0000002578270131)。
* 请准备好已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)的debug或release版本应用包，且应用包大小不可超过4GB。

## 上传应用

1. 设备初始化成功后，系统将自动进入"一帧多屏"控制台页面，点击右上角的"安装应用"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/-Sp7H2GwRbu74_QsLnRXdQ/zh-cn_image_0000002748529557.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C4587BA09F298CAC4567711F81C51FDAE1D0EDE314DA24080E6C41319D319DA "点击放大")

2. 页面右侧弹出"应用列表"窗口。点击"本地上传"，上传本地待调试的应用包。上传完成后，应用将自动安装。 此外，您也可以在调试前进入"我的信息"页签上传应用，具体操作方法请参见[管理应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-manageapp-multidevice-0000002578350145)。这样，应用列表中将可看到之前已上传的应用，鼠标悬停在应用图框上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Yp9DC7GdRnmgfBDLcshFvA/zh-cn_image_0000002718929690.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=01B6379D8757E9DD6BCA7187062FA64E883868B4F6416F9C077641FBDDFCDD2F)即可安装应用。

   > 说明
   > * 当前支持上传和安装已配置签名信息的debug和release版本应用包，暂不支持In-house应用。若应用包未配置签名信息，将被系统拦截，无法上传。
   > * 上传应用包时，系统会对包名、版本和SHA256进行重复性校验。允许上传具有相同包名和版本但SHA256不同的应用包。如果待上传应用包的包名、版本和SHA256与已成功上传的应用包完全一致，则无法上传并弹框提示您。
   > * HAP和APP格式的HarmonyOS应用在真机设备上安装完成后均会自动打开，无需您手动操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/1kDOAbEuSpKIJcQslV_m-g/zh-cn_image_0000002719089644.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=79AA9BAF97FE79F6445B1C0A9336A7635BAD960D1D5307E5F8C01438DD2A80A5 "点击放大")
3. 在应用安装过程中或安装完成后，设备顶部会显示提示信息，以便您了解应用的安装状态及结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/GjEMPBgkRIG8N3s1iFqgbA/zh-cn_image_0000002719089664.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB49EC1CC75FD7D22B6D8C9F3B9409C2C1A3D36212DEB07F457F7B1B27FEFC37 "点击放大")

## 调试说明

应用安装完成后，点击应用列表窗口任意位置将其收起，返回"一帧多屏"控制台页面。

在调试界面，蓝色图框框选的设备为系统首次初始化的主机，其余设备为从机。在主机上进行点击、鼠标滑动等远程操作时，其余从机设备会同步联动，您即可直观了解应用在不同设备上的运行和使用情况。如需单独调试某台从机设备，直接在从机设备上操作即可。

调试过程中，如需更换主机，可以点击某一台从机设备名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/WRCuA-n9QFWuDT284Vdy3A/zh-cn_image_0000002748529555.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=88E3AE35D33A917543789A15537CEAF435F1C92FD0E53A5A93553295FF52C18C)将其切换为主机。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/2ChNsKisQFiknDxf1I02mg/zh-cn_image_0000002718929710.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E88CB5E24F9E0AF7945ECFD52E1CBE4BE5057B7ED91B8F97286B380440B1710A "点击放大")

如果需要手动安装或删除您上传的其他应用，可点击页面右上角的"安装应用"，在右侧弹出的"应用列表"窗口进行操作：鼠标悬停在应用图框上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/juh9AwUrSNCypjC7I8sp1Q/zh-cn_image_0000002718929712.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=314A97BE58D9A2FBEF5A7C34195785CAF53C1F9684C3D9814F3B2A91250438DA)安装应用，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/T7Pplh9FSayYAfmhox8_OA/zh-cn_image_0000002748609625.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=13A4665C5E3B278C4FE102904904331BAFCB425962942F706777A5660D136734)删除应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/kKL2GQeYS42ARZp8yIXEYg/zh-cn_image_0000002718929728.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A659DEE3181425D4B32884C4CCB2B81560D2134404BAB273F5FAEE2B76FD20D2 "点击放大")

**界面按钮说明**

|按钮位置|样式|功能名称|功能介绍||
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-|-|
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/K0izusE3QYeDqi2PbdkhmA/zh-cn_image_0000002718929732.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7284CB3D9929768F0D47EFC19B33D994604081232BBC6CD5D8CCF20F0AB395A3 "点击放大")|截图|对当前设备页面进行截图。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/QIpbZXuRQv2MjoJQVm5MUw/zh-cn_image_0000002748529519.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B0B25F9EA5813C8FDCDAB0D6DEFA56C304E06F73C1A9AD2E5FED44227C75DE3)|获取控件树|由于隐私安全的限制，登录界面不会显示屏幕内容。您可以通过点击该按钮启动辅助控件绘制功能，系统将自动绘制与登录相关的控件，以帮助您完成账号登录。详情请参见[使用获取控件树按钮完成登录](#section1851413117162)。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/uqbVG7YITre_H8QoQerV0w/zh-cn_image_0000002718929752.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=096F7E96F36B9215EEB3C46A605AF712ABFAA3779CC70B8EF47848041EF2F3FD "点击放大")|双指展开|在某些特殊场景下，例如地图或图片处理类应用，当需要在屏幕上模拟双指展开功能时，请点击此按钮。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/qN41IofBSrOemsHZ03wkcg/zh-cn_image_0000002748609661.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEAF1F4D1ABF2F12B016D628E59485B057EE57842CC474C4C709258031D977AB "点击放大")|双指捏合|在某些特殊场景下，例如地图或图片处理类应用，当需要在屏幕上模拟双指捏合功能时，请点击此按钮。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/OH--fb0sQ7O_gNm3eKPvVw/zh-cn_image_0000002748529545.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=05A388AB88C2029135693113840AC59FD0BB96A0B7313AA546A1305F3FBE3F57)|设置该设备为主机|设置当前设备为主机，其余设备则变更为从机。 > 说明 > * 设置主机后，主机作为主控操作设备联动其余从机设备，同时仍可独立操作从机。 > * 一帧多屏模式下，因设备类型、设备型号、系统版本、分辨率及应用界面控件等因素存在差异，部分设备界面可能出现联动失败的情况，属于正常现象。您可以单独操作不同步的设备，以恢复界面联动。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/MsR33D2fTAWVR59Y_XRKvQ/zh-cn_image_0000002748529583.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3526A18285043D464BF7A9E85CB0A53033CEABFCF8E5B2F234242E6E2AEF0D0D)|切换该设备为主机|将当前从机切换为主机，原主机则变更为从机。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/I1bWW9reSAirp8lk9qRgmA/zh-cn_image_0000002748529537.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B47C5F4D26374CB9DD278553A4C5CC1B3A93584868AB82015BC1BF30A3183455)|切换设备分辨率|根据需要选择设备分辨率，分辨率选项包括：流畅、标清和高清。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/pHNFRg1oTq6ep5Gmn7L1Lw/zh-cn_image_0000002718929694.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5F17088B452543F223397D8ABF56CD87A107B84D1E625BDEE5514080550AD89)|切换设备展开状态|仅折叠屏手机设备支持，包括展开态和折叠态。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/GfOhw4uPSPeiH_Cf68p_5w/zh-cn_image_0000002748529515.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1300AA0DBC65B067CD00F6D627A6E9AB3FB1B32382AE11B1D4AF18FB8834E1E)|设备详情|展示当前设备的主机名、系统版本、API Level和分辨率信息。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/ieoKxOKsREWe1aUhzABehg/zh-cn_image_0000002748529547.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=51FE3A02CD86F48DF1CCBDCA1C7ACB54A21642298381476BEDD13D1717152446)|释放设备|单独释放该台设备。仅允许释放单台从机设备，如果当前设备为主机，则不允许释放。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/P9D4d851QMedxHXaTfB2rQ/zh-cn_image_0000002748609635.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=36E72823453C0A4DD54A6F456A2EB811420A9D96F41DB1E97A209D273F58EC07)|安装应用|点击后页面右侧弹出"应用列表"窗口，您可以上传、安装或删除应用。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/t_VdeIt3T36DV9g9k6SQsg/zh-cn_image_0000002748609643.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A52A28CA3472803295DB90645C08835E7B88F8816B4735599C76B7090D9A4C0C)|调试面板|点击后页面右侧将弹出调试面板窗口，包含以下页签： * 控制参数：可与调试设备进行剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等交互操作。 * 截屏：可查看、下载或删除历史截图。 * Hilog：在线查看和导出设备运行期间的系统日志、应用日志，以便定位问题。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/gtF93tWeRIeeFoLPT42Qfg/zh-cn_image_0000002748529539.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BDBCDF73E987B388DD73C540CAE052ECC792F668BA22FBEB34F575AA60A1078)|锁屏|锁定设备界面，使设备立即进入黑屏状态或是从黑屏状态唤醒。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/mV1HOaduT-ukhaHIk0utPA/zh-cn_image_0000002719089690.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0B5B2F4DBABD4FD0F27DBBF7A92C48542A0436D106DDB27737A2BDEC89C7A16)|返回主页|使设备从当前操作界面返回主页。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/d_9y7ugzQQ6k_epHiGMI5A/zh-cn_image_0000002719089678.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=595D80BECFD1B64F86B80B1AA8B1CC18641C700D00C5999ED3401DB2D22DEF27)|菜单|进入最近打开的应用列表。||
|设备区域|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/mI2VZNUAQ82MtKCE7Khkfg/zh-cn_image_0000002719089684.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D93BDF8E845AC698967BCDEE9277A4B550B0DD0A16103241238CE9590CB9A86)|返回|返回上级界面。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B723B8642A9D9DD1953E7E3D0C682A17F571B9ECD1D8FD5F769122BA1D218FB)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/34mH4FT5QxGR4cdlsajx1g/zh-cn_image_0000002718929692.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DAB4B1E3CAC8725942BDC6C5AC76881FFF169FCD22D8D704CCB667997779B3D)|安装|手动安装已上传的HAP/APP应用。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B723B8642A9D9DD1953E7E3D0C682A17F571B9ECD1D8FD5F769122BA1D218FB)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/F39kblDRQPC49AOc_Om0rQ/zh-cn_image_0000002748529585.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A4B7298FEB4F05E8309798CF9DD6DE4C155A4558923C10A0E3F9297F292889F)|删除|删除已上传的应用文件。||
|**点击** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/2kfB5G6WQmiEyhgmb7yYMg/zh-cn_image_0000002748609655.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B723B8642A9D9DD1953E7E3D0C682A17F571B9ECD1D8FD5F769122BA1D218FB)**后右侧弹出的应用列表区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/EceraqdUT1-LHNiSWdvWfw/zh-cn_image_0000002764986965.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=69272CB48C3678A0667EDE98037B25F8B2E4B1D545297233BA9F5768838B72F6)|更多|显示已上传应用的基本信息，包括文件大小、上传时间和API Level信息。||

## 使用获取控件树按钮完成登录

在应用调试过程中，由于隐私安全的限制，当系统检测到进入登录界面时，会显示黑屏以避免展示屏幕内容。您可以按照以下步骤完成登录：

1. 当进入登录界面出现黑屏时，调试界面会弹出提示框，请点击"启动"。若未自动弹出提示框，是由于不同设备存在差异所致，请点击左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/LnpRIhnaTBiMX75F8XbDOA/zh-cn_image_0000002719089688.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D02A3349EFA600B5FACDD517998EFC14B088F74514FC21BEA9CEEE425ED3C2B)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/HXD7IuhhQMO7DHYQPFu1AA/zh-cn_image_0000002748529531.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C7C9DB0BDD0AD86E1A1661DCF34F6393819F4A5B5EBA6A0401A76D758D9F28A "点击放大")
2. 系统将启动辅助控件绘制功能，设备界面会绘制出账号、密码/验证码等控件，展示效果类似如下图。此时，您可以输入账号相关信息进行登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/OrAAXgLETmmWSb2arZFtJA/zh-cn_image_0000002748609639.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=40D3482B2617608BF71A71CB5CB6E6408D6EFB8AA2A369443E33886066A8E917 "点击放大")

3. 登录成功后，设备调试界面会自动完成刷新，界面显示将恢复正常。此时点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/10r2-Wm2RL-h7d-V7TyKeA/zh-cn_image_0000002748609597.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABAA94DA3FE6160FED4D9BD6745B14F3EC45079DC53A9C3318D1DDF70BFCFECD)按钮可以去除设备界面的绘制控件。

## 使用调试面板调试

当前调试面板窗口包含以下页签：

* [控制参数](#section3837959183319)：可与调试设备进行剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等交互操作。
* [截屏](#section1520653317105)：可查看、下载或删除历史截图。
* [Hilog](#section1590075862118)：在线查看和导出设备运行期间的系统日志、应用日志，以便定位问题。

### 控制参数

1. 在调试页面中，点击页面右上角的"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/f6AyZSttSNuL68Hf5lI-dQ/zh-cn_image_0000002748529535.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4844B8AA9C36AC3C6F84DC8EE90EC49D9221C82FBFC2711477DCA24AE5606EBC)调试面板"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/hsmAaV9vQDGncvsQpL8FXA/zh-cn_image_0000002719089656.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C91BEB0E0EC70A2A8E4C14939E410E0836918586EC8D1540E2960FF654A55FDB "点击放大")
2. 页面右侧弹出调试面板窗口，默认进入"控制参数"页签，您可根据需要在该页面的不同列表页进行调试。
   * **剪贴板同步**

     点击"剪贴板同步"列表页，通过"推送至远程真机"或"从远程真机获取"按钮，可实现本地PC与远程真机之间的剪贴板文本数据同步。
     * 推送至远程真机 在应用登录、搜索、发送聊天信息或评论等场景下，手动在调试设备输入效率低。您可先在本地复制账号密码、搜索关键词、评论文案等信息，然后在输入框内粘贴，也可以直接在输入框中输入文本，点击"推送至远程真机"，即可将文本同步至调试设备的剪贴板。随后在调试设备的目标文本框中粘贴即可。

     * 从远程真机获取 调试过程中若遇到调试设备报错，您可复制报错日志，然后点击"从远程真机获取"，可将调试设备剪贴板中的内容同步至文本框内，本地PC复制后进行问题定位。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/d_hIlqTHQrCvxYP4KCMMhQ/zh-cn_image_0000002718929756.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=73D833110B3D83763153E08B7267BE4AE264BCF6578AFE85B973FB2661D007A7 "点击放大")
   * **打开网页**

     H5链接、深度链接、App Linking等长链接字符较多，在调试设备手动输入效率低且易出错，您可以通过"打开网页"功能来提升输入效率。

     点击"打开网页"列表页，本地复制URL后，在网址输入框内粘贴，然后点击"打开网页"，系统将使用调试设备的默认浏览器打开该网址。

     **系统不会校验网址合法性，请确保输入正确的网址。**

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/4yfFy9f1RYuScK5D0QWxeQ/zh-cn_image_0000002719089668.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=548DDB7F833D5305E008F3FD825EB39A90477872B813D5ADEEC13A3A488FC8EF "点击放大")
   * **推送图片**

     点击"推送图片"列表页，您可以将本地图片文件上传至调试设备，以测试应用的扫码直达、图片扫描以及相册图片读取等功能。
     1. 在图框内任意位置点击，选择本地图片（支持png、jpg和jpeg格式，单个图片大小不可超过2MB），系统将自动上传。 每次只能上传一张图片，每个账号每日最多可上传100张图片。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/cCpUUbeTRgiwlLeexSGQxw/zh-cn_image_0000002748529533.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=23CC4303BEC8FF9058BE167851CDC1CBECD37BA21ACFE9B7BBD7D601F61778D3)
     2. 点击已上传图片右上角的叉号，可以继续上传其他图片。上传成功的图片将暂存于调试设备的"图库"中，您可以在图库中查看并管理已上传的所有图片。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Yfv-lzzeSvqqHyRXjSQabw/zh-cn_image_0000002718929746.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=267FDE3CB1930DD23DF7A44052E941AD0C7F045CB00739BFE0B5E140DD1BB271 "点击放大")

   * **Shell脚本**

     点击"Shell脚本"列表页，选择"执行设备"，在"执行命令"输入框中输入hdc shell命令，点击"执行"即可发送命令。 说明
     > * 由于安全限制，当前hdc调试不支持reboot、reboot recovery等命令。
     > * 输入命令时，可不携带"hdc shell"前缀，当携带前缀时，系统会自动过滤前缀后再执行命令。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Bvju5fooSli4rM9QErAgCA/zh-cn_image_0000002718929720.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D7B00863CB9A8B5BE942951C08F0E1417CAF72557147A448BDF75496EB5D085 "点击放大")

     此外，云调试已支持识别持续打印输出的shell命令（如hilog），并新增了停止操作。当系统识别出您输入的为持续打印日志的hdc shell命令时，命令执行一段时间后，"执行"按钮将自动变更为"停止"，如下图所示，您可根据需要随时点击"停止"以暂停命令执行。点击"停止"后，按钮将恢复为"执行"，您可以继续执行当前命令，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/DYkOkea8ThiV13XdgFOpUA/zh-cn_image_0000002719089610.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7F944F2399525D7CBEE44826AD647760279425E7B04EA2B99E5E57D306E8DBE)清除按钮后执行其他hdc shell命令。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/5B6aSS2zTGC1Q2PkEnykVw/zh-cn_image_0000002719089674.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7D17DF1A53BFF11722EA1BEBB769A5B08D1DF4C4E10F68BF17F7663DB7EC7C4)
   * 模拟定位 您可以通过设置调试设备的地理位置信息，以模拟应用在特定位置的使用情况。

     点击"模拟定位"列表页，填写目标位置的城市、经度、纬度和海拔高度信息。填写完成后，点击"确定"，当页面提示设置成功时，即表示地理位置设置完成。

     如需测试其他位置，可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/8XN1W2jOT1GtVLz7Am6fGQ/zh-cn_image_0000002748529565.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=91E1597BF82EE97E46C01F52D33B2F92A9B649B3B6D1513291763749A6070223)清空各项配置，重新输入其他位置信息进行测试即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/XctcRD0yQB-hQ0eBNXPIdA/zh-cn_image_0000002719089618.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B74EDE73D19C2339EB6E212BBAAC2CFB3F1C1EE9CD7E47F681D700A01ACE4D1 "点击放大")

### 截屏

云调试服务支持在调试过程中实时对设备进行截屏。当您在调试应用过程中需要保存特殊场景的信息时，可以通过截屏功能保存场景界面，以便您定位问题。操作方法如下：

* 截图：在"一帧多屏"控制台页面，点击左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/aAqkFBMJQ5mAjLsu-6F1Zw/zh-cn_image_0000002748529579.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E5376C3F35A756C7BD88190F62AF2719E61C32619B608494788466EE949EFB2)，即可对调试中的多台设备操作界面进行截屏。
* 查看截图：在"一帧多屏"控制台页面，点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/KL_6RVinQA29mgwfV_EH7Q/zh-cn_image_0000002748529525.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD8D600EE880506B6C4A0A530A6B5CD1B310651AEB6926B0A8A2AB7675098A0)，页面右侧滑出调试面板窗口。点击"截屏"页签即可查看截图，如下图所示，系统会按照截图时的时间戳分组展示每次的设备截图。


* 下载截图：进入调试面板窗口的"截屏"页签，可点击分组右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/f_XdO75SSiuGXrCKaVle3g/zh-cn_image_0000002748609649.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=686EE3C9AD2F65D34D24BC028C94E3DCD84458F63B7371B8A50358E669979732)图标下载整个分组截图，也可点击单张截图图框右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/6On8tJMgQp6kXhjf0U-Zlg/zh-cn_image_0000002748609667.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=725E94DF38FBC528BDD601028BAF69D771CA004FCB2C53825895578CFBD7E4AC)图标下载单张截图。点击"全部下载"可下载所有分组截图。
* 删除截图：进入调试面板窗口的"截屏"页签，可点击分组右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/gW9AaBdWSUe9YBag19Oh3Q/zh-cn_image_0000002718929700.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=419EAC2A660ADC4810140B6B8383DAC64DDD9763C2ACF4D3530A1D3A30A1B678)图标删除整个分组截图，也可将鼠标悬停在单张截图图框上，点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/6-ovilm-RdW1XEwVL2NKqQ/zh-cn_image_0000002718929758.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E643023C85AE128F2CFC211719300DAB2BCE571355A972996ACAE7E793E2BA9B)图标删除单张截图。点击"全部删除"可删除所有分组截图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/gf5mxQsCSKaiFKejNdpORg/zh-cn_image_0000002748609659.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3708B2AEF36186A4B3E30C4312C4C57B23E8B8F0B95EAD153E824AEA17991980 "点击放大")

### Hilog

1. 在调试面板窗口，点击"HiLog"页签。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Gu7HlygxQ5mXZONXCSpuoQ/zh-cn_image_0000002719089662.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDF9F9A6FC6399C1FC6179913D8354A6F41110FF42AD792835F5F9D9D9F66A86 "点击放大")

2. 下拉框中选择目标设备和日志类型（目前支持的日志类型有verbose、debug、info、warn、error和assert），并可根据需要在输入框输入日志关键字，然后点击"获取日志"。 说明
   >
   > 日志可实时展示500条，下载25000条。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/3CJTxBLhSD2QftbeogvSmg/zh-cn_image_0000002718929762.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8169C2CD32CD60C72009E6DCD1B632BCDBE8362D99B7547960C53B32B8EFE06F "点击放大")
3. （可选）获取到相关日志信息后，您可点击"停止"终止日志获取，或点击"导出日志"将获取的日志保存至本地。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/NLlEfeB4Rb6VUw4eW8KEpA/zh-cn_image_0000002718929734.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F43266082B56DE247BA31D0F10DCA75D3F496F9AA12FBA22A81BB7BE9A1D72DF)

## 释放设备

当您申请的调试设备的使用额度未用完时，您可手动释放设备。设备提前释放后，系统会按照实际使用额度进行结算。

### 释放单一设备

当调试中的设备数量大于2台，且您不再需要对其中某一台设备进行调试时，您可手动释放该设备。
> 说明
>
> * 一帧多屏调试场景下，至少需保留2台设备进行调试。
> * 不允许删除主机设备。如需删除主机，可先将某台从机设备切换为主机，再进行删除操作。

1. 在调试界面，点击待释放的设备图框上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/2x9_ZQ5oRCuG3jWmtkRXzQ/zh-cn_image_0000002718929730.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F90863ED3408336496994DA71B89BB4D40C121B4738660DAB30DCF07A130B6C7)图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/3sHj58NjT5OcDGUC5_64BQ/zh-cn_image_0000002748529529.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3AF4AC965DCB3585FF8243665D158A2B136202C2CAB863F8782690F9087A252 "点击放大")
2. 在弹出框中点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/oo9J1NsCQs6D-Vm93L6E2w/zh-cn_image_0000002719089676.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0402885C9B97FEFD421C5B3DB1E0600C14362B8EC4CCA95B1E1E1EEF833580B4)，即可释放该设备，您可看到释放的设备将从调试界面中移除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/9blSF63uRlOl4-GoXEB-yA/zh-cn_image_0000002719089646.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4199C5CD56EC997C1115C0EAB6BAD584B47C334F0F510DFC0B781D9C697FF07B)

### 释放所有设备

1. 在调试界面中，点击右上角"停止测试"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/mq0sd-_7QbGuDJhcujdaIQ/zh-cn_image_0000002748529527.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C47EFF7BD297BC4CD3D083C62021EC6D8A8043A4F3FA5AE94DBACA4AE02467AD "点击放大")

2. 在弹出的提示框中点击"确定"，即可结束调试并释放所有设备，页面随即跳转回云调试主界面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/e4OH7og7QCq9l2KmDGvU5A/zh-cn_image_0000002748609621.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=79F8D98776A3BE1D5F8E4309CE0B7CA747DBF3E969ACD7BBA8C99C4CB3129AD4)


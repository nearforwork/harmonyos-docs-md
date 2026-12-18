# 调试应用

通过云调试服务，您可以在不同HarmonyOS 5及以上设备上调试HAP/APP格式的应用，从而提前发现并解决问题。
> 说明
>
> 在本场景下，如无特殊说明，"应用"所指代的对象包括HarmonyOS 5及以上应用和元服务。

## 前提条件

* 调试应用前必须先[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-0000002254916518)。
* 请准备好已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)的debug或release版本应用包，且应用包大小不可超过4GB。

## 上传应用

1. 设备初始化成功后，系统将自动进入"单机调试"页面。若您申请的设备为折叠电脑，请勿切换至"显示器模式"，因为该模式会导致网络中断且无法进行其他操作，请点击"确定"继续调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/Phyu3boaQveWQQ0uJJTYDw/zh-cn_image_0000002789635870.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=624EE51775A17F5CCEC85EEFDA5DA5B124768BB96A4FCAB7046E600554BB4A1F)

2. 点击右侧区域"应用"页签下的"本地上传"，上传本地待调试的应用包。上传完成后，应用自动安装。应用安装成功后，您可在左侧设备区域查看安装完成的应用。 您还可以在"我的信息"页签下上传应用，具体操作方法请参见[管理应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-manageapp-0000002578460771)。

   > 说明
   > * 当前支持上传和安装已配置签名信息的debug和release版本应用包，暂不支持In-house应用。若应用包未配置签名信息，将被系统拦截，无法上传。
   > * 上传应用包时，系统会对包名、版本和SHA256进行重复性校验。允许上传具有相同包名和版本但SHA256不同的应用包。如果待上传应用包的包名、版本和SHA256与已成功上传的应用包完全一致，则无法上传并弹框提示您。
   > * HAP和APP格式的HarmonyOS应用在真机设备上安装完成后均会自动打开，无需您手动操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/fmDNmlkfQ1WaD_4mGRpLHg/zh-cn_image_0000002789795742.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=01223D32E09060184FA0E2A9D1B523B4B9442380A90E7EC230B1319D04E29EB0 "点击放大")
3. （可选）如果应用安装失败，您可点击提示框中的"参考文档"查看问题解决方法。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/qVbARXrRQ1uFBjndLuCC6A/zh-cn_image_0000002789635950.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DE8CD65540BF59FDA41B0B12379F474A05CB5DA3E51B29934CE4B0E011C34A3)

## 调试说明

目前支持以下两种方式调试应用，请根据实际需求选择：

* 方式一：[PC上调试应用](#section081042915213)

  应用安装完成后，您可以直接在"单机调试"页面通过鼠标滑动、点击等操作来调试应用。
* 方式二：[扫码在本地手机上调试应用](#section164431443104)

  应用安装完成后，将鼠标悬停在"单机调试"页面的二维码上，然后在您的手机上左滑进入负一屏界面，触摸右上角按钮扫描二维码，将调试界面投屏到您的手机上进行调试。

### PC上调试应用

完成应用安装后，返回"单机调试"页面，您可在左侧设备区域通过鼠标滑动、点击等远程操作调试设备，了解应用的运行和使用情况。

您还可以在右侧区域的不同页签（基于所选调试设备动态刷新）中，根据实际需要进行其他调试操作：

* 应用：您可以手动安装或删除已上传的其他应用。
* [控制参数](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-location-0000002289516745)：您可以通过控制参数面板与调试设备进行交互，支持剪贴板同步、打开网页、推送图片至调试设备、Shell脚本调试和模拟定位等操作。
* [截屏](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-capturescreen-0000002254916522)：当您在调试应用过程中遇到需要保存的特殊场景信息时，可以通过截屏功能保存场景界面，方便后续定位问题。
* [HiLog](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-viewlog-0000002289629825)：您可以在线查看和导出设备运行期间的系统日志和应用日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/pzdZ31R_RvWDnUg8e0ufHA/zh-cn_image_0000002818955315.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1A25E9AA86B6AD7AB06334FD9D944DB4BD392CE1772C880893E80524A16A25A "点击放大")

**界面按钮说明**

|按钮位置|样式|功能名称|功能介绍||
|:-----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------|:-|-|
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/gVgcEajJTc-heNP6bkS7Cg/zh-cn_image_0000002818955211.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F386FB50467E3DFBDBDCE6A9A6D2DD110C989E7FFE2352FCC3939F7CF5B895AD)|设置权限|点击该按钮申请设置权限后，系统将开放已申请调试设备的部分"设置"功能，例如开启深色模式、切换输入法等。详情请参考[设置权限](#section181007123237)。||
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/qCinJO6cSlmu77LoIgyuiw/zh-cn_image_0000002789635872.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=078139A0B79A3A6F1DEBE1C5EF5C53A39AA2EF09027DB1C1549FCA812D957371)|设备报障|调试过程中，如遇调试设备发生故障，可点击该按钮进行反馈。||
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/_mHZxN84RYCtrwU7CUzEfg/zh-cn_image_0000002789635934.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABED14E860A3E45467682BC45C9FA55D4482690A0BC674F4A5C6ED7A8CE249FF)|停止测试|在单次调试时长未用完时，可点击该按钮手动释放设备以提前结束调试，系统将按照实际使用量进行扣费结算。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/evA4vGp1TpaFSPCbCoEbsw/zh-cn_image_0000002818835207.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B73CCDDE74012643B25CF03C79732C23B64CE69E95195B3B006C3986D70583EE)|多设备切换|在调试界面切换想要调试的设备。系统最多支持同时打开两个窗口，申请两台设备进行调试。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/LblnsbyrTBqBd2OQ_D2vrA/zh-cn_image_0000002789795788.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=02091269FDD39499FDCB43C72016FFDEA6CF9C7F41213CDC110E1C6EFB0C266D "点击放大")|显示设备详情|显示当前调试设备的基本信息，包括设备型号、系统版本等。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/zutvWP0yS2-Q6HB-fghMdA/zh-cn_image_0000002789795760.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6E41BA08CFE533C5EE64D9867C0ABED2D14A6E1F2BD30DDC310AC2517783D99)|切换设备分辨率|根据需要选择设备分辨率，分辨率选项包括：流畅、标清和高清。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/fHnwakSqQYuWJl1CNE9XYg/zh-cn_image_0000002818955117.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C89D6C1E9D6701BA90F96B0B6F4AED46AF42421E4561AEE8FF5285E4C79820F2)|放大|放大设备界面。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/GsiCOW0tRVW4Y4vFCuN_IA/zh-cn_image_0000002789635976.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E71204AB4A2364AC5CE0C322A6A293239900BD650FEB10CBDA61C12AF7FD45)|缩小|缩小设备界面。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/0wu-5yglRbSxE4Hc58JWyQ/zh-cn_image_0000002789795920.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=26DF607F2F0F23DE1F3033CB32653A7D01049C2EFAF213C4C5209D69EC78CA4D "点击放大")|按钮组|点击后，将展示按钮组中包含的各个按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/mkQQD8pxRPCNsSmlsO1HpA/zh-cn_image_0000002789635984.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=919275E26EFB7699CCA95915CECB5672C0EE94A18AE705D00DF780C80302D349 "点击放大")|内屏|以内屏展示调试界面。 **仅选择阔折叠手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/XsLnElrGQ4WsvMFn0jeIhA/zh-cn_image_0000002818835219.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E044A134CC1A5E8AA520F4D177EF53565FC2E3C4BDC2FF174A64221A8BA6EF69 "点击放大")|外屏|以外屏展示调试界面。 **仅选择阔折叠手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/XXQAF2cLQKyXKyUqUmT_9Q/zh-cn_image_0000002789795856.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B3A1DCBB29B71F95CB271B60284B1944EB0127009298A1A98A3F0AAD60B8833)|内屏|以内屏展示调试界面。 **仅选择内折叠手机、双折叠手机或折叠电脑调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/PFBKIuxTQN-BOjN70_DbaQ/zh-cn_image_0000002818835199.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0E5A25B325AC7A2F93DF6C5413915631496F655B007E7E8023921AD5F9199D7)|外屏|以外屏展示调试界面。 **仅选择内折叠手机、双折叠手机或折叠电脑调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/5HMBhTCbRtm3GM1CctqoZg/zh-cn_image_0000002818955257.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB26AC4277E76C3DD6DAF76F07ABBD9B4365C8072541095362B3CA79D1BD5B0B "点击放大")|三屏态/三屏|手机完全展开，以全屏展示调试界面。 **仅选择三折叠屏手机（例如Mate XT系列）调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/r9G2PIAmTWWojRyJ28Qcsw/zh-cn_image_0000002818835323.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A751D73F0213632E3F1B492F7B3D140C1D4F213528E96E6A0CA1D2EF9F24F1D "点击放大")|双屏态|手机左右两块翼板向内折叠，以内屏展示调试界面。 **仅选择Mate XT或Mate XTs型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/RfnlTX9gSiawaEj9D8t8ow/zh-cn_image_0000002818955137.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF49BF06EA384CB8EEB0119AF7AEF2D05D7578A18E841CA927F9B32CBA4ED2EF "点击放大")|单屏态/单屏|手机完全折叠，以外屏展示调试界面。 **仅选择三折叠屏手机（例如Mate XT系列）调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Ne-aRbAaS_CkIklbNBE4KQ/zh-cn_image_0000002789635944.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B65478823550CB60AD508A8A8C7AF906B37645E78E0A5E92EF2FB70981D6EF9D "点击放大")|左折叠右展开|手机左边两块翼板折叠，只展开右边翼板，以右边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/8DeUpCNHTMGaHYv9qa9o2g/zh-cn_image_0000002789635806.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=86ADB9D2222D81B55E0C464A81B538DAFEB4F8DDF9D6C52F57E789B3EC3DFDE8 "点击放大")|左展开右折叠|手机右边两块翼板折叠，只展开左边翼板，以左边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/ynKnwiUMSuWxz_IxXxfp9A/zh-cn_image_0000002818955321.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=597071AE1C40BFF3D314FCC202B23EFA6166E858A058056D27180CCBC3508469 "点击放大")|左半折右展开|手机左边翼板半折，右边两块翼板展开，以中间内屏和右边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/bLDSr1U1RfK213Xy_pqeSA/zh-cn_image_0000002789635874.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C293F52CDA4B03F77350EA3D93E4A3497E1BF6E7FB8B170BE9278CC9810A7CF2 "点击放大")|左展开右半折|手机右边翼板半折，左边两块翼板展开，以左边内屏和中间内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Og03XPKoQzOy9x0CYIipNA/zh-cn_image_0000002789635990.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6994601A1B8B5B0DDD306E309FAB0508438921CE551411AB080F8973EC0EA92A "点击放大")|左半折右折叠|手机半展开并反向立在桌面上，以外屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/uxBf7tcbQZ2sE5WLlYAopQ/zh-cn_image_0000002789795864.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9EECCDEC916DC15C54A963C3F9595D859A8DC03B0075318BB172522C7147262)|获取控件树|由于隐私安全的限制，登录界面不会显示屏幕内容。您可以通过点击该按钮启动辅助控件绘制功能，系统将自动绘制与登录相关的控件，以帮助您完成账号登录。详情请参见[使用获取控件树按钮完成登录](#section1851413117162)。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/NLqTVDUcQZCfte2tK1NCvg/zh-cn_image_0000002789795792.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB71F5BFFA05B9C59BD7FD5CE127A09227CAAB06E7ABFFCCC886B2CE7B18F90F)|逆时针旋转|根据实际情况切换横屏或竖屏。 > 说明 > 在不支持旋转的界面，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/WBR9vVMNRXe_jCaY4QxQEA/zh-cn_image_0000002818835245.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B89B5EF46391B537950D514A28DEE44C0374C5E80AFF1744F5FD5DB258E3ABB4)"，界面右上角会提示"不支持屏幕旋转"。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/FN7BbW0wTSmdlPkKR2Iung/zh-cn_image_0000002789795812.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E77FF78AE32F324B201DB7B6F7EDEFFCAA00982AB186C1F293A1D7BE85036B26)|顺时针旋转|根据实际情况切换横屏或竖屏。 > 说明 > 在不支持旋转的界面，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/LHltebPQTA6TZ4wKvaxz3w/zh-cn_image_0000002789635954.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=391F569C425E637F2FCFDC179B232F0B3738E8AB4391235CE628ACD88D238157)"，界面右上角会提示"不支持屏幕旋转"。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/bHGgrFkkRFaR0vyI2SOZtA/zh-cn_image_0000002818955149.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F97D5B612BD7342F391BF129D5B9B8D3DC6332FDB1F059A4AAE89586B5F10F19)|双指捏合|在某些特殊场景下，例如地图或图片处理类应用，当需要使用捏合功能时，请点击此按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/G9tJiN5ERSuRFHpRVCwktw/zh-cn_image_0000002789795914.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=81EF7A9099E651FE3651302ECC69ADE0CCEF2B87AC4AFACF8B28790F4F472F35)|双指展开|在某些特殊场景下，例如地图或图片处理类应用，当需要使用展开功能时，请点击此按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/AKsPalmITYWRcF4yS6O36g/zh-cn_image_0000002789635912.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC65065A548B80A89F29F4885ADFC3C9E52F731DFF131553A3964AA2BC94B8A7 "点击放大")|截屏|对调试设备界面进行截屏。 调试过程中可在调试界面右侧的"截屏"页签查看截图。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/98i0v-5zQyetxEwRORnG2w/zh-cn_image_0000002789795878.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2B177F63BB8575C52B5DC8B46C35F301FC80385DD5C366C86F7772B6BE8D1DB)|电源|使设备立即进入黑屏状态或是从黑屏状态唤醒。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/SLflqgXkTr-fyN15aETQpQ/zh-cn_image_0000002789795838.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B19DA466FD3A22C708DAC4CB5ED68F6A7EDBC0F91C577C3B423BAB9457C0D5)|返回主页|使设备从当前操作界面返回主页。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/6U5YCvs1QxCknxohJADGEw/zh-cn_image_0000002818955103.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC68D13A5469607CB783634FE1D91699F92AB799E9D37992FE74EC5C4EDF3662)|返回|返回上级界面。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/w-52t8a6SJyz9pmZk51J7w/zh-cn_image_0000002789795834.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=691D15347B24175FAE3B1EEAD2EC4F5584665D21455F663B4E9E64DFABDB3E48)|安装|手动安装已上传应用。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/p2uMFWgvSSantGYarGPpTg/zh-cn_image_0000002818955199.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F46044F8FA2DE4A463466855A3DA76E71BDE01F9F51EE676B22DE450DAF4A4C)|删除|删除已上传的应用文件。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Bkquwpo8Qpa1Q2As7hEUxw/zh-cn_image_0000002789635982.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=51F68872C7A4384705821AD1B5FC0125C5F3E72E390A8B5207E7523BA26F8331)|更多|显示已上传应用的基本信息，包括文件大小、上传时间和API Level信息。||

### 扫码在本地手机上调试应用

1. 应用安装完成后，返回"单机调试"页签，将鼠标悬停在二维码上。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/9QOTPj1NSFGeBEuYJuOSLQ/zh-cn_image_0000002789795722.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=776DA02AEFB34C744AB1E5FE408946C4E56B394510EC8F28D50F44C17DBDD424 "点击放大")

2. 左侧设备区域将显示完整的二维码。此时，您可以在本地手机上通过开发者联盟APP扫描二维码，或向左滑动进入负一屏界面，然后触摸右上角按钮进行扫码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/kOL89wWMSOmygxAyfb89rQ/zh-cn_image_0000002818955151.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=48844F5FEEB2E7B0497ADE524DC3088B724B74619702F46EEAA99BE6AD5409CC "点击放大")

3. 当左侧设备区域显示"远程手机操作中..."时，表示调试界面已成功投屏，您即可在本地手机上的浏览器H5页面调试应用。 注意
   >
   > 当您在手机上调试应用时，PC上"单机调试"页面右侧的应用、控制参数、截屏功能将不允许使用。如果您需要上传其他应用软件包、使用控制参数面板调试或者截屏等，可以点击左侧设备区域的"断开"，系统将停止投屏并恢复应用、控制参数、截屏相关功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/RCEANJyaRvScguJSSeBNRw/zh-cn_image_0000002789635972.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA9D72925AC14D4FF208C3D6CCF399374B8C8B7208EFA3B686BCE55F1BB72AC8)
4. 当手机调试界面提示您调试时长不足2分钟时，如果您需要继续调试，请返回PC端延长调试时间。延长调试时间详情请参见[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-0000002254916518#ZH-CN_TOPIC_0000002818954461__li14407164912614)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/IxeRWcSmQ9K5VCFHQkkoXg/zh-cn_image_0000002789635824.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6E914C2EF5C484BF3322793DF9A2CB33EFD638096BF83332E7F1DB7BFEDBFBE "点击放大")

## 使用获取控件树按钮完成登录

在应用调试过程中，由于隐私安全的限制，当系统检测到进入登录界面时，会显示黑屏以避免展示屏幕内容。您可以按照以下步骤完成登录：

1. 当进入登录界面出现黑屏时，调试界面会弹出提示框，请点击"启动"。若未自动弹出提示框，是由于个别设备存在差异所致，请点击左侧设备区域的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/US-LckHMSBqRivche-JN9g/zh-cn_image_0000002818835189.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3E898E65389926F84BFB617B6766A9E46078E19BF043F6A7A6D9BDCE3F1B477)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/g0OJpk3XTpuu79V_Ysbu_g/zh-cn_image_0000002818955107.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DFE7DF403D274D02E4196EA98CB79830AD02B8A3FEBFC5A6747202C1A9CDDAB "点击放大")
2. 系统将启动辅助控件绘制功能，设备界面会绘制出账号、密码/验证码等控件，展示效果类似如下图。此时，您可以输入账号相关信息进行登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/hKDnfFYgRJO2aEP13QeqQA/zh-cn_image_0000002818955131.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C75A0C026036B97D2240FE132ED6796268B07AA2A372EBFAF0408B9B7F234F84 "点击放大")

3. 登录成功后，设备调试界面会自动完成刷新，界面显示将恢复正常。此时点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/SqhLsYz5Sk2YThHTCETVdw/zh-cn_image_0000002789635994.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFF8C82992E2FA4D8F0F2D30773FE213731A35B85A1D0974C15570705AEA033A)按钮可以去除设备界面的绘制控件。

## 设置权限

为满足开发者的日常调试需求，云调试服务对远程真机设备开放了部分"设置"功能，例如开启深色模式、切换输入法等。在修改远程真机设备的系统设置之前，请先按照以下步骤开通设置权限。

1. 在调试界面，点击右上角的"设置权限"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/IyA7H_6TSDSBMb92tTp7Sw/zh-cn_image_0000002789795884.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C2CBD93DB7466AF8276A4B5F7F8FF3AD77AAFA1ECA855CE67C845C446D91B4B "点击放大")

2. 请仔细阅读"设置项权限申请说明"弹窗中的远程真机使用规范说明。如确认需要申请设置权限，请勾选选框，然后点击"申请权限"。 说明
   > * 基于安全风险考虑，开通"设置权限"后，云调试服务仅开放部分"设置"功能，以下高风险操作仍被禁止：设置锁屏密码、登录/修改华为账号、管理云空间、开启设备锁/查找设备、尝试Root、自行升级或降级设备操作系统版本、恢复出厂设置或刷机，以及其他任何因非正常使用行为导致设备无法恢复或严重影响后续用户使用的不可逆操作等。
   > * 每日申请设置权限的次数上限为10次，以账号为维度计数。规则如下：
   >   * 统计周期：自然日（00:00~23:59），以北京时间为准。
   >   * 计数规则：以点击"申请权限"按钮的时间为准，每成功申请1次计数加1。
   >   * 重置规则**：**每日00:00自动重置所有开发者账号的申请次数。
   >   * 权限有效期**：**单次调试结束后，权限将自动收回。如需再次进行设置操作，需重新申请权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/6Bvw-bG0SuWcz78QMlu3Wg/zh-cn_image_0000002818835233.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D268EADB41C23D7C14111DFEEFF0BC4CE62A55A37C309299DAC5B719335766C)
3. 当调试界面顶部出现"权限申请成功"提示时，表示设置权限已申请成功，您即可在左侧设备区域进入系统"设置"界面进行操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/DoYGBgsSR7yxfab_qByVIA/zh-cn_image_0000002789795904.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=970BF8B883C2E0496041DDE08E4344E74F1A35406C2AD302AC65164CFD7EF769 "点击放大")

## 释放设备

当您申请的调试设备的使用额度未用完时，您可手动释放设备以提前结束调试，方法有如下两种：

方法一：

1. 在调试界面，点击右上角的"停止测试"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/1FufF0p-Tsi7PPa9PorXHQ/zh-cn_image_0000002789795814.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=563B183A57FB0F313CAD68FF0525F7DA48568894DFBE0CD4DA0F2D18057CFD76 "点击放大")

2. 在弹出的提示框中点击"确定"，即可结束调试并释放设备，页面随即跳转回"机型选择"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/_wYb-4XxTQOi4bN2CSQ6rw/zh-cn_image_0000002789635822.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFED6181E426848D850ED9F7D87BF598D06D47691FC808E9B0B5032AA85B3F7C)

方法二：

1. 在云调试服务下"我的信息"页面，点击"单机调试"。
2. 在"设备列表"下，点击想要释放设备"操作"列的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Z-eHqHgtTMKGgX8IpyQvJw/zh-cn_image_0000002818955217.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBD99350A8EC60672B55F8030EC69BA90775246EE57EC40180939B0AC0762AAC)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/qutmXdNHTrGV4RQLKYz8AQ/zh-cn_image_0000002818835221.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A2D45A3E8146A6927178B105CD1E3DE8DC0C6B212A1ED28D9E93B83D41E6FE "点击放大")
3. 在弹出的提示框中点击"确定"，即可结束调试并释放设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/oAPEQlmTTuSCLfnB6RaCrA/zh-cn_image_0000002789635916.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD8AEDE800CB83499C98A08E7AD0204A850C097FFA1F3F2CAF5FEAFE301D85B1)

## 设备报障

如果您申请的设备存在故障，您可以通过设备报障告知我们。

1. 在调试界面，点击右上角的"设备报障"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/HW6uHS28STmXiRSrgvMt3Q/zh-cn_image_0000002789635918.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8040F91BA69DCD1F22E959F2AA16D37C82E1723F06677E7A462524EE411B3779 "点击放大")

2. 在"设备报障"弹出框的文本框中输入故障原因后，点击"确定"。收到您的报障后，技术人员会尽快处理。 说明
   >
   > "故障原因"长度为5-100个字符，仅允许包含中英文、数字及以下特殊字符：~$@#%&*/()（）《》-+_，、：:。,!.?？=或空格。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/THobuzlnSR6IOkOiR3AOow/zh-cn_image_0000002789795868.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C15EFE586989C2E80E5A8A9D2CE939CF167880D09974FBA7EE059B99F053C50)


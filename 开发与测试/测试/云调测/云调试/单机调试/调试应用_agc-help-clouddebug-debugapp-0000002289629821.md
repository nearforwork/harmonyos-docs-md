# 调试应用

通过云调试服务，您可以在不同HarmonyOS 5及以上设备上调试HAP/APP格式的应用，从而提前发现并解决问题。
> 说明
>
> 在本场景下，如无特殊说明，"应用"所指代的对象包括HarmonyOS 5及以上应用和元服务。

## 前提条件

* 调试应用前必须先[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-0000002254916518)。
* 请准备好已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)的debug或release版本应用包，且应用包大小不可超过4GB。

## 上传应用

1. 设备初始化成功后，系统将自动进入"单机调试"页面。若您申请的设备为折叠电脑，请勿切换至"显示器模式"，因为该模式会导致网络中断且无法进行其他操作，请点击"确定"继续调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/Phyu3boaQveWQQ0uJJTYDw/zh-cn_image_0000002789635870.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D70445909ED06D0834669BBAABD3B7DEF007B82B1012440A7AA131CB64824FD0)

2. 点击右侧区域"应用"页签下的"本地上传"，上传本地待调试的应用包。上传完成后，应用自动安装。应用安装成功后，您可在左侧设备区域查看安装完成的应用。 您还可以在"我的信息"页签下上传应用，具体操作方法请参见[管理应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-manageapp-0000002578460771)。

   > 说明
   > * 当前支持上传和安装已配置签名信息的debug和release版本应用包，暂不支持In-house应用。若应用包未配置签名信息，将被系统拦截，无法上传。
   > * 上传应用包时，系统会对包名、版本和SHA256进行重复性校验。允许上传具有相同包名和版本但SHA256不同的应用包。如果待上传应用包的包名、版本和SHA256与已成功上传的应用包完全一致，则无法上传并弹框提示您。
   > * HAP和APP格式的HarmonyOS应用在真机设备上安装完成后均会自动打开，无需您手动操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/fmDNmlkfQ1WaD_4mGRpLHg/zh-cn_image_0000002789795742.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A057674311E48F51F441F092D1BA4B562C3B0FF6FFEF51F6934D585C329B16FE "点击放大")
3. （可选）如果应用安装失败，您可点击提示框中的"参考文档"查看问题解决方法。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/qVbARXrRQ1uFBjndLuCC6A/zh-cn_image_0000002789635950.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=001C757D23D5AEBE974B16AAE49DD30945CDBE6B4E88FDE9CE28EA0B9B3E72B7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/pzdZ31R_RvWDnUg8e0ufHA/zh-cn_image_0000002818955315.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC53329167D9ECD07ECF79BEC261C68B9DC3A5F8F8EDAEB8A45C405CA07BBCA7 "点击放大")

**界面按钮说明**

|按钮位置|样式|功能名称|功能介绍||
|:-----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------|:-|-|
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/gVgcEajJTc-heNP6bkS7Cg/zh-cn_image_0000002818955211.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A74E2B050BC064C702F07CBF21574B815F485E60CF9A5350DBBE651015C0FE28)|设置权限|点击该按钮申请设置权限后，系统将开放已申请调试设备的部分"设置"功能，例如开启深色模式、切换输入法等。详情请参考[设置权限](#section181007123237)。||
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/qCinJO6cSlmu77LoIgyuiw/zh-cn_image_0000002789635872.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3756D0DD7DF7EDD1A4485343BED66731F033183E4DA5CB613132DC27268716B9)|设备报障|调试过程中，如遇调试设备发生故障，可点击该按钮进行反馈。||
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/_mHZxN84RYCtrwU7CUzEfg/zh-cn_image_0000002789635934.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=15B2DDAF24118E173CD9F10F5E2197BA42769F7D20D670A101F37602EE24911F)|停止测试|在单次调试时长未用完时，可点击该按钮手动释放设备以提前结束调试，系统将按照实际使用量进行扣费结算。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/evA4vGp1TpaFSPCbCoEbsw/zh-cn_image_0000002818835207.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B2B3DFA45BF0989A166CBF04863250E7608657AD0F76E91B809F0102DC4A024)|多设备切换|在调试界面切换想要调试的设备。系统最多支持同时打开两个窗口，申请两台设备进行调试。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/LblnsbyrTBqBd2OQ_D2vrA/zh-cn_image_0000002789795788.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=85548E8BADB06173FB15DBBFC44B401C1591C9D50A13B497113A8EC98660D907 "点击放大")|显示设备详情|显示当前调试设备的基本信息，包括设备型号、系统版本等。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/zutvWP0yS2-Q6HB-fghMdA/zh-cn_image_0000002789795760.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=30F187A02E3A6A5601D759F7BD3D35BD681003858D99153DDF56F596BC5ADDEF)|切换设备分辨率|根据需要选择设备分辨率，分辨率选项包括：流畅、标清和高清。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/fHnwakSqQYuWJl1CNE9XYg/zh-cn_image_0000002818955117.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=11DC18E39083CB143EE85BF87DC5EABBFE78F34209B7E62D00A5E05FF1A0DC6C)|放大|放大设备界面。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/GsiCOW0tRVW4Y4vFCuN_IA/zh-cn_image_0000002789635976.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A5F43871B790A7206878DC7F91F35C450C792608F4E9BAED48D72BBB07A3E98)|缩小|缩小设备界面。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/0wu-5yglRbSxE4Hc58JWyQ/zh-cn_image_0000002789795920.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C9C9E87EB3B731B68AE7CC7001C5D6501355B4E590DD5E66705FE0F13379BDD "点击放大")|按钮组|点击后，将展示按钮组中包含的各个按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/mkQQD8pxRPCNsSmlsO1HpA/zh-cn_image_0000002789635984.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F93BC2244C4FD136E23E0F6F12F201F1B1622692455563C03A951399D1BE0294 "点击放大")|内屏|以内屏展示调试界面。 **仅选择阔折叠手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/XsLnElrGQ4WsvMFn0jeIhA/zh-cn_image_0000002818835219.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2157E5D570F07FD8743424F41125647FE89180E02A55DD12CBF8E4B234B9AAA0 "点击放大")|外屏|以外屏展示调试界面。 **仅选择阔折叠手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/XXQAF2cLQKyXKyUqUmT_9Q/zh-cn_image_0000002789795856.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C3F7FC4E4FFE2CA4F6F21F698B8F713FA334257514B611ED9B4C796A3F20546)|内屏|以内屏展示调试界面。 **仅选择内折叠手机、双折叠手机或折叠电脑调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/PFBKIuxTQN-BOjN70_DbaQ/zh-cn_image_0000002818835199.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3BE0EC26A201C82FC8EDE300E50551617E22F1359317C85453F60977173DCD4)|外屏|以外屏展示调试界面。 **仅选择内折叠手机、双折叠手机或折叠电脑调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/5HMBhTCbRtm3GM1CctqoZg/zh-cn_image_0000002818955257.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=518F965258978CC0222AC9A09855923DC6882625ADA08D372FDF0ABB0434B234 "点击放大")|三屏态/三屏|手机完全展开，以全屏展示调试界面。 **仅选择三折叠屏手机（例如Mate XT系列）调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/r9G2PIAmTWWojRyJ28Qcsw/zh-cn_image_0000002818835323.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5974314107F86EC35377600A7E0DFA2F7373410682DCD50595CBA970B62F82E "点击放大")|双屏态|手机左右两块翼板向内折叠，以内屏展示调试界面。 **仅选择Mate XT或Mate XTs型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/RfnlTX9gSiawaEj9D8t8ow/zh-cn_image_0000002818955137.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F37356A4000FB5D1A9C410C9FC1C06662B9A7C7F6BDD3158DF2FD7D1896500F6 "点击放大")|单屏态/单屏|手机完全折叠，以外屏展示调试界面。 **仅选择三折叠屏手机（例如Mate XT系列）调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Ne-aRbAaS_CkIklbNBE4KQ/zh-cn_image_0000002789635944.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1B09B10AD9A7AE459670CDB9C2D32087D7BE3C93E7FD622BE897E42C2686976 "点击放大")|左折叠右展开|手机左边两块翼板折叠，只展开右边翼板，以右边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/8DeUpCNHTMGaHYv9qa9o2g/zh-cn_image_0000002789635806.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF4BEE9832148A251E1E37375600E3BA43ED696337D82FDBDFD1E7D70071617A "点击放大")|左展开右折叠|手机右边两块翼板折叠，只展开左边翼板，以左边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/ynKnwiUMSuWxz_IxXxfp9A/zh-cn_image_0000002818955321.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E2AA2D5DA24E2626B173BA2B2492E0C2D01AA727692E7AF661F9D2B26119A87 "点击放大")|左半折右展开|手机左边翼板半折，右边两块翼板展开，以中间内屏和右边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/bLDSr1U1RfK213Xy_pqeSA/zh-cn_image_0000002789635874.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1005DF2BECF895DAEC0EF515B80D92BF9A9AF0556BE1C283255FB2BADEA793C6 "点击放大")|左展开右半折|手机右边翼板半折，左边两块翼板展开，以左边内屏和中间内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Og03XPKoQzOy9x0CYIipNA/zh-cn_image_0000002789635990.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=288138BA8038A82701B9EC99F7162FFE6DBD868BDBF8EEDC3448B2D0D3BE83B5 "点击放大")|左半折右折叠|手机半展开并反向立在桌面上，以外屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/uxBf7tcbQZ2sE5WLlYAopQ/zh-cn_image_0000002789795864.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFDF44F7ECF987B9CACD109BDD04C4854EDB97059C0BB95AF44C63AFC12E5C66)|获取控件树|由于隐私安全的限制，登录界面不会显示屏幕内容。您可以通过点击该按钮启动辅助控件绘制功能，系统将自动绘制与登录相关的控件，以帮助您完成账号登录。详情请参见[使用获取控件树按钮完成登录](#section1851413117162)。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/NLqTVDUcQZCfte2tK1NCvg/zh-cn_image_0000002789795792.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDE6A13E7F79EEDB5F439A78C16AFBE631565E5050615ACBA7D5C20CA79F81B3)|逆时针旋转|根据实际情况切换横屏或竖屏。 > 说明 > 在不支持旋转的界面，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/WBR9vVMNRXe_jCaY4QxQEA/zh-cn_image_0000002818835245.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE54648AFDB2C8BEF76B18224DED5DCD714914E840E3BFC6D0D2EB72697D86E0)"，界面右上角会提示"不支持屏幕旋转"。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/FN7BbW0wTSmdlPkKR2Iung/zh-cn_image_0000002789795812.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=133E24378CA375E5B37479AB9824DB96D5A6DE49BC75EAE30573D1BD6447E437)|顺时针旋转|根据实际情况切换横屏或竖屏。 > 说明 > 在不支持旋转的界面，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/LHltebPQTA6TZ4wKvaxz3w/zh-cn_image_0000002789635954.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3BBCF7AAD5CE9551FFF44EF418496256FD90E996FDBCD71C4E1332EDDDB0F02)"，界面右上角会提示"不支持屏幕旋转"。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/bHGgrFkkRFaR0vyI2SOZtA/zh-cn_image_0000002818955149.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21F7BBC630FF300E799640EFB8014ADC284F722A9F8E9F3D3B2A890C9541A13)|双指捏合|在某些特殊场景下，例如地图或图片处理类应用，当需要使用捏合功能时，请点击此按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/G9tJiN5ERSuRFHpRVCwktw/zh-cn_image_0000002789795914.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9824EE1623F7D54AE24DE4B0DD446D4F1DB3F7CF3EA1820A29C22D5BDF0AAB84)|双指展开|在某些特殊场景下，例如地图或图片处理类应用，当需要使用展开功能时，请点击此按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/AKsPalmITYWRcF4yS6O36g/zh-cn_image_0000002789635912.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F061C8EC3198D1952F10568378A7D5B4A73280A5B401CAF5A6D135558F653D2 "点击放大")|截屏|对调试设备界面进行截屏。 调试过程中可在调试界面右侧的"截屏"页签查看截图。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/98i0v-5zQyetxEwRORnG2w/zh-cn_image_0000002789795878.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D522979D2B17748FC07C2A401B92ABE2ABD225C9C1B3457DE3BB4CE2B0127DB)|电源|使设备立即进入黑屏状态或是从黑屏状态唤醒。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/SLflqgXkTr-fyN15aETQpQ/zh-cn_image_0000002789795838.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F8D5DE194E135316BF804902B600A1102FF0B475AEB5EF89B36BA744BDE71DB)|返回主页|使设备从当前操作界面返回主页。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/6U5YCvs1QxCknxohJADGEw/zh-cn_image_0000002818955103.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCD572D6855A75B7B0D2B6FC862EADE0D79E8E0EF473F1CE67B31FF0B7A49C8F)|返回|返回上级界面。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/w-52t8a6SJyz9pmZk51J7w/zh-cn_image_0000002789795834.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=815F5CB29E5BB2854EB4CA59A928F74D5452C9B3CE853918B1880881F49DB8C9)|安装|手动安装已上传应用。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/p2uMFWgvSSantGYarGPpTg/zh-cn_image_0000002818955199.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=376AB9B96B7FEA8F51B2A49DBDCB2E51FA128DB5CCDFFB4F6E3FD5BCB2D1B538)|删除|删除已上传的应用文件。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Bkquwpo8Qpa1Q2As7hEUxw/zh-cn_image_0000002789635982.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=01E0E078CF3A345C43A443F1B2502EF5A5190179BE3ECA70F46E193DFE855935)|更多|显示已上传应用的基本信息，包括文件大小、上传时间和API Level信息。||

### 扫码在本地手机上调试应用

1. 应用安装完成后，返回"单机调试"页签，将鼠标悬停在二维码上。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/9QOTPj1NSFGeBEuYJuOSLQ/zh-cn_image_0000002789795722.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B19DFDBEE91F0B1F4478309DBD3797C4D5FF0B69F95861EC487BC02ED6AB441C "点击放大")

2. 左侧设备区域将显示完整的二维码。此时，您可以在本地手机上通过开发者联盟APP扫描二维码，或向左滑动进入负一屏界面，然后触摸右上角按钮进行扫码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/kOL89wWMSOmygxAyfb89rQ/zh-cn_image_0000002818955151.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0598DBED708418426211EC4219F17C0FA0089FCA2DC299D4B5442EA6DD1EC33D "点击放大")

3. 当左侧设备区域显示"远程手机操作中..."时，表示调试界面已成功投屏，您即可在本地手机上的浏览器H5页面调试应用。 注意
   >
   > 当您在手机上调试应用时，PC上"单机调试"页面右侧的应用、控制参数、截屏功能将不允许使用。如果您需要上传其他应用软件包、使用控制参数面板调试或者截屏等，可以点击左侧设备区域的"断开"，系统将停止投屏并恢复应用、控制参数、截屏相关功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/RCEANJyaRvScguJSSeBNRw/zh-cn_image_0000002789635972.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A6AF7A9929647FCBE53737CFF728216A8B9349782C555E5B3A9C8A9D40B3DA0)
4. 当手机调试界面提示您调试时长不足2分钟时，如果您需要继续调试，请返回PC端延长调试时间。延长调试时间详情请参见[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-0000002254916518#ZH-CN_TOPIC_0000002818954461__li14407164912614)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/IxeRWcSmQ9K5VCFHQkkoXg/zh-cn_image_0000002789635824.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3B0E842C9B29E0145CC6ED223F01AC0B45E7DF928D2576BD2706201B9AEC3F6 "点击放大")

## 使用获取控件树按钮完成登录

在应用调试过程中，由于隐私安全的限制，当系统检测到进入登录界面时，会显示黑屏以避免展示屏幕内容。您可以按照以下步骤完成登录：

1. 当进入登录界面出现黑屏时，调试界面会弹出提示框，请点击"启动"。若未自动弹出提示框，是由于个别设备存在差异所致，请点击左侧设备区域的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/US-LckHMSBqRivche-JN9g/zh-cn_image_0000002818835189.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C5B19EFD20F02EEBFAE747BC743C1EA24C3E8A4200958A219FB3F77AB878D06)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/g0OJpk3XTpuu79V_Ysbu_g/zh-cn_image_0000002818955107.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CCE0CDDC44613770E36BE6CA5CA044D9620CDF845534254FAD0D5692ED7002F "点击放大")
2. 系统将启动辅助控件绘制功能，设备界面会绘制出账号、密码/验证码等控件，展示效果类似如下图。此时，您可以输入账号相关信息进行登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/hKDnfFYgRJO2aEP13QeqQA/zh-cn_image_0000002818955131.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F0EEF643C71CBD63D32B4D11B4496DE5621A03100A454FE8E3FEC16A3EFFAFB "点击放大")

3. 登录成功后，设备调试界面会自动完成刷新，界面显示将恢复正常。此时点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/SqhLsYz5Sk2YThHTCETVdw/zh-cn_image_0000002789635994.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CD28B82F0A7C86F9216DD4CE49559AEB473330603C382F999FAE7BED3D498B6)按钮可以去除设备界面的绘制控件。

## 设置权限

为满足开发者的日常调试需求，云调试服务对远程真机设备开放了部分"设置"功能，例如开启深色模式、切换输入法等。在修改远程真机设备的系统设置之前，请先按照以下步骤开通设置权限。

1. 在调试界面，点击右上角的"设置权限"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/IyA7H_6TSDSBMb92tTp7Sw/zh-cn_image_0000002789795884.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C31D477574847712BACAD8B6F0AD8A3195C8A04B3C411693EF6D26E1C7677F8D "点击放大")

2. 请仔细阅读"设置项权限申请说明"弹窗中的远程真机使用规范说明。如确认需要申请设置权限，请勾选选框，然后点击"申请权限"。 说明
   > * 基于安全风险考虑，开通"设置权限"后，云调试服务仅开放部分"设置"功能，以下高风险操作仍被禁止：设置锁屏密码、登录/修改华为账号、管理云空间、开启设备锁/查找设备、尝试Root、自行升级或降级设备操作系统版本、恢复出厂设置或刷机，以及其他任何因非正常使用行为导致设备无法恢复或严重影响后续用户使用的不可逆操作等。
   > * 每日申请设置权限的次数上限为10次，以账号为维度计数。规则如下：
   >   * 统计周期：自然日（00:00~23:59），以北京时间为准。
   >   * 计数规则：以点击"申请权限"按钮的时间为准，每成功申请1次计数加1。
   >   * 重置规则**：**每日00:00自动重置所有开发者账号的申请次数。
   >   * 权限有效期**：**单次调试结束后，权限将自动收回。如需再次进行设置操作，需重新申请权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/6Bvw-bG0SuWcz78QMlu3Wg/zh-cn_image_0000002818835233.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA69DC6B3A8B4883AC9A98C189401F1A8AC6821805E6D280532B3361192C9344)
3. 当调试界面顶部出现"权限申请成功"提示时，表示设置权限已申请成功，您即可在左侧设备区域进入系统"设置"界面进行操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/DoYGBgsSR7yxfab_qByVIA/zh-cn_image_0000002789795904.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD8D2C33F1441095CBC215DB45A33D2B668BD374E8623B543400245134D1F44D "点击放大")

## 释放设备

当您申请的调试设备的使用额度未用完时，您可手动释放设备以提前结束调试，方法有如下两种：

方法一：

1. 在调试界面，点击右上角的"停止测试"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/1FufF0p-Tsi7PPa9PorXHQ/zh-cn_image_0000002789795814.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B0B1DEE445F6234BADF6E7F80D4EC5A9047D22A44C9224BD1745FB761C401DF "点击放大")

2. 在弹出的提示框中点击"确定"，即可结束调试并释放设备，页面随即跳转回"机型选择"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/_wYb-4XxTQOi4bN2CSQ6rw/zh-cn_image_0000002789635822.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9106A2722F66CF5C54AE1CCB4FACFED281B717181AB96716D5C7567971C7B44)

方法二：

1. 在云调试服务下"我的信息"页面，点击"单机调试"。
2. 在"设备列表"下，点击想要释放设备"操作"列的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Z-eHqHgtTMKGgX8IpyQvJw/zh-cn_image_0000002818955217.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD70E490EB5DF129A5ED424CC42ED614DD4ECEBB884EB431BF0861A61401DCEA)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/qutmXdNHTrGV4RQLKYz8AQ/zh-cn_image_0000002818835221.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=29FDB79313A3716D4A51C8E0B7C5FC012B55392C7A9225C6BD14D9EEDDDAEF72 "点击放大")
3. 在弹出的提示框中点击"确定"，即可结束调试并释放设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/oAPEQlmTTuSCLfnB6RaCrA/zh-cn_image_0000002789635916.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=52B6AF865478AB4603B9F1B0F935B1C3C836A43C063568FE1445432FD7DBE99A)

## 设备报障

如果您申请的设备存在故障，您可以通过设备报障告知我们。

1. 在调试界面，点击右上角的"设备报障"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/HW6uHS28STmXiRSrgvMt3Q/zh-cn_image_0000002789635918.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB4D57BF6D06A0ABCFCAD02B53F0C727E7581E8DFA46F0C656A212050ECF7842 "点击放大")

2. 在"设备报障"弹出框的文本框中输入故障原因后，点击"确定"。收到您的报障后，技术人员会尽快处理。 说明
   >
   > "故障原因"长度为5-100个字符，仅允许包含中英文、数字及以下特殊字符：~$@#%&*/()（）《》-+_，、：:。,!.?？=或空格。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/THobuzlnSR6IOkOiR3AOow/zh-cn_image_0000002789795868.png?HW-CC-KV=V1&HW-CC-Date=20261221T025430Z&HW-CC-Expire=31536000000&HW-CC-Sign=645B4486F661B553BC6B49BDA079BAD455D2F2872F80461A0ADEE7DFFC6524EA)


# 调试应用

通过云调试服务，您可以在不同HarmonyOS 5及以上设备上调试HAP/APP格式的应用，从而提前发现并解决问题。
> 说明
>
> 在本场景下，如无特殊说明，"应用"所指代的对象包括HarmonyOS 5及以上应用和元服务。

## 前提条件

* 调试应用前必须先[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-0000002254916518)。
* 请准备好已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)的debug或release版本应用包，且应用包大小不可超过4GB。

## 上传应用

1. 设备初始化成功后，系统将自动进入"单机调试"页面。若您申请的设备为折叠电脑，请勿切换至"显示器模式"，因为该模式会导致网络中断且无法进行其他操作，请点击"确定"继续调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/Phyu3boaQveWQQ0uJJTYDw/zh-cn_image_0000002789635870.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB7104C4E469A984433052D91DCEDC408F07F5F9A6C4636AADDFFCA84E3AC2C5)

2. 点击右侧区域"应用"页签下的"本地上传"，上传本地待调试的应用包。上传完成后，应用自动安装。应用安装成功后，您可在左侧设备区域查看安装完成的应用。 您还可以在"我的信息"页签下上传应用，具体操作方法请参见[管理应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-manageapp-0000002578460771)。

   > 说明
   > * 当前支持上传和安装已配置签名信息的debug和release版本应用包，暂不支持In-house应用。若应用包未配置签名信息，将被系统拦截，无法上传。
   > * 上传应用包时，系统会对包名、版本和SHA256进行重复性校验。允许上传具有相同包名和版本但SHA256不同的应用包。如果待上传应用包的包名、版本和SHA256与已成功上传的应用包完全一致，则无法上传并弹框提示您。
   > * HAP和APP格式的HarmonyOS应用在真机设备上安装完成后均会自动打开，无需您手动操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/fmDNmlkfQ1WaD_4mGRpLHg/zh-cn_image_0000002789795742.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DA0974B3EF3A3358210E9A80F7BA73F774BE2AA2CA3EAC630AE327416D58BE6 "点击放大")
3. （可选）如果应用安装失败，您可点击提示框中的"参考文档"查看问题解决方法。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/qVbARXrRQ1uFBjndLuCC6A/zh-cn_image_0000002789635950.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A609F02C2FB08475EC5DEB9EF10ED4BCE663662D956BC94A513270E3F72F4989)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/pzdZ31R_RvWDnUg8e0ufHA/zh-cn_image_0000002818955315.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=27411C9CCA23A10E55E4D6BBA56D32384586B3C2291188BAA6867D3475DE52C8 "点击放大")

**界面按钮说明**

|按钮位置|样式|功能名称|功能介绍||
|:-----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------|:-|-|
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/gVgcEajJTc-heNP6bkS7Cg/zh-cn_image_0000002818955211.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED2E9A3E833EFEE5CCAAE9B9F34F2D0B519C0188FD93D5A827CA3BA72D73F177)|设置权限|点击该按钮申请设置权限后，系统将开放已申请调试设备的部分"设置"功能，例如开启深色模式、切换输入法等。详情请参考[设置权限](#section181007123237)。||
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/qCinJO6cSlmu77LoIgyuiw/zh-cn_image_0000002789635872.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F6F6F55E88475DEB0CAAA94C6F1AE3E22861F32AC982B80EF9B744ACF7AAD57)|设备报障|调试过程中，如遇调试设备发生故障，可点击该按钮进行反馈。||
|**顶端区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/_mHZxN84RYCtrwU7CUzEfg/zh-cn_image_0000002789635934.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCD894ED1524796B46215EA2A7B9249F72A274089751B02A94BFC227282E9BC8)|停止测试|在单次调试时长未用完时，可点击该按钮手动释放设备以提前结束调试，系统将按照实际使用量进行扣费结算。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/evA4vGp1TpaFSPCbCoEbsw/zh-cn_image_0000002818835207.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EB79FE5D8720A6137B7FA7BAFCE3B7FCEA80C0E45DE23CB4B5F80702679E64D)|多设备切换|在调试界面切换想要调试的设备。系统最多支持同时打开两个窗口，申请两台设备进行调试。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/LblnsbyrTBqBd2OQ_D2vrA/zh-cn_image_0000002789795788.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B38A4E66367104106E2290A31FB1EF67227F3AEAE6EAEB94CF146932834CFB2 "点击放大")|显示设备详情|显示当前调试设备的基本信息，包括设备型号、系统版本等。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/zutvWP0yS2-Q6HB-fghMdA/zh-cn_image_0000002789795760.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B61B5DD5EF85E6E8821F6FB8CCD4B18D29AC86F025404D915DF93AD3789C2148)|切换设备分辨率|根据需要选择设备分辨率，分辨率选项包括：流畅、标清和高清。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/fHnwakSqQYuWJl1CNE9XYg/zh-cn_image_0000002818955117.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=36281A1D1DCEC4411E2ECDD400A5A6A39305FE49E0750E0BDB6AF7D9315601A1)|放大|放大设备界面。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/GsiCOW0tRVW4Y4vFCuN_IA/zh-cn_image_0000002789635976.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=646D059CDF52A4B525F597270CC9D00C88D5D42A609BA002CB55BB3C0F23680B)|缩小|缩小设备界面。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/0wu-5yglRbSxE4Hc58JWyQ/zh-cn_image_0000002789795920.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C96348665CA29BEE19A3699649648E2CB662CB87367C4F0BB9BF4394A8319F34 "点击放大")|按钮组|点击后，将展示按钮组中包含的各个按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/mkQQD8pxRPCNsSmlsO1HpA/zh-cn_image_0000002789635984.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CE6BE5FB836C4FB76C8A265E895033F81C0F0E077415D1A9068C78A131773DC "点击放大")|内屏|以内屏展示调试界面。 **仅选择阔折叠手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/XsLnElrGQ4WsvMFn0jeIhA/zh-cn_image_0000002818835219.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D20185C4B6BDCBDF04495F2282252D1D51BEAFECDDE8261E198F3E6FADDADF35 "点击放大")|外屏|以外屏展示调试界面。 **仅选择阔折叠手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/XXQAF2cLQKyXKyUqUmT_9Q/zh-cn_image_0000002789795856.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B1CAD7B441801D414602DF3EFA7B74A103862449F87F4080AD315F135DF2100)|内屏|以内屏展示调试界面。 **仅选择内折叠手机、双折叠手机或折叠电脑调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/PFBKIuxTQN-BOjN70_DbaQ/zh-cn_image_0000002818835199.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=68634AF1750B904A4DE04579E3E2FDD4211569E377460C05ACA66E17EA415E01)|外屏|以外屏展示调试界面。 **仅选择内折叠手机、双折叠手机或折叠电脑调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/5HMBhTCbRtm3GM1CctqoZg/zh-cn_image_0000002818955257.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEACA22FCBA60869A4325C8CF4984A7668AB93FF268C2CF317449A1CC70FC771 "点击放大")|三屏态/三屏|手机完全展开，以全屏展示调试界面。 **仅选择三折叠屏手机（例如Mate XT系列）调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/r9G2PIAmTWWojRyJ28Qcsw/zh-cn_image_0000002818835323.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A27BF6580A31C5FAD16DCFF5A14A439124F1FA7A16BCE44790E92EF1BE63E82 "点击放大")|双屏态|手机左右两块翼板向内折叠，以内屏展示调试界面。 **仅选择Mate XT或Mate XTs型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/RfnlTX9gSiawaEj9D8t8ow/zh-cn_image_0000002818955137.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B513E0A98FEEAB51A2AA3F8C2652D31D350695EBD64A1E2298B71E198530ABF2 "点击放大")|单屏态/单屏|手机完全折叠，以外屏展示调试界面。 **仅选择三折叠屏手机（例如Mate XT系列）调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Ne-aRbAaS_CkIklbNBE4KQ/zh-cn_image_0000002789635944.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=723881A0499004933D15D93CE81905BFA47EEF991405B95FFF6F5EECD61A574D "点击放大")|左折叠右展开|手机左边两块翼板折叠，只展开右边翼板，以右边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/8DeUpCNHTMGaHYv9qa9o2g/zh-cn_image_0000002789635806.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCE7A15307BD36A3759BB76373D287F6FB9C46536F1508DA251A572DAB14DD6D "点击放大")|左展开右折叠|手机右边两块翼板折叠，只展开左边翼板，以左边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/ynKnwiUMSuWxz_IxXxfp9A/zh-cn_image_0000002818955321.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B54BE0294F392C7ACCB36EBEAAC0339ABEFBC8A3EBFF272D65D565B50A3CEBDD "点击放大")|左半折右展开|手机左边翼板半折，右边两块翼板展开，以中间内屏和右边内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/bLDSr1U1RfK213Xy_pqeSA/zh-cn_image_0000002789635874.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1EAD23BFACFBBA17C07AEF8681A7E8E9FEB3C438FFCC63001B3A56A816FD615 "点击放大")|左展开右半折|手机右边翼板半折，左边两块翼板展开，以左边内屏和中间内屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Og03XPKoQzOy9x0CYIipNA/zh-cn_image_0000002789635990.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3513828E449DC371041844759377711CB33EF573B90FCD90EAEAAFB185DE4CA3 "点击放大")|左半折右折叠|手机半展开并反向立在桌面上，以外屏展示调试界面。 **仅选择Mate XT 2型号的三折叠屏手机调试时显示该按钮。**||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/uxBf7tcbQZ2sE5WLlYAopQ/zh-cn_image_0000002789795864.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F149B13ACE9C82E51A95FBE5CF55A3F3679AF848AE15A71ECC0276205365F35)|获取控件树|由于隐私安全的限制，登录界面不会显示屏幕内容。您可以通过点击该按钮启动辅助控件绘制功能，系统将自动绘制与登录相关的控件，以帮助您完成账号登录。详情请参见[使用获取控件树按钮完成登录](#section1851413117162)。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/NLqTVDUcQZCfte2tK1NCvg/zh-cn_image_0000002789795792.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EE5763C1BD1D1829C5B2A7AB48B31008996DAB4DE9FE3E13ABF1F9C0CD18887)|逆时针旋转|根据实际情况切换横屏或竖屏。 > 说明 > 在不支持旋转的界面，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/WBR9vVMNRXe_jCaY4QxQEA/zh-cn_image_0000002818835245.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DB61C88B65741FC416B260CF29E5C19A04ECD142EC3C2639F03FBEDBFF8CC05)"，界面右上角会提示"不支持屏幕旋转"。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/FN7BbW0wTSmdlPkKR2Iung/zh-cn_image_0000002789795812.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5FD945295E003E05B28ABC93E6C483DA0CCD4281BDC19CB40E2A8C6F1526CFC)|顺时针旋转|根据实际情况切换横屏或竖屏。 > 说明 > 在不支持旋转的界面，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/LHltebPQTA6TZ4wKvaxz3w/zh-cn_image_0000002789635954.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CD4D41599C04618962DBD34BDE69BAC1AED367C3C2D56DE9482A1596FAF1376)"，界面右上角会提示"不支持屏幕旋转"。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/bHGgrFkkRFaR0vyI2SOZtA/zh-cn_image_0000002818955149.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=46FE7164D5FA94F93C22F183D86D7A1D4E9777FD632B9419783DA941A96F3EE6)|双指捏合|在某些特殊场景下，例如地图或图片处理类应用，当需要使用捏合功能时，请点击此按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/G9tJiN5ERSuRFHpRVCwktw/zh-cn_image_0000002789795914.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B178301A137EEA24732F96FC4C4D8903E480A98382386DE7D4E2DA438B9F9A2F)|双指展开|在某些特殊场景下，例如地图或图片处理类应用，当需要使用展开功能时，请点击此按钮。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/AKsPalmITYWRcF4yS6O36g/zh-cn_image_0000002789635912.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D96D6934831399ADC832539290BD057404CC3302EACCB34EF0DD268EEE9A70C "点击放大")|截屏|对调试设备界面进行截屏。 调试过程中可在调试界面右侧的"截屏"页签查看截图。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/98i0v-5zQyetxEwRORnG2w/zh-cn_image_0000002789795878.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C7A8DD94D8DECC99B4CC1629C2AB5A048A94CAAAB0413DB437B51DF9C4A4AEE)|电源|使设备立即进入黑屏状态或是从黑屏状态唤醒。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/SLflqgXkTr-fyN15aETQpQ/zh-cn_image_0000002789795838.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=278A7E54BD011DC5762D6EF18F164CA88F85F3AE4836CE676AE9DD223CC09A4C)|返回主页|使设备从当前操作界面返回主页。||
|**左侧设备区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/6U5YCvs1QxCknxohJADGEw/zh-cn_image_0000002818955103.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8378BE6539A86CB67EE8AFE0E1101C3F9AC2756D3EC57EE38C1F2322E2BE4405)|返回|返回上级界面。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/w-52t8a6SJyz9pmZk51J7w/zh-cn_image_0000002789795834.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=49E978FC46E46B6B0629FF0F543A5EF910DC0416DB06579FFBCE82E8B1185B7F)|安装|手动安装已上传应用。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/p2uMFWgvSSantGYarGPpTg/zh-cn_image_0000002818955199.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C50992FA534A8E89544C88A381D469DE237F1A5778B68FF7A820E203A9B1955)|删除|删除已上传的应用文件。||
|**右侧上传应用区域**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Bkquwpo8Qpa1Q2As7hEUxw/zh-cn_image_0000002789635982.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7070A5767E0E9A92A0792D07B78A76991F9B2A55C04AF26D3CA422F5CB0FE31)|更多|显示已上传应用的基本信息，包括文件大小、上传时间和API Level信息。||

### 扫码在本地手机上调试应用

1. 应用安装完成后，返回"单机调试"页签，将鼠标悬停在二维码上。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/9QOTPj1NSFGeBEuYJuOSLQ/zh-cn_image_0000002789795722.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C68057F0D2D1B47A16F82F9EA93615AA9F10073DD2EAE7B9CA5B9B18237BCD1 "点击放大")

2. 左侧设备区域将显示完整的二维码。此时，您可以在本地手机上通过开发者联盟APP扫描二维码，或向左滑动进入负一屏界面，然后触摸右上角按钮进行扫码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/kOL89wWMSOmygxAyfb89rQ/zh-cn_image_0000002818955151.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=239A5019BA55BBEDF64A99522C9F0E670E2E1AA5086339711A3BBA112D9EC779 "点击放大")

3. 当左侧设备区域显示"远程手机操作中..."时，表示调试界面已成功投屏，您即可在本地手机上的浏览器H5页面调试应用。 注意
   >
   > 当您在手机上调试应用时，PC上"单机调试"页面右侧的应用、控制参数、截屏功能将不允许使用。如果您需要上传其他应用软件包、使用控制参数面板调试或者截屏等，可以点击左侧设备区域的"断开"，系统将停止投屏并恢复应用、控制参数、截屏相关功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/RCEANJyaRvScguJSSeBNRw/zh-cn_image_0000002789635972.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A06E12BA33AB502677CE52008C44B40E10A11C2F938ADA9B280B2D47C256E03)
4. 当手机调试界面提示您调试时长不足2分钟时，如果您需要继续调试，请返回PC端延长调试时间。延长调试时间详情请参见[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-0000002254916518#ZH-CN_TOPIC_0000002818954461__li14407164912614)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/IxeRWcSmQ9K5VCFHQkkoXg/zh-cn_image_0000002789635824.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=936ADE31C759F7EA1399EDC92404A63DB99E5E0E8B9AC5C00307A721097CC0B9 "点击放大")

## 使用获取控件树按钮完成登录

在应用调试过程中，由于隐私安全的限制，当系统检测到进入登录界面时，会显示黑屏以避免展示屏幕内容。您可以按照以下步骤完成登录：

1. 当进入登录界面出现黑屏时，调试界面会弹出提示框，请点击"启动"。若未自动弹出提示框，是由于个别设备存在差异所致，请点击左侧设备区域的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/US-LckHMSBqRivche-JN9g/zh-cn_image_0000002818835189.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3A7AB3C7FD4A231B3F2BC0F1D507CF188658D336A6585F4E88E1ADA7256CBE2)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/g0OJpk3XTpuu79V_Ysbu_g/zh-cn_image_0000002818955107.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCB2291EC186759BF260672FCE35DC5B3B17F600389BC47601FFC1ECD1CFE25A "点击放大")
2. 系统将启动辅助控件绘制功能，设备界面会绘制出账号、密码/验证码等控件，展示效果类似如下图。此时，您可以输入账号相关信息进行登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/hKDnfFYgRJO2aEP13QeqQA/zh-cn_image_0000002818955131.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=461E4F35C0217A36F81709745E9F88EF6392D387D43312C66AA46DB38046E010 "点击放大")

3. 登录成功后，设备调试界面会自动完成刷新，界面显示将恢复正常。此时点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/SqhLsYz5Sk2YThHTCETVdw/zh-cn_image_0000002789635994.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E8E7C3682AC5A84BF2E3207922F72836EDEBFAFB2DDAFF11F5C8D3F56E7DB4E)按钮可以去除设备界面的绘制控件。

## 设置权限

为满足开发者的日常调试需求，云调试服务对远程真机设备开放了部分"设置"功能，例如开启深色模式、切换输入法等。在修改远程真机设备的系统设置之前，请先按照以下步骤开通设置权限。

1. 在调试界面，点击右上角的"设置权限"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/IyA7H_6TSDSBMb92tTp7Sw/zh-cn_image_0000002789795884.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1D990AD23731E8EF80C57BE28439977CF748E053F11677BA5FDEBDA43A59B1A "点击放大")

2. 请仔细阅读"设置项权限申请说明"弹窗中的远程真机使用规范说明。如确认需要申请设置权限，请勾选选框，然后点击"申请权限"。 说明
   > * 基于安全风险考虑，开通"设置权限"后，云调试服务仅开放部分"设置"功能，以下高风险操作仍被禁止：设置锁屏密码、登录/修改华为账号、管理云空间、开启设备锁/查找设备、尝试Root、自行升级或降级设备操作系统版本、恢复出厂设置或刷机，以及其他任何因非正常使用行为导致设备无法恢复或严重影响后续用户使用的不可逆操作等。
   > * 每日申请设置权限的次数上限为10次，以账号为维度计数。规则如下：
   >   * 统计周期：自然日（00:00~23:59），以北京时间为准。
   >   * 计数规则：以点击"申请权限"按钮的时间为准，每成功申请1次计数加1。
   >   * 重置规则**：**每日00:00自动重置所有开发者账号的申请次数。
   >   * 权限有效期**：**单次调试结束后，权限将自动收回。如需再次进行设置操作，需重新申请权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/6Bvw-bG0SuWcz78QMlu3Wg/zh-cn_image_0000002818835233.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=A987DAB90872ED23F2099F5976D4A5745C5BC4B9BEA26A11853FC95B6FDF34D5)
3. 当调试界面顶部出现"权限申请成功"提示时，表示设置权限已申请成功，您即可在左侧设备区域进入系统"设置"界面进行操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/DoYGBgsSR7yxfab_qByVIA/zh-cn_image_0000002789795904.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ADCF490E7CD30C90248DB8181C095DBEDB435EA299D657FBBBEA226046932D5 "点击放大")

## 释放设备

当您申请的调试设备的使用额度未用完时，您可手动释放设备以提前结束调试，方法有如下两种：

方法一：

1. 在调试界面，点击右上角的"停止测试"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/1FufF0p-Tsi7PPa9PorXHQ/zh-cn_image_0000002789795814.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C40946BF3D982ABCCA553BF44C24EE1E21BA5739BB2E225752E394831ECB9030 "点击放大")

2. 在弹出的提示框中点击"确定"，即可结束调试并释放设备，页面随即跳转回"机型选择"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/_wYb-4XxTQOi4bN2CSQ6rw/zh-cn_image_0000002789635822.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A88C1E832DCA223FDD35131DC749F57738D08E4F4825C0D4A7DA28741D2FD39)

方法二：

1. 在云调试服务下"我的信息"页面，点击"单机调试"。
2. 在"设备列表"下，点击想要释放设备"操作"列的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Z-eHqHgtTMKGgX8IpyQvJw/zh-cn_image_0000002818955217.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D365665E80307821EEE7FE37AFF291F7736512648EAAEEB84062A4ED1798AAFB)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/qutmXdNHTrGV4RQLKYz8AQ/zh-cn_image_0000002818835221.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AE9C5C89FBEEB4DC6067FF0FF5DD9BD4C2DF82E209353BC44F24BD16D8703A5 "点击放大")
3. 在弹出的提示框中点击"确定"，即可结束调试并释放设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/oAPEQlmTTuSCLfnB6RaCrA/zh-cn_image_0000002789635916.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C15313E80A29E35C2B79A9476D5F9F0866C11118D7E2E80FB9BA1C830956B782)

## 设备报障

如果您申请的设备存在故障，您可以通过设备报障告知我们。

1. 在调试界面，点击右上角的"设备报障"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/HW6uHS28STmXiRSrgvMt3Q/zh-cn_image_0000002789635918.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F68CF48816DEA270DA4E41483318DE45E11EFDB7C70C6A55373709AAFC4CEF51 "点击放大")

2. 在"设备报障"弹出框的文本框中输入故障原因后，点击"确定"。收到您的报障后，技术人员会尽快处理。 说明
   >
   > "故障原因"长度为5-100个字符，仅允许包含中英文、数字及以下特殊字符：~$@#%&*/()（）《》-+_，、：:。,!.?？=或空格。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/THobuzlnSR6IOkOiR3AOow/zh-cn_image_0000002789795868.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1757A857AA6B3A64D23FDC8D3E138443016282273FD41F52196755AF1E0E2E1)


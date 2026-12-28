# 准备工作

## 注册开发者账号

若您还没有实名认证的华为开发者账号，请前往华为开发者联盟网站注册开发者账号并完成实名认证，详细操作请参见[账号注册认证](https://developer.huawei.com/consumer/cn/doc/app/hdc-registration-0000002723008096)。

## （可选）创建项目和应用

若仅在本地查看测试报告，您无需创建项目和应用。若将本地报告上传至HarmonyOS 开发者中心，您需[创建项目](https://developer.huawei.com/consumer/cn/doc/app/agc-help-createproject-0000001100334664)并[在项目下添加应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)。
> 说明
>
> 若仅使用"游戏性能调优"服务，创建项目时请关闭"分析服务"开关。

## 安装工具

### Windows版

1. [下载工具](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-download-0000002321404201)至电脑后，解压缩并双击**HiSmartPerf-Editor.exe**文件。
2. 点击"下一步"正式进入安装过程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/QwJFkc4OQeWGM56ym_EKkg/zh-cn_image_0000002348453824.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=C54879E13955FFE29424291A57A706720E565EF597045944C100259D82570C84)

3. 选择HiSmartPerf-Editor工具的安装目录后，点击"下一步"。 说明
   >
   > 安装路径不能有**中文** 和**空格**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/iWBUZU3vSTOzD6i4V_t0pg/zh-cn_image_0000002382174241.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=02E31C665CF2E10CC57B1681C381B333C7671353B1C21155A04C8B894BDC6568)
4. 选择用户数据的存储目录后，点击"安装"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/0UOKAZ_5RLiMfakX19h9vg/zh-cn_image_0000002348294044.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=C70ECD697D8BE0237B933E45017A61357EF99DB99264D086E92EAB5934F3E5EE)

5. 请耐心等待安装过程，完成后点击"完成"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/ZUqhu3ASQqeNv65w_bFqcg/zh-cn_image_0000002382174261.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7A0A4CF4CE2815A93DEC6BC311AD7781F494A1A1C90684DB8B9276432899D31)

   安装成功后会在电脑桌面出现快捷图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/9BvVxRGwTnWPC_y_QJGYHA/zh-cn_image_0000002348453816.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E979660EE650CC8E61110FC3EE949191C3EE4E9F7ECB568F9A1A5B8DAB4CE5A4)

### Mac版

1. [下载工具](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-download-0000002321404201)至电脑后，双击**HiSmartPerf-Editor.dmg**文件。
2. 将HiSmartPerf-Editor拖动到右边文件夹处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/w2Twu6URSaOoxhd--BYj1w/zh-cn_image_0000002348294052.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=17A5EC55D4F50BFE1F19A1A656F3A74039D231F0A2FF72C0B8F79422B742A101)

3. 安装成功后会在电脑桌面出现快捷图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/T6oD43Y8Q5CleRjh7u-ibA/zh-cn_image_0000002348453808.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A925E62DEDADE1C741151C84F34A94BF9980CD534BFC6E3E0898F2E18D38CAAC)

4. 首次打开会弹出如下弹框，提示无法打开，需点击"取消"后进行如下操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/hHnclpP6SdimwGfxfftfMA/zh-cn_image_0000002348294068.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=68731A3F3B6679346D3D9728BABEE7801F6623EBC6A0BB4D5030B3CF13B32816)

   1. 选择"系统设置 -> 隐私与安全性"，"安全性"设置项处出现"已阻止使用HiSmartPerf-Editor，因为来自身份不明的开发者。"提示，点击"仍要打开"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/W4TSLtpZT02uGsgIJYzzZQ/zh-cn_image_0000002348453836.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FFE4F701E2D61E1761F3DC589D47FF7D5E7620C29E9C4244C8833E2F0FF378D)

   2. 输入密码，解锁。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/iVCOnov2R_emvYehd0Xzcg/zh-cn_image_0000002348453840.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9CB6A75415592A4B7797725CFFA1A38F8FD97A19DC26048C5E2FC1E91BF3045)

   3. 点击"打开"运行工具。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/IDapwJQXTt-TZ3iJ9e7-lQ/zh-cn_image_0000002348453848.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=817A1FC0B784E2C6DE9249EE8F0293E5B3CC800B52F83F74794617E57359D369)

## 登录工具

1. 双击图标进入工具介绍页。点击"开始体验"前往登录页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/jwqGChxERweNQWQUJ_PK4g/zh-cn_image_0000002382054525.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F6707E834EBFBC56E828206FEBEB7D4916723FEBF70341F35AB2C807DA6919B)

2. 若工具有新版本会有升级提示，请根据提示升级版本即可。若没有版本更新提示，本步骤可跳过。 说明
   >
   > 若弹窗出现如下告警信息，建议立即升级工具版本，否则可能影响工具的使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/0lxZPSqNTiC_45g6gvVsug/zh-cn_image_0000002795488227.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E70AEFF4F931349392B99539D17401453D4983386580275511FC527E8A39962A)
3. 使用实名认证的华为开发者账号登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/856SackGRc-U3p_T_FDA7w/zh-cn_image_0000002348294040.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EB01A7615FB69BE7C596AF003F4CDB2F3B0607A8684498A9C0535BBD913512E)

4. 由于游戏性能调优工具需要联网并收集设备的性能数据，首次使用时需要在弹出的隐私声明窗口，点击"同意"才可继续使用工具。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/9XpY6C3hQuS9RAIErD-yjw/zh-cn_image_0000002348294064.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=28318D1518F39F2478E1F475612C57DEB85568E483B0DB55CC27E412F56EED53)

## 连接手机设备

> 说明
>
> Kirin系列芯片手机上的采集程序若长时间连接不上测试工具，可能是GPU Counter初始化异常导致的，建议重启手机后再尝试连接。

1. 打开HiSmartPerf-Editor，并准备合适的手机设备，优先推荐[适配机型](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-adapt-phone-0000002321404233)。
2. 参考[手机设备如何成功连接电脑](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-faq-0000002286844742#section935516916145)连接工具和手机。
3. 工具和手机成功连接后，手机设备将会自动安装**HiSmartPerf** 应用，且工具将会默认使用 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/C5oWfoJtT0SM_v6TghvAmA/zh-cn_image_0000002348453844.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=44388BF6AEF551C7A339579E8EC79FEADF3BEA00CDB19679F51D3F4BCE4E7F8C)（**USB** ）连接方式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/_TVRwpUqSAyeTZvx0iNKFw/zh-cn_image_0000002780808210.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FF65603DD855A2E91293A3E792830B888D06BCD3FA1C8AD826C38316D683A81)
4. 若需要检测游戏功耗，工具也可以下拉切换成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/2SFd0KKHRv6F0RHIAt6l9w/zh-cn_image_0000002348294060.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=460F9BBBEC0A5180F8F05739057344D10E6294C26F6254E2A57735D7166B4093)（**Wi-Fi** ）连接方式，且手机与电脑**必须** 处于同一个**Wi-Fi** 下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/nyYoRlnWQtSz8QO4nVNnsw/zh-cn_image_0000002810007761.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C92F2643792EF6D1BCEA665A535B1809942E4037E08E6DEB671FB0811C62EAE)

## 授权读取已安装应用

HarmonyOS 5.0及以上游戏需要在手机上授权允许读取已安装应用列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/wY5JEM0uR5iguhoZhxX20g/zh-cn_image_0000002382174225.png?HW-CC-KV=V1&HW-CC-Date=20261228T014032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30567671F3E998FE2998B059D868EDC61969B8E51EE7629606AD31AFD119AB0)


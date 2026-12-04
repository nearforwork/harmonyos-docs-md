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
2. 点击"下一步"正式进入安装过程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/QwJFkc4OQeWGM56ym_EKkg/zh-cn_image_0000002348453824.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1C25B944DCEA0852D27754293295B40A31A1752AD77B546B285D173F5DAF6C2)

3. 选择HiSmartPerf-Editor工具的安装目录后，点击"下一步"。 说明
   >
   > 安装路径不能有**中文** 和**空格**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/iWBUZU3vSTOzD6i4V_t0pg/zh-cn_image_0000002382174241.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE0F99D909FD658470BA4F78E71564BE2928D253F2BAC7C5CFF866F017D4CEB7)
4. 选择用户数据的存储目录后，点击"安装"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/0UOKAZ_5RLiMfakX19h9vg/zh-cn_image_0000002348294044.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA24453E72D7943D0D7945525F8979C5E848313D0311B5CDA8E5A99D1A372AD0)

5. 请耐心等待安装过程，完成后点击"完成"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/ZUqhu3ASQqeNv65w_bFqcg/zh-cn_image_0000002382174261.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED1B5EE953EC121D3ABB8F9BA7B5E7C50499A2460F8CBF38D4D3164AADB45DE)

   安装成功后会在电脑桌面出现快捷图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/9BvVxRGwTnWPC_y_QJGYHA/zh-cn_image_0000002348453816.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=337F9D0BB61DA40B4B6B761026E084919AFAB6235E4A83D9366C0EF6112396D8)

### Mac版

1. [下载工具](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-download-0000002321404201)至电脑后，双击**HiSmartPerf-Editor.dmg**文件。
2. 将HiSmartPerf-Editor拖动到右边文件夹处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/w2Twu6URSaOoxhd--BYj1w/zh-cn_image_0000002348294052.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B0BFA5BE5CF1451F06CB483B3610B1E008C5998F4EBDA1CEF73ED501199AC89)

3. 安装成功后会在电脑桌面出现快捷图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/T6oD43Y8Q5CleRjh7u-ibA/zh-cn_image_0000002348453808.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D69B16A6A053938091309FE14283E3949A1641E2205A093EB961B7A2E2C022F)

4. 首次打开会弹出如下弹框，提示无法打开，需点击"取消"后进行如下操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/hHnclpP6SdimwGfxfftfMA/zh-cn_image_0000002348294068.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=47F3C8E95E612072C970B95E2AC243F953447911D649044C18F06FD0DC1DF628)

   1. 选择"系统设置 -> 隐私与安全性"，"安全性"设置项处出现"已阻止使用HiSmartPerf-Editor，因为来自身份不明的开发者。"提示，点击"仍要打开"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/W4TSLtpZT02uGsgIJYzzZQ/zh-cn_image_0000002348453836.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA87842B2C72F69DAEDD7584BFA0765ACF95ABE2805780F919FB10EAAF0DD8BB)

   2. 输入密码，解锁。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/iVCOnov2R_emvYehd0Xzcg/zh-cn_image_0000002348453840.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E6322E28C4B5D7D25FFB34AB9195D94FCB57FA6D98AD8010FA3054DB04D69C9)

   3. 点击"打开"运行工具。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/IDapwJQXTt-TZ3iJ9e7-lQ/zh-cn_image_0000002348453848.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A62BBB8EBDE099C492EE1EAD3822963898B3CCED4D0A70F922E9E4796928F99)

## 登录工具

1. 双击图标进入工具介绍页。点击"开始体验"前往登录页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/jwqGChxERweNQWQUJ_PK4g/zh-cn_image_0000002382054525.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=37D410B351A6D3FE89E115D2A11A0C579FC7FB66CCD60B4ED9A912217FCEE53D)

2. 若工具有新版本会有升级提示，请根据提示升级版本即可。若没有版本更新提示，本步骤可跳过。 说明
   >
   > 若弹窗出现如下告警信息，建议立即升级工具版本，否则可能影响工具的使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/0lxZPSqNTiC_45g6gvVsug/zh-cn_image_0000002795488227.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=7832126DB2D88F8AC4D55D0CA174C2F5FDFEFEC774062BA7B4AE166082CE6B22)
3. 使用实名认证的华为开发者账号登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/856SackGRc-U3p_T_FDA7w/zh-cn_image_0000002348294040.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BD52E2B759F9CE8EB5503BD0129D49151FCFBA0A55CF5CB0EDA7A88549E3782)

4. 由于游戏性能调优工具需要联网并收集设备的性能数据，首次使用时需要在弹出的隐私声明窗口，点击"同意"才可继续使用工具。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/9XpY6C3hQuS9RAIErD-yjw/zh-cn_image_0000002348294064.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA9D400DA8975E605324DAA4E8352F50DFE6AC9D1EF7552C579E658EA78B41D4)

## 连接手机设备

> 说明
>
> Kirin系列芯片手机上的采集程序若长时间连接不上测试工具，可能是GPU Counter初始化异常导致的，建议重启手机后再尝试连接。

1. 打开HiSmartPerf-Editor，并准备合适的手机设备，优先推荐[适配机型](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-adapt-phone-0000002321404233)。
2. 参考[手机设备如何成功连接电脑](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-faq-0000002286844742#section935516916145)连接工具和手机。
3. 工具和手机成功连接后，手机设备将会自动安装**HiSmartPerf** 应用，且工具将会默认使用 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/C5oWfoJtT0SM_v6TghvAmA/zh-cn_image_0000002348453844.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BA338971AA6C80D7AEA868210CB68A464EF0D09B42B965CB63949E24FBE01BE)（**USB** ）连接方式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/_TVRwpUqSAyeTZvx0iNKFw/zh-cn_image_0000002780808210.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB1944A2DF874442B39A04B27B580D82085046B34DED7534A9AE8B9658D6EA2F)
4. 若需要检测游戏功耗，工具也可以下拉切换成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/2SFd0KKHRv6F0RHIAt6l9w/zh-cn_image_0000002348294060.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=37B2E96531B14902B4B80E38FF5A2BEE6038B1DDF0235CC1D1DBD719876DD5F7)（**Wi-Fi** ）连接方式，且手机与电脑**必须** 处于同一个**Wi-Fi** 下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/nyYoRlnWQtSz8QO4nVNnsw/zh-cn_image_0000002810007761.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BFC6C37BD9EF3710AF3BACD42D121B1E68FAB8A216D356D5092AAB144ACB8D1)

## 授权读取已安装应用

HarmonyOS 5.0及以上游戏需要在手机上授权允许读取已安装应用列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/wY5JEM0uR5iguhoZhxX20g/zh-cn_image_0000002382174225.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=B580CAE38C1BEA95527945793F7B74ED379F402A9D30E33136A24D6BCCE4686D)


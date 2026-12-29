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
2. 点击"下一步"正式进入安装过程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/QwJFkc4OQeWGM56ym_EKkg/zh-cn_image_0000002348453824.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=42461CF9E6BF515B88A08FC98AFC16E88511456D6DA339B2B4BAC632F01B6DAE)

3. 选择HiSmartPerf-Editor工具的安装目录后，点击"下一步"。 说明
   >
   > 安装路径不能有**中文** 和**空格**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/iWBUZU3vSTOzD6i4V_t0pg/zh-cn_image_0000002382174241.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7F285B5C879958EA8CF269CB017B670AF6C9C97301DBB7F64D0D1762637E501)
4. 选择用户数据的存储目录后，点击"安装"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/0UOKAZ_5RLiMfakX19h9vg/zh-cn_image_0000002348294044.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=531E93422DF22350F0428C0F9268B2A3A7BB731B6FE17D3C4DC8BE3C57B9A4D6)

5. 请耐心等待安装过程，完成后点击"完成"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/ZUqhu3ASQqeNv65w_bFqcg/zh-cn_image_0000002382174261.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F54B85360CEC4444FEF939E42F47A438D8E728D5A838531BAA4D369FFBD56512)

   安装成功后会在电脑桌面出现快捷图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/9BvVxRGwTnWPC_y_QJGYHA/zh-cn_image_0000002348453816.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D34460E70BDA055CA158BA42543E9D10C97BFBDDBF4792482D161D7B6321C2E)

### Mac版

1. [下载工具](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-download-0000002321404201)至电脑后，双击**HiSmartPerf-Editor.dmg**文件。
2. 将HiSmartPerf-Editor拖动到右边文件夹处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/w2Twu6URSaOoxhd--BYj1w/zh-cn_image_0000002348294052.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=77B1C4510DA409CE42CA96DF90BB2D5EE109E78A7F91085A2ED9C01ED8E9F4D0)

3. 安装成功后会在电脑桌面出现快捷图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/T6oD43Y8Q5CleRjh7u-ibA/zh-cn_image_0000002348453808.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD3ED35697C229EA47C1ABB892535B4D376BF308937476578CBA2D337F1292F5)

4. 首次打开会弹出如下弹框，提示无法打开，需点击"取消"后进行如下操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/hHnclpP6SdimwGfxfftfMA/zh-cn_image_0000002348294068.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DE8EE8A9F8B8D633F79AD24FD59327E6B81A3F21A50A4E6CBB66E437DDAB9FE)

   1. 选择"系统设置 -> 隐私与安全性"，"安全性"设置项处出现"已阻止使用HiSmartPerf-Editor，因为来自身份不明的开发者。"提示，点击"仍要打开"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/W4TSLtpZT02uGsgIJYzzZQ/zh-cn_image_0000002348453836.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCF6200EE44524BDE5E767ED230652B12F1B23F16FEF0B5A6EDB71CE887CBD53)

   2. 输入密码，解锁。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/iVCOnov2R_emvYehd0Xzcg/zh-cn_image_0000002348453840.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=420C935E29227BF858100158AA257A78BF680E208D605571A1AADF8FFC8CD7A5)

   3. 点击"打开"运行工具。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/IDapwJQXTt-TZ3iJ9e7-lQ/zh-cn_image_0000002348453848.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0E142E0A27F87DB55B585F2C17FDB85A8C29C6C57270F460A6B8CDAB9BE9CC7)

## 登录工具

1. 双击图标进入工具介绍页。点击"开始体验"前往登录页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/jwqGChxERweNQWQUJ_PK4g/zh-cn_image_0000002382054525.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB969064A812D5BEFBEB0CFB5185F31F595294B3C911520939BAF96D7D6B6AF2)

2. 若工具有新版本会有升级提示，请根据提示升级版本即可。若没有版本更新提示，本步骤可跳过。 说明
   >
   > 若弹窗出现如下告警信息，建议立即升级工具版本，否则可能影响工具的使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/0lxZPSqNTiC_45g6gvVsug/zh-cn_image_0000002795488227.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE1E99823176F36578A9EBCC6141CCF37828C1983FC58E7374CC755EB7094BB0)
3. 使用实名认证的华为开发者账号登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/856SackGRc-U3p_T_FDA7w/zh-cn_image_0000002348294040.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=08B62BE5053D50C745EA5B7AF187DDD900CCF5933338A82AF93278429BE82A6A)

4. 由于游戏性能调优工具需要联网并收集设备的性能数据，首次使用时需要在弹出的隐私声明窗口，点击"同意"才可继续使用工具。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/9XpY6C3hQuS9RAIErD-yjw/zh-cn_image_0000002348294064.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FB3562C641F147352CE4418D0E01F5609744E23961BD0CF02DA180F4FE76329)

## 连接手机设备

> 说明
>
> Kirin系列芯片手机上的采集程序若长时间连接不上测试工具，可能是GPU Counter初始化异常导致的，建议重启手机后再尝试连接。

1. 打开HiSmartPerf-Editor，并准备合适的手机设备，优先推荐[适配机型](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-adapt-phone-0000002321404233)。
2. 参考[手机设备如何成功连接电脑](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-faq-0000002286844742#section935516916145)连接工具和手机。
3. 工具和手机成功连接后，手机设备将会自动安装**HiSmartPerf** 应用，且工具将会默认使用 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/C5oWfoJtT0SM_v6TghvAmA/zh-cn_image_0000002348453844.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DEAFD6C22BEC2BAF838A5871D20D389F80A209B4569BC7800A056413D5A0E96)（**USB** ）连接方式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/_TVRwpUqSAyeTZvx0iNKFw/zh-cn_image_0000002780808210.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD9C45FE8E9773EB32BE527248819489988518CF7FBB42F2BB737A66F065859B)
4. 若需要检测游戏功耗，工具也可以下拉切换成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/2SFd0KKHRv6F0RHIAt6l9w/zh-cn_image_0000002348294060.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=927CF799F1D7988690D1A8DC3DF8243C49E96A9F9C177F511F65D083FEF33D2A)（**Wi-Fi** ）连接方式，且手机与电脑**必须** 处于同一个**Wi-Fi** 下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/nyYoRlnWQtSz8QO4nVNnsw/zh-cn_image_0000002810007761.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6480907C2120CEEA54C8A16579A14FEF037F8317440532C1A688FE75CA44796)

## 授权读取已安装应用

HarmonyOS 5.0及以上游戏需要在手机上授权允许读取已安装应用列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/wY5JEM0uR5iguhoZhxX20g/zh-cn_image_0000002382174225.png?HW-CC-KV=V1&HW-CC-Date=20261229T054032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4AE1B4E7C72323A592B6D226AFFC3A7A6DDCA4D4D70A1028C77AC81169C8802)


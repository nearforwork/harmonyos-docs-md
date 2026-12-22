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
2. 点击"下一步"正式进入安装过程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/QwJFkc4OQeWGM56ym_EKkg/zh-cn_image_0000002348453824.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3BBD64A97164CDABF646D20EBF256D2506D4EEEBCCD36FAD12A6BB3D0E30AB4)

3. 选择HiSmartPerf-Editor工具的安装目录后，点击"下一步"。 说明
   >
   > 安装路径不能有**中文** 和**空格**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/iWBUZU3vSTOzD6i4V_t0pg/zh-cn_image_0000002382174241.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=603F0DBAB5551D11712C4441CC655BEA51500022CD55AC2BCDBD8193A3FB3EEB)
4. 选择用户数据的存储目录后，点击"安装"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/0UOKAZ_5RLiMfakX19h9vg/zh-cn_image_0000002348294044.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=02ECEA7B802ACA07737D19488EBB0343811B13FD25DC83BEBD392E539668C10E)

5. 请耐心等待安装过程，完成后点击"完成"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/ZUqhu3ASQqeNv65w_bFqcg/zh-cn_image_0000002382174261.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4BD084044C59DBEFD5078553FCB77F6B28BF922E64257E11860D4B4FD6778F2)

   安装成功后会在电脑桌面出现快捷图标。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/9BvVxRGwTnWPC_y_QJGYHA/zh-cn_image_0000002348453816.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FEF43625C8CB4E93FFC37ABDF1E2C95109C22A8D7CAB01DB933A909F9521DCD)

### Mac版

1. [下载工具](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-download-0000002321404201)至电脑后，双击**HiSmartPerf-Editor.dmg**文件。
2. 将HiSmartPerf-Editor拖动到右边文件夹处。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/w2Twu6URSaOoxhd--BYj1w/zh-cn_image_0000002348294052.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=58D3E6C58B7959DAAEDDA604161B10B4E435973EC23AB0FF40830158CF1CEE65)

3. 安装成功后会在电脑桌面出现快捷图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/T6oD43Y8Q5CleRjh7u-ibA/zh-cn_image_0000002348453808.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=729BBA862EB448BF8F683BE5377B9465C7B5ED65A9D1A9C22F80DCE6F135B5DB)

4. 首次打开会弹出如下弹框，提示无法打开，需点击"取消"后进行如下操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/hHnclpP6SdimwGfxfftfMA/zh-cn_image_0000002348294068.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D74B6CEC52B654AA2EA48F37E1A5E0932B56A7E65EF358F6BB31BA6554090D40)

   1. 选择"系统设置 -> 隐私与安全性"，"安全性"设置项处出现"已阻止使用HiSmartPerf-Editor，因为来自身份不明的开发者。"提示，点击"仍要打开"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/W4TSLtpZT02uGsgIJYzzZQ/zh-cn_image_0000002348453836.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B0DA4E0058AF5233499B80412D34ED9A70F22AE5BE00939203255BF219C97A7)

   2. 输入密码，解锁。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/iVCOnov2R_emvYehd0Xzcg/zh-cn_image_0000002348453840.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=9862ABF55BCE0D0D86580BA11BE38FF2ADDFCEBEA22D23CB97B971E3CE3FDFAA)

   3. 点击"打开"运行工具。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/IDapwJQXTt-TZ3iJ9e7-lQ/zh-cn_image_0000002348453848.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=01BCF8CB85E15829CF13A386505CCE6BB0D818597E2AA6EF755D9734932933DB)

## 登录工具

1. 双击图标进入工具介绍页。点击"开始体验"前往登录页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/jwqGChxERweNQWQUJ_PK4g/zh-cn_image_0000002382054525.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=56C24951623EB65A7B8D52A6FD9564CF758CC3F6672A8BADFE85A7CDA4430AB1)

2. 若工具有新版本会有升级提示，请根据提示升级版本即可。若没有版本更新提示，本步骤可跳过。 说明
   >
   > 若弹窗出现如下告警信息，建议立即升级工具版本，否则可能影响工具的使用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/0lxZPSqNTiC_45g6gvVsug/zh-cn_image_0000002795488227.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A0E5BDD53B76DFD9EBCB6AF2ED407365DA0D8AD9C65B1D81FD0B509948BD3E0)
3. 使用实名认证的华为开发者账号登录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/856SackGRc-U3p_T_FDA7w/zh-cn_image_0000002348294040.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CB8127721F5C97E904EB56A0368581E7513962DEE0C22FBF242B4FADAE6296F)

4. 由于游戏性能调优工具需要联网并收集设备的性能数据，首次使用时需要在弹出的隐私声明窗口，点击"同意"才可继续使用工具。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/9XpY6C3hQuS9RAIErD-yjw/zh-cn_image_0000002348294064.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=27B0D650DD85E57709CEB76E84362F36E692519AD8171727505F406F9483C91E)

## 连接手机设备

> 说明
>
> Kirin系列芯片手机上的采集程序若长时间连接不上测试工具，可能是GPU Counter初始化异常导致的，建议重启手机后再尝试连接。

1. 打开HiSmartPerf-Editor，并准备合适的手机设备，优先推荐[适配机型](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-adapt-phone-0000002321404233)。
2. 参考[手机设备如何成功连接电脑](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-faq-0000002286844742#section935516916145)连接工具和手机。
3. 工具和手机成功连接后，手机设备将会自动安装**HiSmartPerf** 应用，且工具将会默认使用 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/C5oWfoJtT0SM_v6TghvAmA/zh-cn_image_0000002348453844.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D88601FCEB3B0A1AF1C6B16961F91CF1E81944E31A6DEFB1DDF225BF12075CC)（**USB** ）连接方式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/_TVRwpUqSAyeTZvx0iNKFw/zh-cn_image_0000002780808210.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B1C9D46F4E3829B1D7A0CDEE1EA98F8A470BDC0E9EE0D1404481085ED1928D)
4. 若需要检测游戏功耗，工具也可以下拉切换成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/2SFd0KKHRv6F0RHIAt6l9w/zh-cn_image_0000002348294060.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7E049AE76B66571FDCE4D64CAD4491B17AD1A9A1785115E89293197419B5108)（**Wi-Fi** ）连接方式，且手机与电脑**必须** 处于同一个**Wi-Fi** 下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/nyYoRlnWQtSz8QO4nVNnsw/zh-cn_image_0000002810007761.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4947A0F9F1A69D087B550B50D51C92D45CCA5A06504B8CD04B9FAC25A57BDC04)

## 授权读取已安装应用

HarmonyOS 5.0及以上游戏需要在手机上授权允许读取已安装应用列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/wY5JEM0uR5iguhoZhxX20g/zh-cn_image_0000002382174225.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F716688278627076921A72AF1A7A3E15ABC6DE650B2C585E011DBF25324B20)


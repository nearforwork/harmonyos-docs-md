# DevEco Studio安装后使用过程中常见配置问题

## 问题现象

问题一：当前代码不展示高亮，并且也不显示代码补全提示。

问题二：开发工具DevEco Studio安装后Tools下没有显示Device Manager选项，在设备预览下拉表中也没有Device Manager选项。

问题三：DevEco Studio开启后特别耗电，如何配置可以降低耗电。

问题四：使用DevEco Studio，新建工程、新建模块、Project Structure、Choose Process等页面显示空白。

## 解决方案

### 问题一

* 检查是否误操作关闭了该文件的语法检查，将OFF修改为All Problems查看代码是否恢复高亮，若未恢复高亮，则重启DevEco Studio重试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/7AnTDrnXTzaSkKmspXsalw/zh-cn_image_0000002658804709.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FD30A139C2B8B51AE1764AB5A17763CFC4EE0142CEFFE8EEFA0CC9F4740E7F2 "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/WpMAn_HCQLa28tbDjd1vFw/zh-cn_image_0000002628565342.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C8DDAE76B799A2BD451F1CE7D8CB3B7E296E432EEEDAAB1F14C79944EB5D541 "点击放大")
* 检查是否开启了省电模式，取消省电模式： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/LTWMAppiSZSodopckLpv2Q/zh-cn_image_0000002628405440.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=51FC03651008FB419A0EC5EC8774E5367CD2FA9ABF7B5BF72B4A944D05DDC268)

* 缓存问题，导致未正确索引该文件，清除缓存重新运行DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ZYKWHlXhSUeakpW1VLOTTA/zh-cn_image_0000002658924649.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F2B98EAAF9EDBF8D5FC0548C6B95E1F3CD32C8B4D688232F12DE813E54CA3D2)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/19yLwqTHTUu1qFZ-kMrNiA/zh-cn_image_0000002658804711.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=232175333CE7C9E04E9A90C4201867A66252CF05CAA42EDCEB3F3B17763E3B95)

### 问题二

* 在DevEco Studio->Settings->OpenHarmony SDK检查是否安装SDK。没有SDK的话可以点击对应版本进行更新或者下载： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/0FPlZoMwTX2BQrkVwqcCJw/zh-cn_image_0000002628565344.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1862C2A31F87CB7516EE5CAD542982027119AF49199991BB773BE67AE50B05A "点击放大")

* 模拟器当前仅支持在中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）使用，确认开发者账号是否满足，通过右上角图标登录或更换账号： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/b3-bmap_SVCChrerR4XCOw/zh-cn_image_0000002628405442.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=48DF486B432C2834133831A88C614E67F200E888B81EA0A3D46E24B959D1B2FF)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/SaZhttxYTv2_eMNIWa81mg/zh-cn_image_0000002658924651.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F67CD70CE3461B7B6D9F2742295D816D67D5D1A89B89220252B79953EDDD38D)
* 检查用户目录下国家码配置是否为CN。路径C:\Users\XXX\AppData\Roaming\Huawei\DevEcoStudio6.0\options\country.region.xml，手动修改为CN重启DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/OGyFHNwbR9OZIckMn2P1gQ/zh-cn_image_0000002658804713.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFDE9A3C33AA5CB3A1E78FE87F779A77A732EE2BF5E09613F3A64DBB0811AD37 "点击放大")

### 问题三

* 可以通过以下方案解决IDE高耗电:
  1. 开启IDE省电模式： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7r3aACuIQHWpIJ8qhTUPBQ/zh-cn_image_0000002628565346.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B63D31204432917E8DB30A270E8C51B00B5707DA8DAEF79D52901E9850209FA4)

  2. 禁用CodeGlance（缩略图）等非必需插件，减少图形渲染负担： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ccJ9Z20NSMyOarvs009cLQ/zh-cn_image_0000002628405444.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDDA408ECC0684AF09291F668D7690220E675193F03ECEEBED7D293323C2C0F2 "点击放大")

  3. 禁用GPU渲染:在idea.properties文件中添加sun.java2d.opengl=false，idea.properties位于DevEco Studio安装目录的bin目录下。

### 问题四

* 关闭jcef的GPU渲染：
  1. 点击右上角的放大镜图标，搜索配置项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/J-FZESr_Rgq7jK08tgg3pQ/zh-cn_image_0000002658924653.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=F79CBB10579396169CF64D5B3BF42FD9789F3574F588335B79A5F02C3380A969)

  2. 输入registry，点击下面的Registry...选项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ztXbvFsqSjqsSgPlFf6X8A/zh-cn_image_0000002658804715.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A24A3DAD1D752F9845923B02A0898B58DDE4124E8654964A7F3AB645D363EE7)

  3. 直接输入gpu进行查找，勾选ide.browser.jcef.gpu.disable这一项，重启IDE： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/fQQefYEVTGKksxthqhW_Yw/zh-cn_image_0000002628565348.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3F2B22134F2071FD9DD258FB6800D885EDF27C10F2478EE47F92880A9BECDEB)

* 可能是DevEco Studio权限不足导致，以管理员身份启动DevEco Studio：
  1. 在DevEco Studio安装目录的bin目录找到DevEco Studio的启动图标： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/Ga50mKhaTsSDznXT9ag0iQ/zh-cn_image_0000002628405446.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DE044CF8896AC5F605A9525C8FD45B8564BCC4C25A84CDDC2ED059A8CC39C28)

  2. 选中启动图标右键->属性->兼容性->以管理员身份运行此程序->确定，启动DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/CLzSpcK9TsmVpJgKVTDPBA/zh-cn_image_0000002658924655.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=96F65FF0505D0C0A9685FB441C0AC79CAFACB7EA6221A37CB403523FBAA2A975)

* jcef文件缺失导致： 检查jbr/bin/server/jvm.dll及jbr/bin/chrome_elf.dll是否存在，jcef文件缺失，导致jcef进程无法拉起，如果不存在，则需要重新安装DevEco Studio：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/oDA6ZErtTFqswoBqvVqXMA/zh-cn_image_0000002658804717.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B0B03FF2D9D76AEA58E4D621A0E242A7FB85022D174CCB3DA6E4B2D091FA164)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/qDYhhAOESuK47f_PWQnxBg/zh-cn_image_0000002628565350.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDE54035566DB2D83535E1BE6E74F4543FB7E16752D4038B79F42C75B5AFA072 "点击放大")
* jcef沙箱环境与当前电脑环境冲突，导致jcef无法正常工作，关闭jcef沙盒功能：
  1. 点击右上角的放大镜图标，搜索配置项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/unkoOM1kT_u36CGSIMw5uw/zh-cn_image_0000002628405448.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F69F869ACF6DBAEBC0B035C7576AF876F250479D25ACE6283EDFCC82C3E72F0)

  2. 输入registry，点击下面的Registry...选项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/m0voCZLnRtyLF0UDenK1GQ/zh-cn_image_0000002658924673.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A76E0EDD3B2BC6558BF71F4DA4BC87E5953817A9290CC1BE279A3F2D7F5284A)

  3. 直接输入sandbox进行查找，取消勾选ide.browser.jcef.sandbox.enable这一项，重启IDE： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/DLcvy3FITUan6X2qP501Vw/zh-cn_image_0000002658804735.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE9F0BB2E5924962AAA2A1483E6C0545A0B540F0546D5F22A842165ECE814956)


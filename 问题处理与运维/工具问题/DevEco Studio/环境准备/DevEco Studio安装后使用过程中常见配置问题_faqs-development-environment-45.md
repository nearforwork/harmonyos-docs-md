# DevEco Studio安装后使用过程中常见配置问题

## 问题现象

问题一：当前代码不展示高亮，并且也不显示代码补全提示。

问题二：开发工具DevEco Studio安装后Tools下没有显示Device Manager选项，在设备预览下拉表中也没有Device Manager选项。

问题三：DevEco Studio开启后特别耗电，如何配置可以降低耗电。

问题四：使用DevEco Studio，新建工程、新建模块、Project Structure、Choose Process等页面显示空白。

## 解决方案

### 问题一

* 检查是否误操作关闭了该文件的语法检查，将OFF修改为All Problems查看代码是否恢复高亮，若未恢复高亮，则重启DevEco Studio重试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/7AnTDrnXTzaSkKmspXsalw/zh-cn_image_0000002658804709.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=F380CC742437A404D0A1078D3F5FAEE43A2B42B91A3D305BCB11950A8BFB1F15 "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/WpMAn_HCQLa28tbDjd1vFw/zh-cn_image_0000002628565342.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAF4E4158237B2B684F85BA35A12F9E57A82BBDADBC07ABA812B17523FAA4BDA "点击放大")
* 检查是否开启了省电模式，取消省电模式： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/LTWMAppiSZSodopckLpv2Q/zh-cn_image_0000002628405440.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB1D5A6DCA6D69C822C977774AB76A9AE5EB2E6E69412986D972C0F0C78EC2FC)

* 缓存问题，导致未正确索引该文件，清除缓存重新运行DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ZYKWHlXhSUeakpW1VLOTTA/zh-cn_image_0000002658924649.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B780A9CFD85E205A3CDB5CE355DF2CD0ABC377EF17E9104B25B76C52AABAB69)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/19yLwqTHTUu1qFZ-kMrNiA/zh-cn_image_0000002658804711.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=91B22ABF28A5008A66C0277BC2502368C8261EAFC7E0B7B609BF130DCF2532D2)

### 问题二

* 在DevEco Studio->Settings->OpenHarmony SDK检查是否安装SDK。没有SDK的话可以点击对应版本进行更新或者下载： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/0FPlZoMwTX2BQrkVwqcCJw/zh-cn_image_0000002628565344.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB0E0D91726006D11B03A0BDF903C45E22FABC6D8B51BC67A3DC4331B5568122 "点击放大")

* 模拟器当前仅支持在中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）使用，确认开发者账号是否满足，通过右上角图标登录或更换账号： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/b3-bmap_SVCChrerR4XCOw/zh-cn_image_0000002628405442.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=57285D8FB74D1E32B0C82FC2428A805804A9A197DA112E481C6F018851E905DD)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/SaZhttxYTv2_eMNIWa81mg/zh-cn_image_0000002658924651.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EB8548A3196F49B11ABC355DFD2AB4B3B2130FAF240901638DCA55D21730E9A)
* 检查用户目录下国家码配置是否为CN。路径C:\Users\XXX\AppData\Roaming\Huawei\DevEcoStudio6.0\options\country.region.xml，手动修改为CN重启DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/OGyFHNwbR9OZIckMn2P1gQ/zh-cn_image_0000002658804713.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=A72B3E5CDF7B4ADC11734318667CD005C49798F5455EF10DA94ECBA2958E7C0A "点击放大")

### 问题三

* 可以通过以下方案解决IDE高耗电:
  1. 开启IDE省电模式： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7r3aACuIQHWpIJ8qhTUPBQ/zh-cn_image_0000002628565346.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=56473AC2B51759857526E4FFE062AA88E98FC0EC9DBAE75A207FD7379047969B)

  2. 禁用CodeGlance（缩略图）等非必需插件，减少图形渲染负担： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ccJ9Z20NSMyOarvs009cLQ/zh-cn_image_0000002628405444.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=42E22850926D8AF18F4DEEB0AFF90B7339844D753CB63DD50E96049647829576 "点击放大")

  3. 禁用GPU渲染:在idea.properties文件中添加sun.java2d.opengl=false，idea.properties位于DevEco Studio安装目录的bin目录下。

### 问题四

* 关闭jcef的GPU渲染：
  1. 点击右上角的放大镜图标，搜索配置项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/J-FZESr_Rgq7jK08tgg3pQ/zh-cn_image_0000002658924653.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=6046E9278CA6DF9FC69891B89B29F31CF9E55E1C33C6FDA60903F221439A1795)

  2. 输入registry，点击下面的Registry...选项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ztXbvFsqSjqsSgPlFf6X8A/zh-cn_image_0000002658804715.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=065FA6ADC2210668E63F18FF91E182221283385E7F73358A779DDDAC27042948)

  3. 直接输入gpu进行查找，勾选ide.browser.jcef.gpu.disable这一项，重启IDE： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/fQQefYEVTGKksxthqhW_Yw/zh-cn_image_0000002628565348.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=36215A2FC73D5A7C1825F53FB047DA6BAADE86762004D4F3A75201912AAEAC76)

* 可能是DevEco Studio权限不足导致，以管理员身份启动DevEco Studio：
  1. 在DevEco Studio安装目录的bin目录找到DevEco Studio的启动图标： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/Ga50mKhaTsSDznXT9ag0iQ/zh-cn_image_0000002628405446.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=841C55CF55CAF6B1D4810A29E985BEBEC5D2B811BFD8101F9160B39E81A095F5)

  2. 选中启动图标右键->属性->兼容性->以管理员身份运行此程序->确定，启动DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/CLzSpcK9TsmVpJgKVTDPBA/zh-cn_image_0000002658924655.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=8036D07DFFE0DCC7F5337EDC5C4253C48D70B9E639CC962C3F0303DAA94145DC)

* jcef文件缺失导致： 检查jbr/bin/server/jvm.dll及jbr/bin/chrome_elf.dll是否存在，jcef文件缺失，导致jcef进程无法拉起，如果不存在，则需要重新安装DevEco Studio：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/oDA6ZErtTFqswoBqvVqXMA/zh-cn_image_0000002658804717.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=135DD02734432575DD26D257CF342434123134477613E6A108EFC557EA70051D)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/qDYhhAOESuK47f_PWQnxBg/zh-cn_image_0000002628565350.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8E47FCDC2C4E0B5FB1225293CDE4CA5B91E12C02262C3B2DD28FC6683B23F19 "点击放大")
* jcef沙箱环境与当前电脑环境冲突，导致jcef无法正常工作，关闭jcef沙盒功能：
  1. 点击右上角的放大镜图标，搜索配置项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/unkoOM1kT_u36CGSIMw5uw/zh-cn_image_0000002628405448.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA3A87A3C15B08E0A9CAA0389241162A68DCEEE544D279C23AD2B75E0EF30B94)

  2. 输入registry，点击下面的Registry...选项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/m0voCZLnRtyLF0UDenK1GQ/zh-cn_image_0000002658924673.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3FDBC07ABFD92506768ED4C0C31375E1D4C02EF94A4175226CCBF2EA29DCD89)

  3. 直接输入sandbox进行查找，取消勾选ide.browser.jcef.sandbox.enable这一项，重启IDE： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/DLcvy3FITUan6X2qP501Vw/zh-cn_image_0000002658804735.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FA12226DB578A0CD1C309F861D41188C312BA7122511FC7462449C36E8853A7)


# DevEco Studio安装后使用过程中常见配置问题

## 问题现象

问题一：当前代码不展示高亮，并且也不显示代码补全提示。

问题二：开发工具DevEco Studio安装后Tools下没有显示Device Manager选项，在设备预览下拉表中也没有Device Manager选项。

问题三：DevEco Studio开启后特别耗电，如何配置可以降低耗电。

问题四：使用DevEco Studio，新建工程、新建模块、Project Structure、Choose Process等页面显示空白。

## 解决方案

### 问题一

* 检查是否误操作关闭了该文件的语法检查，将OFF修改为All Problems查看代码是否恢复高亮，若未恢复高亮，则重启DevEco Studio重试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/7AnTDrnXTzaSkKmspXsalw/zh-cn_image_0000002658804709.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=03E9FF501391C713C137EBBCE513AEE6DD0B908F83145AB39EA0611CE103256B "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/WpMAn_HCQLa28tbDjd1vFw/zh-cn_image_0000002628565342.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AAD310E1853B51ED922B3C42DF08BEBE6AA0F0F6702BCE950A2AD1E9F28CC36 "点击放大")
* 检查是否开启了省电模式，取消省电模式： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/LTWMAppiSZSodopckLpv2Q/zh-cn_image_0000002628405440.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B75DC6B1105C6FA6F6FB0FB51484F2C11DD1B6232BDC4514382A50E2D7F3EA9)

* 缓存问题，导致未正确索引该文件，清除缓存重新运行DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ZYKWHlXhSUeakpW1VLOTTA/zh-cn_image_0000002658924649.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=2294E391EAFA83687BEC19B45D6AD346FA2F1C38E610D59CE23E11EB3D6F794F)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/19yLwqTHTUu1qFZ-kMrNiA/zh-cn_image_0000002658804711.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E90B198E2C80FC9A235A66ED4666CEC685D8DD6DE8C8DDCA85EE86ADE0F8080)

### 问题二

* 在DevEco Studio->Settings->OpenHarmony SDK检查是否安装SDK。没有SDK的话可以点击对应版本进行更新或者下载： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/0FPlZoMwTX2BQrkVwqcCJw/zh-cn_image_0000002628565344.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=8367195E94326A95834D02690CFAA13A381DE371DC906B8F4B7067A5673202DD "点击放大")

* 模拟器当前仅支持在中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）使用，确认开发者账号是否满足，通过右上角图标登录或更换账号： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/b3-bmap_SVCChrerR4XCOw/zh-cn_image_0000002628405442.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4CF8AEB72150EF15074EE09D55CD482D16B9D4ADBED3F8E13587796C2AE717F)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/SaZhttxYTv2_eMNIWa81mg/zh-cn_image_0000002658924651.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=091BDC56654B1B5A5BE224F91F785E460877E031124477D0F6B8A299ADA0C5E1)
* 检查用户目录下国家码配置是否为CN。路径C:\Users\XXX\AppData\Roaming\Huawei\DevEcoStudio6.0\options\country.region.xml，手动修改为CN重启DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/OGyFHNwbR9OZIckMn2P1gQ/zh-cn_image_0000002658804713.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=83EFE43C5AABECD969BE1D7F48EE292BEF3C5E8C5E09E9BBB06A12977011A383 "点击放大")

### 问题三

* 可以通过以下方案解决IDE高耗电:
  1. 开启IDE省电模式： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7r3aACuIQHWpIJ8qhTUPBQ/zh-cn_image_0000002628565346.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=939B74DB76903DE2686602154C6A4AEF390C348C15137005D31F6A69F31FAF91)

  2. 禁用CodeGlance（缩略图）等非必需插件，减少图形渲染负担： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ccJ9Z20NSMyOarvs009cLQ/zh-cn_image_0000002628405444.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F303CABBEC4760B7DC89AAA299E6169035B39283F062F9DDA03ABE9751E9A00 "点击放大")

  3. 禁用GPU渲染:在idea.properties文件中添加sun.java2d.opengl=false，idea.properties位于DevEco Studio安装目录的bin目录下。

### 问题四

* 关闭jcef的GPU渲染：
  1. 点击右上角的放大镜图标，搜索配置项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/J-FZESr_Rgq7jK08tgg3pQ/zh-cn_image_0000002658924653.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=40ED7F0966D87D8CCA2F776C9A3BABCD485A4A7EA4D33877AEE407183348213C)

  2. 输入registry，点击下面的Registry...选项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ztXbvFsqSjqsSgPlFf6X8A/zh-cn_image_0000002658804715.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F50403EF509D0816EA7ED9B76E909CB407571DA733CD8BBCD519DC77316B4BE)

  3. 直接输入gpu进行查找，勾选ide.browser.jcef.gpu.disable这一项，重启IDE： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/fQQefYEVTGKksxthqhW_Yw/zh-cn_image_0000002628565348.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=79200B3CE88A3FFB7551B18C48349048BC75966D2E1E1CF931908B7AAD54C1B4)

* 可能是DevEco Studio权限不足导致，以管理员身份启动DevEco Studio：
  1. 在DevEco Studio安装目录的bin目录找到DevEco Studio的启动图标： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/Ga50mKhaTsSDznXT9ag0iQ/zh-cn_image_0000002628405446.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=914D0DE92CD85E7E39A2E698215107A044A324A2753A00957F3F84B0836D3C6F)

  2. 选中启动图标右键->属性->兼容性->以管理员身份运行此程序->确定，启动DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/CLzSpcK9TsmVpJgKVTDPBA/zh-cn_image_0000002658924655.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=B51C81F90FE0B5EDC48E8A0A22CFB92C6B101EE2351BC6F68A03A15C56E952BE)

* jcef文件缺失导致： 检查jbr/bin/server/jvm.dll及jbr/bin/chrome_elf.dll是否存在，jcef文件缺失，导致jcef进程无法拉起，如果不存在，则需要重新安装DevEco Studio：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/oDA6ZErtTFqswoBqvVqXMA/zh-cn_image_0000002658804717.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C10CA43795976AE66CC916BA7F423C651BE5FCBF88DA01F582C0E7D4B8EDE27)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/qDYhhAOESuK47f_PWQnxBg/zh-cn_image_0000002628565350.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=611C6E7D3C925676921D372830FE0365A6ECC5A08B62EC77216025B436DDA83C "点击放大")
* jcef沙箱环境与当前电脑环境冲突，导致jcef无法正常工作，关闭jcef沙盒功能：
  1. 点击右上角的放大镜图标，搜索配置项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/unkoOM1kT_u36CGSIMw5uw/zh-cn_image_0000002628405448.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFA1AC4F5B8406AFD18CFBC7CA9E73146962A7064037B0CF7E9797762F373D55)

  2. 输入registry，点击下面的Registry...选项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/m0voCZLnRtyLF0UDenK1GQ/zh-cn_image_0000002658924673.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5097405F786A80C8ACBB3621FC0914A4FE6E5ABA798E24ADA41E48185397822)

  3. 直接输入sandbox进行查找，取消勾选ide.browser.jcef.sandbox.enable这一项，重启IDE： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/DLcvy3FITUan6X2qP501Vw/zh-cn_image_0000002658804735.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=45B9910EEA3A317E28FD97345473491E8B9B1F7B255782BEA7DDA07EB704BF7A)


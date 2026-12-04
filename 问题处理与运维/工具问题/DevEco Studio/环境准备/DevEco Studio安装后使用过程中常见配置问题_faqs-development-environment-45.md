# DevEco Studio安装后使用过程中常见配置问题

## 问题现象

问题一：当前代码不展示高亮，并且也不显示代码补全提示。

问题二：开发工具DevEco Studio安装后Tools下没有显示Device Manager选项，在设备预览下拉表中也没有Device Manager选项。

问题三：DevEco Studio开启后特别耗电，如何配置可以降低耗电。

问题四：使用DevEco Studio，新建工程、新建模块、Project Structure、Choose Process等页面显示空白。

## 解决方案

### 问题一

* 检查是否误操作关闭了该文件的语法检查，将OFF修改为All Problems查看代码是否恢复高亮，若未恢复高亮，则重启DevEco Studio重试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/7AnTDrnXTzaSkKmspXsalw/zh-cn_image_0000002658804709.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=164E87ED807A918B3A889996BBF2A6CD8C871BDE175A2B474EAC99487659A69E "点击放大")

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/WpMAn_HCQLa28tbDjd1vFw/zh-cn_image_0000002628565342.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7B1248DD87B3C24718DB920DC20F18CC2FD19CF2D4A9BB01692EB89D3DCD836 "点击放大")
* 检查是否开启了省电模式，取消省电模式： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/LTWMAppiSZSodopckLpv2Q/zh-cn_image_0000002628405440.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC627EDEB0F841856631AB40BB26EF9BFBCCD0E81504E3F3F17E0EA8CDE5291A)

* 缓存问题，导致未正确索引该文件，清除缓存重新运行DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ZYKWHlXhSUeakpW1VLOTTA/zh-cn_image_0000002658924649.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B205F225CB4F2F9E474AD8E824764FFE0245117AB1D26F11B37D04EB43D9433)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/19yLwqTHTUu1qFZ-kMrNiA/zh-cn_image_0000002658804711.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=3952DD665484F797A441CD5521E3A1E4D708356F7346A4F8EDFBB9CD13695E67)

### 问题二

* 在DevEco Studio->Settings->OpenHarmony SDK检查是否安装SDK。没有SDK的话可以点击对应版本进行更新或者下载： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/0FPlZoMwTX2BQrkVwqcCJw/zh-cn_image_0000002628565344.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=C02039D4F39F412FC2E4445374380E7CDCD8025516FBB5AE7A7BF1E890FB6EC2 "点击放大")

* 模拟器当前仅支持在中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）使用，确认开发者账号是否满足，通过右上角图标登录或更换账号： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/b3-bmap_SVCChrerR4XCOw/zh-cn_image_0000002628405442.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F87B9B7F4BC15842A5072BE1BCB0556EF78C67A6F340BFBFE22B95FE951FDCA)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/SaZhttxYTv2_eMNIWa81mg/zh-cn_image_0000002658924651.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=F044964A1B13302AB1BC9C487B9F143A03631ACA9D5ED515A998050C134B1222)
* 检查用户目录下国家码配置是否为CN。路径C:\Users\XXX\AppData\Roaming\Huawei\DevEcoStudio6.0\options\country.region.xml，手动修改为CN重启DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/OGyFHNwbR9OZIckMn2P1gQ/zh-cn_image_0000002658804713.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=117A124ED175B873E5324424E08C6A5E7514FD6C2D09E053BEC4E543103DEF22 "点击放大")

### 问题三

* 可以通过以下方案解决IDE高耗电:
  1. 开启IDE省电模式： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7r3aACuIQHWpIJ8qhTUPBQ/zh-cn_image_0000002628565346.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9C5B4893B94A468813299F48BF637BE2C8A08EE5116EC289B645573144DC10D)

  2. 禁用CodeGlance（缩略图）等非必需插件，减少图形渲染负担： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ccJ9Z20NSMyOarvs009cLQ/zh-cn_image_0000002628405444.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=19D0C0B9546E22E81B11E3FA3EBB3F5C85B310373BE4C4986B5782CB0B5811A0 "点击放大")

  3. 禁用GPU渲染:在idea.properties文件中添加sun.java2d.opengl=false，idea.properties位于DevEco Studio安装目录的bin目录下。

### 问题四

* 关闭jcef的GPU渲染：
  1. 点击右上角的放大镜图标，搜索配置项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/J-FZESr_Rgq7jK08tgg3pQ/zh-cn_image_0000002658924653.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2E4D9F0D32A1C342158A43235734833DBD0BDAA8BEDECACE19CE15F4105B27F)

  2. 输入registry，点击下面的Registry...选项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ztXbvFsqSjqsSgPlFf6X8A/zh-cn_image_0000002658804715.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=907AB7C20AF80569CB8948E28DD8ECC2E9863EBBE25B40C0CFF70FBFAC972DFD)

  3. 直接输入gpu进行查找，勾选ide.browser.jcef.gpu.disable这一项，重启IDE： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/fQQefYEVTGKksxthqhW_Yw/zh-cn_image_0000002628565348.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1ED1B08897B93A4A17BEFF5B356FBF3DA7A382D29586DA69E9AB12FEC06B272)

* 可能是DevEco Studio权限不足导致，以管理员身份启动DevEco Studio：
  1. 在DevEco Studio安装目录的bin目录找到DevEco Studio的启动图标： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/Ga50mKhaTsSDznXT9ag0iQ/zh-cn_image_0000002628405446.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1BC2177544141422366BCF41FA75E48419DB4B50691452BED86E33669E484AC)

  2. 选中启动图标右键->属性->兼容性->以管理员身份运行此程序->确定，启动DevEco Studio： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/CLzSpcK9TsmVpJgKVTDPBA/zh-cn_image_0000002658924655.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C009738814B76AFA7BB7AEFB2604DC29B39B5D685E68B753437A202E345C7EB)

* jcef文件缺失导致： 检查jbr/bin/server/jvm.dll及jbr/bin/chrome_elf.dll是否存在，jcef文件缺失，导致jcef进程无法拉起，如果不存在，则需要重新安装DevEco Studio：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/oDA6ZErtTFqswoBqvVqXMA/zh-cn_image_0000002658804717.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=87E8A7E1F405EF080E4D9C56691A9EB55ECB00EDE25714204ED8564A9552A97D)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/qDYhhAOESuK47f_PWQnxBg/zh-cn_image_0000002628565350.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D2C72CBB03BBDC2165EE40115A3ED44E4BF672C339384B5D742C2824A45F1A7 "点击放大")
* jcef沙箱环境与当前电脑环境冲突，导致jcef无法正常工作，关闭jcef沙盒功能：
  1. 点击右上角的放大镜图标，搜索配置项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/unkoOM1kT_u36CGSIMw5uw/zh-cn_image_0000002628405448.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=44BD4B3BFB6FA32375D23599EDBE26DCA17B4E727183E3B66B684D8022D39F4C)

  2. 输入registry，点击下面的Registry...选项： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/m0voCZLnRtyLF0UDenK1GQ/zh-cn_image_0000002658924673.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=441FB614CC8154FE18BE02CB330D1CC723925C5B8D18151751277567E0A301FD)

  3. 直接输入sandbox进行查找，取消勾选ide.browser.jcef.sandbox.enable这一项，重启IDE： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/DLcvy3FITUan6X2qP501Vw/zh-cn_image_0000002658804735.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=87689ED1F07A9D76B353DD0F0F9FD792AB5B62727DD45B72AE250A6DF068D958)


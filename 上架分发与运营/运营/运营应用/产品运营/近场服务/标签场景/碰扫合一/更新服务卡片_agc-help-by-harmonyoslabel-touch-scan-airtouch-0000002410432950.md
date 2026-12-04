# 更新服务卡片

1. 在标签服务页面，点击"更新服务卡片"跳转到AirTouch服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/N82jWQHKTBCM7dUXBmX33w/zh-cn_image_0000002748529303.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E70DCF5C5D47E64793ED0724D2BAA4C609491493CEA7C9531FBE8A8F3A5467E7)

2. 在AirTouch服务页面，点击"申请直达服务"进入"直达服务列表"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/IO3z6IfJRO2JymOjPo_wXw/zh-cn_image_0000002719089392.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ACAF346EBD2821B644FFEF932C6EA9270CEDE457A432ED7E6647C9973AD4734)

3. 从"直达服务列表"中找到需要修改的服务，点击"修改"，进入"修改商家服务"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/2r3DU1dmRSConl2KARchAA/zh-cn_image_0000002718929470.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B45CEDDF3BE5E11F6E71A84CCB90C9483461635DFB0E6675AD6A672E7C36BBFD)

4. 在"修改商家服务"页面，"设置安全校验方式"步骤直接点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/7hScdvbqRpC514osNdjchA/zh-cn_image_0000002748609375.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B109A63079DF28A9E9DA8F33C5A964D01D8155A93FFE401577E28ED37E19CD)

5. 设置AirTouch Card样式 ，并查看预览效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/vjt0T3YaRIOc9x0UWVttEQ/zh-cn_image_0000002719089400.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=4290676ED538DB6B8FC2284A28A15785CF4A5E04AA52315407A82866ADEC35BB)

   **服务跳转地址设置**

   |链接类型|配置项|填写说明|
   |:-----------|:----------------------|:-------------------------------------------------------------------------------------------------------------------------------------|
   |普通链接跳转|鸿蒙元服务|输入元服务跳转地址，长度为0~256个字符。 地址为Want类型的json格式，示例如下： {"bundleName":"xxx","abilityName":"xxx","moduleName":"xxx","parameters":"{"xxx":"xxx"}"}|
   |普通链接跳转|鸿蒙app|输入应用跳转地址，长度为0~256个字符。 地址为Want类型的json格式，示例如下： {"bundleName":"xxx","abilityName":"xxx","moduleName":"xxx","parameters":"{"xxx":"xxx"}"}|
   |Applinking跳转|鸿蒙AppLinking(应用或元服务均适用)|输入应用链接域名或元服务链接网址。|
   |Applinking跳转|服务路径|如果您需要实现碰一碰该标签，打开应用或元服务内指定页面，可以在此输入自定义域名路径，长度为0~256个字符。 例如：/path1/path2/path3|
   |Applinking跳转|自定义参数|如果您需要实现碰一碰该标签，打开应用或元服务内指定页面，可以在此输入自定义参数，长度为0~256个字符。 需要按key=value的键值对形式输入，多个键值对之间以"&"分隔。 例如：key1=value1&key2=value2&key3=value3|

6. 完成服务卡片修改后，点击"提交"等待审核。审核通过后，即可碰一碰体验更新后的服务，无需再次烧录标签。


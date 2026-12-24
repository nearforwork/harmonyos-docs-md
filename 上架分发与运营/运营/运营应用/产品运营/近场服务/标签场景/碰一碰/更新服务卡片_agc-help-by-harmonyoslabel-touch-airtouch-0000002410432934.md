# 更新服务卡片

1. 在标签服务页面，点击"更新服务卡片"跳转到AirTouch服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/9XhSYDsjSBqMBxpW_UTPAQ/zh-cn_image_0000002748609483.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=E095AEF457796DD8108E679ED960D0C6A01AA1CA0F99EBECD5BEFB6E101A5E80)

2. 在AirTouch服务页面，点击"申请直达服务"进入"直达服务列表"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/ZfK3CeRcQuSUB6UL67Ryfw/zh-cn_image_0000002748609485.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF48D25C1F0A6E24264B4C56B7DA3C7FCAFB0DA6B2E33EF022F4CF4DAF208F03)

3. 从"直达服务列表"中找到需要修改的服务，点击"修改"，进入"修改商家服务"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/1W8xiazqT--WLulX61PjPw/zh-cn_image_0000002748609487.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=32A22EC3F85CDD383A168973A58855587225507E2EC4B84FC962030B8FFC0B22)

4. 在"修改商家服务"页面，"设置安全校验方式"步骤直接点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/Au3GBr4aT7GfLMAdofmCDw/zh-cn_image_0000002719089506.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3378B2581F07E806DFA0861B2A331DDACB55BC7FB5E7098E571014C84803F7AE)

5. 设置AirTouch Card样式 ，并查看预览效果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/r01otO-ES8-dEqNh1Mj4qg/zh-cn_image_0000002718929586.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE94F82B6FDE462D58EB3C6F9D9D6E5819A38346407BE7C90C0DEF46D71369CE)

   **服务跳转地址设置**

   |链接类型|配置项|填写说明|
   |:-----------|:----------------------|:-------------------------------------------------------------------------------------------------------------------------------------|
   |普通链接跳转|鸿蒙元服务|输入元服务跳转地址，长度为0~256个字符。 地址为Want类型的json格式，示例如下： {"bundleName":"xxx","abilityName":"xxx","moduleName":"xxx","parameters":"{"xxx":"xxx"}"}|
   |普通链接跳转|鸿蒙app|输入应用跳转地址，长度为0~256个字符。 地址为Want类型的json格式，示例如下： {"bundleName":"xxx","abilityName":"xxx","moduleName":"xxx","parameters":"{"xxx":"xxx"}"}|
   |Applinking跳转|鸿蒙AppLinking(应用或元服务均适用)|输入应用链接域名或元服务链接网址。|
   |Applinking跳转|服务路径|如果您需要实现碰一碰该标签，打开应用或元服务内指定页面，可以在此输入自定义域名路径，长度为0~256个字符。 例如：/path1/path2/path3|
   |Applinking跳转|自定义参数|如果您需要实现碰一碰该标签，打开应用或元服务内指定页面，可以在此输入自定义参数，长度为0~256个字符。 需要按key=value的键值对形式输入，多个键值对之间以"&"分隔。 例如：key1=value1&key2=value2&key3=value3|

6. 完成服务卡片修改后，点击"提交"等待审核。审核通过后，即可碰一碰体验更新后的服务，无需再次烧录标签。


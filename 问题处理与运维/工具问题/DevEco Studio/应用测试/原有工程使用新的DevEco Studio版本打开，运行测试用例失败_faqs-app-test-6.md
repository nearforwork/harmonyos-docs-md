# 原有工程使用新的DevEco Studio版本打开，运行测试用例失败

**问题现象**

如果工程是在DevEco Studio 3.1.0.400之前版本创建的，升级DevEco Studio至3.1.0.400及以上版本后，原有工程运行测试用例会失败，并提示"A page configured in 'test_pages.json' must have one and only one '@Entry' decorator"。

**图1**   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/zmW9qcj9RWinNOoxVo_Qew/zh-cn_image_0000002654798187.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FF6BADA8318FE13F4F20C17A52511F0C166222DADA718D07CC041271B5D6965 "点击放大")

**解决措施**

将TestRunner、TestAbility目录改为小写testrunner、testability，再次运行测试用例。

**图2**   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Ke-XEQRDQ8qjeezt-syFjw/zh-cn_image_0000002624638726.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B69558476832A97FC5305D3253A6D32D2403879B45E6B5B7097D53B24DED38 "点击放大")


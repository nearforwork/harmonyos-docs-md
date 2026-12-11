# 原有工程使用新的DevEco Studio版本打开，运行测试用例失败

**问题现象**

如果工程是在DevEco Studio 3.1.0.400之前版本创建的，升级DevEco Studio至3.1.0.400及以上版本后，原有工程运行测试用例会失败，并提示"A page configured in 'test_pages.json' must have one and only one '@Entry' decorator"。

**图1**   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/zmW9qcj9RWinNOoxVo_Qew/zh-cn_image_0000002654798187.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A2D6F27AE6992E1983229A6A06FE6D02A65E52533FE094A70A5D5AD0190EFAE "点击放大")

**解决措施**

将TestRunner、TestAbility目录改为小写testrunner、testability，再次运行测试用例。

**图2**   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Ke-XEQRDQ8qjeezt-syFjw/zh-cn_image_0000002624638726.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6543619A7855E87C94EDC3DB2A39BD2E137EA3D61518F19079CF9FDD1AAA3F5 "点击放大")


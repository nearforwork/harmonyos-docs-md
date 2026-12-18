# 新增对象类型

开发者需要基于HarmonyOS 开发者中心创建对象类型。

## 前提条件

已[开通云数据库服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-enable-database)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。

2. 点击左上角切换至项目控制台，在项目列表中点击需要配置云数据库的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/1Ad-nbXTRziMddya4lzf0A/zh-cn_image_0000002810364814.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1C16024BF209F0AE9108C5E158EC607FC0BDD84E265A3F44F237285611741F8)
3. 左侧导航栏选择"开放能力配置 > 云数据库"，进入云数据库页面。

4. 点击"新增"，创建新的对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/63YQDho_QTymKmPJmJPTTA/zh-cn_image_0000002810364836.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=598F4BCAA46E1221549F71096EE8385DAD47D76C13707BC03F053BF78079756C)
5. 输入"对象类型名"为"BookInfo"后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Lz4n8-hXTNGl5G45DPpcgQ/zh-cn_image_0000002838524733.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FF1F9B55583691BD182257E3CF647BCA8424B4AEE4F6A587DDE851D4928AB9C)
6. 点击"+新增字段"，新增如下表字段后，点击"下一步"。

   |字段名称|类型|主键|非空|加密|默认值|
   |:-----------|:------|:-|:-|:-|:--|
   |id|Integer|✓|✓|--|--|
   |bookName|String|--|✓|--|--|
   |author|String|--|--|--|--|
   |price|Double|--|--|--|--|
   |borrowerId|Integer|--|--|--|--|
   |borrowerName|String|--|--|--|--|
   |borrowerTime|Date|--|--|--|--|

7. 点击"+"新增索引，设置"索引名"为"bookName"，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/chCU5XB4SbuwAggT_R4twQ/zh-cn_image_0000002810524832.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EB8E710A204D1A7E360E7691A4580FB71FEF25A5DED5BE7BFA2A97E467D8144)
8. 按照如下要求设置各角色权限后，点击"确定"。

   |角色|query|upsert|delete|说明|
   |:----|:----|:-----|:-----|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |所有人|✓|✓|✓|代表所有用户，包含认证和非认证用户。 该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。 但是，不建议将upsert和delete权限配置给所有人角色。 当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**所有人**角色将不会拥有query、upsert和delete权限，且不允许修改。|
   |认证用户|✓|✓|✓|经过登录认证的用户。 该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。 当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**认证用户**角色将不会拥有query、upsert和delete权限，且不允许修改。|
   |数据创建者|✓|✓|✓|经过认证的数据创建用户。 该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。 每条数据都有其对应的数据创建人（即应用用户），每个数据创建者仅可以upsert或者delete自己创建的数据，不能upsert或者delete他人创建的数据。 数据创建者的信息保存在数据记录的系统表中。|
   |管理员|✓|✓|✓|应用开发者，主要是指通过HarmonyOS 开发者中心或FaaS（Function as a Service，函数即服务）侧访问云数据库的角色。 该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。 管理员可以管理并配置其他角色的权限。|

9. 创建完成后返回对象类型列表，可以查看已创建的对象类型。

10. 勾选创建的BookInfo对象类型，点击"导出"。若不勾选对象类型，默认导出所有对象类型。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/zfOlh8oVRautAz_glLfQKw/zh-cn_image_0000002838484765.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=01447D6336D9CEAFF0D8AFA3DE5D12838837213D823F2B80BFB7D03E83DE3506)
11. 导出"json格式"文件，点击"确定"。后续[引入对象类型文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-database-add-file)时，需要使用此文件。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/_Ql_thpcSUi8d6J0ZLI2yw/zh-cn_image_0000002810364838.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BB7D2A2B2C17CDEEF9D9E05BD40351DA206EB4DA0E307EE40E3C232FB7D25BB)


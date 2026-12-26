# 新增对象类型

开发者需要基于HarmonyOS 开发者中心创建对象类型。

## 前提条件

已[开通云数据库服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-enable-database)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。

2. 点击左上角切换至项目控制台，在项目列表中点击需要配置云数据库的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/elJscagnRFScjO5HSQO8YA/zh-cn_image_0000002843858683.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AEB2F18376B39D36E1DC05D395809C8BD380F94904C2FF55B250134BC633FE5)
3. 左侧导航栏选择"开放能力配置 > 云数据库"，进入云数据库页面。

4. 点击"新增"，创建新的对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/AcR6o3Z5RfmdCHm11KIMXw/zh-cn_image_0000002843858705.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=63E885DDC0F333B7EA27B00F1D96C52A7D25367691BF5CA2AED5360AE0524982)
5. 输入"对象类型名"为"BookInfo"后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/verojnQKSViK1SKKQ0lrFQ/zh-cn_image_0000002843778725.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=367D1CBA46BC616223DDE0AF9BD87101B853787939FF251924FB4887DAB72EA5)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/0kriTw0nTw653NV_wT6gJg/zh-cn_image_0000002815738934.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=45F6FCD7E0B3350047F30AF480FC320535DE1098C3BBDC862175FA0ABCFCE754)
8. 按照如下要求设置各角色权限后，点击"确定"。

   |角色|query|upsert|delete|说明|
   |:----|:----|:-----|:-----|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |所有人|✓|✓|✓|代表所有用户，包含认证和非认证用户。 该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。 但是，不建议将upsert和delete权限配置给所有人角色。 当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**所有人**角色将不会拥有query、upsert和delete权限，且不允许修改。|
   |认证用户|✓|✓|✓|经过登录认证的用户。 该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。 当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**认证用户**角色将不会拥有query、upsert和delete权限，且不允许修改。|
   |数据创建者|✓|✓|✓|经过认证的数据创建用户。 该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。 每条数据都有其对应的数据创建人（即应用用户），每个数据创建者仅可以upsert或者delete自己创建的数据，不能upsert或者delete他人创建的数据。 数据创建者的信息保存在数据记录的系统表中。|
   |管理员|✓|✓|✓|应用开发者，主要是指通过HarmonyOS 开发者中心或FaaS（Function as a Service，函数即服务）侧访问云数据库的角色。 该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。 管理员可以管理并配置其他角色的权限。|

9. 创建完成后返回对象类型列表，可以查看已创建的对象类型。

10. 勾选创建的BookInfo对象类型，点击"导出"。若不勾选对象类型，默认导出所有对象类型。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/-fPsCh0jS4CfbcP-7QhqTw/zh-cn_image_0000002815578964.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B552A3EE977E2383B268DC5938FC11FB82ED479ABC364E8744A21542F19C050)
11. 导出"json格式"文件，点击"确定"。后续[引入对象类型文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-database-add-file)时，需要使用此文件。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/6pHj_xpnQBWc6qOiFlv0Qw/zh-cn_image_0000002843858707.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=17C76FF50EF2B4113A2CCF64DB2C5BFF07EFA44CE077EB7510D127B8368AF3F5)


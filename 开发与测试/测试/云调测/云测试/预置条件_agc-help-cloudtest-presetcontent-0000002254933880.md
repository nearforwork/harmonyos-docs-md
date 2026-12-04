# 预置条件

在云测试自动化遍历测试过程中，您的应用可能需要登录才可以进入，或者您希望在测试过程中能够通过云测试点击某些控件、对某些控件执行文本输入，或者直接忽略掉某些控件，因此，云测试在创建测试任务时增加了预置条件的选项，以实现以上场景。您可以在创建测试任务的过程中新增预置条件，也可通过云测试主界面的"预置条件"页签新增预置条件，在需要时直接使用已预置的条件，省去反复输入的不便。

## 在创建测试任务的过程中预置条件

### 前提条件

* 您准备的必须是已[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)且打包时编译模式设置为"release"的应用包，不同格式的应用包大小均不可超过4GB。
* 您准备的应用需要账号和密码登录，且准备好了账号和密码。或者您获取到了需要自定义指令的应用包名和应用包内对应的控件ID。

### 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 在左上角的应用列表中点击"切换至项目"，选择需要测试的项目。
3. 在左侧导航栏选择"质量和运维 > 云测试"，进入云测试主界面。
4. 选择"测试任务"页签，点击"创建测试任务"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/T9ZaW-A6Tu6HFgUFHQxZ0g/zh-cn_image_0000002764135826.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A46EFD2BC2AA43464FBB196FBA52CCE54AFFA359392B2CAC6E8193A8C26A3B95 "点击放大")

5. 进入"配置测试任务"页面，在"测试对象"和"测试任务"区域进行基础信息配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/XLU2QMRWSjGAoq0_ZBYi4g/zh-cn_image_0000002793455907.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F59EFD48D885602DC5648F626D2D6A33F28DE579B24994FA5219DB033C777FE8 "点击放大")

6. 在"预置条件"区域，您可以新增预置条件，也可以复用历史预置条件。
   * 新增预置条件 如果您之前没有设置过预置条件，请参考以下步骤操作：

     1. 填写登录信息。在"xPath"后的两个方框内分别输入账号控件路径和密码控件路径。在"登录凭据"后的两个方框内分别输入账号和密码，点击"新增"可预置多个账号和密码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Nl6Aa1vJT9GibLEcGKXYHQ/zh-cn_image_0000002764137056.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7816F25BFA2DE5C9D6BE08DD40D8077096AE4E1D1DCB0B8726DB7D85EB1A2AB "点击放大")

        |**参数**|**说明**|
        |:------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
        |账号xPath|账号控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ] > 说明 > xPath可以使用[DevEco Testing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/get-familiar)自带的UIViewer工具查看。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/6H0ndf4oQSe-rTh6csQDeQ/zh-cn_image_0000002793375697.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CB08C98692E0284B7465D224BF459FA38EBFDDFEA8CEF11E96BBCEACB5C5838)|
        |密码xPath|密码控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |账号|应用注册的账号。限长32字符，不允许有空格。|
        |密码|应用注册账号设置的密码。限长32字符，不允许有中文和空格。|

     2. 填写自定义指令。点击"新增"可预置多个自定义指令。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/4k11BgouStiewJkS8IiQkQ/zh-cn_image_0000002764137066.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=21BD3E32DA6215CF359DDA109A5895545B6E2E33C11D83DB934676851F06F73B)

        |**指令**|**说明**|
        |:-----|:-------------------------------------------------------------------|
        |点击|控件路径。某个或某些点击操作控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |输入文字|控件路径。某个或某些输入文字控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |输入文字|输入值。限长512个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |忽略|控件路径。某个或某些忽略控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|

     3. 您可以打开"存为新预置条件"开关，并填写预置条件名称（只能包含中英文、数字、+ @ /_ . : [ ]）和预置条件说明。 说明
        >
        > 此步骤为可选。如果您打开了"存为新预置条件"开关，填写的登录信息将被保存，以便下次直接使用。如果未打开此开关，此次编辑的信息将不会被保存。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/Jj-wcOeeTjC-PgWsnNqsVg/zh-cn_image_0000002763977162.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C29DAB39E4A6AF5D40AD2E782DB6478A76EA6EA55F2827F8B79638547E1AF89B)

        保存的预设条件可在"预置条件"页签中查看和编辑。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/9XvmTxhwQOGmMiYfrWnJKg/zh-cn_image_0000002763977172.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=67551577D39D8F0BAC5BED2AFF78DBA955FD0F097E9F8CC733054B3A2783B8C6)
     4. 完成相关信息填写后，点击页面右上角的"下一步"，继续进行测试设备的配置。
   * 复用历史预置条件 如果您之前在创建测试任务过程中保存过预置条件，或是在"预置条件"页签中创建过预置条件，则可选择复用历史预置条件。

     1. 点击"可选择已有预置条件"下拉框，选择对应的预置条件，登录信息区域将自动填充预置的条件信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/bTx_4xFYQ5OEqzfqsC9aDg/zh-cn_image_0000002793455903.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C73FD45067DED30AF5F7FA5B49A818A5AD1FA94ED8D9DBDABF13404766A86D8)

     2. 完成相关信息填写后，点击页面右上角的"下一步"，继续进行测试设备的配置。
7. 在"选择测试设备"页面，您可以在搜索框中输入机型名称筛选机型，也可以根据设备形态、系统版本、API Level以及我的收藏、是否空闲机型、是否优惠机型等维度筛选您所需的机型。选择完成后，点击右上角的"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/NrjsQltrTGyddMfD7Xct6g/zh-cn_image_0000002763977166.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=49A0E4F49485CD97CBAFA75F5A676EBD3C6D4D9D3082BBF7B5E26B2462377B5F "点击放大")

## 管理预置条件

您可在"预置条件"页签下创建、编辑和删除预置条件。

### 创建预置条件

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 在左上角的应用列表中点击"切换至项目"，选择需要测试的项目。
3. 在左侧导航栏选择"质量和运维 > 云测试"，进入云测试主界面。
4. 选择"预置条件"页签，点击右上角的"新增预置条件"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/lSuTzbBCSKyvALPzD0Ac2w/zh-cn_image_0000002793455905.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED429276FEBDCE1C9B363A5F93243C5171BBB9F99E4F94249EEFE54CA8FC944B)

5. 填写预置条件相关内容。 说明
   > * 一个预置条件中登录信息和自定义指令可二选一填写，也可全部填写。
   > * 登录凭据最多支持设置5个账号信息。
   > * 自定义指令最多支持设置10个指令。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/bga7oDwXT4OQIRDxEtUUvQ/zh-cn_image_0000002764137068.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=39E83B52AF2B5DBFCE7FDE0711208EB9B770012DCD425DAE18A803A410BFA483 "点击放大")
   * 填写预置条件名称（只能包含中英文、数字、+ @ /_ . : [ ]）和预置条件说明。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/vE5rG6MzQtW_jPOaoPlTzg/zh-cn_image_0000002764137072.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=13E6AAA67D152E9507015CB1AAD618B40E0A874074F32EE5816C9B2F0A6B1C81)

   * 填写登录信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/GYQX1X4LQwK86vEjIaq8Dg/zh-cn_image_0000002764137064.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF256399948C36D4170AE4E15DF88240799F58780D3396B755A852A700F28980)

     |**参数**|**说明**|
     |:------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |账号xPath|账号控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ] > 说明 > xPath可以使用[DevEco Testing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/get-familiar)自带的UIViewer工具查看。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nZc9_n3wTGOMG07LKRzviw/zh-cn_image_0000002793455911.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D742B3C5349CF40F1B56F2710A2D1FD94E34131780D9D1A442CA643E1386F20)|
     |密码xPath|密码控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
     |账号|应用注册的账号。限长32字符，不允许有空格。|
     |密码|应用注册账号设置的密码。限长32字符，不允许有中文和空格。|

   * 填写自定义指令。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/URTXaVJ9QEOx205P-RHm8w/zh-cn_image_0000002763977164.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1097A6900F87059D2638F2D89AB455516889957C42EA2181F5A1F997AD8AA23F)

     |**指令**|**说明**|
     |:-----|:-------------------------------------------------------------------|
     |点击|控件路径。某个或某些点击操作控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
     |输入文字|控件路径。某个或某些输入文字控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
     |输入文字|输入值。限长512个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
     |忽略|控件路径。某个或某些忽略控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|

6. 完成配置后，点击页面右上角的"保存"，预置条件列表中会出现新增的预置条件。

### 编辑和删除预置条件

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 在左上角的应用列表中点击"切换至项目"，选择需要测试的项目。
3. 在左侧导航栏选择"质量和运维 > 云测试"，进入云测试主界面。
4. 选择"预置条件"页签，点击预置条件列表"操作"列的"编辑"或"删除"对某个预置条件进行编辑或删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/uBEXEyxqSECEnGzCWlwyNQ/zh-cn_image_0000002793375693.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F6C7B290EA726E8AD88A95A04ADE5C5EBBBA1C4A02F10AF05C96EB3856FDF85)


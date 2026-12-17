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
4. 选择"测试任务"页签，点击"创建测试任务"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/T9ZaW-A6Tu6HFgUFHQxZ0g/zh-cn_image_0000002764135826.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=59C39F5563258AD77A6A82E0B0B5951E72D60113EAAA8C086B31182A46E318FE "点击放大")

5. 进入"配置测试任务"页面，在"测试对象"和"测试任务"区域进行基础信息配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/XLU2QMRWSjGAoq0_ZBYi4g/zh-cn_image_0000002793455907.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD267680853A0FCDECB7DBA93522BBAC352F97F6AF4DC1F195251C22455EF195 "点击放大")

6. 在"预置条件"区域，您可以新增预置条件，也可以复用历史预置条件。
   * 新增预置条件 如果您之前没有设置过预置条件，请参考以下步骤操作：

     1. 填写登录信息。在"xPath"后的两个方框内分别输入账号控件路径和密码控件路径。在"登录凭据"后的两个方框内分别输入账号和密码，点击"新增"可预置多个账号和密码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Nl6Aa1vJT9GibLEcGKXYHQ/zh-cn_image_0000002764137056.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=89503C61B600A11DA94F202CD31F1C91704B1165206364C905538D9537E08969 "点击放大")

        |**参数**|**说明**|
        |:------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
        |账号xPath|账号控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ] > 说明 > xPath可以使用[DevEco Testing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/get-familiar)自带的UIViewer工具查看。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/6H0ndf4oQSe-rTh6csQDeQ/zh-cn_image_0000002793375697.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B1013D6DEEDC47BA177398C88B8A5DF7DEB0E0D4830EBE8B65970F3454C3266)|
        |密码xPath|密码控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |账号|应用注册的账号。限长32字符，不允许有空格。|
        |密码|应用注册账号设置的密码。限长32字符，不允许有中文和空格。|

     2. 填写自定义指令。点击"新增"可预置多个自定义指令。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/4k11BgouStiewJkS8IiQkQ/zh-cn_image_0000002764137066.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=23B9CA3FE33B017CE209EB1D9AA2B92416D3538B135DC4DBB2A73270FFD67EDF)

        |**指令**|**说明**|
        |:-----|:-------------------------------------------------------------------|
        |点击|控件路径。某个或某些点击操作控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |输入文字|控件路径。某个或某些输入文字控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |输入文字|输入值。限长512个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |忽略|控件路径。某个或某些忽略控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|

     3. 您可以打开"存为新预置条件"开关，并填写预置条件名称（只能包含中英文、数字、+ @ /_ . : [ ]）和预置条件说明。 说明
        >
        > 此步骤为可选。如果您打开了"存为新预置条件"开关，填写的登录信息将被保存，以便下次直接使用。如果未打开此开关，此次编辑的信息将不会被保存。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/Jj-wcOeeTjC-PgWsnNqsVg/zh-cn_image_0000002763977162.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D773D92F9A0D30CD75CAAD9864ACA6CE81C2D13531CD921F0E8D4BC335FC1D1C)

        保存的预设条件可在"预置条件"页签中查看和编辑。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/9XvmTxhwQOGmMiYfrWnJKg/zh-cn_image_0000002763977172.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=881D9A7258D1E4B3DDA9826857ABAE6BB62EEBFA4EB05273523AD126497E1A3D)
     4. 完成相关信息填写后，点击页面右上角的"下一步"，继续进行测试设备的配置。
   * 复用历史预置条件 如果您之前在创建测试任务过程中保存过预置条件，或是在"预置条件"页签中创建过预置条件，则可选择复用历史预置条件。

     1. 点击"可选择已有预置条件"下拉框，选择对应的预置条件，登录信息区域将自动填充预置的条件信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/bTx_4xFYQ5OEqzfqsC9aDg/zh-cn_image_0000002793455903.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C7C772FBEA533BCE49C77BFB3FDAD912593AA9B9DF3B0B1D13EB387910382E3)

     2. 完成相关信息填写后，点击页面右上角的"下一步"，继续进行测试设备的配置。
7. 在"选择测试设备"页面，您可以在搜索框中输入机型名称筛选机型，也可以根据设备形态、系统版本、API Level以及我的收藏、是否空闲机型、是否优惠机型等维度筛选您所需的机型。选择完成后，点击右上角的"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/NrjsQltrTGyddMfD7Xct6g/zh-cn_image_0000002763977166.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=32FB090B8357BE40EBED175A73EBA4E8FCF6D9FA5C3616A56E421C20A9E4F8DE "点击放大")

## 管理预置条件

您可在"预置条件"页签下创建、编辑和删除预置条件。

### 创建预置条件

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 在左上角的应用列表中点击"切换至项目"，选择需要测试的项目。
3. 在左侧导航栏选择"质量和运维 > 云测试"，进入云测试主界面。
4. 选择"预置条件"页签，点击右上角的"新增预置条件"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/lSuTzbBCSKyvALPzD0Ac2w/zh-cn_image_0000002793455905.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACB01443D3133FE815134C7D09591B302D1869727D351585984907D84F502B0D)

5. 填写预置条件相关内容。 说明
   > * 一个预置条件中登录信息和自定义指令可二选一填写，也可全部填写。
   > * 登录凭据最多支持设置5个账号信息。
   > * 自定义指令最多支持设置10个指令。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/bga7oDwXT4OQIRDxEtUUvQ/zh-cn_image_0000002764137068.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C9C9E823F7C080193D6F7DF3B4D44914D65B66E06EC8EDA50996F97314B4E31 "点击放大")
   * 填写预置条件名称（只能包含中英文、数字、+ @ /_ . : [ ]）和预置条件说明。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/vE5rG6MzQtW_jPOaoPlTzg/zh-cn_image_0000002764137072.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1DF71E392091BDE0EB85AB16C46F65CF49C250EB20ACAD6DD5CE0B23512D1C6)

   * 填写登录信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/GYQX1X4LQwK86vEjIaq8Dg/zh-cn_image_0000002764137064.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA7D443597747ABC456413D14DECB07E2398A4BBB0D554B78886F66C74C37DF1)

     |**参数**|**说明**|
     |:------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |账号xPath|账号控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ] > 说明 > xPath可以使用[DevEco Testing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/get-familiar)自带的UIViewer工具查看。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nZc9_n3wTGOMG07LKRzviw/zh-cn_image_0000002793455911.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CED2D754403273F3B1BE80E04F7FCB2F4EF01D1BED17A3C3A05E3FD9D4E2AEED)|
     |密码xPath|密码控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
     |账号|应用注册的账号。限长32字符，不允许有空格。|
     |密码|应用注册账号设置的密码。限长32字符，不允许有中文和空格。|

   * 填写自定义指令。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/URTXaVJ9QEOx205P-RHm8w/zh-cn_image_0000002763977164.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9BCB96CAD9997D3466D5ACA955B1ED0BD8B49B1F0B531C8829499F451EF7626)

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
4. 选择"预置条件"页签，点击预置条件列表"操作"列的"编辑"或"删除"对某个预置条件进行编辑或删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/uBEXEyxqSECEnGzCWlwyNQ/zh-cn_image_0000002793375693.png?HW-CC-KV=V1&HW-CC-Date=20261217T060230Z&HW-CC-Expire=31536000000&HW-CC-Sign=400FC86897EA6404828AD98DBE75B01B103783DD49040C88C86A18B0136C782D)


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
4. 选择"测试任务"页签，点击"创建测试任务"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/T9ZaW-A6Tu6HFgUFHQxZ0g/zh-cn_image_0000002764135826.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A3AA969F9F408588FB24D284ED18F6C1041F24EA861D8B88397B219B5B2C008 "点击放大")

5. 进入"配置测试任务"页面，在"测试对象"和"测试任务"区域进行基础信息配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/XLU2QMRWSjGAoq0_ZBYi4g/zh-cn_image_0000002793455907.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE2930AD65D187C7DC8409D1A5B74A0BB5DE6A5834A4F2D04274DE33E15B9D9D "点击放大")

6. 在"预置条件"区域，您可以新增预置条件，也可以复用历史预置条件。
   * 新增预置条件 如果您之前没有设置过预置条件，请参考以下步骤操作：

     1. 填写登录信息。在"xPath"后的两个方框内分别输入账号控件路径和密码控件路径。在"登录凭据"后的两个方框内分别输入账号和密码，点击"新增"可预置多个账号和密码。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Nl6Aa1vJT9GibLEcGKXYHQ/zh-cn_image_0000002764137056.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6AAC25853CFF81DF2825A16F8216448E0514650A657E3105BD8E8EE3F36EC7C "点击放大")

        |**参数**|**说明**|
        |:------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
        |账号xPath|账号控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ] > 说明 > xPath可以使用[DevEco Testing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/get-familiar)自带的UIViewer工具查看。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/6H0ndf4oQSe-rTh6csQDeQ/zh-cn_image_0000002793375697.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1FB1F826E55448BE62F186001CC206B7947167B3396BE4B544AFD27F8EBFFC5)|
        |密码xPath|密码控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |账号|应用注册的账号。限长32字符，不允许有空格。|
        |密码|应用注册账号设置的密码。限长32字符，不允许有中文和空格。|

     2. 填写自定义指令。点击"新增"可预置多个自定义指令。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/4k11BgouStiewJkS8IiQkQ/zh-cn_image_0000002764137066.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D16CE737436827F4C92FE2D193D0C81DB4022EEBCE786D4B3AC1E380EC51347)

        |**指令**|**说明**|
        |:-----|:-------------------------------------------------------------------|
        |点击|控件路径。某个或某些点击操作控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |输入文字|控件路径。某个或某些输入文字控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |输入文字|输入值。限长512个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
        |忽略|控件路径。某个或某些忽略控件的控件ID。限长255个字符，支持大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|

     3. 您可以打开"存为新预置条件"开关，并填写预置条件名称（只能包含中英文、数字、+ @ /_ . : [ ]）和预置条件说明。 说明
        >
        > 此步骤为可选。如果您打开了"存为新预置条件"开关，填写的登录信息将被保存，以便下次直接使用。如果未打开此开关，此次编辑的信息将不会被保存。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/Jj-wcOeeTjC-PgWsnNqsVg/zh-cn_image_0000002763977162.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC10469F84E1ED4491686672AD93458EFC2CC0E495810C5E393D2ACCB239F58B)

        保存的预设条件可在"预置条件"页签中查看和编辑。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/9XvmTxhwQOGmMiYfrWnJKg/zh-cn_image_0000002763977172.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C980A12F4B677EB65CDD5C88245C7263A3581C527880013BF920F3DDA25088BD)
     4. 完成相关信息填写后，点击页面右上角的"下一步"，继续进行测试设备的配置。
   * 复用历史预置条件 如果您之前在创建测试任务过程中保存过预置条件，或是在"预置条件"页签中创建过预置条件，则可选择复用历史预置条件。

     1. 点击"可选择已有预置条件"下拉框，选择对应的预置条件，登录信息区域将自动填充预置的条件信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/bTx_4xFYQ5OEqzfqsC9aDg/zh-cn_image_0000002793455903.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=60348183C801541455DE95808D99DAB717630BE693A305366CFD9F06F1368142)

     2. 完成相关信息填写后，点击页面右上角的"下一步"，继续进行测试设备的配置。
7. 在"选择测试设备"页面，您可以在搜索框中输入机型名称筛选机型，也可以根据设备形态、系统版本、API Level以及我的收藏、是否空闲机型、是否优惠机型等维度筛选您所需的机型。选择完成后，点击右上角的"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/NrjsQltrTGyddMfD7Xct6g/zh-cn_image_0000002763977166.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=408AF7CF5AEC5C5C5624C7CB12CC35492404EED872ABD12F1B3C014316C9F939 "点击放大")

## 管理预置条件

您可在"预置条件"页签下创建、编辑和删除预置条件。

### 创建预置条件

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 在左上角的应用列表中点击"切换至项目"，选择需要测试的项目。
3. 在左侧导航栏选择"质量和运维 > 云测试"，进入云测试主界面。
4. 选择"预置条件"页签，点击右上角的"新增预置条件"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/lSuTzbBCSKyvALPzD0Ac2w/zh-cn_image_0000002793455905.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCCB0C52194F72A70C4D7673ECFA1A75C168824D8B26414AF957CCCE24C74D63)

5. 填写预置条件相关内容。 说明
   > * 一个预置条件中登录信息和自定义指令可二选一填写，也可全部填写。
   > * 登录凭据最多支持设置5个账号信息。
   > * 自定义指令最多支持设置10个指令。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/bga7oDwXT4OQIRDxEtUUvQ/zh-cn_image_0000002764137068.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF2E533637FE3219E0DE2D40F63B01A0BDF9EEAC06957BF88DDFE94B312564D2 "点击放大")
   * 填写预置条件名称（只能包含中英文、数字、+ @ /_ . : [ ]）和预置条件说明。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/vE5rG6MzQtW_jPOaoPlTzg/zh-cn_image_0000002764137072.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F7E0ACEAE76EF69F8E85757435761F70E37CEAB82FC02B2B0577855EBE5DB84)

   * 填写登录信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/GYQX1X4LQwK86vEjIaq8Dg/zh-cn_image_0000002764137064.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A5D1C35E714924820281DBD8D40FFF44A85FA5F798CC4A29960E2A235A91B17)

     |**参数**|**说明**|
     |:------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |账号xPath|账号控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ] > 说明 > xPath可以使用[DevEco Testing](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/get-familiar)自带的UIViewer工具查看。 > ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nZc9_n3wTGOMG07LKRzviw/zh-cn_image_0000002793455911.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2723E2F9C731609E40BF07903D929AE54C90C1DF65BBA0C70E115C81405FABD)|
     |密码xPath|密码控件路径。输入内容限长255字符，只允许大小写字母（区分大小写）、数字和特殊字符+ @ / _ . : [ ]|
     |账号|应用注册的账号。限长32字符，不允许有空格。|
     |密码|应用注册账号设置的密码。限长32字符，不允许有中文和空格。|

   * 填写自定义指令。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/URTXaVJ9QEOx205P-RHm8w/zh-cn_image_0000002763977164.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9170D5FE99E71FF558C5B3899159D1E22BDCBFC34AC685A427F813D501331B3)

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
4. 选择"预置条件"页签，点击预置条件列表"操作"列的"编辑"或"删除"对某个预置条件进行编辑或删除操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/uBEXEyxqSECEnGzCWlwyNQ/zh-cn_image_0000002793375693.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB109DD11BEE3CA3FDC1AE78987B6E930B9254A34773C26922FC5169D6BAEDD9)


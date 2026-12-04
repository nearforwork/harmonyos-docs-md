# 创建外部测试用户群组

您可以将外部测试用户添加到外部测试用户群组中，外部测试用户群组下最多添加10000名外部测试用户。如需邀请外部测试用户进行测试，请先创建外部测试用户群组，为群组分配测试版本，然后通过邮件或公开链接邀请测试用户。
> 注意
>
> 近期HarmonyOS应用邀请测试功能中短信邀请方式被滥用，影响了用户体验，对用户造成了骚扰。后续我们将统一采用电子邮件的方式邀请用户参与应用测试。请您在手动添加测试用户时，使用邮箱格式的华为账号进行添加，或者使用公开链接邀请用户参与测试。
>
> 用户绑定/更改华为账号邮箱请参见：[账号信息设置](https://developer.huawei.com/consumer/cn/doc/start/account-management-0000001052865467)

## 创建外部测试用户群组

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"。
2. 在左上角切换要操作的应用。
3. 在左侧导航栏选择"分发 > 应用测试/元服务测试 > 测试用户"，进入"测试用户"页面，选择"外部测试用户群组"，点击右上角"创建测试群组"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/bPViiaZAQOqEGXVLDMwJIA/zh-cn_image_0000002763184689.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0831C7EE89B0EF8DBEFD8FC1CC3B4095246AF15AF89F72B87B0544FB0E61ACF)

4. 在弹出的"创建测试群组"窗口，填写"群组名称"，点击"创建"。 群组名称不超过50个字符。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/-zeIbVw_Sf2o_dVxCMNRog/zh-cn_image_0000002748610453.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFBFCCF7EFAD5EC8D6E173C44D4556AA1DEF7C5C5581C2AA4C56F1DCC47C95EE)

5. 测试群组创建成功后，"外部测试用户群组"页面展示群组名称。接下来，您便可以点击"操作"列"管理"，进入测试群组管理页面，为测试群组添加测试用户了。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/i95670xaToOwt3A3LEFW7A/zh-cn_image_0000002763344617.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F4F288F8F677BAD1965D06DAB6ABE075065CFA1E2D705ED023A43FFB78425E9)

## 添加外部测试用户

在外部测试用户群组管理页面，支持两种方式添加测试用户，请根据实际场景自行选择：

* [手动添加测试用户](#section197283802510)：此方式适用于已有明确测试用户，且已经收集到测试用户华为账号的场景。测试任务开始，被邀请的用户会收到邮件通知，用户点击邮件中的链接参与测试。
* [创建公开链接邀请测试用户](#section17165421151914)：此方式无需提前收集用户的华为账号，亦无需拼接邀请码，用户可直接点击链接查看测试任务，使用更方便，更推荐您使用公开链接邀请测试用户。

### 手动添加测试用户

1. 点击"添加测试用户"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/eL9bEkrZRkiNcKiMyEhGwA/zh-cn_image_0000002719090474.jpg?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=89F90360C07DEBADCF67508B5E7B027A10A8EAFDAF8B52D6CFE3E9C278627FF4)

2. 在弹出的"添加测试用户"窗口，添加测试用户。当前支持两种不同的添加方式。
   * 单个添加：适用于测试用户数量较少、可手动逐条添加的场景。 填写测试用户的华为账号和用户名后，点击"添加"即可。添加多个测试用户时，需在测试群组管理界面点击"添加测试用户"逐条添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Ac6SXkMdTN2jBjfDZj8lPQ/zh-cn_image_0000002748530379.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F42E5B4DFE0D6A6CCAFC0D6C461C77CA0CFB126B61B26894AC0EC9FF346ECDF0 "点击放大")

     |**参数**|**说明**|
     |:-----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |华为帐号|测试账号必须是已经注册的华为账号，且仅支持邮箱格式或手机号码格式。 邮箱账号只能包含字母、数字、下划线、@、. 字符，最多80个字符。 后续我们将统一采用电子邮件的方式邀请用户参与应用测试。请您在手动添加测试用户时，使用邮箱格式的华为账号进行添加。用户绑定/更改华为账号邮箱请参见：[账号信息设置](https://developer.huawei.com/consumer/cn/doc/start/account-management-0000001052865467)。|
     |用户名称|非必填。不超过50个字符。|

   * 批量导入：适用于测试用户数量较多的场景，上限为10000个用户。 点击"下载导入模板"，使用记事本等txt文本编辑器打开下载的"User_Import_Template.csv"文件，根据模板中的样例格式填写测试用户的华为账号信息。保存文件后，点击"选择文件"将账号信息文件导入，导入成功后再点击"添加"按钮即可。

     > 注意
     >
     > 导入的账号信息文件必须为.csv格式。建议使用记事本等txt文本编辑器编辑，否则可能会出现导入后乱码的情况。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/rK3VslRVQfSdfB2cyRnNZw/zh-cn_image_0000002748610459.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F81B1A81531D9E5D8149DD1CDDAF29D53F91B4DE36A05B8D5F9ABB6040D22259 "点击放大")

### 创建公开链接邀请测试用户

此方式无需提前收集用户的华为账号，使用更方便，您可以将公开链接分享在核心用户群、应用社区论坛、应用内弹窗等您希望用户看见的渠道，用户点击链接即可查看测试任务并加入测试群组，具体可参见[通过公开链接邀请用户](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apptest-invite-testuser-0000002258071224#section11447163533618)。

公开链接功能优势：

* 简化操作流程：公开链接创建后无需手动将版本分享链接与邀请码拼接，省去了繁琐的操作步骤。
* 无有效期限制：公开链接不设有效期，若您需要在多个版本中邀请同一个用户群组进行测试，无需废弃已失效的邀请码再重新创建，可以直接复用同一个公开链接，显著提升了测试的灵活性和效率。

1. 在"公开链接"栏点击"创建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/reHFFupsT6qH5QIlbGL2ww/zh-cn_image_0000002719090464.jpg?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD569BB62B1693448FE138D6626B2B8FDDCD58CCD09706FADD35B03C5F9B1411)

2. 在弹出的"创建公开链接"窗口设置测试用户上限，完成后点击"创建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/LW8DQyanThu_KAv_dS0gCQ/zh-cn_image_0000002718930552.jpg?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F4597BD0447EA0DE28AEA0CCDE19609C41DD2566575FB2D8ADCCF1C29705D6B)

   |**参数**|**说明**|
   |:-----|:-----------------------------------------|
   |测试用户上限|如果有需要，您可以设置测试用户上限，限制可以使用此公开链接加入此测试群组的用户数量。|
   |测试用户数|当选择设置测试用户上限时，需要配置测试用户数。 测试用户数最大支持10000人。|

3. 创建成功后，即可看到公开链接，您可以随时管理测试用户数和启用状态。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Vhnzoz1YTsi5IGIeo59Dzw/zh-cn_image_0000002748530377.jpg?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=72C0746C3A2FC7E8A89B193BE6058C90B0D14B5F4029489849A2F5DD2B89DA46)

   |参数|说明|
   |:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |复制|点击链接右侧复制图标，复制链接地址，即可通过分享公开链接的方式邀请测试用户，具体可参见[通过公开链接邀请用户](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apptest-invite-testuser-0000002258071224#section11447163533618)。|
   |管理|点击"管理"，可修改测试用户上限，不得超过10000人。测试用户下限不能低于当前已加入该测试群组的人数。 例如：公开链接的测试用户上限已设置为1000人，当前已有300人加入群组参与测试，则修改后的测试用户数不得低于300人。|
   |启用状态|您可以随时启用或停用公开链接，以管理用户能否参与测试。 为了确保良好的用户体验，请仔细考虑在哪里分享您的公开链接，以及应在何时将它删除。例如，在达到测试用户人数上限时务必禁用链接，以便让尝试加入测试任务的用户知道您不再接受新的测试用户。|

   用户无法通过公开链接参与测试的情况包含：
   * 公开链接未启用。
   * 通过该公开链接参与测试的用户数量达到该链接设置的数量上限。
   * 所有测试用户群组的数量相加去重，累计达到10000。
   * 公开链接所属测试群组已被删除。

## 管理外部测试用户

外部测试用户添加成功后，在"全部用户"页面和"外部测试用户群组"管理页面可查看已添加的测试用户信息。您可以通过参与状态，来衡量测试用户的参与度。

### 管理外部测试用户群组

您可以在每个外部测试用户群组的管理页面查看并管理该群组的用户信息 。

1. 点击"测试用户"页签，可查看加入该群组的所有测试用户。单个或批量导入的用户，页面展示其华为账号和用户名称；通过公开链接添加的用户，华为账号和用户名称均匿名化展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/XCizRn92QqOllydX2oL5Ew/zh-cn_image_0000002733625278.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA285C70FD2E984AFB60DE56818FD2871BCF083BAC2E29FA1E3F42B01E91678E)

   * 导出：点击"导出"图标，可导出列表中的全部用户。
   * 重新邀请：如果测试群组在邀请测试任务开始后又添加了新的测试用户，新加入的测试用户不会自动收到邀请测试邮件。 您可以在此点击"重新邀请"，邀请指定测试用户：

     * 系统会再次向未安装的用户发送通知；已安装的用户，可以通过"AppTest客户端"参与测试。
     * 用户可以通过邮件参与所有被邀请的测试版本。
   * 删除：点击"删除"，可删除该群组下指定的测试人员。
2. 点击"测试版本"页签，可查看群组关联的测试版本信息。测试版本将会根据实际进度展示测试中、待生效、审核中三种状态。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/9xuSDlooQfiLWHuGbc7rKQ/zh-cn_image_0000002719090472.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B779757AB400FBA6597CD3AA5363967F26D03C52B60D3BBAB9754541C8A49E6E "点击放大")

3. 返回"应用测试/元服务测试 > 测试用户"菜单主页面，还可查看当前测试群组内已添加的用户总数。

   > 说明
   >
   > "已添加测试用户"列仅统计已成功加入当前测试群组的用户数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/1errkS8DSamjBD2cecKGNA/zh-cn_image_0000002733785256.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B4579D7796DE686EF48F9B07109F9DCFA521F39547BEB8C5BB05192D36D48C4)

### 管理全部用户

您可以在"全部用户"页面查看并管理已加入外部测试用户群组的所有用户，及查看每位测试用户有关的指标。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/dUSGw2NvSTuD5rIGhQg7zA/zh-cn_image_0000002763344961.png?HW-CC-KV=V1&HW-CC-Date=20261105T065430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7493660A7737A4C2DA396C7D88596E46DE32E277C440AE24AB6FA35F074184C)

* 导出：点击"导出"图标，可导出列表中的全部用户。
* 重新邀请：如果测试群组在邀请测试任务开始后又添加了新的测试用户，新加入的测试用户不会自动收到邀请测试邮件。 您可以在此点击"重新邀请"，邀请指定测试用户：

  * 系统会再次向未安装的用户发送通知；已安装的用户，可以通过"AppTest客户端"参与测试。
  * 用户可以通过邮件参与所有被邀请的测试版本。
* 删除：点击"删除"，可删除该群组下指定的测试人员。
* 添加到群组：点击"添加到群组"，可以把指定的用户添加到不同的群组中。
* 自动清理长时间不活跃用户：点击图标后，可以在所有群组中，自动清理近90天未参加过该应用测试任务的用户。


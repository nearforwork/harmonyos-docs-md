# 配置隐私政策（HarmonyOS应用）

> 注意
>
> * 请如实填写，当用户个人信息处理或敏感权限调用等场景发生变动时，请及时更新隐私政策。如实际情况与本隐私政策中内容不符，您将承担由此产生的法律责任及风险。
> * 每个应用最多可配置300个隐私政策，但上线时仅能关联1个隐私政策。
> * 仅发布地区包含中国大陆区域、且分发设备为手机、平板或PC/2in1的HarmonyOS应用支持使用隐私托管。

## 新建隐私政策

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"分发 > 更多服务 > 协议服务"。
4. 进入"协议服务"界面，点击"新建协议"。
5. 在弹出窗口，"协议类型"选择"隐私政策"，填写"协议名称"，选择"默认语言"后，点击"下一步"，开始[编辑隐私政策](#section451020459188)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/3MnXeqCRR1iOr7evmcruNA/zh-cn_image_0000002748610105.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC4546CE9764494DF26AAE196755B1826AF29EB0AEF13A47D38B9F8FBD31FC2D)

## 编辑隐私政策

完整隐私政策包含多个模块内容，您需要逐个配置完成，在配置过程中，您可以随时点击右上方的"保存"，以防丢失您填写的信息。

### 导语

导语内容模板比较固定，提供如下信息：

* 产品简介：简单介绍应用提供的功能。
* 版本变更说明：描述协议相对上个版本的变更点。
* 摘要：概要描述应用收集、处理个人信息的目的、方式、范围。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/k_FTrnZSTMOB3IpVAsPVAg/zh-cn_image_0000002748610097.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BFC4673F06532EAAA96AD18C542C9CA21EB2975B55C2DFC10B34C662CB056B6)

### "我们如何收集和使用您的个人信息"模块

本模块需要声明如下信息：

* [收集用户数据说明](#ZH-CN_TOPIC_0000002719088932__p67117382531)
* [个性化推荐说明](#ZH-CN_TOPIC_0000002719088932__p727051052414)：仅当向用户推送个性化推荐内容时，才需要声明。

**【收集用户数据说明】**

您可在第一个标题下的三个章节中选择一个或多个来填写。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2o_E8H8RRuG9wrxAo86GOw/zh-cn_image_0000002727520774.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFDA063013DE67ECCE8A844EA5CA5C3ECF797A2B6486E104502C723DB12B83BC)

* 章节1：声明以提供基本功能服务和全量功能服务的方式收集用户数据
* 章节2：声明基于合约义务的方式收集用户数据。
  1. 填写提供的产品功能，并选择个人信息采集用途。
  2. 点击"增加数据信息"，勾选收集的用户数据项后，点击"确定"。 说明
     >
     > 由于后续会基于数据使用的业务场景维度进行说明，建议一次只选择一个业务场景涉及的数据项。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/oyrnRekdQneqU3V2OdxH8w/zh-cn_image_0000002748610091.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=214C1DB430BA437C3E8588A46BF1D14BA5D1344671A71B8D05628A33E1E60918)

  3. 按实际情况选择使用数据的业务场景、前提条件和时机，填写业务场景。 说明
     >
     > 敏感信息将以加粗形式显示。
  4. 点击"增加数据信息"，可继续增加其他业务场景的数据说明。点击"-"，可删除对应的数据说明。最多支持200条数据说明。
* 章节3：声明基于法律法规的方式收集用户数据。
  1. 点击"增加数据信息"，勾选收集的用户数据项后，点击"确定"。 说明
     >
     > 由于后续会基于数据使用的业务场景维度进行说明，建议一次只选择一个业务场景涉及的数据项。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/a3HAJ5yoS8idWT924AGXhQ/zh-cn_image_0000002718930218.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=341039DFD52DD047D155709BDD5869A8B1AC7FE573F4A36FC8844DD21B59D899)

  2. 按实际情况选择使用数据的业务场景、前提条件和时机，填写业务场景。 说明
     >
     > 敏感信息将以加粗形式显示。
  3. 点击"增加数据信息"，可继续增加其他业务场景的数据说明。点击"-"，可删除对应的数据说明。最多支持200条数据说明。

**【个性化推荐说明】**

仅当向用户推送个性化推荐内容时，才需要声明。

1. 点击"增加个性化推荐说明"，再点击"增加数据信息"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/NX2gOY0QQ4CtxSXeuH6agA/zh-cn_image_0000002727521138.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8407874172D22E466BE4BE31B6FA708CB842B46220D0F3FBFDF059EA2AC6EE7)

2. 勾选个性化推荐内容需要使用的数据项后，点击"确定"。 说明
   >
   > 由于后续会基于数据使用的业务场景维度进行说明，建议一次只选择一个业务场景涉及的数据项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/QVtkoLspRfaoUAbViG9dJw/zh-cn_image_0000002748610075.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=505950623207941F78B3289DA12084D90C8D6F4706EBD2B3C9419948FACE2356)

3. 填写使用所选数据项的个性化推荐内容。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/GctJxrpaRNexZ-ngSE06Xg/zh-cn_image_0000002748610079.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=21CF0FD3C54E832B236236E888DEE9C3E435372B5A62C83B7407DC25583EA308)

4. 点击"增加数据信息"，可继续增加其他业务场景的数据说明。点击"-"，可删除对应的数据说明。最多支持200条数据说明。
5. 填写用户关闭个性化推荐的路径。

### "设备权限调用"模块（可选）

如果应用中使用了设备权限，则需要对调用的设备权限进行声明。

1. 点击"添加权限及使用说明"。
2. 在弹出窗口勾选调用的设备权限后，点击"确定"。 说明
   > * 由于后续会基于权限用途维度进行说明，建议一次只选择一个用途涉及的权限。
   > * 请确保此处声明的设备权限和软件包中实际配置的权限保持一致，否则将无法提交审核。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/TQVHYa6kSHiDhLskMR5NAw/zh-cn_image_0000002748530045.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B4335A83B5611936CBC07C119EA6CCC10575DBE6C74A1E20A6EAE9B2B52AB3F)

3. 填写所选权限的作用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/14e0hX7CQa-zokMfbtkdRw/zh-cn_image_0000002748530001.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=812ACF6F79BBFABCBFB9CE7B818F9E681F34C9E50BD9EB6F480C2202C16454D4)

4. 点击"添加权限及使用说明"，可继续增加其他权限说明。点击"-"，可删除对应的权限说明。

### "对未成年人的保护"模块

本模块需要声明对未成年人的保护政策。

1. 点击"增加对儿童保护声明"，生成对应声明模板。
2. 在模板中填写儿童隐私保护声明的链接，以及补充说明。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/IaZ2FmEuS1Wi4bkfnPh-Ag/zh-cn_image_0000002748610099.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD26CDC31BB65D3E3092CCEAFD70BE9F120586B1FBFA1FC82AECE145BE01F358)

### "与第三方共享"模块（可选）

如果应用涉及将用户个人信息提供给第三方，则需要对三方共享信息进行声明。

1. 点击"增加三方共享信息声明"，生成对应声明模板。
2. 填写共享数据的第三方公司的信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/3ejf9qD1SA-jOfWL-IdtSg/zh-cn_image_0000002748610109.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=63539DC10A891C8445FE696FB379D715F920DD939EAA9B566CA1F6EA35C1982F)

3. 如果将数据共享给多个第三方，点击"增加第三方信息"，继续增加其他第三方共享信息说明。点击"-"，可删除对应的数据说明。最多支持50条数据说明。

### "第三方SDK"模块（可选）

如果应用接入了第三方SDK，则需要对第三方SDK处理个人信息情况进行声明。

1. 点击"增加第三方SDK"，生成对应声明模板。
2. 填写接入的第三方SDK的信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/dPiY2_LYQ0qyez38X5HQvA/zh-cn_image_0000002718930216.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B14D44FBF7B91FF66416FFB5A4157876DAC9FB15C8C432567A09281CBE4F8571)

3. 如果应用接入了多个第三方SDK，点击"增加更多SDK信息"，继续增加其他第三方SDK说明。点击"-"，可删除对应的第三方SDK。最多支持添加50个SDK。

### "管理您的个人信息"模块

根据提供管理信息的能力，填写对应的信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/xXF1KGJoTnu-SZbB14AS3g/zh-cn_image_0000002748610103.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=62F92CF872541BA8B8AD82012AD45B7DB8B0E0566B630435412E0A081039CB56)

### "信息存储地点及期限"模块

本模块需要说明对用户信息的存储位置、存储期限。

1. 设置个人数据存储期限。
   * 固定存储期限：填写信息会存储的具体时间。
   * 实现处理目的所必要的最短时间

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/x40Y95xqSRmyE1g430GUDQ/zh-cn_image_0000002748610117.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EFD9F114ACC9EC4B6407AD18278162B794C2CD984E6810B1CB1336BA0790A6D)

2. 设置个人数据存储位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/wZ3jVwzgSB64sDIXuSprnw/zh-cn_image_0000002718930212.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=62C615A74095DF5866B6991B82B21CB961587DC35FD044A27633DB6BB8E5F13D)

3. 如果涉及跨境数据处理，点击"增加跨境处理声明"，说明跨境数据处理的目的、数据接收方、具体数据项，以及数据存储地。 说明
   >
   > 您需要完成[收集用户数据说明](#ZH-CN_TOPIC_0000002719088932__li1973563714509)，才可以填写跨境处理说明。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/6AX8xmDUT0qQUE9gRPHZ1A/zh-cn_image_0000002748610073.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=E009363921DE458F097312DAEF76B690BACF054C47FB0C5376023192251A34A3)

### "开发者自定义章节"模块（可选）

如果有其他涉及用户利益，需要提示的事项或者免责说明，则在本模块进行说明。

1. 点击"增加开发者自定义章节（如涉及）"，填写相关信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/NPxpghiRTDiWEZkQulORRQ/zh-cn_image_0000002748530013.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=95D676AA0783FDCB9E258A564FD50E1DF87677FE1D0B3A93A580C08E756AC937)

2. 点击"增加开发者自定义章节（如涉及）"，继续增加相关说明。点击"-"，可删除对应的章节。最多支持添加5个。

### "如何联系我们"模块

在此模块提供用户联系您的方式。

1. 点击"增加商业联系方式"，可以配置电话、邮箱和公司地址多个联系方式。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/oyJDKHZ4Tca268AMVxgCtQ/zh-cn_image_0000002718930194.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=EACAB2D875A92153B03893B55B4111D1CC5D920F66D6EB35BE899673C0C986A3)

2. 点击"增加商业联系方式"，继续增加联系方式。点击"-"，可删除对应的联系方式。
3. 如果有除电话、邮箱和公司地址其他联系方式，可以自定义内容。

### "隐私政策生效日期"模块

在此模块设置当前隐私政策的生效日期。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/2Igr01E1ShagNwPPBWoGTQ/zh-cn_image_0000002748530041.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DA938B3982EE76334B3B17857647D7654C42E8E0712AC5CE165C58CA707EBBA)

## 生成隐私政策

### 首次生成隐私政策

所有内容编辑完成，您可以点击右上角"预览"查看内容，确认无误后点击"生成协议"，生成的隐私政策状态为"完成"。

如果暂时不想生成隐私政策，点击"保存"即可，保存的隐私政策状态为"草稿"。当前仅允许保存一个隐私政策草稿。

返回协议列表，可以对协议进行如下操作：

* 点击"编辑"：修改隐私政策名称和内容。 说明
  >
  > 只有以下状态的隐私政策支持修改：
  > * "草稿态"隐私政策
  > * "完成态"但未与在架版本关联的隐私政策
* 点击"删除"：删除对应的隐私政策。 说明
  >
  > 与在架版本关联的隐私政策不允许删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/2oaw7kl-TLidHkhbWFRtPw/zh-cn_image_0000002748610115.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=329E42557E61AE486429F30B098301F1C216FA74131D1889D40DCCCCA4A2515C)

### 修改已有隐私政策

所有内容编辑完成，您可以点击右上角"预览"查看内容，如果暂时不想生成隐私政策，点击"保存"即可，保存的隐私政策状态为"草稿"。当前仅允许保存一个隐私政策草稿。

返回协议列表，可以对隐私政策进行如下操作：

* 点击"编辑"：修改隐私政策名称和内容。 说明
  >
  > 只有以下状态的隐私政策支持修改：
  > * "草稿态"隐私政策
  > * "完成态"但未与在架版本关联的隐私政策
* 点击"删除"：删除对应的隐私政策。 说明
  >
  > 与在架版本关联的隐私政策不允许删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/4zjiAccUTXSlyYwflKJmHw/zh-cn_image_0000002719090126.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=896FDD97CB6337C535AFF725DFAD32283442767131927784E8E6A7B5BAC75CB5)

依据是否关联在架版本，生成隐私政策的处理会有所不同。

* 未关联在架版本：点击"生成协议"，修改的内容将覆盖原隐私政策，对应隐私政策状态为"完成"。
* 关联在架版本：点击"生成协议"，修改的内容会需要华为方审核，审核通过后，更新内容方可生效。
  1. 选择是否需要明示用户重新授权。
     * 选择"需要"：更新的隐私政策审核通过后，用户在使用应用时，将收到弹窗提示隐私政策发生了变化。
     * 选择"不需要"：用户使用应用时，无弹窗提示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/BEn1em8RR22PwAt2I7t3PA/zh-cn_image_0000002718930176.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=F744F97C3747EFCFC5833C8E82BB45136B6F56C9563798835D55CD9BFB49B20B)

  2. 提交审核后，在原隐私政策的基础上新增一个"审核中"的隐私政策。
     * 审核通过：协议状态更新为"完成"，修改内容将覆盖原隐私政策，同时您会收到审核通过的邮件通知、页面置顶消息及互动中心消息。
     * 审核不通过：协议状态更新为"审核不通过"，您会收到审核通过的邮件通知、页面置顶消息及互动中心消息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/HqPs5-WXTfu4JZrrPpIbKA/zh-cn_image_0000002727683620.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=31B94DDBE87D0131BD0BD63FEEA697C5AD776653888CD1C5B47299A8B7C8AF72)


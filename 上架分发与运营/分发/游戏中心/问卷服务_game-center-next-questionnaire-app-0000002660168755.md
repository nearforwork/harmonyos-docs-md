# 问卷服务

为了改善用户体验，现HarmonyOS 开发者中心开放问卷服务，您可以在不同的使用场景下自定义问卷内容，快速向用户分发问卷并在线收集问卷结果，提升您的工作效率。

## 前提条件

* 您已经提前准备好若干问卷题目。
* 若需要在"联运调研"场景的问卷内容说明、问卷题目或题目选项中进行配图，请提前准备不超过2MB且不带有违规内容的图片。

## 操作流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/8FO9Tc9TRXCYpqJXGNLjtQ/zh-cn_image_0000002660644847.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E82BE9BE3AC3EE1F2E1AE23BBBA7A0F281336C175DFEA48468521679495D522)

## 创建问卷

### 进入调查问卷页面

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/dX-MY85nTbqTYzOXA9p1RQ/zh-cn_image_0000002740143706.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A3F466443C9471D849CAD582AD9C882B6D024FCA3194F0F1E171390F1A0A991)，在筛选列表选择想要创建问卷的应用。
2. 选择"分发 > 更多服务 > 问卷服务"，在页面右侧点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/qulvgvPRRYWDFCd_uNkmZQ/zh-cn_image_0000002769543553.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=E529633841CAAB77C9B9FC854249CB052C2318BD2E76488C5BEE37117E8E143A "点击放大")

### 填写基础信息

在"调查问卷"页面的"问卷基础信息"区域根据提示填写信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/0hFni5rzSnSYKz3a3fF5rw/zh-cn_image_0000002769544483.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F0EEA1B0FA694CBCA7931897CCBAD18BBCC2AC8A1D0386EBC9751D6A45CE6BA)

|配置项|说明|
|:-------|:------------------------------------------------------------------------------------|
|问卷ID|问卷首次保存时系统将自动分配唯一问卷ID，该ID在问卷发布后保持不变。|
|问卷URL|问卷保存或发布后，每个问卷会自动生成访问URL。您可以将URL链接复制给用户，或二维码图片下载给用户。|
|使用场景|请选择问卷使用的场景： * 先锋测试：问卷可以运用于先锋测试服务中，该场景的问卷无需审核即可上线。 * 联运调研：问卷可以运用于联运模式场景下，例如品类运营、联合推广等。|
|问卷答复登录方式|请选择用户登录的方式： * 免登录：表示用户可以无需登录，直接答复问卷。 * 华为账号登录：表示用户使用华为账号登录后答复当前问卷。先锋测试仅支持"华为账号登录"方式。|
|是否允许重复填写|请选择是否允许用户重复提交当前问卷： * 是：允许用户在最多次数范围内重复多次提交问卷。 * 否：仅允许用户提交一次问卷。|

### 添加问卷题目

在"调查问卷"页面的"问卷内容设置"区域填写问卷标题、上传提前准备的问卷说明配图并添加问卷题目。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/Fo1yyR-WS-aB1Cn98q1N3w/zh-cn_image_0000002740146118.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=351E4F5CFF09DE24423C923208B838B35F85FDFAA489D9E87F3838F1639CDFA1)
> 说明
>
> 问卷题目中请勿出现涉黄、涉恐、涉毒、敏感字等信息，否则将无法提交问卷或发布问卷。

* 点击"添加题目"，您可以单次仅添加一道问卷题目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/e-Ngy62MRrS7qXMF5oNJ7A/zh-cn_image_0000002739986386.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=5229ECDF515F58900B99F77325CD29FEB233566BDF86D21DDBBA62E55BCF2176)

  |配置项|说明|
  |:---|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |题目类型|您可以选择如下题目类型： * 单选 * 多选 * 单项填空 * 多项填空|
  |题目|* 您可以决定当前题目是否必填。 * 您可以编辑当前题目的提示说明。 * 您可以预览当前题目在手机端或PC端的效果。 * 针对"联运调研"场景，您可以上传提前准备的题目配图。|
  |选项|* 若题目类型为"单选"或"多选"时： * 您可以编辑每个选项的提示说明，并决定是否允许用户填写问卷内容。 * 您可以批量添加选项，并任意调整选项的顺序。 * 您可以决定上线后的选项排列方式是"竖向排列"或"横向排列"。 * 针对"联运调研"场景，您可以上传提前准备的选项配图。 * 若题目类型为"单项填空"或"多项填空"时，您可以对用户填写的内容进行校验，可支持"长度校验"、"数字校验"、"邮箱校验"、"微信号校验"。|

* 点击"批量创建题目"，您可以按照模板或提示单次添加若干问卷题目。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/MRHdeloUSMKaHYlohjNNYw/zh-cn_image_0000002769546045.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF1D488C3748067438E4D50BF8AEC68E55EE3972A9F0FD63F2B6C7E36E9A2B2F)

### 编辑题目配置

成功添加问卷题目后，您可以管理已创建的若干题目或设置题目跳转逻辑。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/sb_QR9ymQdCOWqurZahUzA/zh-cn_image_0000002739995748.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B11D4B127EB89E841459527D8FB1798B0F5BC6A0C54A10C5A2D4AD275B6995B2)

* 题目操作

  |操作|说明|
  |:-------|:------------------|
  |插入新题|您可以在当前题目之后添加新题目。|
  |编辑/复制/删除|您可以编辑/复制/删除当前题目。|
  |上移/下移|您可以将当前题目的位置向上/下调整。|
  |最前/最后|您可以将当前题目放置在问卷的最前/后。|

* 跳转逻辑

  |问卷题目类型|是否支持对应的跳题逻辑||
  |问卷题目类型|按选项跳题|无条件跳题|
  |:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
  |单选|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/zKjlaOJUQXSDqYtu2QeOVg/zh-cn_image_0000002630245682.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=7287F4969CD33A6BE235AA1C40B54668291823DA8DCB1276129EE24648680EBB)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/nVJ3_0kDS0GwRD-klCn7lg/zh-cn_image_0000002660644851.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=914676141D2E280798AFD49759DE49FB623D3B33F322DCBC70660CCC600BB199)|
  |多选|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/FGs7XEBzSh6MPat-KenMyA/zh-cn_image_0000002660524921.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E0094E190A884FC7CC4C08853A6AB271168CB074BADFA1BA741A4F6ED815A8)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/zPIzCv2USxW8LwifZ3ykzQ/zh-cn_image_0000002630405598.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=9337F2F1A81FC930BDE520FBD6C641FCEFA12408230B2AB611CEFD804572BC3A)|
  |单项填空|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/uNnoXNsYT96wz7ViGI3Jyg/zh-cn_image_0000002630245684.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F0C8C08BD81F7BFDEFCD88A6354277ECE4259B9D427AF7E797530DE014FDC65)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/GtAddwHrTzuv03gSgpXwIw/zh-cn_image_0000002660644853.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5ADA22A5ADD38ACAC4B6F9ED84CB6E1FB24E954E61D2625128B17458C2C6944)|
  |多项填空|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/c3OrnX1xT2SSfVaLIZc2ig/zh-cn_image_0000002660524923.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8DF78AD37366E59F9874F9CA0796F403B26F8FEE3634A0C61EE991C7E155E30)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/G4djEImcTViUk9-bLS4ZpQ/zh-cn_image_0000002630405600.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=52B5E41F605E87632F105D28D98D454A1BE039E9E6763CE2FA32B93F5FB2A9B7)|

  * 若勾选"按选项跳题"，您可以设置当前题目中每个选项跳转的下一题。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/evDKntEpS_WlMt959rRZVg/zh-cn_image_0000002630245686.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=6409D0D616DC9A01F11E0BCD08E86DADDDF6D67B4D82B7659562095DB1ACC769)


  * 若勾选"无条件跳题"，您可以直接设置当前题目跳转的下一题。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/zi22aDjwQ5q04gB8BWuQPQ/zh-cn_image_0000002660644855.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C29966AE3738DDD0D554D3D7F65B606E7425E4FF01B929958626BC48FD5CFE2)

### 预览问卷

完成问卷信息和题目的配置后，您可以在页面右上角点击"手机预览"或"PC端预览"进行实时预览。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/ogGsaBfYSsCRWSncKk8A7Q/zh-cn_image_0000002660524925.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F0D7E9632933E361390E987A68B8DA2757A38642FB9C3B82DCB1EEB6D5705EE)
> 说明
>
> 问卷预览界面不能参与作答。

### 编辑分组

完成问卷信息和题目的配置后，您可以点击"编辑分组"并在"编辑分组"页面填写分组标题并添加问题的范围，将配置的问卷题目进行分组。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/tDoHnT7VTA2bAmiWsi0IJw/zh-cn_image_0000002630405602.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9E6286F797DE6B09867E7BF0C783BB099FA23CB1BFFA2CD3C7580C054A061A6 "点击放大")
> 说明
>
> 编辑问题分组后，将无法新增、删减、移动题目顺序等操作。

### 发布问卷

1. 您可以填写提交问卷后的话语，同时根据样例填写当前问卷的期望投放人群。 说明
   >
   > "期望投放人群"仅对"联运调研"场景中"华为账号登录"方式显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/ymBV8YkMQueGae7P5CBBGA/zh-cn_image_0000002630245688.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA26046A7F033A548C282310DBB872B4306FC9716A7317D8CDEC1A13C444EDC4)
2. 问卷信息及问卷题目确定无误之后，您可以发布问卷。不同场景的问卷有不同的流程状态。 说明
   > * "先锋测试"场景的问卷无需审核，发布之后直接上线。
   > * "联运调研"场景的问卷需等华为工作人员审核通过后才能上线。

   |使用场景|所有的问卷状态|
   |:---|:---------------------------------------------------------------------------------------------------------------------------------------|
   |先锋测试|* 已上线 * 已下线 * 草稿|
   |联运调研|* 已上线 * 已下线 * 草稿 * 上线审核中 * 下线审核中 * 待生效 * 审核被拒 > 说明 > * 不能修改"审核被拒"问卷的"使用场景"和"问卷答复登录方式"。 > * 没有答复数量的"已下线"问卷支持重新编辑，但不允许修改"使用场景"和"问卷答复登录方式"。|

## 管理问卷

成功发布问卷后，您可以对不同状态的问卷进行管理操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/S9AdJwaKSEaD7IjByE5Jkw/zh-cn_image_0000002660644857.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D8666C3FF76522D4E8843A5B721C45F68C57F1EF17E080636977946CBC855BD)

### 查看问卷内容

您可以点击"问卷内容操作"列的"查看"，进入"调查问卷"页面查看问卷信息和题目。若"联运调研"场景的问卷审核被拒，您可以根据"审核意见"重新编辑后发布问卷。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/ro1mucDTQcG-8OgaOd8aDg/zh-cn_image_0000002660524927.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=081E81C8BDAC68564F552855782E4656D8F7D2F48B170420604A315F38BF80A6)

### 编辑问卷内容

您可以点击"问卷内容操作"列的"编辑"，对当前问卷的信息和题目进行重新编辑。处于"上线审核中"和"已上线"状态的问卷不支持"编辑"操作。
> 说明
>
> * 为了确保反馈结果统计准确，不允许对已有用户反馈的"已下线"问卷内容进行修改。
> * 没有答复数量的"已下线"的问卷可以重新编辑，但不允许修改"使用场景"和"问卷答复登录方式"。

### 导出问卷题目

您可以点击"问卷内容操作"列的"导出"，将当前问卷的所有题目，包括题目的图片导出Word至本地。

### 下线问卷

您可以点击"问卷内容操作"列的"下线"，将当前问卷即刻下线。处于"已下线"状态的问卷支持"查看"、"编辑"、"导出"、"删除"和"复制"操作。

### 复制问卷内容

您可以点击"问卷内容操作"列的"复制"，将复制当前问卷的所有题目，包括题目的图片。请在弹出的窗口填写新问卷的名称，复制后的问卷初始状态为"草稿"状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/CE9WJ33yRFCT40WrQrdPMA/zh-cn_image_0000002769676357.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=F338C8BA45AD856D67C6368759EAB62E7E8EEEC938E45DDC4845627945789DCC)

## 发送问卷

成功创建"先锋测试"或"联运调研"场景的问卷后，您可以将问卷定向发送给用户。待问卷上线后，用户可在问卷开始时间后填写问卷题目。

* 您可以复制问卷URL链接，用户打开链接后即可作答。
* 您可以下载二维码图片，用户扫描/识别二维码后即可作答。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/NpfqJJquRJmcAdlmcEzk-A/zh-cn_image_0000002630245690.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=48C8AFF61FB75064BDEA74290A510A65AFCA12884213AAB4951772E5148AB60B)

## 查看问卷结果

您可以点击"结果统计"列的"查看"，查看问卷结果统计，后续可以根据选项权重制定有效的改进计划。您也可以将问卷结果导出至本地Word文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/HMFM_tB6QoGoAXhlZrjNNg/zh-cn_image_0000002660644859.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0DEE30DCF32942F7F8090D63542F121A95656E687D23797D4822DFEBA09EFE2)

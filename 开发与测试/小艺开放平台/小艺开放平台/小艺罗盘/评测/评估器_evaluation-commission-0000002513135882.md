# 评估器

## 评估器介绍

评估器是用于衡量Agent表现质量的标准化工具。在执行评测任务时，评估器依据Prompt中定义的评分标准，对评估对象的输出进行自动化打分。评分结果以0.0至1.0的浮点数表示，其中1.0表示完全满足评分标准，0.0表示完全不满足评分标准。同时，系统将生成清晰的打分理由，支持结果可解释性。

## 创建评估器

### 1、新建评估器

进入小艺开放平台，点击【小艺罗盘】-【评测】-【评估器】-【新建评估器】，填写基本信息后，点击【创建】。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/tMBUBRoPStGfL83Kr7w2JQ/zh-cn_image_0000002733262570.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC02FDF12018A170ED5AA188C6603663A3ECB9700CB46D0B730A91BE3F1CDFF3 "点击放大")

基本信息说明：

|配置|说明|
|:-----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|评估器名称|自定义的评估器名称。|
|评估器描述|评估器描述。|
|模型选择|选择用来评估的模型。|
|Prompt|协助模型评测的提示词，支持【选择模板】一键预置提示词。 注意：在Prompt中需明确定义输入、输出及预期输出变量。配置后，相关字段将自动在底部的Variables区域中展示。在后续[评测任务评估器配置](https://developer.huawei.com/consumer/cn/doc/service/evaluation-task-0000002513295812#section588283118019)中，需将评测数据集中的字段与评测对象的实际输出结果进行一一映射，以确保评估器能够准确获取并解析评测数据。|

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/kUxp2-mKQ3KMsJLpdvnIMg/zh-cn_image_0000002733422442.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=83EB797C148A8C551F56A8864D2F52C6120398B8B337AC887FFFB44BE2BB33D4 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/MWDWWEUUTbW3bV-AlQKUbg/zh-cn_image_0000002762981961.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B77A56B2E536CB7320DC5F04773C2B0C496AC5F2E53D46246BE16E0859B0205 "点击放大")

### 2、调试评估器

评估器配置完成后，支持调试，验证评估逻辑与打分效果，确保评分标准的合理性。

调试符合预期后，点击保存即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/52NfrD9qT1m3wKMPv63Glg/zh-cn_image_0000002762981963.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE3DEB19BA924E917B78093080A89E7C5AFB43C4808B30B6C30D3450AB9813C4 "点击放大")


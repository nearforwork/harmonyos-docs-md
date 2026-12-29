# 查看检测结果

实时语音、实时信令文本消息和语音消息内容送检后，您可在HarmonyOS 开发者中心查看到疑似违规的检测结果，并可根据使用需要下载录音或导出文本消息内容进行人工复审，以确保风控的审核准确率。

## 前提条件

* 您已[开启内容检测](https://developer.huawei.com/consumer/cn/doc/games-guides/games-gamemme-console-servicemanagement-0000002338391901#section17288256144510)功能。
* 您已通过自动送检或人工送检方式进行内容送检。

## 操作步骤

1. 点击"内容检测 > 检测结果"，并选择"服务类型"，设置筛选条件（如标签分类、检测评分、用户ID、房间ID等），点击"查询"可查看30天（最长存储时长）内的检测结果详情。 说明
   >
   > "检测评分"是置信度的概念，得分越高表示检测结果的置信度越高。
   * 服务类型一：实时语音 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/DK4vaudrT2yCr25Ecr6CCw/zh-cn_image_0000002542714511.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=421F874F126D471E30A777A333DF25E03B1BA6C05A90D4102031B50EDF8F6ECE)


   * 服务类型二：RTM实时信令 说明
     >
     > "RTM实时信令"服务类型的内容检测，可针对游戏中的文本消息内容进行检测，帮助您重点发现外挂、广告拉人等违规行为。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/t8AVzKrHQlKUiHSLW9isKg/zh-cn_image_0000002542594503.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=448ADE541E68FA231B0836945922841F681DAEE6922121AD8FFC9833AF0205AB)
   * 服务类型三：语音消息 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/hcvRkMbFR6qqa3lIUqPoJg/zh-cn_image_0000002510954550.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0C8829F5581575554EFF70EF6E24F11EACC6156A97B0829FE184AE1DF08F7C6)

2. 如对检测结果存疑或需要人工复审，您还可以进行下载录音或导出检测报告等操作。
   * 实时语音：点击语音流切片检测结果列表对应"操作"列的"录音下载"，可将指定语音流切片下载到本地进行二次审核。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/EbbeRZX1RUGDdlx5th9YXQ/zh-cn_image_0000002511114554.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=810CB67A0F819A4E689D58E96540834AF8998017AC61E60DDFD319FB114F3FAE)

   * RTM实时信令：点击"导出报告"，可将文本消息内容的检测结果下载到本地进行查看。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/PyXQ36T3T865xmTgokSFLw/zh-cn_image_0000002542714513.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=968580D8CC3DCC6090886A1CA4C9ECFC8190D88BCB6F72BD7DC4FB50678BDFDD)

   * 语音消息：点击语音消息检测结果列表对应"操作"列的"录音下载"，可将指定语音消息文件下载到本地进行二次审核。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/8poFrQP9QsysTKFV71vJzQ/zh-cn_image_0000002542594507.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=958A5A4D38733DF4D191A45F62DFB2C977C85C8B9898C9F83E0B1FC99B99B885)


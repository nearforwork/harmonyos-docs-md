# 查看检测结果

实时语音、实时信令文本消息和语音消息内容送检后，您可在HarmonyOS 开发者中心查看到疑似违规的检测结果，并可根据使用需要下载录音或导出文本消息内容进行人工复审，以确保风控的审核准确率。

## 前提条件

* 您已[开启内容检测](https://developer.huawei.com/consumer/cn/doc/games-guides/games-gamemme-console-servicemanagement-0000002338391901#section17288256144510)功能。
* 您已通过自动送检或人工送检方式进行内容送检。

## 操作步骤

1. 点击"内容检测 > 检测结果"，并选择"服务类型"，设置筛选条件（如标签分类、检测评分、用户ID、房间ID等），点击"查询"可查看30天（最长存储时长）内的检测结果详情。 说明
   >
   > "检测评分"是置信度的概念，得分越高表示检测结果的置信度越高。
   * 服务类型一：实时语音 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/DK4vaudrT2yCr25Ecr6CCw/zh-cn_image_0000002542714511.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=377543F0C6A409CDABEF5D05479DC5BBFC5C4C42C0517EF09825A0037AD2092E)


   * 服务类型二：RTM实时信令 说明
     >
     > "RTM实时信令"服务类型的内容检测，可针对游戏中的文本消息内容进行检测，帮助您重点发现外挂、广告拉人等违规行为。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/t8AVzKrHQlKUiHSLW9isKg/zh-cn_image_0000002542594503.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=548085E0CF37B37371056D532E9A94BFF2E02D66888C7AAE4ADD228D47E9E4F3)
   * 服务类型三：语音消息 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/hcvRkMbFR6qqa3lIUqPoJg/zh-cn_image_0000002510954550.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA2FB76625002BA5DA52487C0874A3231D336660355853C82872C5CDF6A858F3)

2. 如对检测结果存疑或需要人工复审，您还可以进行下载录音或导出检测报告等操作。
   * 实时语音：点击语音流切片检测结果列表对应"操作"列的"录音下载"，可将指定语音流切片下载到本地进行二次审核。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/EbbeRZX1RUGDdlx5th9YXQ/zh-cn_image_0000002511114554.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B90684E88C29A253FDA8AE001E8CA66C61A1BEA23053294B651F7576D7D6C7DC)

   * RTM实时信令：点击"导出报告"，可将文本消息内容的检测结果下载到本地进行查看。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/PyXQ36T3T865xmTgokSFLw/zh-cn_image_0000002542714513.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=77C1C0C1C37A1973DCBACFB74E133E6AFD06A807838D66235E977ACE2882BF1B)

   * 语音消息：点击语音消息检测结果列表对应"操作"列的"录音下载"，可将指定语音消息文件下载到本地进行二次审核。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/8poFrQP9QsysTKFV71vJzQ/zh-cn_image_0000002542594507.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FD96372D02E54A8B77C71BE98219A96CEDDD387BF5D8D5ABD7DB13AFC35FBB1)


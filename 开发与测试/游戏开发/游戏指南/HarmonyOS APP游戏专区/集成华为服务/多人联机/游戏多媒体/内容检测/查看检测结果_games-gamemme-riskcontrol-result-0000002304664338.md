# 查看检测结果

实时语音、实时信令文本消息和语音消息内容送检后，您可在HarmonyOS 开发者中心查看到疑似违规的检测结果，并可根据使用需要下载录音或导出文本消息内容进行人工复审，以确保风控的审核准确率。

## 前提条件

* 您已[开启内容检测](https://developer.huawei.com/consumer/cn/doc/games-guides/games-gamemme-console-servicemanagement-0000002338391901#section17288256144510)功能。
* 您已通过自动送检或人工送检方式进行内容送检。

## 操作步骤

1. 点击"内容检测 > 检测结果"，并选择"服务类型"，设置筛选条件（如标签分类、检测评分、用户ID、房间ID等），点击"查询"可查看30天（最长存储时长）内的检测结果详情。 说明
   >
   > "检测评分"是置信度的概念，得分越高表示检测结果的置信度越高。
   * 服务类型一：实时语音 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/DK4vaudrT2yCr25Ecr6CCw/zh-cn_image_0000002542714511.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EC0B371BB4230B0EF921D3CB0A18F51365F18163B6A623A8980085FE33D8F67)


   * 服务类型二：RTM实时信令 说明
     >
     > "RTM实时信令"服务类型的内容检测，可针对游戏中的文本消息内容进行检测，帮助您重点发现外挂、广告拉人等违规行为。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/t8AVzKrHQlKUiHSLW9isKg/zh-cn_image_0000002542594503.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AA34619DA21042F30A5F55C45825BB9874B23E86D263E97ABD95BEA6B843F66)
   * 服务类型三：语音消息 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/hcvRkMbFR6qqa3lIUqPoJg/zh-cn_image_0000002510954550.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB59F2A70CC80A764F201FA706FA2E4B4768AE533BE2BBBD41A1B33713135F2F)

2. 如对检测结果存疑或需要人工复审，您还可以进行下载录音或导出检测报告等操作。
   * 实时语音：点击语音流切片检测结果列表对应"操作"列的"录音下载"，可将指定语音流切片下载到本地进行二次审核。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/EbbeRZX1RUGDdlx5th9YXQ/zh-cn_image_0000002511114554.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=B231D8BF3D16D81FD6529C9E7DE32045E4E257100303E8A79A19BE41633336F9)

   * RTM实时信令：点击"导出报告"，可将文本消息内容的检测结果下载到本地进行查看。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/PyXQ36T3T865xmTgokSFLw/zh-cn_image_0000002542714513.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE02D26D9839CB9763935FE55E9D4F230C7886E31B8266AF90B1FD30AD402A4D)

   * 语音消息：点击语音消息检测结果列表对应"操作"列的"录音下载"，可将指定语音消息文件下载到本地进行二次审核。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/8poFrQP9QsysTKFV71vJzQ/zh-cn_image_0000002542594507.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6487B0CC1EE62F4FABD1C1D70ED26618AE1185FF530F656B3EF968A684886745)


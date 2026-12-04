# 自助测试和自助分析

## 自助测试

自助测试支持开发者模拟服务器推送基于账号的订阅消息，并且生成请求参数报文用于开发者构造发送请求使用。
> 说明
>
> 每个元服务每日至多可推送1000条测试通知，次日刷新可推送次数；包括元服务未上架前调用接口发送的通知以及在自助测试可视化界面发送成功的测试消息。

1. 登录AGC平台，点击"服务通知"菜单入口，进入"自助测试"页，点击"添加通知测试"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/x-gjUFnBTouKwfMTTBtdWA/zh-cn_image_0000002507978524.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D6499057A6F7C4D3CF7B5C7A6B45C01EC814CB5117212980738DB58562FA6E8 "点击放大")

2. 进入通知测试详情页，输入正确的模板ID，即可查询对应模板消息配置区。填写完对应的信息，点击"发送通知"按钮，即可将消息下发至对应接收用户设备上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/kfvap8kIQK-LFM5fQ0w98Q/zh-cn_image_0000002539818787.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=38A5AAD6E8E46209342E254CE994E60962426A1C91C97A6BB686A91AD8AE42EB "点击放大")

3. 点击"生成报文"按钮，弹出报文内容弹窗，点击"复制"按钮，可全文复制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/clNWYtXuQiuZ__GQ5opOiA/zh-cn_image_0000002539939141.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1DA116C5ACD68AACC6101F1D93B3EA161A14D37E664523E870B98DE93A7FDAB "点击放大")
   1. 基础配置
      * 接收用户openId：接收测试通知消息的用户的openId
      * 模板ID：成功选用模板对应的模板ID
      * 模板标题 ：选用模板对应的模板标题，自动关联模板ID显示
   2. 消息配置
      * 模板副标题：开发者在选用模板时配置的副标题
      * 参数信息：包括参数名，参数类型以及具体值，支持根据格式要求修改不同参数值

4. 点击"查看"按钮跳转至对应详情页，查看通知测试详情及测试结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/ixzihQGJTUmnCeKo1xoZAg/zh-cn_image_0000002508139484.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=7464DF68EAA1F1011B05A74C72E881E6486FF8384E78B0A63D631B4682FDF280 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/SpF5N-8xSWK8popg-N7_cw/zh-cn_image_0000002402706357.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=B340F71A604C3294DEE0727EBB6B6D6A50AFFE0689D868709BD6A7D615B06977 "点击放大")

5. 如不需要测试记录，可点击"删除"按钮，删除对应的测试记录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/MDwlGl5zSAGOdN8d1xj0RA/zh-cn_image_0000002539941867.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5E370207879210492296FF9A89749FC6575016F4AE7F43EB21742DD55F2F508 "点击放大")

## 自助分析

自助分析可帮助开发者追踪某通知消息推送情况以及通知模板的用户订阅情况。

### 消息追踪

登录AGC平台，点击"服务通知"菜单入口，进入"自助分析"页面。

输入三天内的有效requestId及正确的openId，点击"查询"按钮即可看到查询结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/JpDR9nlCSsq8ofwer5C95g/zh-cn_image_0000002539941981.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=496BAC0538A252BF197E93D17F29FC66AF239D0C342AF0C28736096CA8966E88 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/4JVfYWRPS7Ov4Yok10E3BA/zh-cn_image_0000002402866209.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=3748FB8D211E85F50F7136F427FD69486958042EE764B0EE983EF7523E23BDCC "点击放大")

### 模板订阅状态轨迹

输入成功选用的模板ID和正确的openId，点击"查询"，即可看到指定模板在对应用户多个设备上的订阅状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/q3BDbHOsQj6OghepmLU5tw/zh-cn_image_0000002539822181.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6B3D9630736958841EC93C08065C6E84121DFE923680A9CA9EA418487EF39CB "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/9Jo-G0_FQdSngiAXdGRydA/zh-cn_image_0000002402866221.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACBD224B80A6AFF12FD631CB37F1718036BA56A840C036EDDC007CBDE353E3B4)


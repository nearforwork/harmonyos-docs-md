# 消耗型/非消耗型/非续期订阅商品

1. 登录HarmonyOS 开发者中心，选择"应用管理"。
2. 在应用列表中点击需要修改商品的应用。
3. 在"运营"页签下的左侧导航栏中，选择"产品运营 > 商品管理"。
4. 在商品列表中，点击待编辑的非订阅类商品对应"操作"列的"编辑"。

5. 可修改商品基本信息和审核信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/0v1FcVLCSXi64WZUP-2woA/zh-cn_image_0000002447117105.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=0967597ECDCA5A22C2505C1DE6BF5F4C89CC7C0466CECC474A59EC0B9FBF0914)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/PDY7dTI0QGqaGvI9wMzT1Q/zh-cn_image_0000002447237093.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=67D7B32CE94DCE4C2995564BA2CDA089FC1EC9E937FC211E5AE076D5544A64ED)
6. 如需修改商品销售范围。在商品编辑页面上点击 "修改销售范围"。
   * 商品销售范围：决定商品可供用户购买的国家/地区，修改销售范围至少选择1个销售国家/地区。
   * 新国家或地区：鸿蒙应用市场会对未来新增的国家或地区自动提供您的商品，届时以您设置的全球商品定价为准，您可以选择是否在新国家或地区销售。

   > 说明
   > * 当前鸿蒙应用数字商品服务的销售范围仅支持中国大陆，如后续新增国家或地区时，您希望商品自动支持在新国家或地区销售，请保持勾选"新国家或地区"选项。
   > * 如您的订阅商品正在生效中，移除原销售国家/地区后，原销售国家/地区的用户将无法购买，生效中的现有订阅者将无法续期。
   > * 如消耗型/非消耗型/非续期订阅商品正在生效中，移除原销售国家/地区后，原销售国家/地区的用户将无法购买。
7. 如需修改商品价格，点击商品编辑页面的"查看编辑"。

8. 修改商品价格。 说明
   >
   > **全球自定价格调整：主要使用场景为针对该商品设置新的全球定价，并在未来某个时间点开始持续生效**。仅支持设置生效日期、不支持设置结束日期，不支持设置特定国家/地区，价格调整设置后，全球国家/地区对应的商品价格会在生效日期开始自动刷新为新价格。
   >
   > **临时价格调整：主要使用场景为针对商品在特定国家或地区，设置一段时间的促销价或临时涨价**。支持设置价格调整的开始和结束日期，以及生效的国家或地区。价格调整设置后，所选国家/地区对应的商品价格会在生效时间段内自动刷新为新价格；价格调整期结束后，将会恢复到原价格。
   >
   > **修改数字商品当前生效价格：** 商品详情页-点击查看编辑商品价格-进入商品价格列表页-点击右上角"编辑"按钮。**编辑此处商品价格为当前立即生效、且无结束日期的"价格调整"。**

## **设置数字商品全球自定价格调整**

a）在"商品价格"页面，点击右上角"设置价格调整"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/xuVJo5_cSrqGksof1QHG4A/zh-cn_image_0000002735964302.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A7907AB28BAD8ABE7BE89F0B1C8D9C5FB587B670E3B57ECFB6B597E5DD1DCD9)

b）选择"全球自定价格调整"，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/XNY3xYjESliGFAV4fQTGHw/zh-cn_image_0000002447117705.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C1B4A21647D7B1635E571011F81D65FA9884C75249020942C2984A098B5654F)

c）设置价格调整计划标识和生效起始日期，完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/Ch3iDIYQSsiopV5XNQQTTw/zh-cn_image_0000002447117749.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5201E66F3C5BA0E23B5563C12C4A7723B2ACAB6B2A9E0AD365408390D753CBE)

> 说明
>
> 价格调整计划标识：主要用于开发者标识此次价格调整的目的，用于后续复盘查看时作区分。
>
> 价格调整的生效日期：最早可选择当日，最晚可选择下一个日历年的最后一天。

d）修改"汇率换算基准价格"，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/LXu-k1y0RziAX0SKABEHpw/zh-cn_image_0000002447118021.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AA7E5BB20E2EBF3E5A81A7F24E19FC7408D91C3B151C414CB921EDD03E163CF)

e）查看价格调整冲突，如有问题，您可以返回上一步进行修改；如您确认价格调整冲突无影响，则点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/BpBQTCS4S06UgBvo18J_vQ/zh-cn_image_0000002413559322.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B1353F34E432F3A9BD063F37CA5E81316A6BE13C3D006A5358A0E361D801FD8)

f）确认价格调整，完成全球自定价格调整设置。

## **设置数字商品临时价格调整**

a）在"商品价格"页面，点击右上角"设置价格调整"。

b）选择"临时价格调整"，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/p6lvCYntSIWplvK4ypLuRQ/zh-cn_image_0000002415978712.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C30DC95AE473A258A0A90E428612459EAF436082E0035F28C53CA42563B4870)

c）设置价格调整计划标识和价格调整的开始/结束日期，完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/kiXPxAS0SKGtVfsQG9gktw/zh-cn_image_0000002415978804.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6D04615D0C691F35F75419EBCCCF575009F8ACA1477F9D75E5BDA0F156AB5B2)

> 说明
>
> 价格调整计划标识：主要用于开发者标识此次价格调整的目的，用于后续复盘查看时作区分。
>
> 价格调整的开始/结束日期：开始日期最早可选择当日，最晚可选择下一个日历年的最后一天，临时价格调整的时间跨度最长为1年。

d）选择价格调整生效的国家/地区，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ogyr3W1aSfK0xJHGVAZ16A/zh-cn_image_0000002449457953.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7AC0B8FB7E812228E45D5FCDA55B8862329D3EC4A9F0A629EC86F0B5B5D07D0)

e）修改"汇率换算基准价格"，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/jtqIj7-JTrK1vdTSnBzspA/zh-cn_image_0000002415818964.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0873E728168482C7C6804BC00E03B04DE9D70BF47F1EECDAB424D6C437E81D5)

f）查看价格调整冲突，如有问题，您可以返回上一步进行修改；如您确认价格调整冲突无影响，则点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/rEqHuWDNRUe-YCq6z-8sww/zh-cn_image_0000002449417925.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E78F199DD8FAF188CC5BCFBF019F015465A1D9BA941C759CD3AD861034013010)

g）确认价格调整，完成临时价格调整设置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/X7LNpdBKRSG2xQjMDyc-kA/zh-cn_image_0000002449458017.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB716230FD2E640A12FEBE3A6937422BDD9E829ACB9371EABE9DE6E16A3B10DF)

## **修改数字商品当前生效价格**

a）在"商品价格"页面，点击右上角"编辑"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/IWvd3XG2S0ygJ4pLYfBKEg/zh-cn_image_0000002415819048.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDB5B1CE2338DC3D936DEF8B02D567ECB6D411510E0545408B250141D92D469C)

b）修改"汇率换算基准价格"，勾选排序规则，在列表中选择使用汇率刷新价格的国家/地区，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。
> 说明
>
> * 当进行切换"汇率换算基准价格"选项（含税或不含税）时，如果此商品存在已设置的价格调整计划，修改数字商品当前生效价格将自动清空所有未来的价格调整计划，保存后此商品定价将立即生效。
> * 当华为数字商品服务新增上线国家后，如果开发者未重新确认保存商品价格，新上线国家的价格会受到汇率变动而变动（已上线国家价格不受影响）。只有当您重新确认保存商品价格后，新上线国家的价格才会固定下来，不再受汇率变动影响。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/pMhov1YpTwKc0gtgOzveww/zh-cn_image_0000002415978904.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=880AB994A9AB13D3C53D80A0557C5256677C137146A124E9E0FAEBBFA94138DE)

## **查看或编辑国家/地区未来价格调整**

a）商品当前价格页面，选择想要查看的国家/地区，点击"查看"。

b）如需删除已设置的价格调整，可点击"删除"并确认。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/8-Th5uoARd6jsZvrUN5QEw/zh-cn_image_0000002449458125.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=498D745F3A7E9921D1735B1372D44FB81211ACBBD51538D95F4D1116E5220008)

c）完成修改后，点击"保存"或"提交审核"。
> 说明
>
> 已通过审核的数字商品，如果仅修改其价格和商品销售范围，则无需重新提交审核，新价格和新的商品销售范围立即生效；如果还修改了其他基本信息或审核信息，则需要再次提交审核，数字商品方可生效。


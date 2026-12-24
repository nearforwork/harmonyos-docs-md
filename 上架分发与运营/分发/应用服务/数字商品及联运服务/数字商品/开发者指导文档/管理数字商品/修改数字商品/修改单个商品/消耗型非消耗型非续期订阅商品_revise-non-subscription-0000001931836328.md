# 消耗型/非消耗型/非续期订阅商品

1. 登录HarmonyOS 开发者中心，选择"应用管理"。
2. 在应用列表中点击需要修改商品的应用。
3. 在左侧导航栏中，选择"产品运营 > 商品管理"。
4. 在商品列表中，点击待编辑的非订阅类商品对应"操作"列的"编辑"。

5. 可修改商品基本信息和审核信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/1X459ZapS4SM1xEiKxkncg/zh-cn_image_0000002447117105.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1A3382AB900C6EB63B215074E464A6C41EF8868B68D43CA08C377EC8B15741F)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/HpKZlXI1RfKnzTGKrOaaPw/zh-cn_image_0000002447237093.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=4241572117F65B5E21EC0126D9B6A885F92437458AC2B18242CCDA63F2FBF514)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/VYc9mIAOQFe-rakgWVcGRw/zh-cn_image_0000002735964302.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F68843D7630FC975D1F5BED6A99E3D05269466EFC5B85E0B8209A05EA79C9838)

b）选择"全球自定价格调整"，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/41nbgoh0TxumlflPbIzh_A/zh-cn_image_0000002447117705.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0FFFDE18906F032DB1F3D1F42A3902825AE6938A5C9984205ADBAA4E7C13C5A)

c）设置价格调整计划标识和生效起始日期，完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/R6mOEyonQhm99quX9PFpPA/zh-cn_image_0000002447117749.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA79B6DEDA8AD287577DB7B17A5E542ECF33041A2322ADB0996E6FA0FA67428E)

> 说明
>
> 价格调整计划标识：主要用于开发者标识此次价格调整的目的，用于后续复盘查看时作区分。
>
> 价格调整的生效日期：最早可选择当日，最晚可选择下一个日历年的最后一天。

d）修改"汇率换算基准价格"，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/MWfInetFTz6xlt84ay4_Vg/zh-cn_image_0000002447118021.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=602CF8AB556E48BA73D3F63BC0EA820F325DB6065ADADCBEFAA8EDF52C45A1E0)

e）查看价格调整冲突，如有问题，您可以返回上一步进行修改；如您确认价格调整冲突无影响，则点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/Hc0NuVpZSGyNG70Od2y2cA/zh-cn_image_0000002413559322.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=77AB07E9D7FD1AEC703B2031AEE7795CB80781882F0214D6E0B4FB9840543705)

f）确认价格调整，完成全球自定价格调整设置。

## **设置数字商品临时价格调整**

a）在"商品价格"页面，点击右上角"设置价格调整"。

b）选择"临时价格调整"，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/91yQMz0SSh2q1GNnvayFnA/zh-cn_image_0000002415978712.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF146956D851BE1B626161E7C418D15764AF491826A63D74AC3E2B36C85C820B)

c）设置价格调整计划标识和价格调整的开始/结束日期，完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/eC8WIUIsQqywHRXUECbfUA/zh-cn_image_0000002415978804.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB84E5A1DB25A43136BAA1952D61B262A45C5E695D3E704907F6C0BF81ACE520)

> 说明
>
> 价格调整计划标识：主要用于开发者标识此次价格调整的目的，用于后续复盘查看时作区分。
>
> 价格调整的开始/结束日期：开始日期最早可选择当日，最晚可选择下一个日历年的最后一天，临时价格调整的时间跨度最长为1年。

d）选择价格调整生效的国家/地区，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/daWogNQ6SKOpUicLYWhYiA/zh-cn_image_0000002449457953.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=322F78B52CF6D839A06F5D7818B1CAC21BC0B87B9390A626D518B37A667805CC)

e）修改"汇率换算基准价格"，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/gcwMmzV4RJ-YwfY3feD_OQ/zh-cn_image_0000002415818964.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=794E98AA5FFCEAA959992D7FE8C1138ABF113DB09DBD5FB3D249293C89690A65)

f）查看价格调整冲突，如有问题，您可以返回上一步进行修改；如您确认价格调整冲突无影响，则点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/_k1EZpXcTnCKw-5cxrJXNA/zh-cn_image_0000002449417925.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E1FA866257A4315041B3D07108B2D9589770748EA9CE0A4ED7C3F56570AC6A9)

g）确认价格调整，完成临时价格调整设置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/v27k8SJsSYO_LARCZL5DAg/zh-cn_image_0000002449458017.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=778A166D9F40F46985E904006EBDC16341902A76F9704C867D48F5C1BEB9E060)

## **修改数字商品当前生效价格**

a）在"商品价格"页面，点击右上角"编辑"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/RoZaRx2EQtiRBa1YiRr-ZQ/zh-cn_image_0000002415819048.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1A31FE9A1114D8D9983C129127C11EE939A0302DB968D41A8A90B22B474090C)

b）修改"汇率换算基准价格"，勾选排序规则，在列表中选择使用汇率刷新价格的国家/地区，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。
> 说明
>
> * 当进行切换"汇率换算基准价格"选项（含税或不含税）时，如果此商品存在已设置的价格调整计划，修改数字商品当前生效价格将自动清空所有未来的价格调整计划，保存后此商品定价将立即生效。
> * 当华为数字商品服务新增上线国家后，如果开发者未重新确认保存商品价格，新上线国家的价格会受到汇率变动而变动（已上线国家价格不受影响）。只有当您重新确认保存商品价格后，新上线国家的价格才会固定下来，不再受汇率变动影响。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/INzgg--IQjmc9JtPODJlrQ/zh-cn_image_0000002415978904.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B528253274337277D28E74331A8F2FB683827068A3D8C48BEF47696B83623385)

## **查看或编辑国家/地区未来价格调整**

a）商品当前价格页面，选择想要查看的国家/地区，点击"查看"。

b）如需删除已设置的价格调整，可点击"删除"并确认。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/RPNjcuayRdae9LeqsKTxhw/zh-cn_image_0000002449458125.png?HW-CC-KV=V1&HW-CC-Date=20261127T021830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7411E0B4646DEA58BF7823C82CF9DD3AAEA31F39EB604C9320CF9A7BA0E69C1)

c）完成修改后，点击"保存"或"提交审核"。
> 说明
>
> 已通过审核的数字商品，如果仅修改其价格和商品销售范围，则无需重新提交审核，新价格和新的商品销售范围立即生效；如果还修改了其他基本信息或审核信息，则需要再次提交审核，数字商品方可生效。


# 消耗型/非消耗型/非续期订阅商品

1. 登录HarmonyOS 开发者中心，选择"应用管理"。
2. 在应用列表中点击需要修改商品的应用。
3. 在左侧导航栏中，选择"产品运营 > 商品管理"。
4. 在商品列表中，点击待编辑的非订阅类商品对应"操作"列的"编辑"。

5. 可修改商品基本信息和审核信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/7G1mblH3RaWS4smCKiKG_A/zh-cn_image_0000002447117105.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DF653D94CB0A1B28E76E85CE9D09BFA90BA6DDDCD4692288015B19F71F0B05C)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/liHx2PIqTkmQrzCjm2782g/zh-cn_image_0000002447237093.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=820975AA279BB322AAF6E3E34AAD9001CF405BA9877BE9BF5AADEB4D7B172BD0)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/DfU7CeHySFiLLcGsmpR1PQ/zh-cn_image_0000002735964302.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D5E2AEDE79ED68308D7473452C176A399F75034CB9C48391FC6A4BD21B9044D)

b）选择"全球自定价格调整"，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/c8ECZ8KuSu6f1IUOJZoR0A/zh-cn_image_0000002447117705.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B81F9AB56933C52D71EA4B4496555E6F22A518BD0D428B2717877D26BFC68BC9)

c）设置价格调整计划标识和生效起始日期，完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/bNps-zl0RS6VuF6uENHeag/zh-cn_image_0000002447117749.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0A9C78844C505126042406A778CF492290BED79D32C900DB4D8715EFAC866A7)

> 说明
>
> 价格调整计划标识：主要用于开发者标识此次价格调整的目的，用于后续复盘查看时作区分。
>
> 价格调整的生效日期：最早可选择当日，最晚可选择下一个日历年的最后一天。

d）修改"汇率换算基准价格"，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/CE3quDutScqzkPK7uYQOSA/zh-cn_image_0000002447118021.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E62D52A8746B1E1D692D2DCB8BC71F507976E42B63456BEC3C69D0139213744)

e）查看价格调整冲突，如有问题，您可以返回上一步进行修改；如您确认价格调整冲突无影响，则点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/uzX3NCblTbmNJ0n9oc0IJQ/zh-cn_image_0000002413559322.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C83B74F726D618C64F5E74CD973C2B32C659DA4B7770A49879C8EBACED05CBC)

f）确认价格调整，完成全球自定价格调整设置。

## **设置数字商品临时价格调整**

a）在"商品价格"页面，点击右上角"设置价格调整"。

b）选择"临时价格调整"，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/kom2iTmSSvC3UazZofJNHw/zh-cn_image_0000002415978712.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=432B1DFE36EC86F39DC9F2078AFB7AC82A752DC60198A22A0494F225AB51B636)

c）设置价格调整计划标识和价格调整的开始/结束日期，完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/7s4WhMnTRkG3B8Lin_RNnA/zh-cn_image_0000002415978804.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=020488DF23B73E508034D3039DCFE7533EF4D2F056EC09422F98C36F2FDF4EF2)

> 说明
>
> 价格调整计划标识：主要用于开发者标识此次价格调整的目的，用于后续复盘查看时作区分。
>
> 价格调整的开始/结束日期：开始日期最早可选择当日，最晚可选择下一个日历年的最后一天，临时价格调整的时间跨度最长为1年。

d）选择价格调整生效的国家/地区，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/AnX3GMnNSpGkAhx4ba6lIg/zh-cn_image_0000002449457953.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CEE30A5707722C926416EB5A583AA093B9E6B698C0FC47525B3642E6EB8E814)

e）修改"汇率换算基准价格"，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/eSjwmQqrQm6Xpdvt0ABLOA/zh-cn_image_0000002415818964.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E4391F398AE5AEA96055D8AFCD304180E3E6CBDEBDBC38FAF2E3D1C3E8849BE)

f）查看价格调整冲突，如有问题，您可以返回上一步进行修改；如您确认价格调整冲突无影响，则点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/HhU76UfWSFi4ARsqTEd8OA/zh-cn_image_0000002449417925.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=270B97FD9663D209F335CB72F24B315F776FD74608542A60A26379CAE84E23FA)

g）确认价格调整，完成临时价格调整设置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/iuYNaQehQIKbYsy0UNI02w/zh-cn_image_0000002449458017.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B264EE25E30F46714EAC6D44C76A1BEF2A2BB8EACD66348855EDBF20031ADE8)

## **修改数字商品当前生效价格**

a）在"商品价格"页面，点击右上角"编辑"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/rrJtIqFuSAWz9a1gE_RVdA/zh-cn_image_0000002415819048.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=323F816A383081A75FD7A8F1414D01A7903A8B33950371E70F3F1BEAA129EC6A)

b）修改"汇率换算基准价格"，勾选排序规则，在列表中选择使用汇率刷新价格的国家/地区，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。
> 说明
>
> * 当进行切换"汇率换算基准价格"选项（含税或不含税）时，如果此商品存在已设置的价格调整计划，修改数字商品当前生效价格将自动清空所有未来的价格调整计划，保存后此商品定价将立即生效。
> * 当华为数字商品服务新增上线国家后，如果开发者未重新确认保存商品价格，新上线国家的价格会受到汇率变动而变动（已上线国家价格不受影响）。只有当您重新确认保存商品价格后，新上线国家的价格才会固定下来，不再受汇率变动影响。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/ry5lSz4NRyCZNORpzIicug/zh-cn_image_0000002415978904.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=58213B9D6AEA02EAC428E649F347AF1820E7684F0841DF100E917EB370AFDFC8)

## **查看或编辑国家/地区未来价格调整**

a）商品当前价格页面，选择想要查看的国家/地区，点击"查看"。

b）如需删除已设置的价格调整，可点击"删除"并确认。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/v0qyxUuVSFy4zXIcTtrhrQ/zh-cn_image_0000002449458125.png?HW-CC-KV=V1&HW-CC-Date=20261110T023231Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F96E4D81CAFEFA14D51BDC3A56F79F9ECC8D7C9314DBAADBF16FC248F114050)

c）完成修改后，点击"保存"或"提交审核"。
> 说明
>
> 已通过审核的数字商品，如果仅修改其价格和商品销售范围，则无需重新提交审核，新价格和新的商品销售范围立即生效；如果还修改了其他基本信息或审核信息，则需要再次提交审核，数字商品方可生效。


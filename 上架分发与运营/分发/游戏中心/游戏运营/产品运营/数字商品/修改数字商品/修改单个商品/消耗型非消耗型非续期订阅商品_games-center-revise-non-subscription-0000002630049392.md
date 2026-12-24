# 消耗型/非消耗型/非续期订阅商品

1. 登录HarmonyOS 开发者中心，选择"应用管理"。
2. 在应用列表中点击需要修改商品的应用。
3. 在左侧导航栏中，选择"产品运营 > 商品管理"。
4. 在商品列表中，点击待编辑的非订阅类商品对应"操作"列的"编辑"。

5. 可修改商品基本信息和审核信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/b3603EqLRe6cp1t8p8HurQ/zh-cn_image_0000002447117105.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=53FE8665AF90A90ADEFCD00E5FCAA6F56A9D2789A1B323B18EF6CD72B9C6EEB1)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/GBMTIqC-TwmnPY123rcDkA/zh-cn_image_0000002447237093.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F32FD1470AB8914DC958E951BC52F85EAF90BD59FDF6C7177C856FE79D06AD)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/EuTxADoGTFWl-cG1mEo3Cw/zh-cn_image_0000002735964302.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=00FA44E96BC0B042DE75FF044B4095BF5F1473E4D3D8E54296ADD4D0770873CC)

b）选择"全球自定价格调整"，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/fUkeFhxqSEmi6GPcUNAqQQ/zh-cn_image_0000002447117705.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=797B940BED4B8EE55B7BC7ABF97C91A1292674BCE50E612B86F792CD56EA5946)

c）设置价格调整计划标识和生效起始日期，完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/0L7aPbS3SGStMLbGnbPn_g/zh-cn_image_0000002447117749.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF87013159D8921970BCEA5165E2F9FAB192763D3211B68E979531C41DA72B41)

> 说明
>
> 价格调整计划标识：主要用于开发者标识此次价格调整的目的，用于后续复盘查看时作区分。
>
> 价格调整的生效日期：最早可选择当日，最晚可选择下一个日历年的最后一天。

d）修改"汇率换算基准价格"，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/nmSMDNWxSLKMdUxJcNkz6w/zh-cn_image_0000002447118021.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7A085C4DABD03CED7B987D0262346F8C7C8FEA38B0560FEFFB84B0918819F2E)

e）查看价格调整冲突，如有问题，您可以返回上一步进行修改；如您确认价格调整冲突无影响，则点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/OSI35Zj0TcaY0kDba9zRzA/zh-cn_image_0000002413559322.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CEFE399C91CD5D0D39A0957BB11B8724F491B3BA38FE6A30F35A5D073965711)

f）确认价格调整，完成全球自定价格调整设置。

## **设置数字商品临时价格调整**

a）在"商品价格"页面，点击右上角"设置价格调整"。

b）选择"临时价格调整"，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/UL9gWXCzRA2mt9w9xp4JjA/zh-cn_image_0000002415978712.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A81D16DC1F1F5BA2B2A844D21E44FC98156128B1DC0C5FFA172353AC0F5791AC)

c）设置价格调整计划标识和价格调整的开始/结束日期，完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/le2ExL0YRk-V18ffG1_U4w/zh-cn_image_0000002415978804.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2856A436031F071515DB3C30C4D837622886108603A9A279650902C7FA603F0D)

> 说明
>
> 价格调整计划标识：主要用于开发者标识此次价格调整的目的，用于后续复盘查看时作区分。
>
> 价格调整的开始/结束日期：开始日期最早可选择当日，最晚可选择下一个日历年的最后一天，临时价格调整的时间跨度最长为1年。

d）选择价格调整生效的国家/地区，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/RxC4K9dCRuKWkgCMU0U3Ng/zh-cn_image_0000002449457953.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8CE273BAAE4AB2BE106260A06A23BE278AA8E05E5CB5C9131EE3B6F1E5D553C)

e）修改"汇率换算基准价格"，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。完成后，点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/J-5vvGk8SLOTguEcP6k7pQ/zh-cn_image_0000002415818964.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBDEDFE49BF308492E03B900647149B0E2A68F23B271F3D7067E93E1EA156A37)

f）查看价格调整冲突，如有问题，您可以返回上一步进行修改；如您确认价格调整冲突无影响，则点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/5106ESasTCO6Klg7K3F4tw/zh-cn_image_0000002449417925.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0F1B566B784E2E2FBE622C704C239EB57382E97FDF746914138E423A5C15567)

g）确认价格调整，完成临时价格调整设置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/1SyFIosiTmC_d706qhS5qw/zh-cn_image_0000002449458017.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E9B10098188EE72D192AB679386A6CEC15FB2358B2CA09A92AB7E504246D760)

## **修改数字商品当前生效价格**

a）在"商品价格"页面，点击右上角"编辑"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/bo2H3HEIRaiA2kbYNbl-Qw/zh-cn_image_0000002415819048.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D0D25022CC4E55E9108EBD9C1511B6E313AEC294F3243482D445EEFBFA5E6CE)

b）修改"汇率换算基准价格"，勾选排序规则，在列表中选择使用汇率刷新价格的国家/地区，点击"刷新"同步更新商品价格。如果您需要对指定国家/地区的商品价格进行调整，还可以手动填写来修改该国家/地区对应的商品的用户支付价格（含税）。
> 说明
>
> * 当进行切换"汇率换算基准价格"选项（含税或不含税）时，如果此商品存在已设置的价格调整计划，修改数字商品当前生效价格将自动清空所有未来的价格调整计划，保存后此商品定价将立即生效。
> * 当华为数字商品服务新增上线国家后，如果开发者未重新确认保存商品价格，新上线国家的价格会受到汇率变动而变动（已上线国家价格不受影响）。只有当您重新确认保存商品价格后，新上线国家的价格才会固定下来，不再受汇率变动影响。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/sBoFG4IQR_K56PAF09Islw/zh-cn_image_0000002415978904.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF608B5378E17A7897375D4BA7DD6C3A4D024D18C9454E4C16C04A385E531F6)

## **查看或编辑国家/地区未来价格调整**

a）商品当前价格页面，选择想要查看的国家/地区，点击"查看"。

b）如需删除已设置的价格调整，可点击"删除"并确认。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/ILrNkr_5SAm_-JlHdi8m_g/zh-cn_image_0000002449458125.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=48BFB802009F826FA07E7A8DE3D26A41BFFAA3C58AF5669BC2B1917059CB5D9F)

c）完成修改后，点击"保存"或"提交审核"。
> 说明
>
> 已通过审核的数字商品，如果仅修改其价格和商品销售范围，则无需重新提交审核，新价格和新的商品销售范围立即生效；如果还修改了其他基本信息或审核信息，则需要再次提交审核，数字商品方可生效。


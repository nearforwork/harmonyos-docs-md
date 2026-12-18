# 自定义转化事件

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/5swktKysTMGnGizHGQ-5-A/zh-cn_image_0000002810524752.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B2019BF23AAA017C8B9BD6D34AF1ABADC2BA66711688C1620C6341648DD8325)
2. 点击右上角"新增"按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/AfxcEzTHQb6WK43Lzq5FWw/zh-cn_image_0000002838484685.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6118156BEB2F54196A627A901AFC34FF5A80085A7A65CD9F5B1391C2E75BEC6)
3. 填写"转化事件名称"、"转化事件编码"、"含义说明"信息，点击"确认"按钮后会生成一条状态是"新建待审核"的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/YBul7fPRSRSXOqKsWLDm3g/zh-cn_image_0000002810364758.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A5358E7BE56FC4B954E4F5766867D5579C9B40363BD7C62EC7D2DC72740D07)

> 说明
>
> * 转化事件编码范围只能为[501, 600]。
>
> * 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧"编辑"按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/eJvTrqAfS0qWXhPos-Ebnw/zh-cn_image_0000002838524655.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=9195894E099FA27FD0C12E29560F06A0EE2D840DF57B8FCB8443DB88DA71B3F4)
2. 进入编辑页面，修改"转化事件名称"、"转化事件编码"、"含义说明"信息后点击"确认"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Tx7iis5VRxGW-wdxSYsKWQ/zh-cn_image_0000002810524754.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C38395C886F7133F03FD0DD1C9D8E40709993479CAD3CD93567BE55998761C9)
3. 修改后的数据状态为"修改待审核"或者"新建待审核"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/OjACgy5MSDu-rTLjLVMUPw/zh-cn_image_0000002838484687.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=4552B426EF4648E5384E31A6B8616BEE8C12A2E6A105880F82C9D1C733D83859)

"修改待审核"状态的自定义转化事件被审核通过后才能生效，如果被驳回，则维持修改之前的转化事件名称和转化事件编码值。
> 说明
>
> * 修改后的转化事件名称或转化事件编码不能与已生效或者审核中的转化事件名称或转化事件编码重复。
>
> * 对驳回状态的自定义转化事件进行编辑修改，修改后的状态为"新建待审核"。

## 删除

点击列表右侧的"删除"按钮，并在弹出框中点击"确认"。

状态为"已驳回"的自定义转化事件可以直接删除。

状态为"生效"的自定义转化事件，点击"确认"后该条自定义转化事件的状态由"生效"变为"删除待审核"。

删除待审核的自定义转化事件需要审核人员审核通过后，才会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/e3fG-U6nRuKI1lyppv1p9w/zh-cn_image_0000002810364760.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=025B6DEACD72D3FF4F919B937C6716ABBE061764C132D8E6830164777CC18B25)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/VZO3jxrgT5y_VO9h0L6FAA/zh-cn_image_0000002838524657.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBF1A4C34EE5DE97210F75D47CB7FD475335D5B6FD70B875D65BBC686CC42DF2)


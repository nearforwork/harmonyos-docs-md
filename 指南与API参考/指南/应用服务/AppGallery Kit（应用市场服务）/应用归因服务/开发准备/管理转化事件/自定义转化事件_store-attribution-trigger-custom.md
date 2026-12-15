# 自定义转化事件

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/HU26hqznTq2mpASdQ6LEkg/zh-cn_image_0000002834465969.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A1F2D174BBCF30262971F26983EFD7386DDB80BDFA14BCBF81CE54233B53799)
2. 点击右上角"新增"按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/goaOJbAtRwCRrqcH6ujFYQ/zh-cn_image_0000002806146218.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EDFFEB3F14FFFD6321D58927AD7B00F1E9AB9345C0172A5FB70FE35AF812E92)
3. 填写"转化事件名称"、"转化事件编码"、"含义说明"信息，点击"确认"按钮后会生成一条状态是"新建待审核"的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/BvwtQUzgSLyTrwnm8E_Rjg/zh-cn_image_0000002834385977.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E494AEAAFAD07A802E27934065FF7E05E9B173FD08F064EBDA51F66B2BADCB3)

> 说明
>
> * 转化事件编码范围只能为[501, 600]。
>
> * 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧"编辑"按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/wc02g8vQSFGPUnmLmRv1_g/zh-cn_image_0000002805986290.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=139CE32CAB6D72BD18587DBAB564CFC64B372B58A2F078E5F72F666AE4587432)
2. 进入编辑页面，修改"转化事件名称"、"转化事件编码"、"含义说明"信息后点击"确认"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/KT3_zMcTQpWQR0tGCMqmMA/zh-cn_image_0000002834465971.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=140A40BC08419B34D4E876A1DDBC6DB3830E77A72F9C63B840A25272C8B31E69)
3. 修改后的数据状态为"修改待审核"或者"新建待审核"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/7jSveDp7SmKCOk4wrlCPaA/zh-cn_image_0000002806146220.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=7052F7242B0BAA60F58D82E3259CF7CA135C499F4411DD97A00C26CA64A1A2AA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/y2cnfCEORbGAwqh7UxUBnA/zh-cn_image_0000002834385979.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5B0960D4D593E2413A527ED3DB6543515AA424C7D68DB799421AA9607C469F2)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/qalEMEgTR02a4ZbiTwsRWg/zh-cn_image_0000002805986292.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB7942F7128E7A59DCC1EADC27E7CB8A4D56C4338B7C09319D2FB2BDBB8B718B)


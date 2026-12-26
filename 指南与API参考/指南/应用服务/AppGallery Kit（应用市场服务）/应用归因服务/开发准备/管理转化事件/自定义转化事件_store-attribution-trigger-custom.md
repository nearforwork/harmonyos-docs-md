# 自定义转化事件

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Qnq9FT1DT2a5-yv0rN-sWA/zh-cn_image_0000002815738854.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=39AE3500F06F05A12AB3FB3941F1314DC0E36EEC32D2E91E96DC56681622B115)
2. 点击右上角"新增"按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/vbTmF9RcRpe9CpDtOkcr-A/zh-cn_image_0000002815578884.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E261E75EF4F1651EBE2F352BD90B6F994100A0568D72F82ED6C7FCC8FA3C613)
3. 填写"转化事件名称"、"转化事件编码"、"含义说明"信息，点击"确认"按钮后会生成一条状态是"新建待审核"的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/DXBMJzm1Rfa2t_WUKAqZRw/zh-cn_image_0000002843858627.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=67A2B43D7A24E44A467E85EB8E7A2EA8B5AB5B4D672CD59ABB2478E4CC99AB47)

> 说明
>
> * 转化事件编码范围只能为[501, 600]。
>
> * 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧"编辑"按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/NjmWG1PJSguvWjPIln3M9Q/zh-cn_image_0000002843778647.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B2BCC32E3571902907BD8DC19B1E54A277867FADE21BB0166F0DFA5937E9933)
2. 进入编辑页面，修改"转化事件名称"、"转化事件编码"、"含义说明"信息后点击"确认"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Fw_mIwD8TCeYbphd5-PhXw/zh-cn_image_0000002815738856.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAD685DECC8B37558475E2BDDAC2CC1B6375C5B4855F7ECF4BBA0E155126F84B)
3. 修改后的数据状态为"修改待审核"或者"新建待审核"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/qd1E8IgNT3WVBl3GN1-peA/zh-cn_image_0000002815578886.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AC4310DA4B1E6FED96A683893202B16AD281256DC46916CC037AE98833C2659)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/uDVgc3QWS8a7BSLRtimcBw/zh-cn_image_0000002843858629.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=368A6DBC3FB566265893A1A75560956E413048C8E56C3AD69B20FC4D004E9524)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/9dprSv-DQ5CwKj30bn66ww/zh-cn_image_0000002843778649.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=11C33AB9F3D1D7891803DE5E087FF08CA1898658C56DC98DFDEDBDAA554F0C06)


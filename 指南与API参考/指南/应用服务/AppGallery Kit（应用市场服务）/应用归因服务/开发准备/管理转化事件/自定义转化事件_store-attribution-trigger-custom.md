# 自定义转化事件

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/fF9T2j8KRHSrUnMkDmlRmA/zh-cn_image_0000002798152528.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9552B8151EAA430040AA5EE5ADE2A13AB202500EF5BEC4165923823E4CACE81)
2. 点击右上角"新增"按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/Ren5e21pTci_2-Fi0JV3WQ/zh-cn_image_0000002797992598.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F1AFECE0520385D5DBD10BE3ECE7C4B5D3059CD02B5564C8068C21096803C11)
3. 填写"转化事件名称"、"转化事件编码"、"含义说明"信息，点击"确认"按钮后会生成一条状态是"新建待审核"的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/nuaBOJvQSuq7ECG93a55Vw/zh-cn_image_0000002826632465.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C65581CC465C7AE839E700B5259F7098B7B05CE8B2343358F896147AE565BA1)

> 说明
>
> * 转化事件编码范围只能为[501, 600]。
>
> * 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧"编辑"按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/54bqQGS3QkeZtqUy0CAghw/zh-cn_image_0000002826512525.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=3330718170CB61B5507C237D3B4D628AC360BA03E19F2CF0D13776AA422C9CE6)
2. 进入编辑页面，修改"转化事件名称"、"转化事件编码"、"含义说明"信息后点击"确认"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/XqnKGcp2SYyww_0jmk-lpg/zh-cn_image_0000002798152530.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B82C7AC0B68239BDB56634975F79560ABFF66F7D1FE439AEE1A5CEF9DFE7CEE)
3. 修改后的数据状态为"修改待审核"或者"新建待审核"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/Yl8rjo6USqal7ZLLpILqDA/zh-cn_image_0000002797992600.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F31C5B0F98C006E0CF7CC8726DC155F4BB0E032C091374837F412920C45D416)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/YJaifAqkRGqMzWe9BEKHqw/zh-cn_image_0000002826632467.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=616BFE2136E5C1AC1411757103E1CD6BA76EC3FC6B112916DA903766813917D0)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/Okfe-qAGSn2kLi4zFi9oQw/zh-cn_image_0000002826512527.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D41C19856214B7EAD5A3F35099C913B7C8BBDFAD013738312E269E60FEFFB8E)


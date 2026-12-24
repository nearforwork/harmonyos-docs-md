# 制作标签

## 获取NFC标签数据

1. 在标签服务的"HarmonyOS标签"列表中，对已生效的碰一碰标签点击"查看"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/Jd0XBjovTISY4igdrs1BZQ/zh-cn_image_0000002719089056.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=28571DFE5AD3A4287C6A884557CF99FCE7ED00B155A20480A787BB01C82DCBB4)

2. 进入"标签详情"页面，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/PbeudAmdSv6-0biR2Epr2A/zh-cn_image_0000002718929136.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FB55EFD8ED546A7FF515487D9A372B52402B2CA4863FEE812A4476F23AB067F)，获取NFC标签数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/4nXAF9sTTZaqSl3zJzK72A/zh-cn_image_0000002748528959.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=505815D57EE2D104EAB70E642C2EE373AE103E72BCF98E1BB6E0B49B3B92CAB6)

## 烧录NFC标签

为确保烧录质量，建议NFC芯片存储≥500字节，如NTAG215、NTAG216标签。

1. 申请获取标签烧录工具。 发送申请邮件至agconnect@huawei.com获取。

   * 邮件主题：【碰一碰标签烧录工具申请】
   * 邮件内容：
     * Developer ID：
     * APP ID：
     * 开发者名称：
     * 应用/元服务名称：
     * 使用场景简述：

     > 说明
     >
     > Developer ID和APP ID的获取方法请参见[查看应用信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-view-app-info-0000002282674569)。
2. 安装烧录工具。 准备一台Android手机，安装烧录工具。

3. 烧录NFC标签数据。
   1. 打开烧录工具，在对应位置填入内容。
      * 标签内容：填入NFC标签数据。
      * 自定义Uri、额外包名：若需兼容其他自定义软件包，可配置自定义Uri及额外包名。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/KnHBBp6qT3aR4fvvAdFB5A/zh-cn_image_0000002748528961.png?HW-CC-KV=V1&HW-CC-Date=20261224T071831Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB994733018E62AD24F91B092DAB2C1F1E7ACF5EA6087C38627A482E03C3D840)
   2. 将标签物料贴近手机NFC感应区域，点击"写入标签"，等待提示"已成功写入标签"即可使用HarmonyOS 5设备验证碰一碰体验。


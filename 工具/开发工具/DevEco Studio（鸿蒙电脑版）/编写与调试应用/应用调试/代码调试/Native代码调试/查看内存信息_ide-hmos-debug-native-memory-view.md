# 查看内存信息

在native调试窗口中，点击**内存**，打开内存查看窗口。

## 查看指定地址内存

在内存视图中，填写地址、数量、进制，点击地址旁的搜索按钮，或者按回车键，查看对应地址处的内存。

返回的数据显示在下面的数据表中，第一列显示地址，0-F每个方框显示一个字节内存数据的十六进制形式，一行显示16个字节的内存数据，最后一列显示每一个字节对应的ASCII值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/yS4rfy9tTdqPlZTXJLSLIg/zh-cn_image_0000002791841304.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=669B986691150C62CD77E13ED923F71222884E4E3FC3047229987832A1CECB3D)

支持内存值以十六进制、十进制、二进制展示，下拉框选择**Hexadecimal、Decimal或Binary** ，默认为**Hexadecimal**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/g8EK_IxnTEekRm3ZgyCObw/zh-cn_image_0000002792001276.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED87088406051920BE0F86BC56092EF9F30043F93F73011CD7FC08ADCCA86219)

## 内存修改

可以在内存格上双击，输入想要修改的内存来修改对应地址处的内存值。十六进制可以输入1-2位，十进制可以输入1-3位，二进制可以输入1-8位，输入的值转换为十进制数值范围为0-255（一个字节8位）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/I3BL-5MTTXK2k7p4MVYjoQ/zh-cn_image_0000002820721247.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5F8719D5389E9E996A3AA563EA2B2746D95F56DCDAB103BC700E5AA20A10025)

修改完之后，ASCII码也会同步刷新。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/TziCnpnZTUaDgqhQxl4ILw/zh-cn_image_0000002820681239.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=45281ABED6B9089286FC13827A804EAB614CA5455A83D19C83643F8E0BB68C68)


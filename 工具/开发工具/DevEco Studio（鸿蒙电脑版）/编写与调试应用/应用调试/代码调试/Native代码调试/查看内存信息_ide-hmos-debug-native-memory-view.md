# 查看内存信息

在native调试窗口中，点击**内存**，打开内存查看窗口。

## 查看指定地址内存

在内存视图中，填写地址、数量、进制，点击地址旁的搜索按钮，或者按回车键，查看对应地址处的内存。

返回的数据显示在下面的数据表中，第一列显示地址，0-F每个方框显示一个字节内存数据的十六进制形式，一行显示16个字节的内存数据，最后一列显示每一个字节对应的ASCII值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/Ok20LM39TGugwmfsX5WciQ/zh-cn_image_0000002827031161.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AE6929632E934A020D0DB991D1406245C48FE3A5D99DD13E9E9BCCDD4888A38)

支持内存值以十六进制、十进制、二进制展示，下拉框选择**Hexadecimal、Decimal或Binary** ，默认为**Hexadecimal**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/-45HbC5gQpS59RMbk6pnbQ/zh-cn_image_0000002827031165.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1A1FAE1AB8FBDB24B9228EDEEC8287230DD10BE217579DF7695C55F9A61CB6E)

## 内存修改

可以在内存格上双击，输入想要修改的内存来修改对应地址处的内存值。十六进制可以输入1-2位，十进制可以输入1-3位，二进制可以输入1-8位，输入的值转换为十进制数值范围为0-255（一个字节8位）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/cezzZy_1T2GIgXqseYOwjQ/zh-cn_image_0000002827191117.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=592481AABF0909D53D91DCBF9D166857DBC39E7FCD0309AD5FD91FC77AAFB1F5)

修改完之后，ASCII码也会同步刷新。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Su6EkuDzQc6OpZqTi26uXQ/zh-cn_image_0000002798591276.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7086394DF73CA36983C6CB6A57D2635299FF28CF95373C6C3D2A842C60051FF)


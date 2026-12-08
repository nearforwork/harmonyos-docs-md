# 查看内存信息

在native调试窗口中，点击**内存**，打开内存查看窗口。

## 查看指定地址内存

在内存视图中，填写地址、数量、进制，点击地址旁的搜索按钮，或者按回车键，查看对应地址处的内存。

返回的数据显示在下面的数据表中，第一列显示地址，0-F每个方框显示一个字节内存数据的十六进制形式，一行显示16个字节的内存数据，最后一列显示每一个字节对应的ASCII值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/ZRmQOZ9XSPWGxxDy96xB4Q/zh-cn_image_0000002827031161.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=50916002ACA98CDEE384B7F102440E72B500C0346B4336690FEAB24B94042049)

支持内存值以十六进制、十进制、二进制展示，下拉框选择**Hexadecimal、Decimal或Binary** ，默认为**Hexadecimal**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/YmDmSZRlSuKjrY3WsYhTpA/zh-cn_image_0000002827031165.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=F00917AA96EE1E8301FB0F58FEE48E7A7A5CE65F634BCF337F62776AB59BC736)

## 内存修改

可以在内存格上双击，输入想要修改的内存来修改对应地址处的内存值。十六进制可以输入1-2位，十进制可以输入1-3位，二进制可以输入1-8位，输入的值转换为十进制数值范围为0-255（一个字节8位）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/v6iLhZdGTDGoRIOiv1xy0Q/zh-cn_image_0000002827191117.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6EAF23C4F03351CF93D572E1889C4C6CDA95ABC28BAB2FDEEC05AC01D0F28A0)

修改完之后，ASCII码也会同步刷新。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/JpXc-e8ISu2YTBLWY6xIIA/zh-cn_image_0000002798591276.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=563B3C4ED83B89FA511B999BBBCA7C82FC73B7342C0B1EBE84F144BFADD68CC8)


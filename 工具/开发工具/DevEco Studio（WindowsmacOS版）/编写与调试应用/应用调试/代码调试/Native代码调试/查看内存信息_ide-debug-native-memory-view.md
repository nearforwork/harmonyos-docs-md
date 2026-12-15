# 查看内存信息

在 native 调试窗口中，点击"Layout Settings"，勾选 Memory View ，打开内存查看窗口。

## 查看指定地址内存

在内存视图中，填写地址，点击"View"按钮，查看对应地址处的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/-gP213boQQSX__OEu-jX2w/zh-cn_image_0000002821743437.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF7558183DB9879C65A7454B738A7F27FC81304B997A2F6524E04D035536728B)

点击"Settings"按钮，设置进制、偏移量和展示的内存字节数量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/ENi1NUe3RFKW-UiJ-TkQpA/zh-cn_image_0000002793023500.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8E9B18E6943644668A1EBAF9B7575B030B06F0960527C7DA38012CA364658F9)

## 内存转换

通过点击某一个内存格子，右侧会自动将内存内容转换成各种类型的值。您也可以按住并拖动，从而选中多个内存格，以显示这部分内存的 ASCII 码转换结果。

## 查看变量内存

在"Variables"变量列表中的某一个变量处右键，在弹出菜单中选择"Inspect Memory"，自动跳转到内存视图展示变量存储地址处的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/CeYpKYryTkaNjzRDFlo5CQ/zh-cn_image_0000002792863528.png?HW-CC-KV=V1&HW-CC-Date=20261215T023604Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B3F1770076363C6DEC1E06595AB9A9FFF0DD92F235C5C8C75E95ECF7A4671B7)

## 内存修改

您可以在内存格上双击，键入要修改的值来修改对应地址处的内存值；您也可以在右侧的数据转换结果框中输入数据，从而修改该数据对应类型的长度的内存值。


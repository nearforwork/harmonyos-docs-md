# 剪贴板粘贴框遮挡智能填充选择框

**现象描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Gyb_ixkuTkeqrJuL9PVgrA/zh-cn_image_0000002810365160.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCFEE08E9496F7D72653910A8C4A597893C0B809AC987551E0464A88E067CDB7)

**解决措施**

在代码文件中设置.selectionMenuHidden(true)，使剪贴板粘贴框隐藏。

```TypeScript
Row() {
  Text('姓名：').textAlign(TextAlign.End).width('25%')
  TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
}
```


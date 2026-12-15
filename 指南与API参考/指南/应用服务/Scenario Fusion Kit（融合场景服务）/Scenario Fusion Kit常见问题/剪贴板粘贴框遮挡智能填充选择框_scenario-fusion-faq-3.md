# 剪贴板粘贴框遮挡智能填充选择框

**现象描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/K90KgggJQ4mFFK1mbo0PMg/zh-cn_image_0000002834386381.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9704B55C6BD69E64CE933D585D02AF22BC50A3920723A893D517C1167936BBB)

**解决措施**

在代码文件中设置.selectionMenuHidden(true)，使剪贴板粘贴框隐藏。

```TypeScript
Row() {
  Text('姓名：').textAlign(TextAlign.End).width('25%')
  TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
}
```


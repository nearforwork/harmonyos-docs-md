# 点击桌面图标跳转到设置界面

## 问题现象

点击桌面应用图标，软件打不开，默认跳转到该应用的应用详情页。

## 定位过程

检查模块中module.json5文件中是否配置skills标签，标签下的entities是否配置或配置内容是否包括"entity.system.home"，并且actions是否配置或配置内容是否包括"ohos.want.action.home"。

## 分析结论

skills标签下的entities未配置或配置内容不包括"entity.system.home"，并且actions未配置或配置内容不包括"ohos.want.action.home"导致。

## 修改建议

在模块中module.json5中skills标签配置如下内容：将entities属性配置为"entity.system.home"，并将actions属性配置为"ohos.want.action.home"。


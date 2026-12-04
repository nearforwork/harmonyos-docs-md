# 如何解决打包时提示删除自定义字体无权限问题

## 问题现象

首次执行build或者先clean后build操作时可正常打包，但连续执行build操作时会出现自定义ttf字体文件因权限不足导致删除失败的问题。

报错信息如下：

```screen
Tools execution failed.
Error: remove file 'E:\harmony_example\calendar-harmony\entry\build\default\intermediates\res\default\resources\rawfile\font\avenir_regular.ttf' failed, reason: Permission denied
Detail: Please check the message from tools.
```

在其他电脑上进行build操作可以成功打包，并不会出现上述报错。

## 背景知识

自定义字体业务流程如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/Ajuw477mQ8SZFI6n1Tb1MA/zh-cn_image_0000002628569180.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B93DA07FFE1EADD23A10DB68427CF3A1634EF02DAE2468F934689298296C9997 "点击放大")

## 问题定位

查看font文件下名为avenir_regular的ttf文件，发现该ttf文件属性为【只读】权限，将该文件添加【读写】权限后，再次进行build构建时，编译通过。

ttf属性截图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/DOjvoIRdTrqlqkvd7TFtbQ/zh-cn_image_0000002658928505.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=689B9B33D76DB91F58608268C364254C509B1C4FCFA18E664C17F6E22A946A69)

## 分析结论

出现删除自定义字体无权限问题的原因为ttf文件属性为只读权限，无法进行删除操作导致报错。

## 修改建议

经检查发现ttf文件属性为只读权限，进行再次build打包时因没有操作权限无法进行删除操作，将只读权限修改为读写权限即可。


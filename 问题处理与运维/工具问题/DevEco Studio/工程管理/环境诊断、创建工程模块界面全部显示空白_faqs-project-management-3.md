# 环境诊断、创建工程/模块界面全部显示空白

**问题现象**

打开环境诊断界面，选择工程或模块模板时，界面显示为空；工程预览界面同样为空。

**原因分析**

这些页面都是使用JCEF绘制的，JCEF无法正常启动会导致这种问题。

**可能原因一**

JCEF窗口组件的GPU兼容性有问题。

**解决措施**

关闭JCEF的GPU渲染。

解决JCEF窗口组件的GPU兼容性问题，点击右上角的放大镜图标。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/IPjNu1jNTRa0RLwwOKroWQ/zh-cn_image_0000002624638324.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E28C6ECA0BAF7CED9C7474922A9432D050CF2985D3BE25DFA85A4E997B85EB2)

输入registry，点击下面的Registry...选项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/xb0rBwM1SQySs3hjjViUOg/zh-cn_image_0000002654837731.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=9635DE04D43DDEA5667D74A614601B882F1107900CF25EA5DA2B6BE3A3217E84)

搜索gpu，找到ide.browser.jcef.gpu.disable，然后勾选这一项，最后重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/A4d2YxfzSoiDrhXQTyOShg/zh-cn_image_0000002624478418.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DC152F5401EBE1D9064CA760CA997EB07CCD6A2AAC6B85CFD8602ECC0B10E0E)

**可能原因二**

IntelliJ底座问题，没有权限启动JCEF。

**解决措施**

可能是DevEco Studio权限不足导致，找到DevEco Studio的启动图标，选中图标，然后右键 > 属性 > 兼容性 > 以管理员身份运行此程序 > 确定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/zegrc4eFRca7rFiXmum8Qg/zh-cn_image_0000002654797785.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=D054675DA180898BD93E371B6819F94E5CD5E37D96B8E732EAC88E47C73AF448)

**可能原因三**

JCEF文件缺失，可能被杀毒软件误删除。

**解决措施**

检查JCEF文件是否缺失。

JCEF文件缺失，可能被杀毒软件误删除，导致JCEF进程无法拉起，查看这两个文件是否还存在，如果不存在，则需要重新安装DevEco Studio。

${DevEco Studio安装目录}/jbr/bin/server/jvm.dll

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/10Fd3AUaRVaEse1Sk8q5fQ/zh-cn_image_0000002624638326.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=45D4727213ADFCE423F0D0B9624B85DC9585E5FE46BC46796EA2831FDA8EFBB1)

${DevEco Studio安装目录}/jbr/bin/chrome_elf.dll

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/eOFx0zQxR4eRgSD5nnfc2A/zh-cn_image_0000002654837733.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=B478900A15EACC3AE29CEF7DE223242E109A8B9104E09E5FFB90586CBEBB2B0A "点击放大")

**可能原因四**

JCEF沙箱环境与当前电脑环境冲突。

**解决措施**

JCEF沙箱环境与当前电脑环境冲突，导致JCEF无法正常工作。

点击右上角的放大镜图标。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/zhP3n-o7Qse9yhEwRZ9D7A/zh-cn_image_0000002624478422.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F86306BB07A811A670C770FA2DA2C358EABA34B2EF202AA57168F47C03A90E1)

输入registry，点击下面的Registry...选项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/lWNghupjSxmjBLwebwgLmA/zh-cn_image_0000002654797789.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=E045F80FC28375D4EB321847C35D66263965E27CC122BB4943D57A6BEB95B811)

搜索sandbox，找到ide.browser.jcef.sandbox.enable，取消勾选这一项，最后重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/1FylIHUlRcyNH1EaxGzkaQ/zh-cn_image_0000002624638330.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E8E957FDB4F7D08CE30E7CCE38DB9E733E8745EBACC7B8B097C6D720E65B830)


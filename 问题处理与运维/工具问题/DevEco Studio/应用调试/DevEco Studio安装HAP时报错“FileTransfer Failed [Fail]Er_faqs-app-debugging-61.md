# DevEco Studio安装HAP时报错"FileTransfer Failed: [Fail]Error opening file: operation not permitted"

**问题现象**

DevEco Studio安装HAP时报错"FileTransfer Failed: [Fail]Error opening file: operation not permitted"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/bUZCye27RtOW0HdKP6cY1Q/zh-cn_image_0000002654838121.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CC2433E1F1D41755FB5B244444D0F8C36BA2DB124E30E676C7699CA7788810F)

**解决措施**

出现该问题的原因是安装包HAP所在路径没有权限。

1、Windows系统建议将工程移出C盘，然后重新运行。

2、MAC系统为DevEco Studio获取完全磁盘访问权，请进入**"系统设置">"隐私与安全性">"完全磁盘访问权限"**，在列表中勾选DevEco Studio软件并重启。


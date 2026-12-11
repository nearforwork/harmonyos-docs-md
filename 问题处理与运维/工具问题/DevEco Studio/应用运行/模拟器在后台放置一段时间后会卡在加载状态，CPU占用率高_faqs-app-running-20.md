# 模拟器在后台放置一段时间后会卡在加载状态，CPU占用率高

**问题描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/t-WzczEtQhCu-t-hP8ZYXA/zh-cn_image_0000002654798119.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=036DC5A425352645F9D498B6592F20D24260477F62B5AAB076F9D02686935D65)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/j6Tbho0fQgqu2jFqU3xJDw/zh-cn_image_0000002624638666.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBB90924D17BE1DB32C3FA2590552FBC5E24F7B2D71FC1269C089F22F5774395)

打开活动检测器，发现模拟器的CPU占用率为80%。

**解决措施**

1.打开模拟器设备管理页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/9Akcon-7TQOTiTlDofTFCw/zh-cn_image_0000002654838069.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F16BEB5B572AAE078AD88F4E670B1941D17C4858C5899987725C8704681F3822)

2.选择"新建模拟器"弹窗。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/TGIjDc65SIen7f42QxfVFA/zh-cn_image_0000002624478756.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=09C8A976E17698E422A0C9C159AB90AAC14079CFD9DF03F17FD97C318F4679F5)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/2H7ccmwQTNuvYjiCX7p4PQ/zh-cn_image_0000002654798121.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EB13B3FBCC331EA58971BA7354E36563480339DB0C1E126B33E3221226C2690)

3.复制路径并用文件夹打开system-image\HarmonyOS-NEXT-DB1\phone_x86。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/3AiSNp-_SXq1OIHmU5vehA/zh-cn_image_0000002624638668.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1E26BDF67364C6242F959222DAFAAE3CABB0609004D8D7EA010AE52DC569352)

4.打开features.ini文件，将bootanimation.feature.key的值改为true，保存后重启模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/di7vuAhSR0yzkKep4KIBkQ/zh-cn_image_0000002654838073.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=B76F725EDCB1BA9DC68E7DFD8FCFC583FD5C99EE742F521882118FDB0FBB406D)


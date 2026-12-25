# 模拟器在后台放置一段时间后会卡在加载状态，CPU占用率高

**问题描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/t-WzczEtQhCu-t-hP8ZYXA/zh-cn_image_0000002654798119.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=70698B49A80564A84ED969A5900F7D55528407069F5C0F53BFA279A30F3A96E0)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/j6Tbho0fQgqu2jFqU3xJDw/zh-cn_image_0000002624638666.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=954C012D7850D779834D3C7C13F26C11A86F278F8FA7F2AE5C55FD2EF22AE148)

打开活动检测器，发现模拟器的CPU占用率为80%。

**解决措施**

1.打开模拟器设备管理页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/9Akcon-7TQOTiTlDofTFCw/zh-cn_image_0000002654838069.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=03B5F2A65CA24F8FB4CC8E6CDFD6245D0CCCA46956309A064028989A00DD968D)

2.选择"新建模拟器"弹窗。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/TGIjDc65SIen7f42QxfVFA/zh-cn_image_0000002624478756.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4D945289642572224D25D6941C3D4E0478CD041ECD5FA76D7F71AF2DFC73691)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/2H7ccmwQTNuvYjiCX7p4PQ/zh-cn_image_0000002654798121.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A6E63DFF5C3B9983F6DCFB005F2639D65B575622E2138A3C0A5ABE7AE0C118B)

3.复制路径并用文件夹打开system-image\HarmonyOS-NEXT-DB1\phone_x86。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/3AiSNp-_SXq1OIHmU5vehA/zh-cn_image_0000002624638668.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=F571B2421E459AA81417ECA3FB84137572EAAA283413306E34891C8B233B6A10)

4.打开features.ini文件，将bootanimation.feature.key的值改为true，保存后重启模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/di7vuAhSR0yzkKep4KIBkQ/zh-cn_image_0000002654838073.png?HW-CC-KV=V1&HW-CC-Date=20261225T062447Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BFB77F93C57851F487A3A3F7FF3D554055E959DDABE5752F93EAFA5C439E9D9)


# 模拟器在后台放置一段时间后会卡在加载状态，CPU占用率高

**问题描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/t-WzczEtQhCu-t-hP8ZYXA/zh-cn_image_0000002654798119.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4AA2BAC1A38B2351E97980B6CCC43C0EB591AAF019A6323A940BA08AC2B2245)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/j6Tbho0fQgqu2jFqU3xJDw/zh-cn_image_0000002624638666.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=E26CB629BD8F0D57528BB0344851D4C5A834058E125BB1EE55766E246C4A11F4)

打开活动检测器，发现模拟器的CPU占用率为80%。

**解决措施**

1.打开模拟器设备管理页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/9Akcon-7TQOTiTlDofTFCw/zh-cn_image_0000002654838069.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=B947D66FE61A49682033322182F5442302471499962D8B0978996803E56568A5)

2.选择"新建模拟器"弹窗。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/TGIjDc65SIen7f42QxfVFA/zh-cn_image_0000002624478756.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=85941FD3DDDAA25554D83CBF5FC2104FDB2B5FB45BF1BE1AD40B975255E96947)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/2H7ccmwQTNuvYjiCX7p4PQ/zh-cn_image_0000002654798121.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B889F2D6C2FA37D9512BCE12DE223BBD6C89CC193462DDCF6D94CD434188A37)

3.复制路径并用文件夹打开system-image\HarmonyOS-NEXT-DB1\phone_x86。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/3AiSNp-_SXq1OIHmU5vehA/zh-cn_image_0000002624638668.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F6AFFA41A3E53367F57B4CFAD727BA842F749A194CF1CF469575671B5CC9BBE)

4.打开features.ini文件，将bootanimation.feature.key的值改为true，保存后重启模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/di7vuAhSR0yzkKep4KIBkQ/zh-cn_image_0000002654838073.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A2EEC3E0DC6AF00335476976F2AC86CE4FC547E70A03330382DF31714A14CCD)


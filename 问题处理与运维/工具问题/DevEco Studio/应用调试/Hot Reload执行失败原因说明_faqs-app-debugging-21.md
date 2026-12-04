# Hot Reload执行失败原因说明

**问题现象**

热重载执行结果失败，控制台打印蓝色重启链接："Reloaded 1 files failed. Please reinstall and restart."

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/Kke89riVSzWnXRo9QZWp_A/zh-cn_image_0000002624638702.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FE3B457C42C40988D67977A3AF58EA8A0E74821CF6127A88A40A0FEC6BAB96B "点击放大")

**解决措施**

热重载的最后一步是将补丁包安装到设备并执行quickfix命令。如果quickfix命令执行失败，热重载也会失败。

导致补丁包安装失败的原因可检查以下几个方面：

* 检查工程签名是否正确，热重载需要使用debug签名（不支持release签名），否则热重载将无法执行。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/1-0a4GGKSeaYeksYQcM_dw/zh-cn_image_0000002654838115.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF3F07CD34FA0D04414301DEC0085C6F9D1FFDD352B1BA134E25A26D969F5C7C "点击放大")

* 检查工程的Build Mode，热重载不支持release模式，支持debug和<None>。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/kowYyXkTSAuaLZD86AUj2Q/zh-cn_image_0000002624478796.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ED4F67C1085008B52D95406191D089FAAC6DA2ED996D2DD642EAA9791DC53A0)


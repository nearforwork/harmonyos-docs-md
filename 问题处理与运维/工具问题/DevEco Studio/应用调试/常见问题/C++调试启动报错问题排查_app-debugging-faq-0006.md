# C++调试启动报错问题排查

**Q：启动C++调试时出现错误，提示"Failed to connect to unix-abstract-connect://*********.sock: Connection shut down by remote side while waiting for reply to initial handshake packet"。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/bm17iQ-ERzSJ5DUg6e2Wfg/zh-cn_image_0000002766071482.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA88941DA33E1B74A1EE53ECFB756A6BA00B7687DF1C994A32DEEDB1E37A06F0)

**A** ：解决措施如下：

1. 如果设备镜像与DevEco Studio版本不匹配，请尝试更换设备镜像版本以解决问题。
2. 签名使用了release证书，请更换为debug证书。
3. 到设备路径 /data/local/tmp/ 下，删除debugserver文件夹，并重启设备。
4. MacOS下 /etc/hosts文件被修改，在/etc/hosts文件后添加如下内容：

   ```text
   127.0.0.1 localhost
   255.255.255.255 broadcasthost
   ::1 localhost
   ```

   重启电脑使修改生效。

**Q：启动C++调试时出现错误，提示"com.huawei.bitfun.utils.DapRuntimeException: server already exited"。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/pxJZtdAZSmaRqjS7BZuFkQ/zh-cn_image_0000002795310523.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5C05FD37903011D6A62D76423FCB66535BC0D454B0A01F89E63EF7D1A9C4019)

**A**：使用的sdk与DevEco Studio内置的sdk版本差异过大，请更新sdk或使用DevEco Studio内置的sdk进行调试。


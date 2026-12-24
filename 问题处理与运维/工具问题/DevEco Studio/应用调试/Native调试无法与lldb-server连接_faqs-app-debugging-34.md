# Native调试无法与lldb-server连接

**问题现象：**Native调试长时间没有启动，最后DevEco Studio超时报错"Attach request timeout after 600000 milliseconds"或Native调试启动后报错"Failed to connect port"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/mvwJoZARSpONk5kpK_zZ4A/zh-cn_image_0000002654838119.jpg?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=58DEC8036152883814AB0127BCFFA8AAD2764C8851189E2E4BC8DEAA384448C6)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/CJ4dcJYYSJ6jP5V7UlEtuA/zh-cn_image_0000002624478800.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2202A3FABD58406657F0E74BD08CC28A9B3B8B9C29089AB364E3C371606C15B)

**可能原因：**

linux或MacOS 下 /etc/hosts文件被修改。

**解决措施：**

1. 在/etc/hosts文件后添加如下内容：

   ```text
   127.0.0.1 localhost
   255.255.255.255 broadcasthost
   ::1 localhost
   ```

2. 重启电脑使修改生效。


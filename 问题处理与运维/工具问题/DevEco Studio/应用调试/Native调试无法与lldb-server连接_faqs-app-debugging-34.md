# Native调试无法与lldb-server连接

**问题现象：**Native调试长时间没有启动，最后DevEco Studio超时报错"Attach request timeout after 600000 milliseconds"或Native调试启动后报错"Failed to connect port"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/mvwJoZARSpONk5kpK_zZ4A/zh-cn_image_0000002654838119.jpg?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D67D6B443EA6EBC3594426B0D38AB563B39A42ECF9A4FEE057E0D97D9CFD71E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/CJ4dcJYYSJ6jP5V7UlEtuA/zh-cn_image_0000002624478800.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=A38F3D67D44FEDD12119220E603F9F96C63F91F106D8C1BAA31B29D46C89FB6E)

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


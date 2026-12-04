# 设备管理点击"新建模拟器"按钮无响应

**问题现象**

点击New Emulator按钮无响应。

**解决措施**

1. 打开本地计算机的设置，查找"**可选功能** "，然后选择"**添加可选功能**"。
2. 搜索wmic，然后点击安装。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/2PlaYocFRQ2E0XHEj_uaTA/zh-cn_image_0000002654798127.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=577FDB7FAC90853A343C6F7DD0E69B9247994A2E48C3F0303529B2F77F2F9731 "点击放大")

3. 配置系统环境变量，以Win10为例，点击**此电脑 > 属性 > 高级系统设置 > 高级 > 环境变量**，在系统Path变量中添加%SystemRoot%\\System32\\Wbem。


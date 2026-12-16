# HDC调试端口占用问题排查

**Q：在设备中运行HAP时，提示"Hdc server port XXXX已被使用。请配置环境变量'OHOS_HDC_SERVER_PORT'并重启DevEco Studio。"**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/zI5ZJamDTHGfPFeECKyD9Q/zh-cn_image_0000002802394017.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CC2A6386E88C3CE703D626730ED6F9B16B73B18AD4E22498B64EE69BCEEE577)

**A**：HDC的默认端口8710导致服务无法启动。解决方法如下：

方式一：结束掉占用该端口的应用。

1. 运行CMD命令行工具，输入"netstat -ano | findstr *端口号* "，查询占用端口号的进程PID。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/qjqmQQJVR_GT8uLBNrRP6Q/zh-cn_image_0000002802394019.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFF74220F2CCBC32C05626B4E2CAAADAFA2B048CAAE5D5F6B6CF3BC27ED18CF4 "点击放大")
2. 打开任务管理器，选择详细信息页，查看PID对应的应用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/8AJAbyvfTfyhhWPzW8JPIg/zh-cn_image_0000002773154174.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=D334423C2E1FD4A2AC96D1A7AE737D3134CF4193E76972267C9E53E99FE09E85 "点击放大")

3. 结束掉对应应用后，重启DevEco Studio。

方式二：为HDC端口号设置其他的环境变量。

* Windows环境变量设置方法： 在**此电脑 > 属性 > 高级系统设置 > 高级 > 环境变量**中，添加变量名OHOS_HDC_SERVER_PORT，变量值设置为任意未占用的端口，例如7035。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/s_XjcosWQkSll3FnY_GXiQ/zh-cn_image_0000002802353941.png?HW-CC-KV=V1&HW-CC-Date=20261216T093752Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DD6BE360CBF06C59018B71E972A466D8E503E6819352B04D4A003A47855D730)

  环境变量配置完成后，关闭并重启DevEco Studio。
* macOS环境变量设置方法：
  1. 打开终端，执行以下命令，根据输出结果执行不同命令。

     ```shell
     echo $SHELL
     ```

     如果输出结果为/bin/bash，则执行以下命令以打开.bash_profile文件。

     ```shell
     vi ~/.bash_profile
     ```

     如果输出结果为/bin/zsh，则执行以下命令以打开.zshrc文件。

     ```shell
     vi ~/.zshrc
     ```

  2. 按字母"i"，进入**Insert**模式。
  3. 输入以下内容，添加OHOS_HDC_SERVER_PORT端口信息。

     ```shell
     OHOS_HDC_SERVER_PORT=7035
     launchctl setenv OHOS_HDC_SERVER_PORT $OHOS_HDC_SERVER_PORT
     export OHOS_HDC_SERVER_PORT
     ```

  4. 编辑完成后，单击**Esc** 键退出编辑模式，然后输入":wq"并单击**Enter**键保存。
  5. 执行以下命令，使环境变量生效。 如果步骤1打开的是.bash_profile文件，请执行如下命令：

     ```shell
     source ~/.bash_profile
     ```

     如果步骤1打开的是.zshrc文件，请执行如下命令：

     ```shell
     source ~/.zshrc
     ```

  6. 环境变量配置完成后，关闭并重启DevEco Studio。

方式三：如果查询端口未被占用，检查端口是否被防火墙拦截。如果被拦截，放行端口，然后重启DevEco Studio重新尝试。


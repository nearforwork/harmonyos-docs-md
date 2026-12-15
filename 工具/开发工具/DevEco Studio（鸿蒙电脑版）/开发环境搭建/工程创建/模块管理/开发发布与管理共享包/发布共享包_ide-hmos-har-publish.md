# 发布共享包

## 发布HAR共享包

发布打包的HAR，可供其他开发者安装和引用。接下来将介绍如何发布HAR共享包。
> 说明
>
> OpenHarmony三方库中心仓仅支持HAR共享包发布，不支持HSP共享包发布。

1. 在库模块中（与src文件夹同一级目录下），添加如下文件：
   * 新建README.md文件：在README.md文件中必须包含包的介绍和引用方式，还可以根据包的内容添加更详细介绍。
   * 新建CHANGELOG.md文件：填写HAR的版本更新记录。
   * 添加LICENSE文件：LICENSE许可文件。
2. 重新[编译库模块](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-har#section7892044183814)，生成*.har文件。
3. 利用工具ssh-keygen生成公、私钥，可执行以下命令：

   ```screen
   ssh-keygen -m PEM -t RSA -b 4096 -f ~/.ssh_ohpm/mykey 
   ```

   > 说明
   > 1. ~/.ssh_ohpm/mykey 为私钥文件 mykey 的文件路径，按照实际情况指定。指定的私钥存储目录必须存在。
   > 2. 追加了.pub后缀的相应公钥文件会存放在和私钥相同的目录下。
   > 3. OHPM包管理器只支持加密密钥认证，请在生成公私钥时输入密码。
4. 登录[OpenHarmony三方库中心仓](https://ohpm.openharmony.cn/#/cn/home)官网，单击主页右上角的**个人中心，** 新增OHPM公钥，将公钥文件（mykey.pub）的内容粘贴到公钥输入框中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/SIZIr47vRISnj2QBDUVnsQ/zh-cn_image_0000002798751072.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC153DB7FF971A5712CA041CA8954995CAB1AEE488B55E79229FBFC51EBBFDF2 "单击放大")
5. 打开命令行工具，将对应私钥文件路径配置到 .ohpmrc 文件中 key_path 字段上，可执行以下命令进行配置：

   ```screen
   ohpm config set key_path  ~/.ssh_ohpm/mykey
   ```

6. 登录[OpenHarmony三方库中心仓](https://ohpm.openharmony.cn)官网，单击主页右上角的**个人中心** ，复制发布码，获取发布码并配置到 .ohpmrc 文件中，可执行如下命令：

   ```screen
   ohpm config set publish_id your_publish_id
   ```

7. 执行如下命令发布HAR，<HAR路径>需指定为.har文件的具体路径。

   ```screen
   ohpm publish <HAR路径>  
   ```

## 发布HSP共享包

如需在应用内共享HSP，需编译生成*.tgz包后，将HSP共享包上传至私仓。

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/PeEtVWutSM2zVZ6-Ml8Iig/zh-cn_image_0000002827031043.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AEC49BF46D3FF018DEC4BA5213404AEC406762E8F057AC87B340CDE1547D3B8)图标，在下拉菜单中选择**Product配置** ，将**构建** **模式** 切换成**release** 模式。更多请参考[指定构建模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-compilation-options-customizing-guide#section192461528194916)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/strcFQWNSaqj0BPZ-LH2BQ/zh-cn_image_0000002827190999.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=87E8E8AF53651E6A070E387EA09BA566888BCC87728F3980F6CD8E02E56D6B05 "单击放大")
2. 选中HSP模块的根目录，鼠标右键点击**构建模块** ，启动构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/ADTGFXoqQ36qkJCFmiQ05A/zh-cn_image_0000002798591156.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C7317FDD0BF70367F8E5A259AF5488FC86ED95B5E9930CE34763435B8B8FF3)

   构建完成后，build目录下生成HSP包产物，其中.tgz用来上传至私仓。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/PC2pceowRj25SJG2fW_K_Q/zh-cn_image_0000002827031047.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=63EB25C5AB8FF56C3158ABCCE4E84D7036E0527F276DAB2027B571C801BC49D8 "单击放大")
3. 将HSP共享包上传至私仓，具体参考[将三方库发布到 ohpm-repo](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-ohpm-repo-quickstart#section1710514092415)。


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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/mrCG3s-3QDG6kjlEG7rmtg/zh-cn_image_0000002798751072.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF19B8CABD0F7D8787986F98480FC7221A65D73414EC2420C09A6AC38A6FC97A "单击放大")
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

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/4g3-t25aQYqe9uYWX1cOAw/zh-cn_image_0000002827031043.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0F70AE6C3C86C12314D92EA5AC41CA01ADC931F0500D99A00462D89C1985BF4)图标，在下拉菜单中选择**Product配置** ，将**构建** **模式** 切换成**release** 模式。更多请参考[指定构建模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-compilation-options-customizing-guide#section192461528194916)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/03sd2cZmTXKE62DVdNEDjA/zh-cn_image_0000002827190999.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8F2270ED090A70495B7B98C75E43C072430D80EF7BA2B14963A00183F059B26 "单击放大")
2. 选中HSP模块的根目录，鼠标右键点击**构建模块** ，启动构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/aA_wOaKSRxGAtt9VDfW3oQ/zh-cn_image_0000002798591156.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=45BA101A91A3065201E06AD9F484EF537F1F8E519D92A6E32806593582ECC265)

   构建完成后，build目录下生成HSP包产物，其中.tgz用来上传至私仓。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/fudLinfCRHSEZ24MStJn1g/zh-cn_image_0000002827031047.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EA647C3B9E96E597DE88299FE214A1FCE6D510D22B3977572DBCF385B6360AA "单击放大")
3. 将HSP共享包上传至私仓，具体参考[将三方库发布到 ohpm-repo](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-ohpm-repo-quickstart#section1710514092415)。


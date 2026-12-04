# IDE编译报错SDK component missing问题排查

**Q：写好的脚本，在流水线中可以运行，但是放在IDE的Terminal中，无法编译，报错：**

```shell
> hvigor ERROR: SDK component missing. Please verify the integrity of your SDK.
```

**A**：此报错表示SDK路径已配置，但是路径里面没有找到SDK。

方案一：版本兼容性问题。

1. 开发工具IDE的SDK版本与Command Line Tools的hvigor版本不兼容。
   * 按照官网文档在流水线配置[command-line-tools](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-command-line-building-app#section88316312414)，不配置环境变量DEVECO_SDK_HOME，编译的时候会自动找到command-line-tools的SDK；如果配置了DEVECO_SDK_HOME，就优先找DEVECO_SDK_HOME指向的。
   * IDE的Terminal在打开的时候会注入环境变量DEVECO_SDK_HOME，指向的是IDE里的SDK。

   在流水线中跑脚本，使用的是command-line-tools的SDK，与hvigor的版本配套；但是在IDE的Terminal中跑脚本，hvigor用的是command-line-tools里的版本，SDK用的是IDE里的版本，两者不匹配，故导致报错。

   安装相同Build Version的command-line-tools与IDE即可解决问题。
2. IDE错误的使用其他版本的hvigor。
   1. 查看当前报错日志的首行，确认调用的hvigorw.js是否在当前IDE所在目录中。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/jc9C4H0DSxW42eq7MzJmvQ/zh-cn_image_0000002770976596.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=50D0F6C6447F8EE7750DF762ECC4C6198991E19BD45709408096F970367DC55E "点击放大")

   2. 若非当前IDE所在目录，点击下图任一按钮，选择编辑配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/5yQjDBfASz-j3cBtoXdIbA/zh-cn_image_0000002770976598.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A7A9028A0F30B5E44ACF71D66D9934A5C4616B4A03446054C6865891620D66D)

   3. 选中Hvigor下的配置，配置JavaScript file：当前IDE根目录/tools/hvigor/bin/hvigorw.js。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/LVnzSqFtR2m_dujFebPNVQ/zh-cn_image_0000002800176461.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E02DE0C73FBCD2082BF3FB6E23C86737076BBE26B1A97373BB016DC07B0AA8E "点击放大")

   4. 将hvigor-config.json和oh-package.json5中的modelVersion修改为当前版本。

方案二：环境配置问题。

通过以下步骤进行排查。

1. 找到SDK所在目录，在IDE的Terminal中输入echo $env:DEVECO_SDK_HOME，路径应为："IDE安装路径/sdk"，SDK根目录不要指向default目录或OpenHarmony下载目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/rqCED6Q-Q7awJYEq5pkE_Q/zh-cn_image_0000002800296447.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B15BBB62B5607F0CCEE2D7CFE7F2F4225305332541A2D07409A9ADE050AFDA1 "点击放大")

2. 检查SDK路径下的文件放置顺序是否正确。检查各文件、目录是否有缺失，如有缺失，请将对应的文件补齐。确保这些文件和文件夹的名称都是正确的并存在，目录结构如下： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/wEkyy6d8RFWB4c25gi9PoQ/zh-cn_image_0000002800296449.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EE489D4224E434803BFAAFB2484E58179B090A77490C453C58EB9E0E841B330 "点击放大")

3. 检查sdk-pkg.json文件是否与IDE配套：
   * 在替换full SDK时可能会修改sdk-pkg.json文件的内容，导致该文件内容与IDE版本不配套（如非必要，请在替换full SDK时不要修改此文件）。
   * 打开sdk-pkg.json文件，查看apiVersion字段是否与IDE支持的API匹配，两者必须要相同，否则就会出现找不到SDK的错误。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/J2nX9-6kRxuFr08Ruqjnrg/zh-cn_image_0000002771137100.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=75AC855C4C7F85BDB9CB6A3998E645645B9B653E0C7B30A5FADE0CDEF1304CD9 "点击放大")

4. 如果上面几步都无效，检查工程是否做了一体化适配：
   * 执行同步工程的操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/ioBkX4b3TeG3SEVLyhXXcg/zh-cn_image_0000002770977138.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=00B62D4E027CAE692E2B93EAC32ECA5308C9A1213D17F20A39BAC5B4BC3960A2 "点击放大")

   * 观察右侧Notifications中是否出现了Sync failed的提示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/UBpGQci-R8CkBliilASiOg/zh-cn_image_0000002770977140.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D6C03A453AA73548070E70F94CF9F3A649B565670890E627FEA7C68A21ADC74 "点击放大")

   * 点击提示语中的Migrate Assistant，工程下方会打开Migrate Assistant的窗口，点击里面的Migrate按钮，待执行成功后再去编译。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/y5BrBTF3Suix5kC4hKk9Iw/zh-cn_image_0000002800177013.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6E7B5261D70027FA5381AB683052775FDB61F18CFF223FE88B9C6996591B108 "点击放大")

5. 检查工程是否配置了hvigor版本： 如果有，需要删除，因为目前都是使用一体化的版本，版本自带有hvigor工具。删除之后重新同步工程。

**Q：使用高版本API, Command Line Tools工具(最新版本)打包报错：hvigor ERROR：00303168 Configuration Error？**

**A**：是因为SDK版本低导致的，需要将build-profile.json5文件里面compatibleSdkVersion字段删除或者将字段后面的API18改成19，就能成功打包。


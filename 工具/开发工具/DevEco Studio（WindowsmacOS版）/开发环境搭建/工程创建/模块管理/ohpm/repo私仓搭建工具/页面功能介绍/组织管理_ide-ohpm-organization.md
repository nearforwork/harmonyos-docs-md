# 组织管理

在ohpm中包的命名格式为@<group>/<package_name>或者<package_name>。其中group是组织，package_name是包名。当想要上传一个含有组织（例如@ohos/axios）的包时，在ohpm-repo中需要先创建出该组织（例如ohos）才能进行上传。在发布HAR/HSP包时，建议将组织名称包含在包名（package_name）中，便于管理和识别三方库。

在ohpm-repo中，只有组织成员才能上传该组织的包，如果一个包没有组织，那么后续版本更新只能由该包的首个上传者上传。组织管理用于管理组织信息。

* 管理员用户的组织管理页面：可以查看所有组织的信息，编辑任何组织的管理员信息。此外，还能添加新组织、搜索现有组织，以及编辑和删除负责管理的组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/OHFdtbqdSdqFRYe-GQIzHQ/zh-cn_image_0000002793023536.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EB0919C7ACB97B4F54F8512574508FED4C6D812419A6029D7E004044D3C0817 "单击放大")

* 普通用户的组织管理页面：只能够看到当前用户所属组织的信息，能够查看和搜索组织，编辑和删除所管理的组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/OdkofewjTzGUvlp6WEYX0w/zh-cn_image_0000002821743473.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F98EA241A40878EEEA074A2A3AD00DF2D06ADB475A13BC836F565009CD0D711A "单击放大")

1. 点击"新增"组织按钮，需要管理员用户权限，弹出添加新组织面板，可以新建一个组织，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/RvG-651mTCS5tgbYOAgNKQ/zh-cn_image_0000002821823463.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FF936B2DA3338D8FF1A21836F72FA4220C19543BDD7B1E3A464A285D11D8B2A "单击放大")

2. 点击"详情"按钮，进入组织详情面板。包含描述、包、成员三个页签，其中描述页签是展示组织的基本信息；包页签展示该组织下仓库所上传的所有包信息；成员页签用于组织管理员对组织内成员的管理，可以输入用户名去添加成员或将成员移除出组织。
   * 描述：展示组织的基本信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/cAvAIcqVSKOtb3UsyjW_Pw/zh-cn_image_0000002792863532.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E1EAA130D62B9E014874E308CA2FB271EF3607C77861976987B5B0C742AA5B5 "单击放大")

   * 包：展示该组织下仓库所上传的所有包信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/5MyhLyd2TVqqq8b1ZFYUTw/zh-cn_image_0000002821823443.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=172064BA1911B392F7A3105DDFA09C1D9F3FB0262E5F0D772B94DD55B8E86055 "单击放大")
   * 成员：组织管理员对组织内成员的管理，可以输入用户名去添加一位成员进入组织和将成员移除出组织；组织成员只有查看组织成员列表权限。
     * 组织管理员页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/wgBaMd7mTNCCWJegl6PLgw/zh-cn_image_0000002821743455.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BC1359BE75950C0A250306EC90075B4B850CDA3BC3A60CEF96840A5E49C2C87 "单击放大")

     * 组织成员页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/R8BBaNGMRfCmDzQAQPLPLA/zh-cn_image_0000002821823449.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2253B055263EC7ECE1413ED78A57E45E8F0DDA660039031E4C8D65E989E6E9BF "单击放大")


     * 点击"新增成员"按钮：需要组织管理员权限，输入用户名，能够把该用户添加到组织中，成为组织成员。当组织成员添加后，成员用户将自动具有组织下所有包的维护者权限。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/C5PfC-UsRlSkINE1IjVzqA/zh-cn_image_0000002821743459.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=604386AB4DE9CB2FF2530FBB7D12AF2903440EB2D049433589D2DE882E8A14C3 "单击放大")

     * 点击"删除"组织成员按钮：需要组织管理员权限。如果删除的成员是组织管理员，且没有其他组织管理员，则不允许删除，一个组织必须有至少一个组织管理员。当删除组织成员是普通成员时，如果当前用户对组织下的包具有维护者权限，权限将被删除；当删除的组织成员是组织管理员时，如果当前用户对组织下的包具有所有者权限，权限将被删除。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/16bRz-IKQmiWgMHcTz0x3Q/zh-cn_image_0000002821823473.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BD2ED31555A981AA89C16158152E4EFD14DCC94190713C07C7C031939551AB9 "单击放大")


3. 点击"编辑组织"按钮，需要组织管理员权限。进入编辑面板，可以修改组织的名称和描述，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许修改名称： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/_6INnpfbRKOqfhOKeV7TNQ/zh-cn_image_0000002821823457.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=84185D4A963940B1239C35FE3A0181C45C74441B0462853408DB277E94374967 "单击放大")

4. 点击"编辑组织管理员"按钮，进入组织管理员详情页面，需要管理员用户权限。能够查看组织的管理员列表，并且对组织管理员进行新增或删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/aK_XEzEeRf-_46U0iGYkTA/zh-cn_image_0000002793023516.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD3C022CA1E3637C37AA0B2D68ECBA2476580E7E0EF3A6200426522B604583B2 "单击放大")

   * 点击"新增组织管理员"按钮，输入用户名将用户添加为组织管理员。当成功添加组织管理员后，当前用户将自动具有组织下所有包的所有者权限。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/7Ln_69YWTp-NZcx0FTORRA/zh-cn_image_0000002792863544.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=87FCD95B9A5E97AFC9A30B02EC286C578336F724886FCCB3D16DC83368B7C48C "单击放大")


   * 点击"删除"组织管理员按钮，当组织管理员只有一个时，则不能被删除，一个组织必须有至少一个组织管理员。如果当前用户对组织下的包具有所有者权限，权限将被删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/-GblSaOcT0iv1YcdYrl9jA/zh-cn_image_0000002821823439.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C340DECE35981F30DF1AEAEDD3574BDB222EF0D06A19874E01345A8115F30FFB "单击放大")

5. 点击"删除"组织按钮，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许删除组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/x_N8JuR-TliMbEEfXClzUA/zh-cn_image_0000002821823453.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE367C0D4850A62D56A5C2EB36C8848D29FA5AFB7238034FF16F2763117A5194 "单击放大")

6. 点击搜索组织，组织搜索可以根据组织名称和组织管理员名称搜索。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/SYzyASsiS46nqJTxxCapQg/zh-cn_image_0000002821743463.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=069F4AC48959C1CF66B755524C633DE6B64450406A969FC2A6850CF5CF62576F "单击放大")


# 组织管理

在ohpm中包的命名格式为@<group>/<package_name>或者<package_name>。其中group是组织，package_name是包名。当想要上传一个含有组织（例如@ohos/axios）的包时，在ohpm-repo中需要先创建出该组织（例如ohos）才能进行上传。在发布HAR/HSP包时，建议将组织名称包含在包名（package_name）中，便于管理和识别三方库。

在ohpm-repo中，只有组织成员才能上传该组织的包，如果一个包没有组织，那么后续版本更新只能由该包的首个上传者上传。组织管理用于管理组织信息。

* 管理员用户的组织管理页面：可以查看所有组织的信息，编辑任何组织的管理员信息。此外，还能添加新组织、搜索现有组织，以及编辑和删除负责管理的组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/vZbVoLkBTwO4pW7I864LYg/zh-cn_image_0000002793023536.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=95F5F6C4724DB4064F1C945AE4ECE8184676F89A92DD538F269A4133E50AA135 "单击放大")

* 普通用户的组织管理页面：只能够看到当前用户所属组织的信息，能够查看和搜索组织，编辑和删除所管理的组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/gRxxdjbNSBmTbJNRdhF5IA/zh-cn_image_0000002821743473.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC7D0AEB7558BA02A3881D697FF3C9B884ADB1B6F3B3857A8B7BFF8B469998E2 "单击放大")

1. 点击"新增"组织按钮，需要管理员用户权限，弹出添加新组织面板，可以新建一个组织，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/28xRyiKkQkCr6wFfpPHECQ/zh-cn_image_0000002821823463.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=58DA759FEBADC6750E79402F19E1CE175B0B9AE3AD59DE84EC912331C1B89BDB "单击放大")

2. 点击"详情"按钮，进入组织详情面板。包含描述、包、成员三个页签，其中描述页签是展示组织的基本信息；包页签展示该组织下仓库所上传的所有包信息；成员页签用于组织管理员对组织内成员的管理，可以输入用户名去添加成员或将成员移除出组织。
   * 描述：展示组织的基本信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/P8d5OYf6QM6WrPhwjiDHfQ/zh-cn_image_0000002792863532.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=074C53B4C9CA0B389A8AFD318F6AEEEFFB9152BA78A7D2809EC5F0A2C9A72C04 "单击放大")

   * 包：展示该组织下仓库所上传的所有包信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/JLuGFOmQSom4UJNOn7jq3g/zh-cn_image_0000002821823443.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=287DC26884FC47DE7F7378674FD2496951C672352341543A7D7579CC598FF7E2 "单击放大")
   * 成员：组织管理员对组织内成员的管理，可以输入用户名去添加一位成员进入组织和将成员移除出组织；组织成员只有查看组织成员列表权限。
     * 组织管理员页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/GnZNZpT4SSKsiLuD6iG5IQ/zh-cn_image_0000002821743455.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=19A0647B2B87BB526F0A8B1AA23D69D76A9EC0D9CA33DD134F346DD30883AA5A "单击放大")

     * 组织成员页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/qihLQ8o8TaCpk1kzgOksGA/zh-cn_image_0000002821823449.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17D50C1316CA340B9153B1A2D11855BED485AF2D79704EEC26908469BCFFF7B "单击放大")


     * 点击"新增成员"按钮：需要组织管理员权限，输入用户名，能够把该用户添加到组织中，成为组织成员。当组织成员添加后，成员用户将自动具有组织下所有包的维护者权限。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/-5c1KVDxS0iWMEvJICJWjQ/zh-cn_image_0000002821743459.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EA362F6EB47835ABC9C0E826177FCDB6E1617278470B6A805E5CBBE8A202B42 "单击放大")

     * 点击"删除"组织成员按钮：需要组织管理员权限。如果删除的成员是组织管理员，且没有其他组织管理员，则不允许删除，一个组织必须有至少一个组织管理员。当删除组织成员是普通成员时，如果当前用户对组织下的包具有维护者权限，权限将被删除；当删除的组织成员是组织管理员时，如果当前用户对组织下的包具有所有者权限，权限将被删除。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/9aUSfdDGRRG03WRNmxZqDQ/zh-cn_image_0000002821823473.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6C3BC80601E0E853812523532ECF6A151934C14CF41FE357C87600C247A9353 "单击放大")


3. 点击"编辑组织"按钮，需要组织管理员权限。进入编辑面板，可以修改组织的名称和描述，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许修改名称： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/9j-IpLJHSzGxBIIeNUmvwA/zh-cn_image_0000002821823457.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=332426F4B332D27F081A5A53DC42CDBFD681F98A176D1C8512318537B6587D5E "单击放大")

4. 点击"编辑组织管理员"按钮，进入组织管理员详情页面，需要管理员用户权限。能够查看组织的管理员列表，并且对组织管理员进行新增或删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/q8vuszOzS4edvyW-4kxJkg/zh-cn_image_0000002793023516.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D46EFAAE43A00ED29199384D5DE03BE779422DD632AB4F777DABECC768208C3A "单击放大")

   * 点击"新增组织管理员"按钮，输入用户名将用户添加为组织管理员。当成功添加组织管理员后，当前用户将自动具有组织下所有包的所有者权限。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/rGg5ZCNyTraFVcS4O6b_FA/zh-cn_image_0000002792863544.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=641F9CD8D202D0D4D7B7711F6D2752896F9C6E1215D8B3F1A0EEA2BE22AE9C5D "单击放大")


   * 点击"删除"组织管理员按钮，当组织管理员只有一个时，则不能被删除，一个组织必须有至少一个组织管理员。如果当前用户对组织下的包具有所有者权限，权限将被删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/TVSqWdrBTE-RkFOGeY0giQ/zh-cn_image_0000002821823439.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CE033CEE18FB33B21FA5A370971EEE8ADE49F56DF17A3F80C7D67540E531E03 "单击放大")

5. 点击"删除"组织按钮，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许删除组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/B62fo3wVRsmLqSZedBf03w/zh-cn_image_0000002821823453.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=854728F881BD7A4079C73F0F23D21930B7DFB29981D473DA62F26FF7CBE6B71B "单击放大")

6. 点击搜索组织，组织搜索可以根据组织名称和组织管理员名称搜索。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/7l5k-HClRC6IkZ78QfKTlA/zh-cn_image_0000002821743463.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=903E6D7E7BD292F4BB0D449D398FBDDA14AD8371590976FAD3A2B382FC64125B "单击放大")


# 组织管理

在ohpm中包的命名格式为@<group>/<package_name>或者<package_name>。其中group是组织，package_name是包名。当想要上传一个含有组织（例如@ohos/axios）的包时，在ohpm-repo中需要先创建出该组织（例如ohos）才能进行上传。在发布HAR/HSP包时，建议将组织名称包含在包名（package_name）中，便于管理和识别三方库。

在ohpm-repo中，只有组织成员才能上传该组织的包，如果一个包没有组织，那么后续版本更新只能由该包的首个上传者上传。组织管理用于管理组织信息。

* 管理员用户的组织管理页面：可以查看所有组织的信息，编辑任何组织的管理员信息。此外，还能添加新组织、搜索现有组织，以及编辑和删除负责管理的组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/BZy2OPs8SvKnRdKM-8hR0A/zh-cn_image_0000002793023536.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=723FF739F4D8729362F3986E2DAAF354B951EEDE55F3A0DC1C118D230EEAB945 "单击放大")

* 普通用户的组织管理页面：只能够看到当前用户所属组织的信息，能够查看和搜索组织，编辑和删除所管理的组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/8hLVxhwrScGMRyOIdfNsIQ/zh-cn_image_0000002821743473.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5E12A271411BC4FA5C3ED15620D1D105F768C1CAE23FBEB66F0F97100121BDD "单击放大")

1. 点击"新增"组织按钮，需要管理员用户权限，弹出添加新组织面板，可以新建一个组织，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/iVYz2kQBR3Kmq2PWOOdtcw/zh-cn_image_0000002821823463.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF800C4482AB76E4594B3D69403C68561B91E8D5C790DD10D792F894D1DA4F95 "单击放大")

2. 点击"详情"按钮，进入组织详情面板。包含描述、包、成员三个页签，其中描述页签是展示组织的基本信息；包页签展示该组织下仓库所上传的所有包信息；成员页签用于组织管理员对组织内成员的管理，可以输入用户名去添加成员或将成员移除出组织。
   * 描述：展示组织的基本信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/xVPe0DCZQBmfzSa10TI6Ig/zh-cn_image_0000002792863532.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4EC9EAF68EDDC81485EFA132C0940ABDC3AB77B285403BFABAB01E1747D9D31 "单击放大")

   * 包：展示该组织下仓库所上传的所有包信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/DwpbtehtR3KJOwtDK_XHCw/zh-cn_image_0000002821823443.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF9DAAFB43F1A33590F78BC5E6BF071DDA472CBB519B204AEAA90B7DAB98C45B "单击放大")
   * 成员：组织管理员对组织内成员的管理，可以输入用户名去添加一位成员进入组织和将成员移除出组织；组织成员只有查看组织成员列表权限。
     * 组织管理员页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/TbBNRmDqT-a3QA7N9EPY2w/zh-cn_image_0000002821743455.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4801462806B2434DE63284D93E8D5201E8B2867D478492445866572B33DF56E "单击放大")

     * 组织成员页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/l7emvNIdScacIGPGQqHMzQ/zh-cn_image_0000002821823449.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6680C8543014D3D2599859BAE3A740A4FB515241E5D36E9B5090DA00E9F1FBE4 "单击放大")


     * 点击"新增成员"按钮：需要组织管理员权限，输入用户名，能够把该用户添加到组织中，成为组织成员。当组织成员添加后，成员用户将自动具有组织下所有包的维护者权限。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/nYfjXyNdTjaYUdFKsyFfNA/zh-cn_image_0000002821743459.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE9FA04B19C3FC3BCE93943190504E95D36EC491186080B0D7502FF456042717 "单击放大")

     * 点击"删除"组织成员按钮：需要组织管理员权限。如果删除的成员是组织管理员，且没有其他组织管理员，则不允许删除，一个组织必须有至少一个组织管理员。当删除组织成员是普通成员时，如果当前用户对组织下的包具有维护者权限，权限将被删除；当删除的组织成员是组织管理员时，如果当前用户对组织下的包具有所有者权限，权限将被删除。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/9mtgP0LbSQim-lDfBuCwvg/zh-cn_image_0000002821823473.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=50AEF6423A123F052BBF936EB094D4BAFED147FA3C05655046AD16DAA671FB82 "单击放大")


3. 点击"编辑组织"按钮，需要组织管理员权限。进入编辑面板，可以修改组织的名称和描述，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许修改名称： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/gkExjMjPTG2U3HMGHtAQfw/zh-cn_image_0000002821823457.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA7DA2FA92164DD3B21339E271DB8700966CAE648987B8A1C18DBA5F6EDB74B9 "单击放大")

4. 点击"编辑组织管理员"按钮，进入组织管理员详情页面，需要管理员用户权限。能够查看组织的管理员列表，并且对组织管理员进行新增或删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/RpDtr0iFRQ6Wn7genm0HOw/zh-cn_image_0000002793023516.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF2CF9A1BA672F9EDB8B0857CBFA625C7E8738492740CEFD1D5857E1A9C58E45 "单击放大")

   * 点击"新增组织管理员"按钮，输入用户名将用户添加为组织管理员。当成功添加组织管理员后，当前用户将自动具有组织下所有包的所有者权限。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/GDcOsI07T8ObA2k_kD8NVg/zh-cn_image_0000002792863544.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BA7FAEAB5844929171C43B58C2185D74D064494E92445297F9C57A4762C9154 "单击放大")


   * 点击"删除"组织管理员按钮，当组织管理员只有一个时，则不能被删除，一个组织必须有至少一个组织管理员。如果当前用户对组织下的包具有所有者权限，权限将被删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/QgX1apy6TJuOp4ZZr5VYpQ/zh-cn_image_0000002821823439.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AB278BC6359415A181CC9638EF1F9D16E59838BC37A441F4E644B1AA8B2B212 "单击放大")

5. 点击"删除"组织按钮，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许删除组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Po_yye3mRcG-UmnHDHy1wA/zh-cn_image_0000002821823453.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EC8CB066EAE57D78DFC473D1C5FB3E15F0815B7EC8AFB79A5CE87352D027C78 "单击放大")

6. 点击搜索组织，组织搜索可以根据组织名称和组织管理员名称搜索。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/9mzr4fB5T-iuekFH14PPjQ/zh-cn_image_0000002821743463.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD313667BF33486476335E06EBB3094CD37250A1077A08025FFBC49E87442141 "单击放大")


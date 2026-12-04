# 组织管理

在ohpm中包的命名格式为@<group>/<package_name>或者<package_name>。其中group是组织，package_name是包名。当想要上传一个含有组织（例如@ohos/axios）的包时，在ohpm-repo中需要先创建出该组织（例如ohos）才能进行上传。在发布HAR/HSP包时，建议将组织名称包含在包名（package_name）中，便于管理和识别三方库。

在ohpm-repo中，只有组织成员才能上传该组织的包，如果一个包没有组织，那么后续版本更新只能由该包的首个上传者上传。组织管理用于管理组织信息。

* 管理员用户的组织管理页面：可以查看所有组织的信息，编辑任何组织的管理员信息。此外，还能添加新组织、搜索现有组织，以及编辑和删除负责管理的组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/b_OEWKyVRCCn3TvSrfoqyA/zh-cn_image_0000002793023536.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE06F85BD9663E3DDBF3CD042C5F3B60C1C9E9EA76C5E917555893B6DAC3C136 "点击放大")

* 普通用户的组织管理页面：只能够看到当前用户所属组织的信息，能够查看和搜索组织，编辑和删除所管理的组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/1SQa2vW_SwqlhhWx7S9VgQ/zh-cn_image_0000002821743473.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B756A63E60BFD099908AE55687E4CB5B0F25625503C415E41E4A70C91356927 "点击放大")

1. 点击"新增"组织按钮，需要管理员用户权限，弹出添加新组织面板，可以新建一个组织，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Hct7FG4sSkCcBIA8_e0xVg/zh-cn_image_0000002821823463.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=D16B259D3084BA0CF3D43DE74B561AED5A0B5E79BCFC2CE0E451A0E5B269F76C "点击放大")

2. 点击"详情"按钮，进入组织详情面板。包含描述、包、成员三个页签，其中描述页签是展示组织的基本信息；包页签展示该组织下仓库所上传的所有包信息；成员页签用于组织管理员对组织内成员的管理，可以输入用户名去添加成员或将成员移除出组织。
   * 描述：展示组织的基本信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/HoW3QcAVR2Wz3j098FScxQ/zh-cn_image_0000002792863532.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2DBCD63DE9ABC6EF779D8F7B0676B4CAEA28DF4B314877C1611DC3D40F1018A "点击放大")

   * 包：展示该组织下仓库所上传的所有包信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/3vvK7bKITMS-nUODI1NrCA/zh-cn_image_0000002821823443.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FFFA566E33C99BECAE53A008FDEB555C1AC9E2F4C71D3DE77AE9F755B9989DE "点击放大")
   * 成员：组织管理员对组织内成员的管理，可以输入用户名去添加一位成员进入组织和将成员移除出组织；组织成员只有查看组织成员列表权限。
     * 组织管理员页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/PblEXKT0SPGegXZl9-B6sg/zh-cn_image_0000002821743455.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABC09E34C2D1DA188A05C1EAE74FADD2838B554EE0C55251A8FE15FAD593F950 "点击放大")

     * 组织成员页面： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Uc4XQLq8S3qJ2nR1x-F7pw/zh-cn_image_0000002821823449.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=877BCDC6281EEF6D4F5A1FC726E3222EE8A7080F922FD2FA6D89796A66BA3EEE "点击放大")


     * 点击"新增成员"按钮：需要组织管理员权限，输入用户名，能够把该用户添加到组织中，成为组织成员。当组织成员添加后，成员用户将自动具有组织下所有包的维护者权限。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/nJfHvDvARhy7lznUHhdu9A/zh-cn_image_0000002821743459.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDB0102E4771526AB56D3EB814D87BFC9FF8F8B13ED57E5526584A68BF6E4971 "点击放大")

     * 点击"删除"组织成员按钮：需要组织管理员权限。如果删除的成员是组织管理员，且没有其他组织管理员，则不允许删除，一个组织必须有至少一个组织管理员。当删除组织成员是普通成员时，如果当前用户对组织下的包具有维护者权限，权限将被删除；当删除的组织成员是组织管理员时，如果当前用户对组织下的包具有所有者权限，权限将被删除。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/jdOVPdzVQfOfZWSVQBF0qw/zh-cn_image_0000002821823473.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=34F660708AE619AD3CF76FA7B5778D2E7FB086B227C7E6ADDD29C124258A79AA "点击放大")


3. 点击"编辑组织"按钮，需要组织管理员权限。进入编辑面板，可以修改组织的名称和描述，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许修改名称： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/VKa-nmjrRuaR6awEfh2ZfQ/zh-cn_image_0000002821823457.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C160E3770AE69887447486081FEBB8CFFF3CEE92B6B28FA0E1131D0D69E0FD4 "点击放大")

4. 点击"编辑组织管理员"按钮，进入组织管理员详情页面，需要管理员用户权限。能够查看组织的管理员列表，并且对组织管理员进行新增或删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/VnGRMUN3S1-eL7p0gnqhRw/zh-cn_image_0000002793023516.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B578E5A41C1CE98C9DEB3C8E475BD44E07B7CD2DD7D640010AAF075AE128EA6 "点击放大")

   * 点击"新增组织管理员"按钮，输入用户名将用户添加为组织管理员。当成功添加组织管理员后，当前用户将自动具有组织下所有包的所有者权限。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/9w-WBXbqQeKdP-L19Pfwig/zh-cn_image_0000002792863544.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA823274551453CADD621EE76EF94140593D64B8B4F2C84DF1E8AD173EC88C05 "点击放大")


   * 点击"删除"组织管理员按钮，当组织管理员只有一个时，则不能被删除，一个组织必须有至少一个组织管理员。如果当前用户对组织下的包具有所有者权限，权限将被删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Sd8fGU_GTj2Nx-JSMdRwpQ/zh-cn_image_0000002821823439.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=111F2FE5CA7E35F57368A305AFF6CCE8484525688E3AB8F00325893683F8DC62 "点击放大")

5. 点击"删除"组织按钮，如果ohpm-repo内已经有该组织的包（组件数量不为0），则不允许删除组织。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/aLTl40VnTwecmOXjE1wpbw/zh-cn_image_0000002821823453.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=85899D5DF48E624D99D6209F5FA1BAC4A302F675E49676DDEFF188D2E3A55EB5 "点击放大")

6. 点击搜索组织，组织搜索可以根据组织名称和组织管理员名称搜索。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/ycasBry4TQins8sbPvBtjg/zh-cn_image_0000002821743463.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDB16D07BDAC3B12204FD4CADAA02B7BD0059AE8074269D41C9D6CCFA5AA7101 "点击放大")


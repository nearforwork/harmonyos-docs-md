# 意图标准协议上架指导

该配置需开发者完成自测后，先将携有对应意图信息的App在AppGallery Connect（以下简称AGC）完成应用上架，具体操作步骤参见[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)。

## 意图注册配置操作步骤

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/_ghGqerDQZaB-ZejrFXauw/zh-cn_image_0000002810525336.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9C0D649C113539A6726E3641B25CFAA4F986BDC98F80F391E5F7E6A741D2325)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/mzWL35dtSFeQXIFzMZ0Mng/zh-cn_image_0000002838485269.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE0DF7E1652DF0706B5DF5D4BE4DF254CB37DBE01BB052AE98844C478F4F2376)
   3. 在资源库中点击"意图框架"页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/czvD-CtlSyKXdvPy1xP17g/zh-cn_image_0000002810365342.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=07FC087A0CE9408B60B612AB8FDDEF7993D28C459F6DF0439E86903680ECA94A)
2. 选择意图集：携有意图声明文件的应用在AGC**正式上架** 后可**自动生成** 一条草稿态的记录，记录中包含开发者在意图配置文件中声明的所有**端侧意图** 。如果本次接入意图框架也涉及到使用**云侧意图**，则需要在意图集内手动进行云侧意图的配置（配置方式参考下文意图配置部分）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/TCZQFnfNRb2rDNve1FhCsA/zh-cn_image_0000002838525241.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=2580538E6BFEEDBA4315DCAC0798BFE08E66D9FE0F96BBDE8E4119A11914317B)
3. 基本信息编辑：点击对应的意图集记录的"编辑"按钮，进入基本信息编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/zgV-pGx3SmaN_3suIcrReQ/zh-cn_image_0000002810525338.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA02BFAA2918F0F0A8F23212FDAA43194EF3B31F1E49D4945B4D4950DEF952CC)

   此处的版本号和版本描述为智慧分发配置的版本信息，用于开发者记录和识别智慧分发配置版本变更，与APP软件包版本无关，意图注册名称与APP名称保持一致。开发者补充完基本信息后点击"保存"即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Vp3jyxAJQbmmcTkMF0DvrQ/zh-cn_image_0000002838485271.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=521165A80236E0955DDA89C7F2C4B194049056F3E6E802046E8309FCB7299831)
4. 意图配置：切换至"意图"页签，点击"保存"会触发刷新，需检查接入特性所依赖的全量意图是否在此页面都已列出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/w8KUt7_MR6ueMEddBIUsmg/zh-cn_image_0000002810365344.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FA9963B5C363FDED8206F58FC68CDE7A60FE45663CC887ED632DAFBB3308192)
   * 端侧意图："端云类型"为端侧的意图，在APP软件包中定义，此处会自动呈现。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/shsxpb-hTkKldESYl-oTPw/zh-cn_image_0000002838525243.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=C46CBE0719D92D619FC95BBC869B33E6AF0397D3BF7E6D7CA9643C1A7378C06E)
   * 云侧意图："端云类型"为云侧的意图，需在此页面手动添加。可参照如下步骤配置：

     1. 点击"添加"，进行意图新增。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/WNTAfYU3RECxuVg7pz0Okg/zh-cn_image_0000002810525340.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A67C63444FDECC904FFA41506FA90FD5B01F2131F3FF484C7B47F8A4BEB5F22)
     2. 选择云侧意图分类，搜索意图名称，勾选所需意图进行添加。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/fgXbP4I1TH-t7cDdTdW7Qg/zh-cn_image_0000002838485273.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1A2B8198DA4553DA5214FD28F87B579EAD60BD54C0F8D7BB8AB25C553DC8C80)
     3. 添加完成后，需录入接口信息配置，具体信息如下：

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/evXYtfEbRPqa2RnL9SIyCw/zh-cn_image_0000002810365346.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1786F443D653B80FE4FC96B509CD5D71E094D0CFDA2EC0BED37BA14FCBF2963)
        * API：即开发者的URL地址信息，供华为侧服务器进行云侧意图调用。
        * 认证方式：如果涉及接口鉴权，则选择认证方式（例如AK/SK认证）并配置密钥信息；如果不涉及则选择不认证。
        * 个人数据授权：该信息是指华为侧服务器携带对应信息访问开发者服务器，当有个性化推荐诉求时需要填写，默认不填写；比如选中"用户授权的用户唯一标识"（即SID），则华为侧服务器访问开发者服务器时会携带SID，开发者服务器则可以识别用户返回个性化的数据用户推荐展示。
   * 如仍未全部列出，检查软件包中意图注册配置文件是否漏配，若漏配则在意图配置文件中补充配置，并重新在AGC进行应用上架/升级，完成后在小艺开放平台进行意图注册。

   * 如果提示声明意图不存在，开发者可以继续点击保存走完本次流程，但相应意图和关联特性不会生效；如需使该云侧意图生效，请按照[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该意图的配置即可。

5. 检查完成：如果特性依赖的所有意图都已列出，检查意图名称、意图调用配置和意图共享配置等是否正确，正确则点击"保存"，进入下一步。

6. 选择"发布"页签，进入配置检查页面。点击"开始检查"，检查接入特性和其关联的意图是否正确。

   * 如果正确会同时生成特性以及abilityId，若开发者接入特性的方案涉及此参数（例如事件推荐场景），则意图共享中请求字段的abilityId参数需要填写当前界面的abilityId值。特性检查无误后，点击"提交审核"。
   * 若提示特性undefined，则说明华为意图框架后台未配置该特性。如需使该特性生效，请按照[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该特性的配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Cix9_VAAQsSgUgaKquU1CQ/zh-cn_image_0000002838525245.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=983D5B8F33A7DB250A2D0D69CF113DACFAF31525194315EDD935BE2992CD8C43)
7. 审核：提交审核后，该条记录状态变为"上架审核中"，一般审核周期为3-5个工作日，审核通过后状态变为"已上架"，至此意图标准协议上架配置已完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/niYI5_FBSgGSxPUOeNX6aw/zh-cn_image_0000002810525342.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=E66977F559BC1BC45851C19927FCDA8CC785B26A3DD176561E39A2F774361D8B)
8. 若开发者后续有新意图上架，可在同一条意图记录上进行编辑后提交，操作流程同上述步骤，未提交审核不影响已经注册的意图。


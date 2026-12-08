# 意图标准协议上架指导

该配置需开发者完成自测后，先将携有对应意图信息的App在AppGallery Connect（以下简称AGC）完成应用上架，具体操作步骤参见[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)。

## 意图注册配置操作步骤

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/PuCtCpmcRZODzi5M5pKoLA/zh-cn_image_0000002801308544.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0A0A56017C98659F692C26E987BBC4061A6C02E28BAF3403292646300140DEA)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/bgmNHq6BSy2RyiQdWq_ZQg/zh-cn_image_0000002801148602.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5E4E6A4A085FE45CF3644F3E917BDFEAD8F18FFA0B3A431D02C4421F0440F99)
   3. 在资源库中点击"意图框架"页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/Tcvg18juSWe81qboNmL_CA/zh-cn_image_0000002829708457.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6B851F74342E24EAF98AC2647370586404CAEACBDC1A0B074CC53AE582DF996)
2. 选择意图集：携有意图声明文件的应用在AGC**正式上架** 后可**自动生成** 一条草稿态的记录，记录中包含开发者在意图配置文件中声明的所有**端侧意图** 。如果本次接入意图框架也涉及到使用**云侧意图**，则需要在意图集内手动进行云侧意图的配置（配置方式参考下文意图配置部分）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/qmCoX74zQlOwoY8nmbK3wQ/zh-cn_image_0000002829748401.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=685FD8E4F21F2598AE2A8A5F10A6D394F859CA1CBCED8FAF88EBD80E1C4F4E1D)
3. 基本信息编辑：点击对应的意图集记录的"编辑"按钮，进入基本信息编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/XPIhdTzsTFqU2_xZhQDNHQ/zh-cn_image_0000002801308546.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D914F46A3E97FE257E76FD805302A531E8291DEAA20D802F1E9AF36BCA7AB0A)

   此处的版本号和版本描述为智慧分发配置的版本信息，用于开发者记录和识别智慧分发配置版本变更，与APP软件包版本无关，意图注册名称与APP名称保持一致。开发者补充完基本信息后点击"保存"即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/XfxCumc5SNOhOBIsXHQYkA/zh-cn_image_0000002801148604.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=0067079CB5D142BA0EE4F4FEF3185592B2465CA88FDD8E4F6B1F51A496B395A7)
4. 意图配置：切换至"意图"页签，点击"保存"会触发刷新，需检查接入特性所依赖的全量意图是否在此页面都已列出。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/yEwVegCIRVyizy2m0tHmHQ/zh-cn_image_0000002829708459.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=C58806C2112F6648A92ED1C7BBE024E8E69B278B38A7EA1C7A209437F9DF35F0)
   * 端侧意图："端云类型"为端侧的意图，在APP软件包中定义，此处会自动呈现。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/yU0i4XXUR6ipJoJNxpSKYQ/zh-cn_image_0000002829748403.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=7829B2C82F8EBF7D534E4BF17A9D311B1A8891F52D0CBA7F3B6B4AFF3227FF37)
   * 云侧意图："端云类型"为云侧的意图，需在此页面手动添加。可参照如下步骤配置：

     1. 点击"添加"，进行意图新增。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/VfZQC6GJTGqkq9vwdn-QxQ/zh-cn_image_0000002801308548.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BB16ACD209306587B8FA1B4CED212BCEA3DE5D0D44E25D58B1387B69AC006DB)
     2. 选择云侧意图分类，搜索意图名称，勾选所需意图进行添加。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/ZzgJybjAR1u8iZ0VH5xw9g/zh-cn_image_0000002801148606.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFF35B987D8B7441CB1F27FCBE09CE8F89388F761C5C864D734890EDFDD4249C)
     3. 添加完成后，需录入接口信息配置，具体信息如下：

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/Yeyx1PoKTb6DWwy-tcgmmA/zh-cn_image_0000002829708461.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E8C825FD3A9877B4B273EB3F2BDB85B26E3BC7A9BB6CAE95B9112E6FCC31344)
        * API：即开发者的URL地址信息，供华为侧服务器进行云侧意图调用。
        * 认证方式：如果涉及接口鉴权，则选择认证方式（例如AK/SK认证）并配置密钥信息；如果不涉及则选择不认证。
        * 个人数据授权：该信息是指华为侧服务器携带对应信息访问开发者服务器，当有个性化推荐诉求时需要填写，默认不填写；比如选中"用户授权的用户唯一标识"（即SID），则华为侧服务器访问开发者服务器时会携带SID，开发者服务器则可以识别用户返回个性化的数据用户推荐展示。
   * 如仍未全部列出，检查软件包中意图注册配置文件是否漏配，若漏配则在意图配置文件中补充配置，并重新在AGC进行应用上架/升级，完成后在小艺开放平台进行意图注册。

   * 如果提示声明意图不存在，开发者可以继续点击保存走完本次流程，但相应意图和关联特性不会生效；如需使该云侧意图生效，请按照[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该意图的配置即可。

5. 检查完成：如果特性依赖的所有意图都已列出，检查意图名称、意图调用配置和意图共享配置等是否正确，正确则点击"保存"，进入下一步。

6. 选择"发布"页签，进入配置检查页面。点击"开始检查"，检查接入特性和其关联的意图是否正确。

   * 如果正确会同时生成特性以及abilityId，若开发者接入特性的方案涉及此参数（例如事件推荐场景），则意图共享中请求字段的abilityId参数需要填写当前界面的abilityId值。特性检查无误后，点击"提交审核"。
   * 若提示特性undefined，则说明华为意图框架后台未配置该特性。如需使该特性生效，请按照[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)中的能力申请步骤，表述意图使用的场景提交审核。审核成功后，根据审核成功的反馈提示，重新操作该特性的配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/yekrX_bkTuaCU-UOH2katQ/zh-cn_image_0000002829748405.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=E39B90ABDBB582D9E20991D048D98A324F6480F3E439911F53D11367F84DDA91)
7. 审核：提交审核后，该条记录状态变为"上架审核中"，一般审核周期为3-5个工作日，审核通过后状态变为"已上架"，至此意图标准协议上架配置已完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/FGWCKvs-Qu2EgYsMaNd09g/zh-cn_image_0000002801308550.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=48866C9BD7C652365A39EE45360CF6E3F2C0C8E612EA46518BE894AF7B23173A)
8. 若开发者后续有新意图上架，可在同一条意图记录上进行编辑后提交，操作流程同上述步骤，未提交审核不影响已经注册的意图。


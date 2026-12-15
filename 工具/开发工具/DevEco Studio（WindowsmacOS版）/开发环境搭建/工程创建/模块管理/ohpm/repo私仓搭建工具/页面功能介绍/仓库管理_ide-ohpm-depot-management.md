# 仓库管理

仓库管理主要负责管理仓库信息，包括仓库中所有包权限管理，包的上传与下架和uplinks管理。

## 管理仓库

ohpm-repo从5.3.0开始支持多仓配置，并且支持对每个仓库进行权限编辑。

仓库权限分为读权限和写权限。当用户在执行下载包、上传包、下架现有包和编辑包标签时，需要同时具有仓库的对应权限和[包的对应权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-package-permission-management)，缺一不可。

|仓库权限类型|前提条件|可执行操作|典型场景|
|:-----|:---------------------------|:-------------------------------|:--------|
|可读|1. 公开可读 2. 授权可读，用户位于授权可读白名单中|* 下载包|开发者获取依赖包|
|可写|1. 公开可写 2. 授权可写，用户位于授权可写白名单中|* 下载包 * 上传包 * 下架现有包 * 编辑包标签（Tag）|维护者更新仓库内容|

管理仓库页面展示当前所拥有的仓库信息，包含如下四个功能：

1. 管理仓库三方包。
2. 编辑仓库。
3. 删除仓库。
4. 新增仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/kTtsdxLbT5eevo7oERxYVw/zh-cn_image_0000002821743605.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=065D71C1382EBF6D48D92E76033CF021522D769AD7119730942D7932826E0FAB "单击放大")

### 管理三方包

管理三方包页面包含权限管理和上下架两部分。

### 权限管理

ohpm-repo从5.3.0版本开始支持配置包级别的访问权限。系统管理员能够对仓库中所有的包进行权限管理，支持配置包的可见性、白名单和管理所有者。支持通过包名模糊检索到需要管理权限的包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/7mbwLnRPRBeXcE7F77bOcQ/zh-cn_image_0000002821823621.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B077BD7B736BD5988FBC2BFA99DDF47B255EBA5D7E4DAB49F469DAAFCACF241 "单击放大")

* 区域1：可见性配置，能够配置一个包的可见性，默认为公开可读。当配置为授权可读时，支持在区域2中添加可读白名单。当包设置为公开可读时，所有用户对包具有下载和查看权限；当包设置为授权可读时，仅添加在可读白名单中的用户具有包的下载权限。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/jy5xP3VdR6-PEEROKm8Dog/zh-cn_image_0000002821823593.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D7CE3A8B1FE49057F184FAC4F37278F1A68CB13098ED711C6FE8C3ED84EC01E "单击放大")


* 区域2：白名单配置，在白名单中的用户将具有包的下载和查看权限，包的所有者和维护者会自动添加到包的白名单中。点击"新增用户"或"删除"按钮，可以在白名单配置中添加或者删除查看者用户，所有者和维护者用户禁止被删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/eJuRbILpRrOAtfNoSden5g/zh-cn_image_0000002793023644.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=85194398BFCDA9FDEE67E35B2E2D0C441DBD5C1E561438E3A797109D6E4BA4C3 "单击放大")


* 区域3：管理所有者，包的所有者具有包的下载，上传，下架和编辑包tag权限。支持对包所有者进行新增和删除，当包仅剩唯一一个所有者用户时，禁止被删除。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/8rSPhkthTCqrLm1_ptL6zw/zh-cn_image_0000002821823603.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D814A3F90C21954488BA99AEDE2002CAA8C9A91B7C1D6837505DF9967359390E "单击放大")

### 上下架

点击"管理ohpm仓库三方包"按钮，进入仓库管理详情面板，展示所有已上传至ohpm-repo的三方包信息。上下架包含上传三方包、批量上传三方包、单个包下架、批量包下架和搜索三方包功能。

ohpm-repo从6.0.1版本开始，支持批量上传三方包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/RqbjFK9sTU2Wn0Z3o55uDA/zh-cn_image_0000002792863690.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A47FBA6FB06AB23A43B04EBC12B9C13F8F0A64E5ACC3DACD4D1015A09E33145 "单击放大")

* 区域1：上传三方包，点击"上传三方包"按钮，选择本地的三方包文件，将其上传至仓库中，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/rf4FrF9XT6qlrFaxe7vvJg/zh-cn_image_0000002792863704.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F32F0B95A7A2303BD6DDBA7E82E9A00033E28EDC40AD11DE92E705DCD3B7EE8 "单击放大")

* 区域2：批量上传三方包，点击"批量上传三方包"按钮，选择本地的.zip文件，将其上传至仓库中，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/krPmEh3NQRWNomkHhV_U9g/zh-cn_image_0000002793023656.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7C83B8A8CDF5B41D2C3062C759DE0BFA3482A709264FF754481DDBEE1883416 "单击放大")

* 区域3：下架，点击指定包右边的"下架"按钮，进行单个包下架操作，输入下架原因即可完成包的下架，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/OzUjf70UQLyqqJ9wBVqRCQ/zh-cn_image_0000002821743627.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDEEAA5CB7413E5F33EF68D63673959C514108842928A1D7BC80E4E7343AF957 "单击放大")

* 区域4：批量下架，勾选包左边的待选框，点击"批量下架"按钮，能够批量下架已勾选的包，可以通过改变页面底部每页包含的数据值，批量下架更多的包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/_od5W0JHRx22fEDDxsedYw/zh-cn_image_0000002793023690.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=17459E33AAEC4FD2E2438AFA762BE728A96371030ED96539AE6953D1347D5F39 "单击放大")

* 区域5：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选。支持通过Name、Version、Publisher、Author和PublishTime字段筛选包数据。例如筛选出Name带有数字3，版本号大于等于2.0.0，发布人为accessToken1的包，数据筛选效果如下图所示： - Name：支持对包名进行模糊搜索。

  - Version：支持输入最小版本号和最大版本号，进行版本号区间搜索。

  - Publisher：支持对包发布者名称进行模糊搜索。

  - Author：支持对包作者名称进行模糊搜索。

  - PublishTime：支持对包发布时间进行区间搜索。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/u29hfTPFSUyPIZx0acK88w/zh-cn_image_0000002793023648.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=825A2C1271F63A03D545C8FAD171D934693EB96D98CAEC2A48B718B1F243EB34 "单击放大")

### 编辑仓库

**ohpm-repo 6.0.0及以上版本**

从ohpm-repo 6.0.0版本开始，发布策略设置发生变化，支持分别设置标准版本发布策略和先行版本发布策略。标准版本（如1.0.0）和先行版本（如1.0.0-snapshot快照）的定义具体请参考[版本号格式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-version-rules#section1340910343311)。

点击指定仓库的"编辑"图标按钮，进入仓库信息编辑界面，可以修改仓库的Name 、Uplink、可读策略、授权可读白名单、可写策略，授权可写白名单、标准版本发布策略、先行版本发布策略和描述信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/fuIO880FReC76FrB8JhaWA/zh-cn_image_0000002821823617.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=850B05DEDEBB8F0652B0956A644DF0AB8DA6797336C7D6441EFAC061EE17DFF0 "单击放大")

* Name：仓库的名称。当仓库发过包或者已添加授权可读白名单或可写白名单时，禁止修改仓库名。
* Uplink：配置代理仓库地址。其中Uplink为下拉框选择，选项为仓库管理页面的[uplinks](#zh-cn_topic_0000001792256181_uplinks)面板配置的Uplink仓库。
* 可读策略： 分为公开可读和授权可读。当一个仓库被设置为授权可读时，将出现授权可读名单配置项，系统管理员默认具有仓库读和写权限。当仓库设置为公开可读时，所有用户对仓库具有读权限，能够访问仓库中包的信息和下载包；当设置为授权可读时，仅授权可读白名单中用户拥有仓库的读权限。当仓库可读策略设置为授权可读时，可写策略默认选择授权可写，不可修改。
* 授权可读名单：当可读策略选择授权可读时，将出现授权可读名单配置项，能够逐个添加仓库可读用户。授权可读白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 可写策略：分为公开可写和授权可写。当一个仓库被设置为授权可写时，将出现授权可写名单配置项，仅在可写名单中的用户具有仓库的写权限，具有写权限默认具有读权限，系统管理员默认具有仓库读写权限。当仓库设置为公开可写时，所有用户对仓库具有写权限，能够对仓库中的包进行下载，上传，下架和编辑tag操作；当设置为授权可写时，仅授权可写白名单中用户拥有仓库的写权限。
* 授权可写名单：当可写策略选择授权可写时，将出现授权可写名单配置项，能够逐个添加仓库可写用户。授权可写白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 标准版本发布策略：分为禁止同版本覆盖和支持同版本覆盖两种模式，只针对标准版本生效。在禁止同版本覆盖模式下，若尝试向仓库重复发布同一版本的包，系统会报错提示"该三方库已存在此版本"，确保版本唯一性。在支持同版本覆盖模式下，允许重复发布同版本包，新包将直接覆盖旧包，适用于需要持续更新的场景。用户可通过配置灵活选择适合的发布策略。**覆盖操作不可逆，请谨慎选择**。
* 先行版本发布策略：分为禁止同版本覆盖和支持同版本覆盖两种模式，只针对先行版本生效。在禁止同版本覆盖模式下，若尝试向仓库重复发布同一版本的包，系统会报错提示"该三方库已存在此版本"，确保版本唯一性。在支持同版本覆盖模式下，允许重复发布同版本包，新包将直接覆盖旧包，适用于需要持续更新的场景。用户可通过配置灵活选择适合的发布策略。**覆盖操作不可逆，请谨慎选择**。

**ohpm-repo 6.0.0以下版本**

点击指定仓库的"编辑"图标按钮，进入仓库信息编辑界面，可以修改仓库的Name 、Uplink、可读策略、授权可读白名单、可写策略，授权可写白名单、发布策略和描述信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/WZzkBdE6RFK77B43awMChw/zh-cn_image_0000002793023682.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=503FB157802C5F945ABB06457FDAB1D5890B714F2142A6DE3298992D29A87F82 "单击放大")

* Name：仓库的名称。当仓库发过包或者已添加授权可读白名单或可写白名单时，禁止修改仓库名。
* Uplink：配置代理仓库地址。其中Uplink为下拉框选择，选项为仓库管理页面的[uplinks](#zh-cn_topic_0000001792256181_uplinks)面板配置的Uplink仓库。
* 可读策略： 分为公开可读和授权可读。当一个仓库被设置为授权可读时，将出现授权可读名单配置项，系统管理员默认具有仓库读和写权限。当仓库设置为公开可读时，所有用户对仓库具有读权限，能够访问仓库中包的信息和下载包；当设置为授权可读时，仅授权可读白名单中用户拥有仓库的读权限。当仓库可读策略设置为授权可读时，可写策略默认选择授权可写，不可修改。
* 授权可读名单：当可读策略选择授权可读时，将出现授权可读名单配置项，能够逐个添加仓库可读用户。授权可读白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 可写策略：分为公开可写和授权可写。当一个仓库被设置为授权可写时，将出现授权可写名单配置项，仅在可写名单中的用户具有仓库的写权限，具有写权限默认具有读权限，系统管理员默认具有仓库读写权限。当仓库设置为公开可写时，所有用户对仓库具有写权限，能够对仓库中的包进行下载，上传，下架和编辑tag操作；当设置为授权可写时，仅授权可写白名单中用户拥有仓库的写权限。
* 授权可写名单：当可写策略选择授权可写时，将出现授权可写名单配置项，能够逐个添加仓库可写用户。授权可写白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 发布策略：分为禁止同版本覆盖和支持同版本覆盖两种模式。在禁止同版本覆盖模式下，若尝试向仓库重复发布同一版本的包，系统会报错提示"该三方库已存在此版本"，确保版本唯一性。在支持同版本覆盖模式下，允许重复发布同版本包，新包将直接覆盖旧包，适用于需要持续更新的场景。用户可通过配置灵活选择适合的发布策略。**覆盖操作不可逆，请谨慎选择**。

### 删除仓库

点击"删除"图标按钮将删除当前选中的仓库。当仓库下存在上架包时禁止删除仓库，当仅剩最后一个仓库时禁止删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/5wWostfTS0CEt0rQ7Bl4nQ/zh-cn_image_0000002821743591.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EF38E33E124FB2EC0781C47AA930F4ED0BA2E598950D1027BB68A4308AC3B82 "单击放大")

### 新增仓库

**ohpm-repo 6.0.0及以上版本**

点击"+"图标按钮将新增一个仓库，可以对仓库的Name、Uplink、可读策略、可写策略、发布策略和描述信息进行编辑。可读策略默认为公开可读，可写策略默认为公开可写，标准版本（如1.0.0）发布策略默认为禁止同版本覆盖，先行版本（如1.0.0-snapshot快照）发布策略默认为禁止同版本覆盖。最多支持创建20个仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/zNbT3NXKTt2TO6bXg2ovsw/zh-cn_image_0000002792863708.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=755A4A5A00D4C881C2610CF5EB5A1C34B1F2F83D19E60AA4F1ECDB4DE8390074 "单击放大")

**ohpm-repo 6.0.0以下版本**

点击"+"图标按钮将新增一个仓库，可以对仓库的Name、Uplink、可读策略、可写策略、发布策略和描述信息进行编辑。可读策略默认为公开可读，可写策略默认为公开可写，发布策略默认为禁止同版本覆盖。最多支持创建20个仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/M4yqfWyyQFamBgPvYpC8pg/zh-cn_image_0000002821823585.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C973B7267947DC5593E83EADDD76DA604EB8FBA05AD075EBE77190731B4EA0F "单击放大")

## uplinks

uplinks功能可以让当前仓库获取配置的uplink仓库的所有包，若从某个已配置uplink的仓库下载当前仓库中不存在的三方包时，则会通过uplink仓库下载该包，如果访问uplink仓库需要代理，请配置好所需代理信息，uplink页面如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Z_agJq3KQemggCqlYBCUCg/zh-cn_image_0000002792863724.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A3902995448E019E81FFEC19AB7D62FC7DCEF55CE0C5512175C5E5DDA7219F "单击放大")

1. 点击新增按钮，可以创建新的uplink仓库。一旦完成新增uplink仓库的设置，必须前往仓库管理 > 管理仓库 > 编辑页面进行应用，这样该功能才会生效，且ohpm-repo只允许同时配置一个uplink仓库。uplink仓库地址不建议配置为其他ohpm-repo的地址，避免出现仓库A配置uplink为仓库B，仓库B配置uplink为仓库A，导致循环查找问题。 ohpm-repo从6.0.1版本开始，新增uplink证书校验开关（默认开启）。开启状态下，系统将验证HTTPS协议uplink地址的服务器证书，请提前在config.yaml的uplink_ca_files中配置可信CA证书，详见[配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-configuration#zh-cn_topic_0000001745376470_uplink)，关闭开关则跳过证书校验。

   页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/abCvbz6vS1qFuu0TKhElfQ/zh-cn_image_0000002821743611.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=7443E82430DAEDCA861471F01AA0FB4DD8CA097300B399A3EAECE80E6541D21B "单击放大")

2. 点击编辑，可以修改已配置的uplink仓库信息，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/CYncOgNxRyaua5UEdTb8LA/zh-cn_image_0000002821823607.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB1D017993F81DAB4946457D4394873D4A3F5D1F29D2A1BD40E614FC9D354429 "单击放大")

3. 点击删除，可以删除配置的uplink仓库，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/tagEqPwiQayp4JNUotXzGw/zh-cn_image_0000002792863678.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C17994297507798E95405F33096ADA598D5FB017F60F2BB66767348F5BFBED3 "单击放大")

4. 由于搭建的ohpm-repo私仓可能需要通过代理来访问已配置的uplink仓库，因此ohpm-repo提供了代理功能。点击配置代理，可以添加代理信息，页面效果如下图所示： 说明
   >
   > HttpProxy、HttpsProxy和uplinks仓库地址有关，与搭建的代理服务器协议无关。若uplinks仓库地址是http协议，则选择HttpProxy配置代理；若uplinks仓库地址是https协议，则选择HttpsProxy配置代理。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/PUEJ84lRQFqECC1mWdHEIg/zh-cn_image_0000002821823589.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6CDD1A1D116B8C9A2EABBC6C95FF8D9C0C5C84879D2B6DE48B2A029907AFA86 "单击放大")


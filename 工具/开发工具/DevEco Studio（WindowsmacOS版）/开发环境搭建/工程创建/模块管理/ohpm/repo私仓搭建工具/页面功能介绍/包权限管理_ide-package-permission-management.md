# 包权限管理

ohpm-repo从5.3.0版本开始支持配置包级别的权限管理。系统支持对单个三方包配置精细的权限控制，包含包的所有者、包的维护者和包的查看者。

系统管理员在仓库管理页的[包的可见性配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-depot-management#li183931814142614)，能够把包设置为授权可读，并通过[白名单配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-depot-management#li174331117117)，添加包的查看者。当用户在执行下载、上传、下架和编辑Tag标签时，需要同时具有[管理仓库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-depot-management#section8501304122)和包的对应权限，缺一不可。

|包权限角色|操作权限|适用场景|
|:----|:--------------------------------|:---------------------|
|所有者|* 下载包 * 上传新包 * 下架现有包 * 编辑包标签（Tag）|包的管理员，需要所有控制权限|
|维护者|* 下载包 * 上传新包 * 编辑包标签（Tag）|核心开发者，允许更新但不允许删除包（下架包）|
|查看者|* 下载包|仅需访问权限的成员或外部协作者|

在包权限管理页，支持对所拥有的包执行如下操作：管理所有者、管理维护者、转移所有者；对所维护的包执行如下操作：查看所有者、查看维护者。

## 所拥有的包

在所拥有的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 管理所有者。
4. 管理维护者。
5. 转移所有者。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/hv16LfleSoWCsXk6a-EUag/zh-cn_image_0000002821743561.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=57D78B2DCEBB25C088B3773D84EC57ADDDB710C56E20A6D1F68C11815EB1F9C2 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有group3，仓库名为ohpma的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/stSFt0QMSoqKV2EMWmngGg/zh-cn_image_0000002821743567.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ADB50BC42F40C7BFB9AC1AF519F6264E4BE8D431DE3CF483543671168512D8C "单击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/_r2esV15TOK9cpDVpih8SA/zh-cn_image_0000002821743549.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DB9DE94BB0828CE80229704759646F56692074E21E0FC8339BF298035F328A2 "单击放大")

* 区域3：管理所有者，包的所有者具有包的下载、上传、下架和编辑包Tag权限，支持对包所有者进行新增和删除。 当包仅剩唯一一个所有者用户时，禁止删除。当一个用户已经是包的维护者时，禁止被添加为包的所有者。禁止删除当前用户的所有者权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/k-s8pcq9TgGZs8i4xz8Ngg/zh-cn_image_0000002792863644.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=501B22B48F93C4E0B52CB058AE9B3367B6C702ACE728030F3BD63BA2753C29A9 "单击放大")
* 区域4：管理维护者，包的维护者具有包的下载，上传和编辑Tag权限，支持对包维护者进行新增和删除。当一个用户已经是包的所有者时，禁止被添加为包的维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/bqoZ84UjTM-CYmg9bkhxeg/zh-cn_image_0000002821823573.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E67484D4C214680802C4C7B7B18EE7178D0E42FA9798FB9AB2BC4F530875934 "单击放大")

* 区域5：转移所有者，支持当前用户将包的所有者转移给其他非包所有者或维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/z_zvksGTSmCsmKTdmWVTXw/zh-cn_image_0000002792863668.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACFB2017C61C7185AFF638073C06E139C196ECEFF528FB557D8317C9EAAA5BEC "单击放大")

## 所维护的包

在所维护的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 查看包的所有者用户列表。
4. 查看包的维护者用户列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/tmQzcAJrQpWfLGqCED4oPA/zh-cn_image_0000002793023632.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDA1C797250DEF86BC817E91FE1DAD42FCFCC0559E556040D2B463F3D0464412 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有a1，仓库名为ohpm的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Gp_3N43ATkuoK1uvAPD30A/zh-cn_image_0000002792863652.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=91968F55D47FE9BE66D95E14596070536F514C1E2C40CDE2A46F4E7BCC31DAB3 "单击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。
* 区域3：查看包的所有者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/zoZuRD0kQzWyNYrw7c83ug/zh-cn_image_0000002821743555.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=21731A6EEEF59B6C1157830D829DB76A2AE7DED71F4CB9607702F33611DF0CE6 "单击放大")

* 区域4：查看包的维护者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/-B5oXbwCTN2Bhximner35A/zh-cn_image_0000002793023618.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=512590CC304C3F4AB6591C145797C8B27F06CA565B6AE2060CD5CEF1FAA656A6 "单击放大")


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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/x_oaDneGT-C7H_C257Gu4g/zh-cn_image_0000002821743561.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8AF6697C50F5E31252059EDD0D29336C6548C2E1B14DE8F15941621B07FAD8C "点击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有group3，仓库名为ohpma的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/22S8pQdVSySS7afqK2YCnQ/zh-cn_image_0000002821743567.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC5D44EAF722A5743F4F016278401F51F7DE8C82FE08DAADD2ABFA9E09F7D126 "点击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/p3mlkBGzRaKpfiIuLK8zLA/zh-cn_image_0000002821743549.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=746207F9E33B1B37DB9D270304FA34227D341A1827FFD02B840020DC35FF3FAE "点击放大")

* 区域3：管理所有者，包的所有者具有包的下载、上传、下架和编辑包Tag权限，支持对包所有者进行新增和删除。 当包仅剩唯一一个所有者用户时，禁止删除。当一个用户已经是包的维护者时，禁止被添加为包的所有者。禁止删除当前用户的所有者权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/ibbmmyHmTWqpX7Fke18d2Q/zh-cn_image_0000002792863644.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F548E2E58EBC76E4573961D2BA702CC0A46CCE11D3956C17C6B13FAF5BCC102 "点击放大")
* 区域4：管理维护者，包的维护者具有包的下载，上传和编辑Tag权限，支持对包维护者进行新增和删除。当一个用户已经是包的所有者时，禁止被添加为包的维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/IK8_zfBWSWm2hqclmp28Hw/zh-cn_image_0000002821823573.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=634D8AF8E39FE76DE85BCB0B8773100CB3CD0876ED9845FC1EDE5D69D5D3FB6F "点击放大")

* 区域5：转移所有者，支持当前用户将包的所有者转移给其他非包所有者或维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/aXKJKW7rSAeUT10b6SeMgg/zh-cn_image_0000002792863668.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=78CC5966EC8A65C8753E116A29EDDB46473A23D9C04DC7A2A1C0955D4819B4CE "点击放大")

## 所维护的包

在所维护的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 查看包的所有者用户列表。
4. 查看包的维护者用户列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Jw09i7HySw2PC_SRz-jIjA/zh-cn_image_0000002793023632.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=76D18B8455F2F463F865B120D485DB58B1F596F39C2B6CE88F98CE27661EDE36 "点击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有a1，仓库名为ohpm的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/8efEr7ikTOuQCk_kz1X69g/zh-cn_image_0000002792863652.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA94D9C4FA835EEB489DE29086D95D657AEA2C870C2DD6F9005800D658DE028E "点击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。
* 区域3：查看包的所有者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/96UkNSGoROip4lVH5yplLg/zh-cn_image_0000002821743555.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=9797C889AE30B8C715A32CF3952154AA5D6480C1E389ABDB9DCB1041F4CB2F1B "点击放大")

* 区域4：查看包的维护者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/vE6FVfT5TVmEjsyGYjdz-w/zh-cn_image_0000002793023618.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4C565B407253C3364C42484FA26D701EAA1AEA5EABBF1738D0C11BED0923DA0 "点击放大")


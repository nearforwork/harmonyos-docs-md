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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/lKl-ACtRTKeJ_9a95xqLFw/zh-cn_image_0000002821743561.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA8DAC882FF81360F3BFB80A0CE03B8CBC28569E45192A0904CBFFC883AAD158 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有group3，仓库名为ohpma的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/vZKfxKH5QJm-bU0VG4eRDQ/zh-cn_image_0000002821743567.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=B72B9360E6DBDB51CE085AA74EE8BA04AF233C4E91CC64593EFDEDBD7FACCD66 "单击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/b2EliPkNSZu1gPymxKNQfA/zh-cn_image_0000002821743549.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=76C02BBCF2FD1209FE9FE5D2BEF2B7FC661B799FF9FEDACDB5152354BF45C7F7 "单击放大")

* 区域3：管理所有者，包的所有者具有包的下载、上传、下架和编辑包Tag权限，支持对包所有者进行新增和删除。 当包仅剩唯一一个所有者用户时，禁止删除。当一个用户已经是包的维护者时，禁止被添加为包的所有者。禁止删除当前用户的所有者权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/1JW0QutNSuSePgPNd6ncgw/zh-cn_image_0000002792863644.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=C65609C199E1C4367DBEFEC3A4ED6F0A625BA7CDE0FE239A2C464802C0BF0AFA "单击放大")
* 区域4：管理维护者，包的维护者具有包的下载，上传和编辑Tag权限，支持对包维护者进行新增和删除。当一个用户已经是包的所有者时，禁止被添加为包的维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/DOXvbCgAQymYn7-mXAEvvg/zh-cn_image_0000002821823573.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=A68B54623D607F6CC9E717EF4CAAB0D41358E0D8894D47FD2F5F4D3821E2D136 "单击放大")

* 区域5：转移所有者，支持当前用户将包的所有者转移给其他非包所有者或维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/9-Zmz87NQnW8pR5Qo0A_Rw/zh-cn_image_0000002792863668.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFF8F308EE6C7F637600051CA45D98294E4AAC7683B8409401A91B063FB6938D "单击放大")

## 所维护的包

在所维护的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 查看包的所有者用户列表。
4. 查看包的维护者用户列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/vElsAWR1RgO_5kbqUH6Z4w/zh-cn_image_0000002793023632.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=531AA8DB75DF0D026F5F95BF8346B1A276B4EEFB67974D1D8F62C0B4BD040A7F "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有a1，仓库名为ohpm的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/uTnTq2SiT9i8W8dB8j4ltw/zh-cn_image_0000002792863652.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A70A1E144F68FED4F2EACBD64C2E190D4CE67B62CD1B1F691A3C3CE5FFE9DC1 "单击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。
* 区域3：查看包的所有者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/8f0rtCgyQtWBe4veqwpRdw/zh-cn_image_0000002821743555.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=85C7E77A295F77EB362A51CD6394DE5EEF4982BB0BE8BD92AF56C52F14BDE99A "单击放大")

* 区域4：查看包的维护者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/XbFKeVVITAKHL-x2N0tpvg/zh-cn_image_0000002793023618.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D93D5ADA1A91EEBAAB0C2E19C849C5821444165F944AE678B35D0DE62E1F8CA "单击放大")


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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/wbZaQnAuSXa2s4tqFCD7Aw/zh-cn_image_0000002838589691.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1F65B946731F1C694F78AF40A41FAEB9AA848D02C5BE260DCE265F9F0F25648 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有group3，仓库名为ohpma的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/zLN595jETEqJdPSH6FLr-w/zh-cn_image_0000002810589782.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D6D85F5822D1C7E79681A3ACEDFFA6B37EB098EF59DAE50D2ADFF5E3CF6CEA5 "单击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/4Xw0ZYTxQVS-zimIogizNw/zh-cn_image_0000002838709769.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=72645110E214CCB7AA61F23E65FBBBD36A741B9888BE8A614BC21A2CD44398CB "单击放大")

* 区域3：管理所有者，包的所有者具有包的下载、上传、下架和编辑包Tag权限，支持对包所有者进行新增和删除。 当包仅剩唯一一个所有者用户时，禁止删除。当一个用户已经是包的维护者时，禁止被添加为包的所有者。禁止删除当前用户的所有者权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/BCDkdeTLTNu5K2LuI79COQ/zh-cn_image_0000002838709743.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A81D55228E17B0ADA4E50CF9BC26DA367DF8848C6041B26D35CCA283D1852CE "单击放大")
* 区域4：管理维护者，包的维护者具有包的下载，上传和编辑Tag权限，支持对包维护者进行新增和删除。当一个用户已经是包的所有者时，禁止被添加为包的维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/LEukBgIgSBaz_tdsgCKg8w/zh-cn_image_0000002810429788.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E079AC621E1CCED2D35695285CB3DA08956F56E350345061615BD0EBC7638CE "单击放大")

* 区域5：转移所有者，支持当前用户将包的所有者转移给其他非包所有者或维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/nhdDsu9NRLeQZvGm3Q8Piw/zh-cn_image_0000002810589798.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=877E9D5F5ED3229329D3CAB0EA4C3FD2A03A50EE4C8427939EF63CEBDA8B014B "单击放大")

## 所维护的包

在所维护的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 查看包的所有者用户列表。
4. 查看包的维护者用户列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/IpJOj5ohR_-lExJPkKeZ_Q/zh-cn_image_0000002810429774.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=92CE6B8425B37C86C4A16275D13273EDA28E8FEC16140AA0383E6D3F4086A3FE "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有a1，仓库名为ohpm的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/-wBX27iXS9WcYwaDuRWRCA/zh-cn_image_0000002838709709.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFB839F7EFEF52639C99BF53F7BF4C2F02406A5C84B6F85D3655352D2FF229BE "单击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。
* 区域3：查看包的所有者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/2c9Id5d7S9a8uMbH-CCsQQ/zh-cn_image_0000002838589707.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=0759594D666E08B10B346FF7976A83A2FCA37E694086B3E4E4BF17DE4A6B1CD3 "单击放大")

* 区域4：查看包的维护者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/MxUa1xMEScChgnHH27hBFw/zh-cn_image_0000002810429848.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE63F9D0C907639B51C4E652F80C6D07A1FBF759FF2F9A256B5D74107B06C0F5 "单击放大")


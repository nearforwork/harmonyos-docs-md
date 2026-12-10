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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/Ri4jryiCTzC3vgbkYioM4g/zh-cn_image_0000002821743561.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CE3097BA6A49C6C5F540B43923AAEAE7D0962DB7F1569631DEB2CC4C6A35E72 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有group3，仓库名为ohpma的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/r7_XnSmZRMyL6sPUFYhtrQ/zh-cn_image_0000002821743567.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC8A2B74DE4CF26C27456B0E425DB8986A18797EAB42B7D789DAEEA9A3F9EA8F "单击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/fNYel-jkTcKoWA79pS0rdw/zh-cn_image_0000002821743549.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=634941CFCBC7492A5C65AD3A26BD79CD32D09449737AAC2B5C565A4059EDFACC "单击放大")

* 区域3：管理所有者，包的所有者具有包的下载、上传、下架和编辑包Tag权限，支持对包所有者进行新增和删除。 当包仅剩唯一一个所有者用户时，禁止删除。当一个用户已经是包的维护者时，禁止被添加为包的所有者。禁止删除当前用户的所有者权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/w7qNx6t_TWK6601Xwd6ePw/zh-cn_image_0000002792863644.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A03093445B4DAE2F4EB947B8D8BB0121989882B5E759E4809544854A1D6540C9 "单击放大")
* 区域4：管理维护者，包的维护者具有包的下载，上传和编辑Tag权限，支持对包维护者进行新增和删除。当一个用户已经是包的所有者时，禁止被添加为包的维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/o4wzTdB2T5S1kb_znaUI-Q/zh-cn_image_0000002821823573.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA86757282F70BEEF3251BDE7925376FDCB321EB30FDD4E832A333597880D650 "单击放大")

* 区域5：转移所有者，支持当前用户将包的所有者转移给其他非包所有者或维护者。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/lA5CbtqzTqeIYPkIv6TWxg/zh-cn_image_0000002792863668.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BA0BA578B5AFB09A001890B07C9A1CEF8865C29AC4CAF69ACAE90E38CFF7B12 "单击放大")

## 所维护的包

在所维护的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 查看包的所有者用户列表。
4. 查看包的维护者用户列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/VMR1N9noQSOECzvyLOGToA/zh-cn_image_0000002793023632.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB515D1B7471572D0DD7652F6BB4341011C0994DB7C7B835248B1096C8F4CC42 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有a1，仓库名为ohpm的包，数据筛选效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/6a0a-CuYSVOLGIcKenDuWA/zh-cn_image_0000002792863652.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BC198276A62DEAB001A7C35FECB4177407AD0809C8C364A128826C24D77DBC6 "单击放大")

* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。
* 区域3：查看包的所有者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/MJXctPD6S6CgmHpUDeLWjA/zh-cn_image_0000002821743555.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C6C47ED124C807E2E4FE1DDFF846E5D1C641333E969B75AB3EE300251D34A68 "单击放大")

* 区域4：查看包的维护者用户列表。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/dHVIXUapRIerfUfsF1n9Bw/zh-cn_image_0000002793023618.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAF83BCBE25867819D80EBBCA4E5FC2CB1D69A82CD592E9DBD84618343388F06 "单击放大")


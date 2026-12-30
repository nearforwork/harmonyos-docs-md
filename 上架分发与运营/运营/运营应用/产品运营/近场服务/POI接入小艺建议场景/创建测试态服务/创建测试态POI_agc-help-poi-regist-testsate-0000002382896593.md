# 创建测试态POI

> 说明
>
> * 每个应用/元服务最多支持添加2000个POI位置。
> * 批量导入功能仅适用于"全网"使用场景的POI。

## 创建单个POI

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 在左上角的应用列表中选择您的应用/元服务。
3. 若应用类型是HarmonyOS应用，则在左侧菜单栏选择"推广运营 > 增长运营 > 近场服务 > 近场管理"；若应用类型是元服务，则选择"基础服务 > 近场服务 > 近场管理"。
4. 在近场管理主界面，选择"POI管理"页签，然后点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Dh479bHCSfWg81QjrEcPzw/zh-cn_image_0000002754360839.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A95F11207706478D62807B22609F11348D57FF813A3A7EE691B221B20C6BBD6)

5. 在"新建POI"页面，"使用场景"选择"测试"，"位置名称"处输入测试位置关键词，选择您需要的地点，并根据需要设置该POI位置的"位置标识"（需确保在App中全局唯一），然后点击"发布"。发布后，该POI为"已激活"状态，可以被近场服务关联使用。若点击"保存"，该POI为"草稿"状态，将无法被近场服务关联使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Uzev-RzOQxGXYOHiDz42fg/zh-cn_image_0000002719089486.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=17DDD2086CD4C0388468E0D2C8E72E14CEA314651D46AB22D222A85A1CBA9E50 "点击放大")

## （可选）批量导出POI

当您需要检查已创建POI的点位信息是否正确时，为提高效率，可以使用近场服务的批量导出POI功能。您可以一次性导出所有POI，也可以通过POI的位置名称、使用场景、状态筛选出某些POI后进行导出。

1. 进入"POI管理"页面，根据需要筛选需要查看的POI。
   * 在搜索框中输入POI位置名称关键词进行模糊筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/e3tmNsVXRxygOOi5XXxpFw/zh-cn_image_0000002719089102.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=F31897332BB6FDD555BF24A54BDDB1285B01CA9A50B3AE07450787883A7CE4E4 "点击放大")

   * 选择POI的使用场景或状态进行筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/Lrt7jtMyRAGcow-_qebMHw/zh-cn_image_0000002748529009.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=753452E5398C16491786802E78E1B0387B6AA5BFD1913E009B0551B14B820F90 "点击放大")

2. 完成POI筛选后，点击"导出"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/s5X4UyXnQ7uEE5ru701IZA/zh-cn_image_0000002718929198.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C1C0EC1D02F5060E310C05E2566F3636CFB1B6EF56EB723B3F9FBA17964416A "点击放大")

3. 页面顶端显示"导出成功"时，表示POI数据已导出到本地。导出文件以"近场服务POI信息_时间戳.xlsx"格式命名。


# 应用为什么无法进行应用探索测试

若发现应用界面控件无法点击，请使用 DevEco Testing 实用工具中的 UIViewer 打开该应用界面，逐层检查控件树以排查问题。

1. 查看页面控件树，如果仅存在一个节点且最底层组件为XComponent，则不支持进一步遍历。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/iH_lKhVTQzuDpLtg6nvLBA/zh-cn_image_0000002624478984.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=53146BF554382C81A226A0BA94B0CE197E099ECC325EDF4143EF46A629CAA197 "点击放大")

2. 查看该页面的控件树。如果页面中大部分控件的clickable属性为false，则表示这些控件不支持点击或点击无效。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/gGUzPT0AQl-Jc7yLSRfC9Q/zh-cn_image_0000002654798347.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CA5D01E10D9E88881369074F07036DE70151C3D76CF141FA2ED53ADDE930BBB "点击放大")

3. 当前页面的遍历层级限制为8层。如果测试场景的页面层级超过8层，将无法继续遍历。


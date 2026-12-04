# 应用为什么无法进行应用探索测试

若发现应用界面控件无法点击，请使用 DevEco Testing 实用工具中的 UIViewer 打开该应用界面，逐层检查控件树以排查问题。

1. 查看页面控件树，如果仅存在一个节点且最底层组件为XComponent，则不支持进一步遍历。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/iH_lKhVTQzuDpLtg6nvLBA/zh-cn_image_0000002624478984.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=144D72201EE7837C910BA47265B6C58982521A8C2013B9EC3577023CA242B9C1 "点击放大")

2. 查看该页面的控件树。如果页面中大部分控件的clickable属性为false，则表示这些控件不支持点击或点击无效。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/gGUzPT0AQl-Jc7yLSRfC9Q/zh-cn_image_0000002654798347.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=58FA86FFE7812A4EAE20738715505FC0FD6A9427868F844B8F515FD9AE03B293 "点击放大")

3. 当前页面的遍历层级限制为8层。如果测试场景的页面层级超过8层，将无法继续遍历。


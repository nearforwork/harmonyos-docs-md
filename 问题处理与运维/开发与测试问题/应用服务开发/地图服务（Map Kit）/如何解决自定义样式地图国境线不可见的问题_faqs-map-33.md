# 如何解决自定义样式地图国境线不可见的问题

## 问题现象

使用Petal Maps Studio的Night模式预览时有国境线，发布后作为自定义地图在真机上运行，缩小至能见全国时，没有国境线，即肉眼不可见。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/BKrkfOBER4irIhm-CsUNmg/zh-cn_image_0000002658793633.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=F844B548DE36647E08C697D6787102B7DD54D698E020A94F60D7853B9A2335D0 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/mI8EbOLSRhS6GobeyT2zUQ/zh-cn_image_0000002628554266.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=C520C3DC7B2F3C36CB4C8F96E74DA2123D215C1C8CE5E65D680447F88BF3471A "点击放大")

## 解决方案

浏览器中打开[Petal Maps Studio](https://developer.petalmaps.com/console/studio/)，进入Night模式，在左侧目录找到Administrative>Country>Geometry>stroke>color，点击色板修改颜色，建议设置明亮的颜色。发布后在真机上验证，即可看见国境线。

效果图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/psTdBiKdQt-NMDDjUFdNvg/zh-cn_image_0000002658913587.png?HW-CC-KV=V1&HW-CC-Date=20261224T062305Z&HW-CC-Expire=31536000000&HW-CC-Sign=377886BEF550A79CDC4176955131AB6613AAE0643A4A139DEA7584A3CB3E9D25 "点击放大")


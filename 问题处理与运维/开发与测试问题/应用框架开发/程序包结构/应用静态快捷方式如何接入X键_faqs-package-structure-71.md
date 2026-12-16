# 应用静态快捷方式如何接入X键

**现有机制：**

X键当前已经支持将应用的静态快捷方式，添加至X键的九宫格面板，后续用户可以通过单击X键呼出九宫格面板后，点击已添加进来的静态快捷方式图标，快速启动，一键直达。注：当前X键九宫格面板对所有应用开放静态快捷方式，X键双击/长按列表中只对部分应用开放静态快捷方式。

**适用场景：**

应用的功能入口深，操作步骤复杂。

**实现方案：**

应用的静态快捷方式可以接入X键的前提是，应用需要创建自己的静态快捷方式，创建出来的静态快捷方式，在桌面长按应用图标，图标上方会显示静态快捷方式（注：桌面上最多显示4个静态快捷方式），另外X键编辑界面中也会显示（注：X键编辑界面暂不限制应用静态快捷方式的显示数量），并且可以点击快捷方式后面的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/E0Y794SjS6ueKBXnPhLfpw/zh-cn_image_0000002624475872.png?HW-CC-KV=V1&HW-CC-Date=20261216T093735Z&HW-CC-Expire=31536000000&HW-CC-Sign=F26E2AF9F3C745B9A20443940B702D092B833BD4F074B77F1DF50F2A6204710A)图标添加至X键九宫格面板，具体效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/pJj25HNVQ7izdQpmFPYyZA/zh-cn_image_0000002654835177.png?HW-CC-KV=V1&HW-CC-Date=20261216T093735Z&HW-CC-Expire=31536000000&HW-CC-Sign=65FC66867AD2003C76C6942ED5B03067C41070418D0A677A81B2C10ECE010420)

**参考链接：**

[创建应用静态快捷方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/typical-scenario-configuration)


# 多页签组件用法

一、子页签个数允许设置固定个数和绑定变量。

切换子页签数量的类型会导致页签组件的所有子页签内容清空，请提前考虑好页签数量类型，谨慎切换。

点击切换子页签数量模式时，将弹出提示框确认是否更改：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/qQ38yjDlT0CvbpTnysymrA/zh-cn_image_0000002762846839.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=C261C631278B5A9BBE8F351F6B33B35A88C154E61C601C15F5ACE1C347C6BE07 "点击放大")

1、固定个数

需要手动输入每个子页签的名称，点击编辑按钮可以配置子页签的交互属性和图标内容，图标内容非必填。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/QyFRz_rFRgmYrBl3AQMZjQ/zh-cn_image_0000002763006723.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=432D0EA6F111BF8F37457CECB0C2C271A022A424F0D8BE6F10F1E1B846CD2D20 "点击放大")

允许每个子页签下配置不同的内容，拖入组件配置即可，点击切换按钮，可以切换当前编辑的子页签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/_yBQ00m1QEaayYmZgICiCw/zh-cn_image_0000002733447198.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=314F0750F99CDB2BF0A10680B2C2E80A896BA6E3F15158567519D611AC61FD7B "点击放大")

允许删除和新增子页签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/3IN6aRvQQnejqe53A3pt7g/zh-cn_image_0000002733287320.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CE396E586B91CCA85972500AA1D536C1B55947792EEEB44461F48FE76164CCB "点击放大")

默认选中子页签指的是卡片在端侧展示的时候的初始子页签，仅用于下发给端侧的字段，不影响云侧显示。

2、绑定变量

整个页签绑定一个数组变量，然后每个子页签的名称、可交互属性、图标、子页签具体内容绑定数组里的子元素的属性，类似列表，每个子页签的构成组件完全相同，具体值不同。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/qq90hTqtRiKTCb5kyjiFyA/zh-cn_image_0000002762846841.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=46D64EDA98665CAB62DC2C9A98717EBE1ECF7F62DEBD6E93081A2D3C8C3DE992 "点击放大")

编辑子页签选框，等同于固定个数类型的切换按钮，用于切换不同的子页签预览。

默认选中子页签，等同于固定个数的默认选中子页签，用于卡片在端侧展示的时候的初始子页签，仅用于下发给端侧的字段，不影响云侧显示。

二、组件配置

1、胶囊型和下划线型

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/mJk5UsIzQfm2wP5o2uEJew/zh-cn_image_0000002763006725.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=41FB231BC822A469094638FBE51A957F535FA3D51E505E92AC3817DD125353DA "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/w7dRM2S0Q7qoEu8vDphtZQ/zh-cn_image_0000002733447200.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D5D4C738EC209E0D3F8A1FC69AD57CB4B33E6B541A169CFE94982151D1738DC "点击放大")

胶囊型允许配置选中和未选中时的填充颜色、边框颜色、字体颜色，类似标签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/yn7EcnfeRQeGKz0mgVpLaw/zh-cn_image_0000002733287322.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=7653CD2805FF6B4FF987225908D152160731B710E2413691243C86014CDC9EE9 "点击放大")

下划线型只允许配置选中和未选中时的字体颜色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/HOustPZRQ_2W23x0mA5Z6Q/zh-cn_image_0000002762846843.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE91AF372B416F2DA040FAD82AA0717E9ED0265C9B1A1ABF3DBF277E54C33403 "点击放大")

2、背景颜色

指的是整个子页签的背景颜色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/Qv1BppNnTX--xLh5_Y0yzA/zh-cn_image_0000002763006727.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=04D8DB99FE9801DA8DDEB77AB10D116A64D1ADD711A6DE2FF301E4ED9C03A1CF "点击放大")


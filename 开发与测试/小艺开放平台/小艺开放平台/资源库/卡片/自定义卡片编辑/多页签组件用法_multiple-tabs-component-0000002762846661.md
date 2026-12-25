# 多页签组件用法

一、子页签个数允许设置固定个数和绑定变量。

切换子页签数量的类型会导致页签组件的所有子页签内容清空，请提前考虑好页签数量类型，谨慎切换。

点击切换子页签数量模式时，将弹出提示框确认是否更改：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/qQ38yjDlT0CvbpTnysymrA/zh-cn_image_0000002762846839.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=8043AFFFC8964DA72BDE20804D1CA6690345C43E6D4DDC99C7DFC970074FBBE3 "点击放大")

1、固定个数

需要手动输入每个子页签的名称，点击编辑按钮可以配置子页签的交互属性和图标内容，图标内容非必填。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/QyFRz_rFRgmYrBl3AQMZjQ/zh-cn_image_0000002763006723.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BF79B738A046DDF672393555065289E8D461C007A10DB99E4D0D940D0E6D89A "点击放大")

允许每个子页签下配置不同的内容，拖入组件配置即可，点击切换按钮，可以切换当前编辑的子页签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/_yBQ00m1QEaayYmZgICiCw/zh-cn_image_0000002733447198.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=63654C0A90F05E284E75F752CA39C53C48342350816094628018557FAAA2C7AD "点击放大")

允许删除和新增子页签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/3IN6aRvQQnejqe53A3pt7g/zh-cn_image_0000002733287320.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=83FB5EB10283B70905D65A81C5B49EE4EE5F4F7A016798EF914258E9D448D27D "点击放大")

默认选中子页签指的是卡片在端侧展示的时候的初始子页签，仅用于下发给端侧的字段，不影响云侧显示。

2、绑定变量

整个页签绑定一个数组变量，然后每个子页签的名称、可交互属性、图标、子页签具体内容绑定数组里的子元素的属性，类似列表，每个子页签的构成组件完全相同，具体值不同。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/qq90hTqtRiKTCb5kyjiFyA/zh-cn_image_0000002762846841.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E8B79CB4EEBF1A5F44A9938B8BCECA91B3D496FD2C2A4A03B357F0AC6BFFB79 "点击放大")

编辑子页签选框，等同于固定个数类型的切换按钮，用于切换不同的子页签预览。

默认选中子页签，等同于固定个数的默认选中子页签，用于卡片在端侧展示的时候的初始子页签，仅用于下发给端侧的字段，不影响云侧显示。

二、组件配置

1、胶囊型和下划线型

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/mJk5UsIzQfm2wP5o2uEJew/zh-cn_image_0000002763006725.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CF8F2FB3356CEEFC87C44CB13B361C9ED6117D70D33EC03860961D3C7C9E4CD "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/w7dRM2S0Q7qoEu8vDphtZQ/zh-cn_image_0000002733447200.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=7498715A36E0291DE1A739170E2958EA83924C0810207C1DFA4922A613088836 "点击放大")

胶囊型允许配置选中和未选中时的填充颜色、边框颜色、字体颜色，类似标签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/yn7EcnfeRQeGKz0mgVpLaw/zh-cn_image_0000002733287322.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0FF943B9D6D6CB1AC6A881791705A4C132A9A6DDC390A12F9DAED4884819BD4 "点击放大")

下划线型只允许配置选中和未选中时的字体颜色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/HOustPZRQ_2W23x0mA5Z6Q/zh-cn_image_0000002762846843.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=8503A576EC742F07470782E2886E208B05ED936776A80D04B77D5C43CFAC13AA "点击放大")

2、背景颜色

指的是整个子页签的背景颜色。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/Qv1BppNnTX--xLh5_Y0yzA/zh-cn_image_0000002763006727.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=84842E7B4AA8E1BADE1577CF1CA0691A794820A3619F24AD4D2C2ECC43EBDB3F "点击放大")


# 查看ArkUI状态变量

从DevEco Studio 6.0.2 Beta1版本开始，支持在调试时查看ArkUI状态变量的实时变化情况。

在调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/qJD335HvRXyPxkEdMw18uw/zh-cn_image_0000002793022614.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9119CB0AE0A54EC4290BBBF243B9711081EA715489F16F3F7BC44F49BF96349)，勾选**ArkUI State**，打开ArkUI状态变量面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/i9sgdwiYSq-lK7GktegkEQ/zh-cn_image_0000002793022616.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A8C58FB0805F14DFC1F73B8DD290781EDDCFAB0E3091FBB4121110A148DCE83)

状态变量面板分为总览（Summary）和当前值（Current Value）两个子面板：

* 总览面板显示了当前应用运行时，状态变量更新的总体情况，包含了状态变量的名称、更新次数、装饰器类型、所属组件、所属类、当前值。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/g8ONaLFtQte-uSITnL7BXQ/zh-cn_image_0000002821742559.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=81E8CAA0CD9DC524060FCC4E6B871DCB14C12A4225FF39CB988BF5F57A857A1D)

* 当前值面板记录了状态变量实时变化的数据，包含了状态变量的更新时间、名称、所属组件、所属类、装饰器类型、当前值、影响的组件数量。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/KixPzsQESI-wyL_PZI8JIQ/zh-cn_image_0000002821822551.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=547B299ACB41F2CEB618FF19EF5CE6C54AE137762CD8FD8EEAA7663DD1E315B4)当点击右侧的箭头时，新弹出的面板将显示当前选中状态变量影响的组件列表，包含影响组件的组件名、组件ID、是否为自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/zDsTbRjGSdSFEhGIKI1IKQ/zh-cn_image_0000002793022610.png?HW-CC-KV=V1&HW-CC-Date=20261128T013707Z&HW-CC-Expire=31536000000&HW-CC-Sign=433DCA4C653E5BF329DBAD3506A28561A7A2277795E52AA02F8076803424F33F)

> 说明
>
> * 打开状态变量面板后才会开始监听状态变量的更新，因此，无法查看面板打开前状态变量的更新情况。
> * 同一次调试过程中，关闭状态变量面板不会清空之前的数据，当前值面板最多展示1000条数据，超过限制后，仅展示最新的1000条数据。


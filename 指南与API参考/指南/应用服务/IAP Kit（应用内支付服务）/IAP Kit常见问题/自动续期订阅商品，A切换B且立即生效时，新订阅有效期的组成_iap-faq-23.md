# 自动续期订阅商品，A切换B且立即生效时，新订阅有效期的组成

订阅在发生切换且立即生效时，原订阅的剩余权益价值会自动按照比例，折算并叠加至新订阅。所以，切换后订阅有效期的组成 = 原订阅剩余权益的折算时间 + 新订阅原本的周期时间。

比如，某个用户首先购买了订阅A（普通会员，20元/30天），使用了15天后，切换成同订阅组下的订阅B（高级会员，60元/30天）。切换时，A订阅剩余权益自动按比例折算，折算至B订阅的时间为5天。则切换后，B订阅有效期的天数 = 5天 + 30天 = 35天。

时间轴（MM/dd）如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/Scv3JiHxRY2rSS4NkpNXGA/zh-cn_image_0000002810524922.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=A13EC4ECCC5FD119553AEC256F2650D49445E43DE6F4531DEADA65DDDF21D519)

对于沙盒环境，按照生产1天 = 沙盒10s换算，等效时间轴（hh:mm:ss）如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/ZvMXSk1LSSSnpy3MoiGeXA/zh-cn_image_0000002838484855.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=14B5110149A24EE7979A98E249A1CB944620AA10584131CF4DDCD98A0BD022B8)


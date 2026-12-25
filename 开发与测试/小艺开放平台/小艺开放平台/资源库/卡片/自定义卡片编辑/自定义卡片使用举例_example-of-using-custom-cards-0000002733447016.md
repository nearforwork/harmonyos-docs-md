# 自定义卡片使用举例

**华为商城卡片**

构建思路：将卡片分为顶部栏和商品栏上下两部分依次绘制

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/RFiLXRl0SX-OVB8JO1KEnQ/zh-cn_image_0000002733447130.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F67EF789BA9C772DFA498CAA48B78F44C30AF4CED4F6D95FE1F205CD10DB153 "点击放大")

**顶部栏效果实现**

框架搭建效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Two5oWAnRJGQ26kJalowYQ/zh-cn_image_0000002733287256.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3866F095456FCF0A63CC04F6CD01DD08BC035AD7D3B1320D3D20813D20278ABA "点击放大")

框架搭建实现步骤

1、选择外层行布局（将元素横向排列的容器），在右侧属性栏中内部组件位置找到水平对齐方式，选择两端对齐。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/3xXh-lvcQg2k-68mlZ6D0Q/zh-cn_image_0000002762846773.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=84AEB35569E524213C48C9551A16BDB08B638D05548104A602E834280EC9D19B "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/uAf5DwIiTC2ISAXWhkZ51A/zh-cn_image_0000002763006659.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ADB5A746020267530C1F74C595D15A8417F24C5DB6178D5F8851B23CAAB90C6 "点击放大")

2、插入新的行布局，在其内依次插入图片组件和文本组件后，宽高设为自动。再次插入新的行布局，依次插入文本组件和图标组件，将其宽高设为自动。

（将行布局作为容器，把两个基础组件绑定为一个小单元）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/iGun2rXxTuKjZUN1Bz1R6w/zh-cn_image_0000002733447132.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EEF59FC88A409D5D01D8319BBD2684FBE5B6BE5B92D22058E7EC4AA6C4F5C93 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/KZJ62bjgSpqgdlNOVxguGQ/zh-cn_image_0000002733287258.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AE857F02BD8D31C6DABDABDF6157ACBC367AEC8D31B5B4CC14C30EAEEA201E8 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/yOvwOsNNRJSuQk05CbSJMg/zh-cn_image_0000002762846775.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A7DA587F80325727460F8C6829D0001E6DD398812DE74A11F4AAC4CE11D18CF "点击放大")

3、然后将上述三个行布局内边距设为0。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/mrAPZprhRvy_xdyXi_Y88g/zh-cn_image_0000002763006661.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD4ACE71C936B20892C63C45CE055BE7AB50F71990DBD3D50CFA67AB331DDBF "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/6nQqzVNgRTiNB5M0L2io5Q/zh-cn_image_0000002733447136.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1F51BB27EC1752D67781D3516347705E6BAEB64CB370F40BA3185D1F25548EF "点击放大")

样式配置效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/WANUdooyQm-yHAfzXdKLVQ/zh-cn_image_0000002733287260.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB91A5EB289CF07D4DFFA56F4B7AE7A218F07E6157D098D64B35B761954CDA99 "点击放大")

样式配置实现步骤

1、通过变量绑定的方式，给图片组件绑上变量globalContent.logo对应的图片地址

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/qemNBJIRTxOc8nGoc5vHgg/zh-cn_image_0000002762846777.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=C805E657EE3B3800687361BA8A4F2565ADE78D0BEFDC711B1ABFD01045F2AB59 "点击放大")

2、进行样式配置，图片尺寸选择自定义、宽高比选择1:1、宽度设为20px、图片缩放类型为等比缩放。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Y3UH8oedRF2mmKagTaOR3w/zh-cn_image_0000002763006663.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAB7618CA7B65513BC4E3A8C533D2FC192DB43F5169446E5DCC123F35B8D8C4B "点击放大")

3、文本组件"商城"：字体大小：12、字体粗细：700、不透明度：100%；文本组件"更多"：字体大小：10、字体粗细：500、不透明度：60%。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/Pj_0_8oAT5uYfW5HA-ltsw/zh-cn_image_0000002733447138.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D2EA68EB86EA78316A445C41AF1B3C57ADE9F960273E4279045D19720855947 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/QQYY6gXMS3SBc_h8V2hc-w/zh-cn_image_0000002733287262.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DB2ED94751AB8BE475C2DFA3EC453C05B5E55164818535C0E9E53CEF1C81C97 "点击放大")

4、图标标签："向右"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/uDSGIScgT4GvXuZJUnJx1w/zh-cn_image_0000002762846779.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=058856E6D3185729BC23D21E7C42B0FC38017443950E7F95EEA51E260246185F "点击放大")

**技巧：组件间距设置方法**

1、在行布局组件的默认设置下，可能会出现这种组件间距过小而影响视觉体验的情况：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/-I_Rei_ERz6FmbYKpY4aOA/zh-cn_image_0000002763006665.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=910DB55C2A53AF1647EC1CC19BC6ED8EE8655BDE0A7A7A1BD51ECEEE0B19F600 "点击放大")

此时，您可以通过改变该行布局组件的组件间距属性来调整相关效果。首先，在画布或结构页面中选中该行布局组件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/91Bew1apTYSLL2Xkqulvbw/zh-cn_image_0000002733447140.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DAC5CE5C392044B8E56169F163401B752063942CF5A9BBDB1EC5023A32E9505 "点击放大")

行布局设置组件间距为4，图片组件和文本组件外边距设为0，即可改善视觉效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ZYLq6Yw8RNOzyaNBQTIF6w/zh-cn_image_0000002733287264.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FB63F8A7D46BC2537C44649EBCA058EB878DAD937F6A0BEB07AB0954833A615 "点击放大")

2、类似的，将右侧的行布局组件设置为组件间距为0，图片组件的右侧外间距设为2，或者文本组件左侧外间距设为6（由于标签组件左右有留白，间距为2的效果大于第一点间距为4的效果）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/_ZbN_pmtSGi1jwqfgqwevA/zh-cn_image_0000002762846781.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDBDA4D07C9926269F4B35F1BFC093B85CF88A5BDA2CD67479F85E2D33099E11 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/IpM-Vo_PRDKIjxihTd3KlQ/zh-cn_image_0000002763006667.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F5B508A29404FAB68F02B2A19C28A7EE7352649BFB8B597A7C6312D46CC97E1 "点击放大")

**商品栏效果实现**

1、动态列表组件的视觉效果与绑定的数组变量有关。例如，在变量页面选择添加变量选项，创建一个有3项内容的数组变量：

```json
"listContent": [
    {
        "button3":"购买",
        "listLeftImage": "https://res.vmallres.com/pimages//uomcdn/CN/pms/202404/gbom/6942103121098/800_800_E02C87D685D08071877D20E410E8A04Emp.png",
        "listMainTitle": "HUAWEI Pura 70 Ultra",
        "listSubTitle1Sub1": "超聚光伸缩摄像头，超高速风驰闪拍，双卫星通信",
        "listSubTitle2Sub1": "新品",
        "listSubTitle2Sub2": "12期0分期利息",
        "listSubTitle2Sub3": "赠积分",
        "listSubTitle3Sub1": "￥9999.0"
    },
    {
        "button3":"购买",
        "listLeftImage": "https://res1.vmallres.com/pimages/uomcdn/CN/pms/202404/gbom/6942103121081/800_800_E01463FFB1D9208814652C56045C5234mp.png",
        "listMainTitle": "HUAWEI Pura 70 Ultra",
        "listSubTitle1Sub1": "超聚光伸缩摄像头，超高速风驰闪拍，双卫星通信",
        "listSubTitle2Sub1": "新品",
        "listSubTitle2Sub2": "12期0分期利息",
        "listSubTitle2Sub3": "赠积分",
        "listSubTitle3Sub1": "￥9999.0"
    },
    {
        "button3":"购买",
        "listLeftImage": "https://res.vmallres.com/pimages//uomcdn/CN/pms/202404/gbom/6942103120374/800_800_606AD050130CDD9F17DBBB7EECDD9B4Amp.png",
        "listMainTitle": "HUAWEI Pura 70",
        "listSubTitle1Sub1": "超高速风驰闪拍，第二代昆仑玻璃，双超级快充",
        "listSubTitle2Sub1": "新品",
        "listSubTitle2Sub2": "12期0分期利息",
        "listSubTitle2Sub3": "赠积分",
        "listSubTitle3Sub1": "￥5999.0"
    }
]
```

然后为动态列表组件绑定该数组变量，系统便会自动遍历数组并绘制对应的动态列表组件，其中动态列表的区块数量与数组长度相同：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/tEOQy-b3QGW-oH2SEgFLUw/zh-cn_image_0000002733447142.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC14D19F8CFC8A7D1337E7027AFAADCE99A4069BE1A74985F2FD66FF6DFCC582 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/7dJUoneUSGuNFcZfVz4QuQ/zh-cn_image_0000002733287266.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B6A257DDF62BDB5F792F2893C9C1397F60A69A72211CADAD6DD5D55283E7539 "点击放大")

2、给图片组件绑定对应的变量，由于listContent数组中，每项的listLeftImage的内容不同，因此系统生成卡片时，每一区块中的图片组件会对应地根据不同的图片地址生成对应的图片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/XIXQLbbeS2uN-9qYtQpTqQ/zh-cn_image_0000002762846783.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDC1CDF868BE41E2013C93500BB035CB5C190306ADAF3A202858A11160824C13 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/uKNj8J00QxqeauggWMFqeQ/zh-cn_image_0000002763006669.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5BE146FEBB4BAD05BE76F1CE386985C59677417B0B973285838075FE8389859 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/nbUHPtKsR223hEgMDrXi0g/zh-cn_image_0000002733447144.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=E431FF258AC97360EF41819326EC2BF2C56977D16DD10BDB0BB24EB5F8FE69C3 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/L-tTSpSVQy6I4GXCQMIfTw/zh-cn_image_0000002733287268.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D94730AEAC445041D468FC82412B437EC64087018A1E5205B61BEC209344A602 "点击放大")

3、标签组件可设置圆角大小，左上和左下圆角为20、右上和右下圆角为4，根据需求来调整。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/PLo9ENjqREmVG_DkQD_aAA/zh-cn_image_0000002762846785.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B8A017E6765C60BFE67D71B8767B613EFE075A485CF7A3FB934D5A6E40F7FB2 "点击放大")

4、选择需要复制的组件，点击+按钮，再更换文本内容，能够提高开发效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/wbqObv0QTv-1WrASCXzGGQ/zh-cn_image_0000002763006671.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BACE2DE4283EAC5EE9913D5FEADC49BB01208DC16120517B615744808D8B9A4 "点击放大")


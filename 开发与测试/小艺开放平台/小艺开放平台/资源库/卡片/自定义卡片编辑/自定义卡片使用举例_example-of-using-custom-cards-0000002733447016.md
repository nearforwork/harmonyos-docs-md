# 自定义卡片使用举例

**华为商城卡片**

构建思路：将卡片分为顶部栏和商品栏上下两部分依次绘制

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/RFiLXRl0SX-OVB8JO1KEnQ/zh-cn_image_0000002733447130.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DCDFD8D99F65D005899FE12F99F5EBAAF0430068BE50F336D198D1A185B1A69 "点击放大")

**顶部栏效果实现**

框架搭建效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Two5oWAnRJGQ26kJalowYQ/zh-cn_image_0000002733287256.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E47333FCAD0085336D966CD55F889E7B69B7DF508B7E190429A61148DA06513 "点击放大")

框架搭建实现步骤

1、选择外层行布局（将元素横向排列的容器），在右侧属性栏中内部组件位置找到水平对齐方式，选择两端对齐。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/3xXh-lvcQg2k-68mlZ6D0Q/zh-cn_image_0000002762846773.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F42B657A956CE6C7E09980ABECBBD3E857F51D54D7297B29613C23E4D4552C8 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/uAf5DwIiTC2ISAXWhkZ51A/zh-cn_image_0000002763006659.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2790079BFFAD5C3067ADC277EFC0BEE25ACC00CC9C1F61BFE022A93F7D2E332F "点击放大")

2、插入新的行布局，在其内依次插入图片组件和文本组件后，宽高设为自动。再次插入新的行布局，依次插入文本组件和图标组件，将其宽高设为自动。

（将行布局作为容器，把两个基础组件绑定为一个小单元）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/iGun2rXxTuKjZUN1Bz1R6w/zh-cn_image_0000002733447132.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C4066F515BAB5C6B43ABDB658635D779D9C40A53694581233AE57D0B647E32C "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/KZJ62bjgSpqgdlNOVxguGQ/zh-cn_image_0000002733287258.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=80E6442830585F5A968094B7CD589AEEBFB1E3187E3CE3F87F6FDA44A8E6D83E "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/yOvwOsNNRJSuQk05CbSJMg/zh-cn_image_0000002762846775.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A839F5D22CD67C54803BDCCF1FC94B28439F251D1B20E0A1D4E556524EFED48 "点击放大")

3、然后将上述三个行布局内边距设为0。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/mrAPZprhRvy_xdyXi_Y88g/zh-cn_image_0000002763006661.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDD4379D6EEE515D4BA4AE526B85DD77B17BF608B71FC2B17CBC6088E1DD4D7B "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/6nQqzVNgRTiNB5M0L2io5Q/zh-cn_image_0000002733447136.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=006437C891633B8C6DFB2EA0D9F6323E70B02F46D518AA8CEC0A44D574506354 "点击放大")

样式配置效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/WANUdooyQm-yHAfzXdKLVQ/zh-cn_image_0000002733287260.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA895A45D56142DD4B9859212DF10DAE530DF27524716FFB32F0CCE1A7408E42 "点击放大")

样式配置实现步骤

1、通过变量绑定的方式，给图片组件绑上变量globalContent.logo对应的图片地址

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/qemNBJIRTxOc8nGoc5vHgg/zh-cn_image_0000002762846777.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=6136753D7727FC03C5D124BB3C111545F7C0C5E776A27B5C9FC4801FA512E210 "点击放大")

2、进行样式配置，图片尺寸选择自定义、宽高比选择1:1、宽度设为20px、图片缩放类型为等比缩放。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Y3UH8oedRF2mmKagTaOR3w/zh-cn_image_0000002763006663.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7B36A0B22EB7F9F106DBBB80619AE9337BBE39BECDE52A1B0A0FAC71A211AFD "点击放大")

3、文本组件"商城"：字体大小：12、字体粗细：700、不透明度：100%；文本组件"更多"：字体大小：10、字体粗细：500、不透明度：60%。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/Pj_0_8oAT5uYfW5HA-ltsw/zh-cn_image_0000002733447138.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=777FDC3B4837B1E6E813FCBF1A2861F1D865F6CF9111014504E82FEB3A7B1BF7 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/QQYY6gXMS3SBc_h8V2hc-w/zh-cn_image_0000002733287262.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=39DCF660866EDDA51F11F13073CE0E880757FA131BC934902B753929E5435E7B "点击放大")

4、图标标签："向右"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/uDSGIScgT4GvXuZJUnJx1w/zh-cn_image_0000002762846779.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCCCE84652C052FC38745C71285857CFC5969E9503EF1278D7C5C650CAB56CFC "点击放大")

**技巧：组件间距设置方法**

1、在行布局组件的默认设置下，可能会出现这种组件间距过小而影响视觉体验的情况：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/-I_Rei_ERz6FmbYKpY4aOA/zh-cn_image_0000002763006665.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=C868682DA39CECF456BA6EE2D28B1AB373B40B8D36BED9A8C2E0A901F6C58305 "点击放大")

此时，您可以通过改变该行布局组件的组件间距属性来调整相关效果。首先，在画布或结构页面中选中该行布局组件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/91Bew1apTYSLL2Xkqulvbw/zh-cn_image_0000002733447140.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=79B1441B22636EC13808392F70F2B14454A7BC635015EA973DE84820381975A1 "点击放大")

行布局设置组件间距为4，图片组件和文本组件外边距设为0，即可改善视觉效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ZYLq6Yw8RNOzyaNBQTIF6w/zh-cn_image_0000002733287264.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=D18EE0A111BD8E51D917899EF1F4918649F63351E4D05906CFC61E2D8F4444ED "点击放大")

2、类似的，将右侧的行布局组件设置为组件间距为0，图片组件的右侧外间距设为2，或者文本组件左侧外间距设为6（由于标签组件左右有留白，间距为2的效果大于第一点间距为4的效果）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/_ZbN_pmtSGi1jwqfgqwevA/zh-cn_image_0000002762846781.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=20715423A5D008B51DFA18B2FC3A3683FF43DDBEFF6E19A39E002EFB3DA6DEB5 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/IpM-Vo_PRDKIjxihTd3KlQ/zh-cn_image_0000002763006667.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=09137B01B34389AD6CF9609C3C3178D3DF52930A7FAD752FD608C24282A70973 "点击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/tEOQy-b3QGW-oH2SEgFLUw/zh-cn_image_0000002733447142.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEC8461DF7F964819151AC9319BF1F9C825F90ABB195D4EF009F1A7CFEF74252 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/7dJUoneUSGuNFcZfVz4QuQ/zh-cn_image_0000002733287266.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=447F8BB31CEDECF3191C71C518B5642481D14A078DB91A1D7C6B524AE9333039 "点击放大")

2、给图片组件绑定对应的变量，由于listContent数组中，每项的listLeftImage的内容不同，因此系统生成卡片时，每一区块中的图片组件会对应地根据不同的图片地址生成对应的图片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/XIXQLbbeS2uN-9qYtQpTqQ/zh-cn_image_0000002762846783.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=361A1CB6F8001BA072DD0E98CD190D8251D734287B93EAAFF87996191B311DC0 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/uKNj8J00QxqeauggWMFqeQ/zh-cn_image_0000002763006669.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=F14139F0B4D3834E85B4C84CBA4C1FEECDE3C82FD3827A213F3D990DBD3E9D80 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/nbUHPtKsR223hEgMDrXi0g/zh-cn_image_0000002733447144.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=856E4E89E012748DC35ED33B9CC6E504351CFDF7813F2029F0B0CF6018BADB3C "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/L-tTSpSVQy6I4GXCQMIfTw/zh-cn_image_0000002733287268.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=E503142FDBCBFAE69502D5F0793F242770487F926BC7FA54ACFA275368A463D7 "点击放大")

3、标签组件可设置圆角大小，左上和左下圆角为20、右上和右下圆角为4，根据需求来调整。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/PLo9ENjqREmVG_DkQD_aAA/zh-cn_image_0000002762846785.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EADFF41A0BCC18ED5849D74C47443A5BD35E63FE38EFA449203C7A3958CA9FA "点击放大")

4、选择需要复制的组件，点击+按钮，再更换文本内容，能够提高开发效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/wbqObv0QTv-1WrASCXzGGQ/zh-cn_image_0000002763006671.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=D80E28FC748D99664A26E91140DCAE37572239C11EAFECF60D68F01AE88C17F6 "点击放大")


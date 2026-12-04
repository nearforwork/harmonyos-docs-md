# 间隔参数

间隔是 UI 设计中用于控制界面元素与元素、元素与容器之间空白距离的布局规范，用于定义界面的疏密关系、呼吸空间与视觉层次。

在视觉与体验上，合理的间隔能够塑造清晰有序的界面结构，核心作用包括梳理模块边界、避免视觉杂乱，引导自然顺畅的视觉流，明确信息阅读优先级，提升内容可读性与视觉舒适度。

通过统一间距数值规范，可以保证多页面、多组件风格高度一致，强化整体设计的秩序感与专业度，是构建规整、易用界面的基础布局属性。

## 间隔使用规则

**遵循统一栅格体系**：界面内所有间距优先使用固定基数的倍数（如 4vp、8vp 体系），避免随意数值，以保证全平台、全页面视觉统一。

**按照层级区分间距**：大小信息层级越高、独立性越强，间距越大；同级元素间距保持一致，上下级内容间距逐级区分，让视觉层次自然清晰。

**同类元素间距一致**：相同类型组件、相同场景的间距保持统一，如按钮组间距、列表间距、卡片间距等，减少用户认知负担。

**屏幕边缘间距固定**：规范界面内容与屏幕边缘、保留固定安全边距，避免内容贴边，提升握持与阅读舒适度，同时适配不同设备尺寸。

## 常用间隔类型

**屏幕边缘间隔**：指界面元素与屏幕四周边缘的留白距离，即外边距（margin），可结合产品定位与使用场景，统一调整界面整体留白尺度。

**元素间间隔**：指界面内各类视觉控件、功能组件、图标按钮、卡片模块等元素之间的留白距离，是平衡页面布局层级、区分功能模块、优化视觉节奏的核心基础规范。

**文本间间隔**：指界面内不同文本内容（如多行文字、功能说明文字、标题与正文等）之间的留白距离，合理设置可提升文字阅读舒适度与页面整洁度。

## 多设备屏幕边缘间隔尺寸

HarmonyOS 针对手机、平板、折叠设备、PC 等不同终端，分别定义标准化屏幕四边外边距（margin）数值，图例请参阅[系统安全区](https://developer.huawei.com/consumer/cn/doc/design-guides/design-layout-basics-0000001795579413#section167383215015)

|-------------|------|-------|------|-------|------|------|--------|--------|
|**间隔类型**|**手机**|**折叠屏**|**平板**|**智慧屏**|**穿戴**|**PC**|**智能座舱**|**场景**|
|屏幕边缘间隔/margin|16vp|24vp|32vp|48vp|26vp|40vp|48vp|屏幕左右两侧边距|
|屏幕边缘间隔/margin|36vp|36vp|36vp|27vp|20vp|/|/|屏幕顶部边距|
|屏幕边缘间隔/margin|28vp|28vp|28vp|27vp|20vp|/|/|屏幕底部边距|

## 多设备间隔使用场景示例

结合泛手机、智慧屏、穿戴设备等多类终端设备，抽取系统中常用的几个间隔，分别展示不同使用场景下的元素间间隔与文本间间隔应用示例，直观呈现跨设备间距规范的落地效果。

### 泛手机

**元素间间隔**

卡片之间的间隔，12vp。

控件间上下方向较大间隔，一般用于有明显边界元素间间隔，16vp。

控件间上下方向普通间隔，一般用于无明显边界元素间间隔，8vp。

控件间左右方向较大间隔，一般用于有明显边界元素间间隔，16vp。

控件间左右方向普通间隔，一般用于无明显边界元素间间隔，8vp。

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/PqbaFksTT3qvqT1-UK1nVA/zh-cn_image_0000002563879404.jpg?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AD6D5CEF704AEF295D63443F50289895C69EAD69FC9CA2AC266F531CC9EB71E "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/4bDxmhELQvW7QcnVJ6NHTg/zh-cn_image_0000002594443231.jpg?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=6593D8A9264A29FD3C2CD320E374275F442425A99E5D3ED5FC82D3F6751AE3C9 "点击放大")|
|卡片间间隔，12vp|控件间较大间隔，16vp|

**文本间间隔**

主次文本上下间隔 ，2vp。

主次文本左右间隔，8vp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/PKK4naY2RU-KI3xVIRs7qA/zh-cn_image_0000002594373199.jpg?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=A657A28C8EFBB0E785608806D9EDA51203760155F796A74065C924E0C6E49834 "点击放大")

### 智慧屏

**元素间间隔**

控件间上下方向较大间隔，一般用于有明显边界元素间间隔 ，24vp。

控件间上下方向普通间隔，一般用于无明显边界元素间间隔，12vp。

控件间上下方向较小间隔，一般用于无明显边界元素间间隔，8vp。

控件间左右方向较大间隔，一般用于有明显边界元素间间隔，24vp。

控件间左右方向普通间隔，一般用于无明显边界元素间间隔，12vp。

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/44yUklndRyme8u5EHdY42A/zh-cn_image_0000002593924215.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AE649803D4B99DB12BCF399B2F8E7F85766FE4AA17B7273BC1D77EFF1249F37 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/QROFwlaKTmOR-VJ2G3gZ9Q/zh-cn_image_0000002593924241.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AF37E397A518C593F0DE82A4F5C306CAA5F2B9834D405EC886C11A70D5C215B "点击放大")|
|控件间上下间隔|控件间左右间隔|

**文本间间隔**

第一层级文本段落间隔，32vp。

第二层级文本段落间隔，24vp。

第三层级文本段落间隔，16vp。

第四层级文本段落间隔，8vp。

第五层级文本段落间隔，4vp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/ZkKQQqqgSaOXLyH3X-_TmQ/zh-cn_image_0000002563491542.jpg?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F68723D23AD752EE4936679E28A4CAA745F0DA2C6F581657D90F22E019A511B "点击放大")

### 穿戴

**元素间间隔**

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/P_eBMlGKRiep5uwa2csY6w/zh-cn_image_0000002563331520.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AB67A9B1B46878AB4DABDEAFCB4779C08BD0BE46922111CFE4D57521E9E5C73 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/HTh_q8oxRTuvupI5ZteIqQ/zh-cn_image_0000002593970917.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C2C847886C87E47179C1AF63EEF2572C7A9060B9B5A53E7F689AB57370CC67F "点击放大")|
|间距 9（12vp）|间距 9（12vp）|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/cPDuvhM8Q4m-PHZnVTR_UA/zh-cn_image_0000002563491172.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=11CEF6D5685C13DF99240EACD7BD386060CC5D3F60702CB9431FA4A9D39F1889 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/0-7gog3uQBuWFjV7TVb2RA/zh-cn_image_0000002593930873.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E8E9807C48F3A9A1704900119AD2865E3C86B98E51574055CD3C8EEF423ADD "点击放大")|
|间距10（6vp）|间距 10（6vp）|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/1OPTZmNRSxyRvCGvCzD4vw/zh-cn_image_0000002563331522.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE3CBE953B723AE36C9F6C384B8612B3B6F7FB2519278C18EF74FA3791E895AC "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/nXH72-j6SaykHxts2Ht-5w/zh-cn_image_0000002593970919.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=027C0E9FA60E9293A147A7447CB8BD1F687DE3F3178B58A89875F16A0BFC4751 "点击放大")|
|间距 11（8vp）|间距 12（26vp）|

**文本间间隔**

|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/lyCv_TR4SNq_arzdZZF6yw/zh-cn_image_0000002563326264.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C54CB4D3051F35C05D7DA103CFB1BF3380F5088957E74129B2B02F240D0EB95 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/V4KvlhAsRDWetU3QenXyzA/zh-cn_image_0000002563326372.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=0119AF141ABAF28A02DC6DF016C2FA18771FE6839FDA00806FF02018C615930A "点击放大")|
|间距 13（16vp），间距 15（6vp）|间距 14（12vp）|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/utOqE_szTHqLAQh0cg9pBA/zh-cn_image_0000002563486740.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1F6D9844AD3120B87130B1BEAB276D66170CDB4B641C08B7D68FE052FADC779 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/OoJSxYR-Tfy6LfaSUwGRkA/zh-cn_image_0000002593926533.png?HW-CC-KV=V1&HW-CC-Date=20261030T110700Z&HW-CC-Expire=31536000000&HW-CC-Sign=B69FA0BAF6F824F9B36F54AF4B06771D79DFC4BF371B62EB8D109F26693A88E5 "点击放大")|
|间距 16（2vp）|间距 17（2vp）|

## 系统间隔Token全量表

|---------------|------|
|**Token**|**数值**|
|Padding_level0|0|
|Padding_level1|2|
|Padding_level2|4|
|Padding_level3|6|
|Padding_level4|8|
|Padding_level5|10|
|Padding_level6|12|
|Padding_level7|14|
|Padding_level8|16|
|Padding_level9|18|
|Padding_level10|20|
|Padding_level11|22|
|Padding_level12|24|
|Padding_level13|26|
|Padding_level16|32|
|Padding_level17|34|
|Padding_level18|36|
|Padding_level19|38|
|Padding_level20|40|
|Padding_level21|42|
|Padding_level22|44|
|Padding_level23|46|
|Padding_level25|50|
|Padding_level26|52|
|Padding_level27|54|
|Padding_level28|56|
|Padding_level29|58|
|Padding_level30|60|
|Padding_level32|64|
|Padding_level33|66|
|Padding_level34|68|
|Padding_level35|70|
|Padding_level36|72|


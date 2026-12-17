# 查看ArkUI状态变量

从DevEco Studio 6.0.2 Beta1版本开始，支持在调试时查看ArkUI状态变量的实时变化情况。

在调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/Yy2BcLJtQZSNCV9unVv-mA/zh-cn_image_0000002793022614.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3263FCE90A2441326B5C9C260FE7527D545F532BF8B21DCF87EF6BB60A87826)，勾选**ArkUI State**，打开ArkUI状态变量面板。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/iTFL_O2fSgKPPnaPHD-f9w/zh-cn_image_0000002793022616.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C761F3D860497D5A825E5BDEFEAE9B4608056C8A19476AB5C3297A24BFA9164)

状态变量面板分为总览（Summary）和当前值（Current Value）两个子面板：

* 总览面板显示了当前应用运行时，状态变量更新的总体情况，包含了状态变量的名称、更新次数、装饰器类型、所属组件、所属类、当前值。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/Q1GsjPd5Q9Gwt5YNBTStjw/zh-cn_image_0000002821742559.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CEAD575E2F83B41BC05179923D0B0B49F2EDDB39CF81D0E3D2A99A0CDA61D20)

* 当前值面板记录了状态变量实时变化的数据，包含了状态变量的更新时间、名称、所属组件、所属类、装饰器类型、当前值、影响的组件数量。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/7k1YpUeeTm2C-pkFs3x59A/zh-cn_image_0000002821822551.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=B88140E20B5E4DFCCBC7B36FA9DEC64C8C7F0D3E8BFEABA179A32DFC81B8F3AD)当点击右侧的箭头时，新弹出的面板将显示当前选中状态变量影响的组件列表，包含影响组件的组件名、组件ID、是否为自定义组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/JqrdyFfpQEKm7ooT22yJLw/zh-cn_image_0000002793022610.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB3D1EF77D534CFADF526192AD9297F66C6805DC38BBB91F1080FFCA8BE6E4D)

> 说明
>
> * 打开状态变量面板后才会开始监听状态变量的更新，因此，无法查看面板打开前状态变量的更新情况。
> * 同一次调试过程中，关闭状态变量面板不会清空之前的数据，当前值面板最多展示1000条数据，超过限制后，仅展示最新的1000条数据。


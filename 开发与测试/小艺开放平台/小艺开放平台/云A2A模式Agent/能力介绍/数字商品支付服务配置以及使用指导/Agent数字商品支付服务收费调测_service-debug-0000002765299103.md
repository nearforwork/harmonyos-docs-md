# Agent数字商品支付服务收费调测

**1.** **配置测试接口，可参考[订单通知&权益查询](https://developer.huawei.com/consumer/cn/doc/service/service-configuration-0000002735779656#section86943511115)。**

开发者服务器需要对来自于正式/测试接口的请求做状态区分（基于url或者入参purchaseTest判断），基于不同状态做相应的适配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/ra9H_yB7Q9mn1i0CAAhFoQ/zh-cn_image_0000002735779822.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=A85CE48E7F60C3A8662DA1C7AA89DD97C4618E777A83D0B867F205F845853DE1 "点击放大")·

**2. 测试时商品说明**

测试使用已保存的最新商品数据，不需要上架。

测试商品按照默认的顺序展示，不支持基于【端侧商品展示】配置排序。

**3. [配置测试白名单](https://developer.huawei.com/consumer/cn/doc/service/list-of-user-groups-for-real-machine-testing-0000002471264273)，配置收费调测的白名单测试组，打开【模拟付费验证功能】开关。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/oOtkeA4oRqCd7xPnCSWIDg/zh-cn_image_0000002765299269.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD613BE9D3D03BC725081A3FE5E2364DE3998F7B8538C4050C11C93AEFD1443A "点击放大")

**4. 发布真机测试** **，在Agent编排页的【调试与预览】界面下，点击右上角的手机图标发布真机测试** **。**

仅针对已打开【模拟付费验证功能】开关的测试组生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/skAtdA0hTa22R-sJ11tmNw/zh-cn_image_0000002765459151.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D6C4BBCCB966D31568C742B86B75BC54BA3C1DDD96287867FA44879D606F4A1 "点击放大")

**5. 开启真机测试** **，进入小艺对话页，找到测试Agent即可进行测试验证，具体流程可参考下图。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/v76Ki2KWRje7fWLILcrv8g/zh-cn_image_0000002749129696.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4EFDB316872926EA68FFE6A0857CDB7C9E9F2384EDD682DD95C53484C840B1E "点击放大")

**6.** **支持在【配置】-【商品管理】-【测试交易明细】查看测试交易明细和触发【补发】、【退款】操作来进行调试。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/HOvwFXZSRJebx6Z4yVdWyw/zh-cn_image_0000002735779824.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44B6FDFBDF3527A930C4FEA4D24EED2A4A2144AF90DB34265E7CFC62FB558EB "点击放大")


# Agent数字商品支付服务收费调测

**1.** **配置测试接口，可参考[订单通知&权益查询](https://developer.huawei.com/consumer/cn/doc/service/service-configuration-0000002735779656#section86943511115)。**

开发者服务器需要对来自于正式/测试接口的请求做状态区分（基于url或者入参purchaseTest判断），基于不同状态做相应的适配。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/ra9H_yB7Q9mn1i0CAAhFoQ/zh-cn_image_0000002735779822.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=C12D8873A5F534A1527614833E5096B5B0320405AF87FA1F2131CDC6A31B0CDA "点击放大")·

**2. 测试时商品说明**

测试使用已保存的最新商品数据，不需要上架。

测试商品按照默认的顺序展示，不支持基于【端侧商品展示】配置排序。

**3. [配置测试白名单](https://developer.huawei.com/consumer/cn/doc/service/list-of-user-groups-for-real-machine-testing-0000002471264273)，配置收费调测的白名单测试组，打开【模拟付费验证功能】开关。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/oOtkeA4oRqCd7xPnCSWIDg/zh-cn_image_0000002765299269.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D96C982E4601F06F816F89DA649FBCD22B322FE5BBE7E6A213C974B64A4936E "点击放大")

**4. 发布真机测试** **，在Agent编排页的【调试与预览】界面下，点击右上角的手机图标发布真机测试** **。**

仅针对已打开【模拟付费验证功能】开关的测试组生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/skAtdA0hTa22R-sJ11tmNw/zh-cn_image_0000002765459151.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7D0C208D062972234C24F01C2F65EDD5449EDC87F4392073B7383031D12E810 "点击放大")

**5. 开启真机测试** **，进入小艺对话页，找到测试Agent即可进行测试验证，具体流程可参考下图。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/v76Ki2KWRje7fWLILcrv8g/zh-cn_image_0000002749129696.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4086638C074583E7F5577D4B143F1CC3A7D2D25468A860BA6130FCEDB3F15D0 "点击放大")

**6.** **支持在【配置】-【商品管理】-【测试交易明细】查看测试交易明细和触发【补发】、【退款】操作来进行调试。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/HOvwFXZSRJebx6Z4yVdWyw/zh-cn_image_0000002735779824.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=73AD83CCE66D3EF7BE1F3465BA015AC3040F3BA08870CF1977F1E05E0A8CD44A "点击放大")


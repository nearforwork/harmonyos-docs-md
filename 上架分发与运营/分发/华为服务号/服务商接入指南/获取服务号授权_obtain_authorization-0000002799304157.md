# 获取服务号授权

作为服务商身份，管理商户的服务号，需要先获取商户的授权，否则不具备管理商户服务的资格。新增授权需要先与商户沟通，获取到商户和服务号信息（商户的开发者ID、服务商ID)

进入菜单"授权管理"，点击"新增授权"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/SuwPlQcwQQax87GRmZTVRA/zh-cn_image_0000002822313365.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=69D8C68D93564C60200394A9503AFBD7D276A8F8A4EC6E3BB2D9DFF4972B1027 "单击放大")

第一步：服务商从商户侧搜集到相关信息，先填写商户的开发者ID和服务商ID。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/g3rcjSz_QAmt4so5wSchtw/zh-cn_image_0000002793654610.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD02F8A61422181DB6F96B5FFB9B7E264A6B7154B20008E7CEBE62D5FE2F90D "单击放大")

* 如果商户还未开通服务号，联系商户先自己先开通服务号（本期暂不支持服务商代理开通服务号）。
* 输入的服务号ID与开发者ID（全数字字符串）必须匹配，否则无法完成授权。


* 注意：开发者ID可以到"管理中心"-"基本信息"-"认证信息"-"开发者ID"复制和查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/NQ9m-LkgRDyc7YSrhZKiLA/zh-cn_image_0000002822316753.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BC8D5968E49A96F2646A7DB1B0380F4CA02462F81C0FA9C6ED51DEDFEE60E52 "单击放大")

第二步：确认输入信息对应的公司名称和服务商名称是否正确，点击下一步。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/k1WiUjuiRsaFkKNNaWQdLA/zh-cn_image_0000002822438279.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE129ABF6D398E576BFE20601FCA4DFF66D223C192E780A257044C27F4002286 "单击放大")

第三步：选择权限集（本期暂只支持勾选所有权限集，请勾选所有权限）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/hJUDGd3UTG2o1Vjbwg2ihg/zh-cn_image_0000002793639564.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=A483CBD92F3331F2EFBCFB391730E2F9AC4356E159E78D51D1E44618E0040926 "单击放大")

第四步：生成授权链接。生成成功可复制授权链接发给商户进行授权，如果生成失败，请检查参数或重新操作。

注意：授权链接有效期为7天，如果过期需要重新生成才能正常授权，链接有效期可以在"授权链接管理"中查看。

第五步：获取商户授权。

1、将授权链接发给商户确认授权，需要对应开发者账号登录才能确认授权，否则会报错。

2、商户将服务商的开发者账号加入商户自己的团队账号，商户的具体操作参见：[管理团队账号与成员账号](https://developer.huawei.com/consumer/cn/doc/service/team-0000002476725124)。


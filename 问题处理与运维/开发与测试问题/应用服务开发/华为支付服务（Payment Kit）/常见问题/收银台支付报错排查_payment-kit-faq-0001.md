# 收银台支付报错排查

**Q：拉起华为收银台进行支付，支付失败，提示：服务暂不可用，请稍后重试，如何解决？**

**A**：可以从如下几个方面进行排查：

1. 账号账户是否被冻结，如被冻结需要按照此路径："钱包"App-"我的"-"华为支付"-"账户与安全"-"证件影像"，上传身份证解冻。
2. 检查[orderStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/payment-model#orderstr)入参格式、字段值（如merc_no、app_id、auth_id等）是否正确，auth_id是否归属于merc_no（即公私钥对以及商户是否匹配）。
3. 应用是否在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)注册，本地使用的调试签名证书是否是从HarmonyOS 开发者中心上面下载的。
4. 订单信息[orderStr](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/payment-model#orderstr)传入的app_id是否与[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)上面创建应用的APPID一致（如orderStr不传app_id字段时可正常拉起收银台，则需仔细检查传递时的app_id是否正确）。


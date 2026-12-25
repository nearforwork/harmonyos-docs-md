# 商家券对接

## 接入商家券后有什么好处？

商家接入商家券后，可以利用华为的公域为商家代发放优惠券，引流到商家的元服务内进行核销使用，提升商家元服务的曝光和获客量。

## 怎么在华为的公域申请投放商家券？

可以联系您对应的华为运营，由华为运营配置露出，也可以在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)直接发起申请（构建中），运营经过1-2个工作日审核通过后就直接投放在华为公域了。

## 商家券接入需要付费吗？

不需要，商家券是华为为活跃生态而构建的，免费对接。

## 商家券的接入指导在哪里？

可参考如下地址：[商家券接入指导](https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/payment-merchant-coupons-0000001871681997)。

## 如何接入商家券Skill?

[下载Skill](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20260813114803.52464969467165303551192258820972:20260822161457:2800:FB968B1D1F86C6F203D9DB569836C4815D6DEC209F2FF918D290E662C2137F3B.zip?needInitFileName=true)，具体可查看[接入Skill说明](https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/payment-merc-coup-skill-introduction-0000002696288983)，助力更高效完成商家券全链路接入。

## 创建券批次时，merchantLogoUrl 是否需要通过专门接口上传图片？

不需要，商户仅需提供公网可访问的 Logo 图片链接，系统会直接使用该链接展示商户标识。

## 修改批次预算时，库存（总限额/日限额）的校验规则是什么？

批次总限额（targetMaxCoupons、currentMaxCoupons）：仅支持递增，即新值必须大于当前值；

日限额（targetMaxCouponsByDay、currentMaxCouponsByDay）：支持递减，可按需调低。

## 查询用户券列表接口支持哪些过滤条件？券量多时是否一次性返回？

接口支持分页，不会一次性返回全部数据，避免超时。请求体可按券批次号、券状态等条件进行过滤，便于精准查询。

## 发券事件回调中coupons 为List 结构，什么情况下会一次推送多张券？

当用户以"券包"形式一键领取多张券时，回调通知会一次性将该批次所有券的领取信息批量推送给商户。

## 创建批次时设置的回调地址，与商户号级别的回调地址，哪个优先级更高？

商户维度回调地址优先级高于批次维度。如果商户号已配置回调地址，则会覆盖批次中单独设置的地址。

## 发券回调数据是否加密？加密类型能否由商户指定？

当前回调数据不加密，且加密类型不支持商户自定义。

## 接入时提示"商户权限不足"，需要如何在商户后台处理？

请首先检查接口请求中是否正确传入商户号。若缺失该参数，会导致权限校验失败，请补全后重试。

## 回调接口验签失败，应如何排查？

建议开发人员前往开发者中心查看完整的验签规则：[签名与验签规则](https://developer.huawei.com/consumer/cn/doc/HMSCore-References/api-signature-rule-0000001538533912#section395172634813)

## 华为我的权益页面点击按钮"去使用"，提示文案"活动太火爆啦，请稍后重试"，应如何排查？

此种情况一般为跳转链接漏配置或配置错误导致的。请检查券批次信息CouponDisplayInfo中的jumpUrl、nextJumpUrl、hmosNextJumpAction、hmosJumpAction这四个字段的值是不是有填写，jumpUrl和hmosJumpAction适用于配置鸿蒙4.X以及一下的版本中的跳转链接，nextJumpUrl和hmosNextJumpAction适用于鸿蒙5.0及以上版本中的跳转链接。在nextJumpUrl和hmosNextJumpAction都有值的情况下，优先使用hmosNextJumpAction中的配置。jumpUrl和hmosJumpAction都有值时，优先使用hmosJumpAction的配置。请确认是否有正确配置。

## 商家券领取成功后，在华为侧用户权益中心可以查询到对应的券，但在商户侧的优惠券中心没有查询到？

用户在华为负一屏等公域领到优惠券时，如果商家有配置回调地址，华为在第一时间会回调通知商家，商家可以根据回调消息，在商家应用内同步把这张券创建起来，便于显示 。如果商家没有收到回调消息，请首先检查券批次上的notifyUrl或商户级的notifyUrl是否有配置，并配置正确。

当然，商家也可以不用回调消息。在用户打开元服务时，先获取用户的OpenID，并调用"查询用户优惠券列表"接口，查看用户在华为系统中是否有新发的优惠券。如果有，可以第一时间给用户在商家的系统中同步创建即可，特别留意这块逻辑需在元服务冷启和热启中都要处理。


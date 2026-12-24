# 创建全网态POI

> 说明
>
> 每个应用/元服务最多支持添加2000个POI位置。

## 创建单个POI

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 在左上角的应用列表中选择您的应用/元服务。
3. 若应用类型是HarmonyOS应用，则在左侧菜单栏选择"推广运营 > 增长运营 > 近场服务 > 近场管理"；若应用类型是元服务，则选择"基础服务 > 近场服务 > 近场管理"。
4. 在近场管理主界面，选择"POI管理"页签，然后点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/r57iH5GLSpablhTN3mwBEQ/zh-cn_image_0000002754360839.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7D75C99F60C35618E062A8C7B520D2FB563DAF4ED76664ECA2F08F8F84E01DE)

5. 在"新建POI"页面，"使用场景"选择"全网"，"位置名称"处输入位置关键词，选择您需要的地点，并根据需要设置该POI位置的"位置标识"（需确保在App中全局唯一），然后点击"发布"。发布后，该POI为"已激活"状态，可以被近场服务关联使用。若点击"保存"，该POI为"草稿"状态，将无法被近场服务关联使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/1HgCWuxuReeIxfvd9gGoQA/zh-cn_image_0000002718929190.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2C92FF1FBE9FEB4CFD0FB0DB32A322FFE8E2D231F052C32053136D7C6B1A18A "点击放大")

6. 如果新建POI出现问题，请参考如下方法解决。
   * 未查询到想要的位置信息时，请参考[如何反馈位置信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-position-info-feedback-0000002349181500)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/ayByxeo3RJiEM3mdJfLYLQ/zh-cn_image_0000002724878980.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=574BEF0D38083BA87524B03A6C6781A11BB2EF343969515B4E9FCE2B0911C98E)
   * POI被其他应用占用时，请参考[申请使用已发布的POI](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-publish-poi-0000002382902157)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/0NZv-E65QrG_In1LzLakjA/zh-cn_image_0000002719089280.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=49453D3CB49588412EF010918075FA8FDAEE102FD2356F916EFDA16F6D4DEBB7)
   * 提示POI位置信息非法时，请参考[邮件模板](https://developer.huawei.com/consumer/cn/doc/app/agc-help-position-info-feedback-0000002349181500#section6548195854110)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/EOfrlLCrSmGp3koaq0YQ0Q/zh-cn_image_0000002718929358.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=022574B68A2D3E71535C7A6D987FE8C6D50D8D5236D5418EF03AB5F957710328 "点击放大")

## 批量导入POI

为提高开发者创建POI的效率，近场服务提供了批量导入POI的功能。每次最多可导入500个POI，如果POI总数超过500但不超过2000上限，可以分多次导入。

1. 进入"POI管理"页面，点击"导入"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/8qiuUhwMSGKAez5iKKZU6A/zh-cn_image_0000002719089094.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=08C1E93D9B04FADED7BCA9DB176950978AA4410904C840EDB5BC8311F6097E81 "点击放大")

2. 在"导入"弹框中，点击"下载导入模板"将模板Excel文件下载到本地。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/EYbrCzMERqq-ilx9eS45dA/zh-cn_image_0000002724717266.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E22E454EE6EDA5A7A0EC4660D6975A3F4004A87F35EFDFB37DBFC8416339416)

3. 按照模板文件中列出的字段和配置要求，填写要导入的POI信息。 注意
   > * 模板中的所有字段都必须以文本形式填写。
   > * 每个模板文件中填写的POI总数最多支持500个。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/O_ZANzAYSBucehjTTN24mA/zh-cn_image_0000002718929196.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DC8C0106C8588CC8BCE6F428872271CDA5D123A517338DC6F2B4F5D38D04C79)

   |字段|必填|说明||
   |:----|:-|:-|-|
   |位置标识|是|该POI位置的唯一标识，由开发者自定义，可用于区分不同的实体门店。需全局唯一，长度不超过128个字符。||
   |位置名称|是|该POI位置的名称，长度不超过128个字符。||
   |所在省份|是|该POI位置所在省份的名称。||
   |所在城市|是|该POI位置所在城市的名称。||
   |所在区县|是|该POI位置所在区/县的名称。 > 说明 > 所在省份、所在城市、所在区县3个字段拼接后的长度不允许超过64个字符。||
   |具体地址|否|建议尽量详细到XX路XX街道XX门牌号，以提高匹配率。长度不超过256个字符。||
   |地理坐标系|是|下拉选择坐标系，支持的坐标系包括： * GCJ-02：默认值。 * BD-09 * WGS-84 > 说明 > 如果选择了BD-09或WGS-84，导入POI时系统将统一转换为GCJ-02坐标。||
   |经度|是|需精确到小数点后6位，长度不超过128个字符。||
   |纬度|是|需精确到小数点后6位，长度不超过128个字符。||
   |一级分类|否|通常按照行业来划分，例如饮食、购物、休闲中心等，详情请查询[POI一级分类](https://developer.huawei.com/consumer/cn/doc/app/agc-help-poi-classification-query-0000002395746324)。||
   |二级分类|否|一级分类下细化出的功能分类，例如饮食分类下包括餐厅、饮品店等，详情请查询[POI二级分类](https://developer.huawei.com/consumer/cn/doc/app/agc-help-poi-classification-query-0000002395746324)。||

4. 本地模板文件编辑完成后，返回"导入"窗口，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/9Yr7euSOQZuoI0HX3qAn8A/zh-cn_image_0000002718929194.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E6437539278D950BC9FC2EDA5D1120E09AFFC4CD0D284AC7BA6D908FE8CD6D1) 选择文件"选择编辑完成的模板文件，然后点击"上传"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/3iLzzNsuSCiUanyr6ofhGQ/zh-cn_image_0000002754235933.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=435EA17B9332267D237B4B2473979BB4FAECC02AA3BA06E5219F89CCEA9B361A)
5. 系统对导入的POI数据进行校验，预计耗时5分钟。
   * 如果您要导入的POI总数超过500，可点击"继续导入"，在模板中填写剩余的POI信息并完成导入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/pLbUq4ZlRWuFJS5qn3xnCQ/zh-cn_image_0000002748609091.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=27ADEE5DC95316020317FBB498299D89ABBC83F316F554503DFF0BA59BA878FB)

   * 如果POI导入完成或暂不打算继续导入其他POI，可点击"查看结果"或弹窗右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/gHQQBWvUQIeHkzBzDDMH-A/zh-cn_image_0000002748609075.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADA260662C72E5750C45E1277F3A52D39D5F2BE6D5448DC8972FB9B6408EBFBD)，返回到POI列表查看导入的POI信息。此时，可看到已导入POI的状态为"激活中"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/bpZdVT3iQDGFMwj-mEFxYQ/zh-cn_image_0000002748529025.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=863F810FE2A13FDE50801FC908C8B292316E8D944A58CFEFBC2250BA3772DD4C "点击放大")
6. 当系统确认导入的POI为合法数据时，会将POI的状态更新为"已激活"，并同步更新POI的位置ID、城市名称、具体地址等信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/60WmwkDnRL-ez6uUOx8UmA/zh-cn_image_0000002748609077.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE790683C547BE4A6449B63F237DEB5D9A1D84F4ACC5F7356D9A0D0992A1B17E "点击放大")

   当系统判断导入的POI数据不合法或POI已被其他应用使用时，会将POI的状态更新为"激活失败"。您可点击"激活失败"旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/pSuxNGJWR0ap8dkzbpX5-g/zh-cn_image_0000002748529019.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBDE82959FFE442C924F092E50020198100ECC245735B6A17739EAD3981D5628)查看报错信息。如果POI某些信息设置有误，请刷新模板文件后再次尝试导入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/673WVxzrS-iZwp1GIwvqkA/zh-cn_image_0000002748529021.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C34A630A5C0555C5DF081CE73536D4738A0B6F970FF1AEE1E2FA497F46CF0BB3 "点击放大")
7. 如果导入POI出现其他问题，请参考如下方法解决。
   * 出现下图中报错，可能原因有两种：
     * 模板文件中的POI数量超过500。请将多余的POI数据拆分至另一个模板文件中，分批导入。
     * 模板文件格式错误导致系统解析失败。请检查模板文件是否包含非法的列或Sheet页。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/i0XeYx6oRPOKYS5ouHH6yQ/zh-cn_image_0000002748529017.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=832E7E81936B63A4B0826286ECF2883ECEB0D3C192BC2FEB32A91EB36C78BEE2)
   * 模板文件中的某些字段为空或格式错误。请点击"下载"下载表格查看失败原因。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/6wjIbAoYTBSFIz2XrIT4fA/zh-cn_image_0000002754356941.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE51ED623CB0A174D6F1AF357613E4D4ADCBB984BC054F7429DA075E9B274577)

     根据"失败原因"列的描述，如下图所示，修改存在问题的字段后，再次尝试导入。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/mAluQH4DQiSXMamtM8KfoA/zh-cn_image_0000002719089114.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F16EBFB8003D6ABDE0C25F5C11FD50D9F2C07F2A91C47554DEA43F0BFA6A7A "点击放大")
   * POI总数已超过2000上限。请核对POI列表中是否存在冗余的POI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/ndqZGCj9Q9auOm_eNbYFuw/zh-cn_image_0000002748529023.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=730861C76BEA385F01B8B0A2330A5C600CE9CD7F2EEA9ABFB86C82B21705CF0C)

   * 系统校验POI数据时出现异常。请稍后再尝试导入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/yqDaB_LITpevvWmx5PaV5g/zh-cn_image_0000002748529001.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=596E7B6C043D7C423D6134295A136F7856FE2E55C5ECE0E1759AFD6C6E88FCEF)

## （可选）批量导出POI

当您需要检查已创建POI的点位信息是否正确时，为提高效率，可以使用近场服务的批量导出POI功能。您可以一次性导出所有POI，也可以通过POI的位置名称、使用场景、状态筛选出某些POI后进行导出。

1. 进入"POI管理"页面，根据需要筛选需要查看的POI。
   * 在搜索框中输入POI位置名称关键词进行模糊筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/QtxFCFYIQbq5OX-w28cyvw/zh-cn_image_0000002719089102.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE414F05264C20BD5CDBE26BEBF6E59281C6FD5CE4CAD76DC52D4F9B281DAF0F "点击放大")

   * 选择POI的使用场景或状态进行筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/SrdcF4tYQoGGUoG8YP8PLA/zh-cn_image_0000002748529009.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A39AEACD6D5E2A941A7F80CB0D3D38A5AF0A5AC2997677C981E3F36F07C30CA8 "点击放大")

2. 完成POI筛选后，点击"导出"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/s9slNaOqRcKUZpQ_gZuhEQ/zh-cn_image_0000002718929198.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=39C0B5EB9D60FF341ECAE94607A649325F3F9317471D36F14223B35B8C6E5C88 "点击放大")

3. 页面顶端显示"导出成功"时，表示POI数据已导出到本地。导出文件以"近场服务POI信息_时间戳.xlsx"格式命名。


# 创建全网态POI

> 说明
>
> 每个应用/元服务最多支持添加2000个POI位置。

## 创建单个POI

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 在左上角的应用列表中选择您的元服务。
3. 左侧菜单栏选择"基础服务 > 近场服务 > 近场管理"，进入近场管理主界面。
4. 选择"POI管理"页签，点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/BTHZoJ6KTY653SpO9nNAXg/zh-cn_image_0000002719089108.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=35FA2E1BE5E50FCC803DED2ED71C02E379B760A2993238F13FBBC87D3B79EA15)

5. 在"新建POI"页面，"使用场景"选择"全网"，"位置名称"处输入位置关键词，选择您需要的地点，并根据需要设置该POI位置的"位置标识"（需确保在App中全局唯一），然后点击"发布"。发布后，该POI为"已激活"状态，可以被近场服务关联使用。若点击"保存"，该POI为"草稿"状态，将无法被近场服务关联使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/cadLktAuQO61K3-yAaxVkw/zh-cn_image_0000002718929190.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=6873D18636B6AE70E69DA81BCA92C8A72FABAE8BC3F77B4D6F39E07F28FAA975 "点击放大")

6. 如果新建POI出现问题，请参考如下方法解决。
   * 未查询到想要的位置信息时，请参考[如何反馈位置信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-position-info-feedback-0000002349181500)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/x0P2cpMLT8qlq9JZIMATuw/zh-cn_image_0000002754438565.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=186CC25F6558E807412C3F5DB8C1D7EFD8CF04D32104CDA7D5369AD3F83BFADF)
   * POI被其他应用占用时，请参考[申请使用已发布的POI](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-publish-poi-0000002382902157)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/lZpT_A_wT1mCV32EXFKZCg/zh-cn_image_0000002719089104.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1844EADC715454330CC9108FD07B591B9AE0BB9177A9E5FCE30728EF6CE443B8)
   * 提示POI位置信息非法时，请参考[邮件模板](https://developer.huawei.com/consumer/cn/doc/app/agc-help-position-info-feedback-0000002349181500#section6548195854110)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/JJRyX6QPQGKc4EF4d5mFdg/zh-cn_image_0000002718929174.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0884FECCF6CBABF7BA6103E8AD8A032AAAFC49FA1E3E5DB16CFCF304DADECDAF "点击放大")

## 批量导入POI

为提高开发者创建POI的效率，近场服务提供了批量导入POI的功能。每次最多可导入500个POI，如果POI总数超过500但不超过2000上限，可以分多次导入。

1. 进入"POI管理"页面，点击"导入"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/TWn2uvjeQaGoVmzDqmA0Hw/zh-cn_image_0000002719089094.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EA06BEBF193F700D036B5C0490AC662C0CBE05DF3801B0F38276129FD3D0880 "点击放大")

2. 在"导入"弹框中，点击"下载导入模板"将模板Excel文件下载到本地。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/VhBCp1iaRl699FYYiVsyqA/zh-cn_image_0000002724717266.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB4ECA0AA98B14A39860E2DB71C229999924D9E05E35D7FE83559781E685209A)

3. 按照模板文件中列出的字段和配置要求，填写要导入的POI信息。 注意
   > * 模板中的所有字段都必须以文本形式填写。
   > * 每个模板文件中填写的POI总数最多支持500个。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/SSbX7Nt8SVGPhTSuBL6a3Q/zh-cn_image_0000002718929196.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB81EB39FAC168C215A4B7845C4DDD8F1ECA025CC807501DE8A5C9AC430487C)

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

4. 本地模板文件编辑完成后，返回"导入"窗口，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/nYD1Nl6VTVmzdwE-GPY20g/zh-cn_image_0000002718929194.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B293346C195F2B65FE2F4246828767D15FDC11B76955EF38FFF73EB90031265) 选择文件"选择编辑完成的模板文件，然后点击"上传"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/zNAf_XNSTkeZpHe-NVXqzA/zh-cn_image_0000002754235933.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4FE1AF85E79C7801D5E4C2D78B572DF9B63D780598B9A88FC1DDD873F51E283)
5. 系统对导入的POI数据进行校验，预计耗时5分钟。
   * 如果您要导入的POI总数超过500，可点击"继续导入"，在模板中填写剩余的POI信息并完成导入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/WjzpXTRsS6yR1CYFKeXVgQ/zh-cn_image_0000002748609091.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0015B60520C9F7EE5DC53B124ED094F437BED90A073E372F895353FB07964F13)

   * 如果POI导入完成或暂不打算继续导入其他POI，可点击"查看结果"或弹窗右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/u4ibl2mQRc2uiveVWCZayA/zh-cn_image_0000002748609075.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EFC21AD51DE08B79BC1A0E4F799D06162D9303812EB2395847269314E922F5F)，返回到POI列表查看导入的POI信息。此时，可看到已导入POI的状态为"激活中"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/HnLWIOgQSEKSgDs_iwKCaA/zh-cn_image_0000002748529025.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=381F798F9A9828D25D200AEEE3BC1DD941157DD499BE77431790508FDAC4328F "点击放大")
6. 当系统确认导入的POI为合法数据时，会将POI的状态更新为"已激活"，并同步更新POI的位置ID、城市名称、具体地址等信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/c_fnsw0fT_WvTzfyJLhJzw/zh-cn_image_0000002748609077.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=42A96611AF9A3187FB26B9AD62BD3D0C2D35C8DCB442EAF3FF106C4D3949A008 "点击放大")

   当系统判断导入的POI数据不合法或POI已被其他应用使用时，会将POI的状态更新为"激活失败"。您可点击"激活失败"旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/pSEjQNuyTRq1pPNICGQPNw/zh-cn_image_0000002748529019.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=530434DF867D9E6224980B6F4090360B8B78689A8E198F548143D518EA9E628C)查看报错信息。如果POI某些信息设置有误，请刷新模板文件后再次尝试导入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/cFxLwlYMTlqbVa1aUZRi1g/zh-cn_image_0000002748529021.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=67DF32378128B205EF5F326E4E9BEB270139E7D29DE69D3873B9E30B8DD5C87E "点击放大")
7. 如果导入POI出现其他问题，请参考如下方法解决。
   * 出现下图中报错，可能原因有两种：
     * 模板文件中的POI数量超过500。请将多余的POI数据拆分至另一个模板文件中，分批导入。
     * 模板文件格式错误导致系统解析失败。请检查模板文件是否包含非法的列或Sheet页。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/-NDRb6KFQqCv2M8N0hjFIw/zh-cn_image_0000002748529017.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F134ADBBE0C1216F731E828823D7F34DBB8A6ACEAA5AE6EBCC0B6DA4434E48D7)
   * 模板文件中的某些字段为空或格式错误。请点击"下载"下载表格查看失败原因。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/QLlMfoEGQyCGjxDmZwtlPQ/zh-cn_image_0000002754356941.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=7283AF090B66C3C411A2D24BA3C5843D29A883C4CB85731B3183DC788E3E78F1)

     根据"失败原因"列的描述，如下图所示，修改存在问题的字段后，再次尝试导入。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/fm7BhL4pRGGhCtQwkckMkQ/zh-cn_image_0000002719089114.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D168044F10DA9A2FD4B7568234328063A2E279920BB8B6A182CDB02F1D7D461A "点击放大")
   * POI总数已超过2000上限。请核对POI列表中是否存在冗余的POI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/YqrWs72GR0OQlTfwImEZEA/zh-cn_image_0000002748529023.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A636A4DACAFAA103205039051DF245B89A276A6D11FD127450FD03D5ECD69CBD)

   * 系统校验POI数据时出现异常。请稍后再尝试导入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/va5NHN56QleEGHcfdZu1Vw/zh-cn_image_0000002748529001.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=99CFBB59613AD6DCC63DF13AB6D2CAEF41C2106A2C08B18C4670BD8A136BCCEE)

## （可选）批量导出POI

当您需要检查已创建POI的点位信息是否正确时，为提高效率，可以使用近场服务的批量导出POI功能。您可以一次性导出所有POI，也可以通过POI的位置名称、使用场景、状态筛选出某些POI后进行导出。

1. 进入"POI管理"页面，根据需要筛选需要查看的POI。
   * 在搜索框中输入POI位置名称关键词进行模糊筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/AKUh9mpURT6yhlSxqfw0iw/zh-cn_image_0000002719089102.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=53CFCFBF880B2375A7574E7181ACF39CEE77A1A3647047951A234409435F3CE9 "点击放大")

   * 选择POI的使用场景或状态进行筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Jr1I-pdoRJSyVAxEVRTiTw/zh-cn_image_0000002748529009.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9D2CB002C9B2E4214BDA219C14841F6F65152020DF0E632229B2EACE6BF9BA6 "点击放大")

2. 完成POI筛选后，点击"导出"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Qz_AuBw0Smm3zi6F9dvp4w/zh-cn_image_0000002718929198.png?HW-CC-KV=V1&HW-CC-Date=20261224T071830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4864F7BD2F30E8D4B471F5B924C57D69B46B7C86586475825A649ADE284656E "点击放大")

3. 页面顶端显示"导出成功"时，表示POI数据已导出到本地。导出文件以"近场服务POI信息_时间戳.xlsx"格式命名。


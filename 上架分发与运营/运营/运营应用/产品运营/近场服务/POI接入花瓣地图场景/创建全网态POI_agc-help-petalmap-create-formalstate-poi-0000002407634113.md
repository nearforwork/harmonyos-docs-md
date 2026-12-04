# 创建全网态POI

> 说明
>
> 每个应用/元服务最多支持添加2000个POI位置。

## 创建单个POI

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 在左上角的应用列表中选择您的元服务。
3. 左侧菜单栏选择"基础服务 > 近场服务 > 近场管理"，进入近场管理主界面。
4. 选择"POI管理"页签，点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/BTHZoJ6KTY653SpO9nNAXg/zh-cn_image_0000002719089108.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A6768AB85F3985C5C7D49105D2463D4C68584FC7156EA6613F0812E5D02834A)

5. 在"新建POI"页面，"使用场景"选择"全网"，"位置名称"处输入位置关键词，选择您需要的地点，并根据需要设置该POI位置的"位置标识"（需确保在App中全局唯一），然后点击"发布"。发布后，该POI为"已激活"状态，可以被近场服务关联使用。若点击"保存"，该POI为"草稿"状态，将无法被近场服务关联使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/cadLktAuQO61K3-yAaxVkw/zh-cn_image_0000002718929190.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=4927FDE0D729B940224779BD13D8E2E775F593A16665CC09C31E636798BCFEFA "点击放大")

6. 如果新建POI出现问题，请参考如下方法解决。
   * 未查询到想要的位置信息时，请参考[如何反馈位置信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-position-info-feedback-0000002349181500)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/x0P2cpMLT8qlq9JZIMATuw/zh-cn_image_0000002754438565.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=877DF4D83A39ED951A26F7BD64124D4736AEAC3AE9B7BB17E9FCCE992EE4BE3B)
   * POI被其他应用占用时，请参考[申请使用已发布的POI](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-publish-poi-0000002382902157)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/lZpT_A_wT1mCV32EXFKZCg/zh-cn_image_0000002719089104.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC03757F582DA99B58076C9A15011B95B22AC26F1F7F3EB7864F06E938B968F1)
   * 提示POI位置信息非法时，请参考[邮件模板](https://developer.huawei.com/consumer/cn/doc/app/agc-help-position-info-feedback-0000002349181500#section6548195854110)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/JJRyX6QPQGKc4EF4d5mFdg/zh-cn_image_0000002718929174.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=108FF299C949845B2AF3EFFB3CE7B1345476D229FEA05797EDD36A059A38B800 "点击放大")

## 批量导入POI

为提高开发者创建POI的效率，近场服务提供了批量导入POI的功能。每次最多可导入500个POI，如果POI总数超过500但不超过2000上限，可以分多次导入。

1. 进入"POI管理"页面，点击"导入"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/TWn2uvjeQaGoVmzDqmA0Hw/zh-cn_image_0000002719089094.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4BDC2D544051561DF11C181A818C2FBA4B305F9A0A5F9DEF0051867DAA9ECD8 "点击放大")

2. 在"导入"弹框中，点击"下载导入模板"将模板Excel文件下载到本地。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/VhBCp1iaRl699FYYiVsyqA/zh-cn_image_0000002724717266.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3BD105472317E3AE8F246686B2F2DE69D07D084F2E48A4084DC0F449AE04E32)

3. 按照模板文件中列出的字段和配置要求，填写要导入的POI信息。 注意
   > * 模板中的所有字段都必须以文本形式填写。
   > * 每个模板文件中填写的POI总数最多支持500个。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/SSbX7Nt8SVGPhTSuBL6a3Q/zh-cn_image_0000002718929196.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E53606820F4B84B40B50D63DEFA2C75BD4A92A90F14799077D390FD4722BD1B5)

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

4. 本地模板文件编辑完成后，返回"导入"窗口，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/nYD1Nl6VTVmzdwE-GPY20g/zh-cn_image_0000002718929194.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B31EFEE1DEE05EC5D0DD11FA8AA4EC8FBD99BD842DDED82AFB79947525C16F4) 选择文件"选择编辑完成的模板文件，然后点击"上传"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/zNAf_XNSTkeZpHe-NVXqzA/zh-cn_image_0000002754235933.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B76B44E93626CEB678CA3DEEED7ABA9D6FA4998576057EC316DBD2FF41F4177)
5. 系统对导入的POI数据进行校验，预计耗时5分钟。
   * 如果您要导入的POI总数超过500，可点击"继续导入"，在模板中填写剩余的POI信息并完成导入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/WjzpXTRsS6yR1CYFKeXVgQ/zh-cn_image_0000002748609091.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7491F00402390058133494A2B1318C36A09A55482EA2CE97F16306DE4FB2502)

   * 如果POI导入完成或暂不打算继续导入其他POI，可点击"查看结果"或弹窗右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/u4ibl2mQRc2uiveVWCZayA/zh-cn_image_0000002748609075.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F33BC513D86176212806DEBEB49AA02EFD1CC134B9DBC507079799415A5EE71)，返回到POI列表查看导入的POI信息。此时，可看到已导入POI的状态为"激活中"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/HnLWIOgQSEKSgDs_iwKCaA/zh-cn_image_0000002748529025.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=D01C4CAD72150F025DFF07DCF4338A8CF5E17BF272DEF455888E6AEC12663DC3 "点击放大")
6. 当系统确认导入的POI为合法数据时，会将POI的状态更新为"已激活"，并同步更新POI的位置ID、城市名称、具体地址等信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/c_fnsw0fT_WvTzfyJLhJzw/zh-cn_image_0000002748609077.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE366FE75F3AB197AE14EF70074DF6B2CF789441D8D323366A33873FF8759226 "点击放大")

   当系统判断导入的POI数据不合法或POI已被其他应用使用时，会将POI的状态更新为"激活失败"。您可点击"激活失败"旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/pSEjQNuyTRq1pPNICGQPNw/zh-cn_image_0000002748529019.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D41FA9CB926E70628596E2E73C5293FB628FF43212850AF36949C07B10CD900)查看报错信息。如果POI某些信息设置有误，请刷新模板文件后再次尝试导入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/cFxLwlYMTlqbVa1aUZRi1g/zh-cn_image_0000002748529021.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4016A122787DBC7399824F2828139C951098407B2B759BC7A5821BF2E0E36CE "点击放大")
7. 如果导入POI出现其他问题，请参考如下方法解决。
   * 出现下图中报错，可能原因有两种：
     * 模板文件中的POI数量超过500。请将多余的POI数据拆分至另一个模板文件中，分批导入。
     * 模板文件格式错误导致系统解析失败。请检查模板文件是否包含非法的列或Sheet页。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/-NDRb6KFQqCv2M8N0hjFIw/zh-cn_image_0000002748529017.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B31F9FD24E86B7673248E2B95E5E55255B0070B80CA68480AA67CA24AAB674B)
   * 模板文件中的某些字段为空或格式错误。请点击"下载"下载表格查看失败原因。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/QLlMfoEGQyCGjxDmZwtlPQ/zh-cn_image_0000002754356941.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1CD0D40766AF30B66EE2CF892D0960ED8C0ADFBD11F411B0925324C32E7EF2E)

     根据"失败原因"列的描述，如下图所示，修改存在问题的字段后，再次尝试导入。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/fm7BhL4pRGGhCtQwkckMkQ/zh-cn_image_0000002719089114.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6A67C4AC1E8994620177D85B13D2339E98D33E13579D56663F7078B87E6C2A9 "点击放大")
   * POI总数已超过2000上限。请核对POI列表中是否存在冗余的POI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/YqrWs72GR0OQlTfwImEZEA/zh-cn_image_0000002748529023.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EA66136D391E5F62FBEBEABA6F3E4B835DF95913AFB60B52CA864D4395727BB)

   * 系统校验POI数据时出现异常。请稍后再尝试导入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/va5NHN56QleEGHcfdZu1Vw/zh-cn_image_0000002748529001.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=71568E2F10E94511B6E13E9C4FEEC8DD290BAAA14CE101573B2B353DA6D781B7)

## （可选）批量导出POI

当您需要检查已创建POI的点位信息是否正确时，为提高效率，可以使用近场服务的批量导出POI功能。您可以一次性导出所有POI，也可以通过POI的位置名称、使用场景、状态筛选出某些POI后进行导出。

1. 进入"POI管理"页面，根据需要筛选需要查看的POI。
   * 在搜索框中输入POI位置名称关键词进行模糊筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/AKUh9mpURT6yhlSxqfw0iw/zh-cn_image_0000002719089102.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECE5C76C4FCCC1AA3C778DDEFEDFB7026C6189AF4EB7E5C6A0C231757ADD55F6 "点击放大")

   * 选择POI的使用场景或状态进行筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Jr1I-pdoRJSyVAxEVRTiTw/zh-cn_image_0000002748529009.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DC5E46EB1AAA37A4CA8D725C7225CE96240B4AFAE10F2DDDF6105713A8A3600 "点击放大")

2. 完成POI筛选后，点击"导出"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Qz_AuBw0Smm3zi6F9dvp4w/zh-cn_image_0000002718929198.png?HW-CC-KV=V1&HW-CC-Date=20261105T092032Z&HW-CC-Expire=31536000000&HW-CC-Sign=47F201AEAD371C4F849C9AE7F41D8448D14E07624A7B43EF1356F0FE1DDC420E "点击放大")

3. 页面顶端显示"导出成功"时，表示POI数据已导出到本地。导出文件以"近场服务POI信息_时间戳.xlsx"格式命名。


# 创建全网态POI

> 说明
>
> 每个应用/元服务最多支持添加2000个POI位置。

## 创建单个POI

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 在左上角的应用列表中选择您的元服务。
3. 左侧菜单栏选择"基础服务 > 近场服务 > 近场管理"，进入近场管理主界面。
4. 选择"POI管理"页签，点击"新建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/BTHZoJ6KTY653SpO9nNAXg/zh-cn_image_0000002719089108.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=93CD93BD0944CE64DD71336C2096CEB378560307527F8FE63B3564EABEF808D3)

5. 在"新建POI"页面，"使用场景"选择"全网"，"位置名称"处输入位置关键词，选择您需要的地点，并根据需要设置该POI位置的"位置标识"（需确保在App中全局唯一），然后点击"发布"。发布后，该POI为"已激活"状态，可以被近场服务关联使用。若点击"保存"，该POI为"草稿"状态，将无法被近场服务关联使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/cadLktAuQO61K3-yAaxVkw/zh-cn_image_0000002718929190.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=7850AB188B7E811645F86AD41379F25734017D6F7E9B669861CE394D7AA49D80 "点击放大")

6. 如果新建POI出现问题，请参考如下方法解决。
   * 未查询到想要的位置信息时，请参考[如何反馈位置信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-position-info-feedback-0000002349181500)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/x0P2cpMLT8qlq9JZIMATuw/zh-cn_image_0000002754438565.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=53BA9134B925D12E85C27F8E93DC226910B0CC5DBD2AF0A4C82543258F755D9A)
   * POI被其他应用占用时，请参考[申请使用已发布的POI](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-publish-poi-0000002382902157)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/lZpT_A_wT1mCV32EXFKZCg/zh-cn_image_0000002719089104.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=893D1F88FF35A6C4BAEA260F2C5820F4C43D1D8B2743A1712AAB2E5FE83BF917)
   * 提示POI位置信息非法时，请参考[邮件模板](https://developer.huawei.com/consumer/cn/doc/app/agc-help-position-info-feedback-0000002349181500#section6548195854110)反馈。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/JJRyX6QPQGKc4EF4d5mFdg/zh-cn_image_0000002718929174.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E484D7A06CE51CB7F0FEFF2E3B9803B37601E4CB3067E82A5D671F2FF46EEEF "点击放大")

## 批量导入POI

为提高开发者创建POI的效率，近场服务提供了批量导入POI的功能。每次最多可导入500个POI，如果POI总数超过500但不超过2000上限，可以分多次导入。

1. 进入"POI管理"页面，点击"导入"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/TWn2uvjeQaGoVmzDqmA0Hw/zh-cn_image_0000002719089094.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B767EF73CF098ADB66451BEF93041B86F13E167BBE1A2FC77BE0A2E0ACCF550 "点击放大")

2. 在"导入"弹框中，点击"下载导入模板"将模板Excel文件下载到本地。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/VhBCp1iaRl699FYYiVsyqA/zh-cn_image_0000002724717266.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F502E968281C3DE448547DADC2108D2B11091F336EF085FD7490C0538183873)

3. 按照模板文件中列出的字段和配置要求，填写要导入的POI信息。 注意
   > * 模板中的所有字段都必须以文本形式填写。
   > * 每个模板文件中填写的POI总数最多支持500个。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/SSbX7Nt8SVGPhTSuBL6a3Q/zh-cn_image_0000002718929196.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F03F6A8B74E47B6F62548F1F9D80B2E4F70EF7A8C34635D761C2C08431FDA2F)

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

4. 本地模板文件编辑完成后，返回"导入"窗口，点击"![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/nYD1Nl6VTVmzdwE-GPY20g/zh-cn_image_0000002718929194.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=03E1C46A3B6B754F2C0C93EB5C301AAD735C5ADA2AD4BB4A8D53120B6651B710) 选择文件"选择编辑完成的模板文件，然后点击"上传"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/zNAf_XNSTkeZpHe-NVXqzA/zh-cn_image_0000002754235933.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BB38166FDEAF1A7F2AD079AC32CE64C51440082755975700CF5C34EDAC03CE4)
5. 系统对导入的POI数据进行校验，预计耗时5分钟。
   * 如果您要导入的POI总数超过500，可点击"继续导入"，在模板中填写剩余的POI信息并完成导入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/WjzpXTRsS6yR1CYFKeXVgQ/zh-cn_image_0000002748609091.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=954A7D6B723A77952BDA75DF2958A69EDD41B0A7D15E38CDFCEFD2B116F21AEF)

   * 如果POI导入完成或暂不打算继续导入其他POI，可点击"查看结果"或弹窗右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/u4ibl2mQRc2uiveVWCZayA/zh-cn_image_0000002748609075.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=44FFBF3AE359A49D9D2048A3587FB773CB35F3329D28661A921A2B65BDCA349E)，返回到POI列表查看导入的POI信息。此时，可看到已导入POI的状态为"激活中"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/HnLWIOgQSEKSgDs_iwKCaA/zh-cn_image_0000002748529025.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=F03ECB71379137726BB21C5FABEFF3CC7596561D582AFEE72B19B05E751772BF "点击放大")
6. 当系统确认导入的POI为合法数据时，会将POI的状态更新为"已激活"，并同步更新POI的位置ID、城市名称、具体地址等信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/c_fnsw0fT_WvTzfyJLhJzw/zh-cn_image_0000002748609077.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=46E00B68DBCB34D4779BF411037E48BE0BAABC9F7AD16AFBAEE94C2A5A850EAA "点击放大")

   当系统判断导入的POI数据不合法或POI已被其他应用使用时，会将POI的状态更新为"激活失败"。您可点击"激活失败"旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/pSEjQNuyTRq1pPNICGQPNw/zh-cn_image_0000002748529019.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3FF90A0F71C29F027DB7F05A551347413DC7BB520CBE8B04C449CE75FBDA6C2)查看报错信息。如果POI某些信息设置有误，请刷新模板文件后再次尝试导入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/cFxLwlYMTlqbVa1aUZRi1g/zh-cn_image_0000002748529021.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=26E7DDCAF691AB7B7EEADAF60E83FCE26C43A5DC6A4A5F1C541AD361940AD7DA "点击放大")
7. 如果导入POI出现其他问题，请参考如下方法解决。
   * 出现下图中报错，可能原因有两种：
     * 模板文件中的POI数量超过500。请将多余的POI数据拆分至另一个模板文件中，分批导入。
     * 模板文件格式错误导致系统解析失败。请检查模板文件是否包含非法的列或Sheet页。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/-NDRb6KFQqCv2M8N0hjFIw/zh-cn_image_0000002748529017.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1F00E0A1B85930D679F2B59891B7E7954322F09633A793D5319C03ECED4CFA5)
   * 模板文件中的某些字段为空或格式错误。请点击"下载"下载表格查看失败原因。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/QLlMfoEGQyCGjxDmZwtlPQ/zh-cn_image_0000002754356941.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=21CFB6159727D489D00E617A4B9B5E8ED3BF942EAD74660FA03C8A6760270EFD)

     根据"失败原因"列的描述，如下图所示，修改存在问题的字段后，再次尝试导入。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/fm7BhL4pRGGhCtQwkckMkQ/zh-cn_image_0000002719089114.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB35419694925BC6D1FB000BFDA7C6F9CEEF54721CEC93AE9759F9543068CEB5 "点击放大")
   * POI总数已超过2000上限。请核对POI列表中是否存在冗余的POI。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/YqrWs72GR0OQlTfwImEZEA/zh-cn_image_0000002748529023.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=09537441AE767413521C2A2E641990B5D6CF5B896015EA8386AC33297B9A6ACE)

   * 系统校验POI数据时出现异常。请稍后再尝试导入。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/va5NHN56QleEGHcfdZu1Vw/zh-cn_image_0000002748529001.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=62AF6BBAE305548F0717B155CC72A946C41FB64AD1063FC8D5D69283445235F0)

## （可选）批量导出POI

当您需要检查已创建POI的点位信息是否正确时，为提高效率，可以使用近场服务的批量导出POI功能。您可以一次性导出所有POI，也可以通过POI的位置名称、使用场景、状态筛选出某些POI后进行导出。

1. 进入"POI管理"页面，根据需要筛选需要查看的POI。
   * 在搜索框中输入POI位置名称关键词进行模糊筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/AKUh9mpURT6yhlSxqfw0iw/zh-cn_image_0000002719089102.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D7149974A41C2D989170A3F2BA6D194095DC135DA6514812746D4FD6D01AEF3 "点击放大")

   * 选择POI的使用场景或状态进行筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Jr1I-pdoRJSyVAxEVRTiTw/zh-cn_image_0000002748529009.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED9C9AD750A2DCBEBACBB42D098F8D430E794667C03973C1B44B50405AFCAE5E "点击放大")

2. 完成POI筛选后，点击"导出"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Qz_AuBw0Smm3zi6F9dvp4w/zh-cn_image_0000002718929198.png?HW-CC-KV=V1&HW-CC-Date=20261230T084231Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C2AC8DDFD0B76D945E2146E5817B066C5440757978F0244EA670B3A01778DAD "点击放大")

3. 页面顶端显示"导出成功"时，表示POI数据已导出到本地。导出文件以"近场服务POI信息_时间戳.xlsx"格式命名。


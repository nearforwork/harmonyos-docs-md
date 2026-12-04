# 模块找不到类型声明编译报错排查

**Q：Stage模板工程编译引用native文件(.so)提示"Cannot find module XXX or its corresponding type declarations."，如何解决？**

**A**：当前Stage工程在编译构建阶段新增对native文件（.so）导出符号的语法校验。如果现有工程引用了没有对应声明文件（.d.ts）的native文件（.so），语法校验工具会报错，提示找不到对应的声明文件。

如果出现类似问题，尝试以下解决方法：

1. 在对应cpp目录下新建types/libxxx目录，并在该目录下新增index.d.ts用于声明native文件的类型符号；新增oh-package.json5配置文件用于校验工具的模块查询。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/eHb8egkXTOWLqNud-noDfw/zh-cn_image_0000002772705796.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8B773EA6DC086CF43B8F05CF418713E3EF6E9569A50304EC592F01433F7AC2F)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/hR73mqVSRcOH-ILRiTrZXg/zh-cn_image_0000002802145607.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=135A888BE1AEC19D1147764B42D0732E07C222FE0622E92072857111C1B37A7B)


2. 在native文件引用的模块内的oh-package.json5中添加native文件的本地依赖，并根据DevEco Studio提示点击Sync Now同步工程，下图以entry模块引用native文件为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ob9lWCCKS4a8VZvYR5yOXw/zh-cn_image_0000002772865762.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE05E6AEB9982811D032EEF2F43E24717EB44D70940EBE86AC084C02994DC90B "点击放大")

**Q：API 11 Stage模板工程编译失败，提示"Cannot find module '@kit.xxx' or its corresponding type declarations"，如何解决？**

**A**：出现该问题的原因是使用DevEco Studio NEXT Developer Preview1及之后版本。新创建的API 11 Stage模型的模板文件中，import方式改为import xxx from '@kit.xxx'。若SDK使用的是HarmonyOS NEXT Developer Preview1之前的版本，将会出现编译报错，因为旧的SDK不支持此类方式导入。

如果出现类似问题，需要对SDK进行更新或更新DevEco Studio。

* 如果使用的是DevEco Studio NEXT Developer Preview1至HarmonyOS NEXT Developer Beta1（5.0.3.300）之间的版本，在菜单栏点击Tool > SDK Manager，将SDK更新至HarmonyOS NEXT Developer Preview1及以上版本后，重新进行编译。
* 如果使用的是HarmonyOS NEXT Developer Beta1（5.0.3.300）及以上的版本，SDK随DevEco Studio软件包安装，无需单独下载，请在[下载中心](https://developer.huawei.com/consumer/cn/download/)下载并使用新版本DevEco Studio。

**Q：引用第三方包，构建失败，提示"Cannot find module 'xxx' or its corresponding type declarations"，如何解决？**

**A**：进入模块级或工程级的oh-package.json5文件，检查第三方包是否已安装。若未安装，执行ohpm install安装。若已安装，检查"main"字段是否配置正确。若未配置或配置错误，需配置为正确的入口文件。

**Q：包路径被混淆，代码中又是在引用包路径后面拼接了路径，导致模块引用不到而报错，如何解决？**

**A**：例如：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/PQBIZ1PDSTGzvuZX_WrUMA/zh-cn_image_0000002772865764.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F30079E655B7E7AAD0B90039885C19EFC848D445C4E884597FB9F071D6AF4D1A "点击放大")

代码中这样引用：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/v5I6h_pSRfKSGzJsBGeCJg/zh-cn_image_0000002772705798.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=37F03E11D8D2D5058C7397794303E75BB30899347FA46E86F6CB00A10E227B3D "点击放大")

这样引用会找不到模块，导致报错。修改引用方式，采用推荐的方式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/89VZ2y10Q3CiziwOi7a5JQ/zh-cn_image_0000002802145611.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DE0B13E75332839C20E47247AF238D1D9209DBBB8507B0A3FFF5CEF1209EF1F "点击放大")

**Q：被引用模块oh-package.json5配置有误，执行了ohpm install 并且成功地安装了依赖，但是还报错模块找不到，如何解决？**

**A**：被引用模块的 oh-package.json5 中配置了错误的types字段。该字段优先于main字段。如果 types 字段配置的不存在，就会报错模块找不到。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/wnM2r2JNRLicAi9dD8c19w/zh-cn_image_0000002802145613.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4249ED565FE0B3012B7515282543005BE10DB8A2A3F920E517F0E2EFB346B8D7)

如果该包中没有d.ets声明，可以删除这个字段。配置错误或不存在会导致报错。

**Q：oh-package.json5中dependencies中引入模块的名称和实际使用时import的不一致，如何解决？**

**A**：在代码中"import"时，应使用大写的"HAR"而不是"dependencies"里配置的"har"。务必保持完全一致，否则在Linux系统中会报错，提示模块找不到。引入和使用改成一致。

**Q：引用模块的oh-package.json5中main字段值和实际的文件名称大小写不一致，如何解决？**

**A**：将main字段和实际文件名称大小写改为一致。

**Q：Stage模板工程编译构建失败，提示"Cannot find module '@bundle:rollup_plugin_ignore_empty_module_placeholder' or its corresponding type declarations"，如何解决？**

**A** ：该问题源于工程引用了无对应实现文件的.d.ts声明文件。

1. 在build目录搜索rollup_plugin_ignore_empty_module_placeholder定位问题模块。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/6wdDCt7wR0OQi-T-Q-KXrQ/zh-cn_image_0000002802065529.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=26E2DE7AC01FB300AD11589DCBF09A26E7D73CB7D5E18AB86BFB11DF403CCE20)

   在输入栏中输入"rollup_plugin_ignore_empty_module_placeholder"，找到问题模块的中间文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/BOw8fV_TRd-sNoLBCaHpzg/zh-cn_image_0000002802065533.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=59D6C492B60267754FCA8E413F8473D510B5F77E6E737585ACFD58246C7455BC "点击放大")
2. 在引用类型文件中通过添加type显式声明符号类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/rZkQzmi3Ske9s2sEy6uicQ/zh-cn_image_0000002772705800.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=82BCEDC775BF645B8183B4836599C4F6CE2AA421DB2EBE930F8729BD141A7EDF "点击放大")

3. 同时排查是否从d.ts/d.ets中引用值类型符号。禁止在声明文件中声明值变量。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/IjBCKy2ySzO9PTPOqy7_SQ/zh-cn_image_0000002772865770.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E52E3C2FACFEBAB865ABAB9AC5D51F0976F8F0ADE5B8951A17857CB33885E9E5 "点击放大")


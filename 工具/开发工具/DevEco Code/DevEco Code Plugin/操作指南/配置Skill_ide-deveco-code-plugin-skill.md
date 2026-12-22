# 配置Skill

在日常工作中，我们经常需要处理重复性任务，如调整文档结构、撰写周报告等，每次都需要输入格式要求、偏好、操作流程，这种模式不仅耗时，也容易遗漏关键细节。Skill是一份标准化的操作指导教程，用于规范DevEco Code处理任务时的思考方式、执行步骤、输出格式及注意事项。开发者只需要定义一次，DevEco Code便能在后续的每次对话中自动识别并应用，实现"一次定义，长期稳定复用"。

DevEco Code支持导入Global Skills（全局Skills）和Project Skills（项目Skills）两种。其中，Global Skills支持当前用户在本地所有项目中使用，不可跨设备同步；Project Skills仅适用于当前项目。开发者根据业务需要选择导入对应的Skills。

## Skill的结构

Skill实际是一个包含SKILL.md文件的文件夹，在SKILL.md文件中以自然语言描述技能的名称、触发条件和执行步骤，定义自动化工作流。

SKILL.md文件写作时，严格遵循业界YAML Frontmatter（元数据） + Markdown Body（正文） 的统一规范，以及要确保内容结构清晰、触发词准确、没有错误处理，提升Skill可维护性和可复用性，使Agent能够稳定执行。

**Skill目录结构**

一个Skill中须包含SKILL.md文件，还可以根据实际需求添加其他文件，例如开发指南和API参考资料、可执行代码等。

```txt
<name>/                              # 技能根目录
│
├── SKILL.md                         # 【必填】技能的唯一入口文件
├── references/                      # 【可选】开发指南和API参考资料，帮助工具生成精准内容
│   ├── ref1.md
│   └── ref2.md
├── scripts/                         # 【可选】用于确定性、可靠性要求高或被反复重写的任务的可执行代码
│   └── helper.sh
├── assets/                          # 【可选】生成输出时的引用文件，如PPT模板
│   └── template.txt
└── 其他文件/文件夹                    # 【可选】其他更多文件/文件夹
```

**SKILL.md** **文件格式**

```md
---
name:必填，技能名称
description:必填，简要描述这个技能的功能和使用场景
when_to_use:选填
license:选填
metadata:选填
---

# 技能名称

正文指令内容...              
```

* SKILL.md命名固定，区分大小写，不支持修改，且SKILL.md文件大小不超过1MB。
* SKILL.md中Frontmatter要求：以"---"开始，以"---"或"..." 结束。
* SKILL.md中name要求：长度不超过128个字符，由字母、数字、点号、中划线、下划线组成，以字母或数字开头。
* SKILL.md中正文要求：必须有一级标题（技能名称），正文指令内容以纯净Markdown格式书写。
* Skill文件夹和压缩包的要求：压缩包的大小不超过100MB，其中文件个数不超过2048个；文件夹或压缩包中均为常规文件（不可为符号链接和设备文件等）；文件夹或压缩包中仅包含一个SKILL.md。

## 操作步骤

1. 点击DevEco Code界面**Menu** 中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/8SYKbAzSQ2ONbPB5uiyCjg/zh-cn_image_0000002838591901.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B91E6B6ADE2D3FEA17FAAA2E98A100B1FAB0DA42165F0D8D35C377AFB55F55C "单击放大")Skill卡片，或点击菜单栏**File > Setti**n**gs > AI > Skills** （鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting > Skills**），进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/XJL9LzJASh2uGEwwqM2qeA/zh-cn_image_0000002838711921.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2804A0DAF2629EEEC059B82ECC699F744F0FB910CDC4FE0A48E4AA252408B8F)

2. 在**Global Skills** 或**Project Skills** 下，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/fHifJSjQRsqD8kY0MDWD3A/zh-cn_image_0000002810591986.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC7D87E02473FB63D3C61DCD44A39AD967D9C5A75F755F5FAEABAD8193CA10A8)导入Skill文件夹或文件夹的压缩包（.zip格式），点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/wxnkdZH0QI272YD7gAmC2g/zh-cn_image_0000002810431984.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B760ABD241849DCE6B6981259D631BC862CAD4D148C8639164554F9F78A86C4)删除。SKILL.md的父目录为技能根目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/d1jlfdTRR1udTMdIT2Z8SA/zh-cn_image_0000002838591907.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E3F7D3874281D2201B51CFA50F1F4F07ADEBF02225214E72D53AA591A72C047 "单击放大")

3. 在**Global Skills** 和**Project Skills** 列表中，显示已导入的技能信息，包括启用状态、技能名称、描述信息（最多显示60字符）。鸿蒙电脑版DevEco Code不支持禁用/启用功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/xZfiOJhuThK23EbhtMpOdw/zh-cn_image_0000002810431990.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=970BC167118878AD21BFEB166A975BB50AC61AD80D6B81ED49EF6D63C816D093 "单击放大")

4. 返回DevEco Code，在输入框输入"**/**"可以查看所有的Skills，选择对应Skill后进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/YTVLFSuhSzyjtBM8_o6M7w/zh-cn_image_0000002838711915.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F06216BDD783B94981BA7AE5D61FCEEFB56A28B2D3192518FD765C80F2C615A6 "单击放大")


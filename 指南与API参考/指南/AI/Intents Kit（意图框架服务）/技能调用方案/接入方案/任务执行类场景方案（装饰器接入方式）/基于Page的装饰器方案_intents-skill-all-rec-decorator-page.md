# 基于Page的装饰器方案

## 概述

开发者使用@InsightIntentPage装饰器进行基于Page的意图声明，可快速将已有的Navigation页面接入意图框架，实现功能页面的拉起。

## 约束说明

* 仅支持Navigation页面架构跳转。
* 该跳转不能有自定义上下文依赖，比如必须打开前置页面才能跳转，开发者需要进行验证，确认兜底策略。
* 跳转页面时，默认使用Navigation页面栈进行push，如果开发者需要实现其他跳转逻辑，则需要自行适配。

## 开发示例

以购买电影票的意图为例，详细说明如下：

1. 装饰器添加位置：基于Page的装饰器需要添加在Entry页面组件上，建议在目标页面中进行声明。

   ```TypeScript
   import { InsightIntentPage } from '@kit.AbilityKit';

   class PurchaseMovieTicketsParam {
     public cinema?: string = '';
     public film?: string = '';
     public time?: string = '';
   }

   @Builder
   export function purchaseMovieTicketsIntentPageBuilder(pageName: string, param: object) {
     PurchaseMovieTicketsIntentPage({ param: param });
   }

   @InsightIntentPage({
     intentName: 'PurchaseMovieTickets',
     domain: 'PurchaseTickets',
     intentVersion: '1.0.1',
     displayName: '购买电影票',
     llmDescription: '用于在线购买电影票，允许用户选择指定影院、电影和场次时间进行购票。在用户明确表达购票需求，且已提供所有必要信息（cinema, film, time）时使用。如果信息不全或者用户只是查询电影信息、放映时间或票价，不应调用此工具。',
     uiAbility: 'EntryAbility',
     pagePath: './ets/pages/MainPage',
     navDestinationName: 'PurchaseMovieTicketsIntentPage',
     parameters: {
       'type': 'object',
       'properties': {
         'cinema': {
           'type': 'string',
           'description': '目标影院名称，仅支持平台合作的影院'
         },
         'film': {
           'type': 'string',
           'description': '目标电影名称，需为当前上映或即将上映且在影院排片列表中的电影'
         },
         'time': {
           'type': 'string',
           'description': '放映时间，必须为未来的场次，且需为影院当天有效排片时间；时间格式应为\'YYYY-MM-DD HH:MM\'（例如\'2025-07-01 19:30\'）'
         }
       },
       'required': ['cinema', 'film', 'time']
     }
   })
   @Entry
   @Component
   struct PurchaseMovieTicketsIntentPage {
     param: PurchaseMovieTicketsParam = new PurchaseMovieTicketsParam();
     cinema: string = '';
     film: string = '';
     time: string = '';
     aboutToAppear(): void {
       this.cinema = this.param?.cinema ?? '';
       this.film = this.param?.film ?? '';
       this.time = this.param?.time ?? '';
     }
     build() {
       NavDestination(){
         Text(`${this.cinema} ${this.film} ${this.time}`)
           .fontSize(30)
           .fontWeight(FontWeight.Bolder)
       }
       .title('IntentPage')
       .width('100%')
     }
   }
   ```

2. 装饰器的字段说明以及示例：@InsightIntentPage字段以及具体说明如下。

   |字段名称|类型|必选|说明|
   |:-----------------|:---------------------|:-|:---------------------------------------|
   |intentName|string|是|意图名称，最大长度：64。|
   |domain|string|是|意图所属的功能垂域。|
   |intentVersion|string|是|意图的版本号，用于兼容性管理。|
   |displayName|string|是|意图的展示名称，用于界面显示，最大长度：64。|
   |llmDescription|string|否|意图的描述，详细描述该意图可实现的能力，便于大模型理解并调用。|
   |parameters|Record<string, object>|否|意图参数定义，描述参数类型以及含义。|
   |uiAbility|string|否|页面依赖的UiAbility名，如果不传递默认使用EntryAbility。|
   |pagePath|string|是|Navigation组件所在页面的路径，路径基于Module的根目录的相对路径。|
   |navDestinationName|string|否|Navigation子页面名称，如果不填写，则跳转到pagePath指定的页面。|

   为便于大模型理解和调用，相关参数定义需要遵照[自定义意图相关信息定义规范](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-specification)。
3. 装饰器的添加方式：装饰器可以直接手动添加，同时也支持一键生成装饰器，建议使用后者，此方式需要安装相应插件，详细步骤如下。

   1. 打开CodeGenie插件：在DevEco Studio右侧边栏点击CodeGenie或输入快捷键Alt/Option+U，可以进入DevEco CodeGenie。若使用非最新版本的DevEco Studio，可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-codegenie)获取并使用相关功能，具体请参考[插件获取及安装](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-codegenie#section18337533718)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/-g-9pZmoQD2asOVFY-ghqg/zh-cn_image_0000002797993166.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F804E7F9DA5EC1CA0C21CBD09E3B96C112668BEB29D21B0450F4CB51C2EE92C)
   2. 框选想要接入意图框架功能的代码。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/WX5tOrhJQru2oSKou5sL7A/zh-cn_image_0000002826633035.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=50DE3479CE5B968AE4C54AD67BB7E5F43B7B884889C3F3454A708003C9A6BF92)
   3. 在选中的代码块上右键CodeGenie > Insight Intent，选择适合的装饰器。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/ej9mUojISKuuKCXESerliA/zh-cn_image_0000002826513097.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=418469285BF2D028D25C67D664D51E47FB05AA815885AA62A4BFB8EF6FF6670F)
   4. 在DevEco CodeGenie对话框中对意图定义，功能，参数等进行描述。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/_szBW255TceVE-orFbQ5Fg/zh-cn_image_0000002798153096.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=118FCD8C945DA6C86ED169E36DD46C780AF4058855CA83A7DCCCD6804ECCD53F)
   5. 回车或者点击发送按钮，即可生成对应的装饰器内容。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/hKN3ZckPQyScBnCFqccb0w/zh-cn_image_0000002797993168.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB21CB19393BBA6834A0378B007F87EB9055A9D1A31BF6B6B02635325EDF5ECB)
   6. 将光标放置于要插入装饰器的位置，点击插入图标，即可在对应位置插入装饰器。

      插入前：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/l-UfmPBGQDy1AK5y_HotSw/zh-cn_image_0000002826633037.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=21F962C8BE646B0A0272166B83E95A17451E759F1FDACC8B9644ED321881FE74)

      插入后：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/BfSHW2nUTo2fw9Okv73F3A/zh-cn_image_0000002826513099.png?HW-CC-KV=V1&HW-CC-Date=20261130T072724Z&HW-CC-Expire=31536000000&HW-CC-Sign=7841E3CB34824EDEE33FB7228BD7E4DF1A74DB5E150C5718C34446692D70F074)


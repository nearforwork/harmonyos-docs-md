# (可选）一键生成Model Class

云数据库支持从端侧或者云侧云函数（含云对象）访问云数据库，代码涉及调用云数据库时，需引入对应云数据库对象类型的Model Class。当前支持为对象类型一键生成Server Model与Client Model，供您在端侧及云侧云函数（含云对象）开发时引用。

## 生成Server Model

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Server Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/jrVFnL4WTNaEpxJrNOdQ5w/zh-cn_image_0000002214704509.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D2A8C78339C56FCD722D93AD3CED86DFE1D9F65D7AF417571B8F03787E088ED)

2. 选择生成的Server Model文件存放的云函数（或云对象）目录，以"id-generator"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/aIl1LTW4SL2SCnZUoECXXw/zh-cn_image_0000002214704513.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=B75FFFAE97D066E54956243EAB9DE74831BE3FC61AF57583EC07E4953DACCBF9)

3. 点击"OK"。 指定目录下生成对应对象类型的Server Model文件，后续您便可以在代码中方便地引用该Server Model 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/NJT5a3xWSAeLEHfUM_Mx3g/zh-cn_image_0000002179498268.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=966AC8F89ADE7581A12F64EE491B7D65C5317AD775F605801FC9BC7A2071AC2A)
4. 在云对象"id-generator"目录的package.json文件中引入@hw-agconnect/cloud-server依赖。

   ```typescript
   "dependencies": {
     "@hw-agconnect/cloud-server": "latest"
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/XoKUdFFiRnOddWGgBU9dmg/zh-cn_image_0000002308906729.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF5D2E431947DF6C74C9F74B4E891FA69FF416A54F75F91BCF633F7B4FE66848)
5. 在云对象文件idGenerator.ts中添加如下代码，实现云函数访问云数据库。

   ```screen
   import { cloud } from '@hw-agconnect/cloud-server'; 
   import { Post } from './Post'; // Post是Server Model 

   // Demo是Post对象类型使用的存储区名
   const collection = cloud.database({ zoneName: 'Demo' }).collection(Post);

   // IdGenerator云对象，实现了对Post对象类型的查询和更新
   export class IdGenerator {
     query() {
       return collection.query().get();
     }

     upsert(posts: Post[]) {
       return new Promise((resolve, reject) => {
         collection.upsert(posts.map(post => Post.parseFrom(post)))
           .then(result => resolve({ result }))
           .catch(err => reject(err))
       });
     }
   }
   ```

   > 注意
   >
   > 如果定义的云数据库表字段中包含ByteArray或Date类型的字段，在插入或者更新云数据库时需要使用Server Model的parseFrom方法将入参转化成API识别的类型，例如上述示例中的Post.parseFrom方法。

## 生成Client Model

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Client Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/3RmhFCQ4Sl2Z6ef98Y3Ltw/zh-cn_image_0000002214858901.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BC830C2CB11479174D607A9A701782D2A36CD0D46EE5433C5200E23D758CB4C)

2. 选择生成的Client Model文件存放的端侧目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/MtjPFyp-S9Cs6T8D1bCVWA/zh-cn_image_0000002214858897.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=9993376640D546286C50570C9302ACF4D95ED110ADF1E208A245F347C97F8654)

3. 点击"OK"。 指定目录下生成对应对象类型的Client Model文件，后续您便可以在端侧代码中方便地引用该Client Model，具体可参考端云一体化工程初始化代码中的Client Model示例（"ets/pages/CloudDb/Post.ts"）在CloudDb.ets以及DbInset.ets中的引用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/n9n6AfkqR2amL-W4FgjuOQ/zh-cn_image_0000002179338564.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4460A3CEC04801E8D7FB0B5FED89E844B9DFBFFCD341A2368BDF604B36DBB16)


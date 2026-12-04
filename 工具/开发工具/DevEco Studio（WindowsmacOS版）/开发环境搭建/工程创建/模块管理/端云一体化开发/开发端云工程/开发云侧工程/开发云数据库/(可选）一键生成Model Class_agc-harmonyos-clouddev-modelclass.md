# (可选）一键生成Model Class

云数据库支持从端侧或者云侧云函数（含云对象）访问云数据库，代码涉及调用云数据库时，需引入对应云数据库对象类型的Model Class。当前支持为对象类型一键生成Server Model与Client Model，供您在端侧及云侧云函数（含云对象）开发时引用。

## 生成Server Model

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Server Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/WEXwplDSSQCyAn46FVAFsA/zh-cn_image_0000002214704509.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=B89706009C565C9884066D7A4CA74BE5BAC454EDCDF465239B5FB48C8AD9F3FB)

2. 选择生成的Server Model文件存放的云函数（或云对象）目录，以"id-generator"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/M4mmly1QRPi_mV20MDc58A/zh-cn_image_0000002214704513.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=51F8150542452B168B21A9CDA511AE1BC97CFB1E634850BAEE34F8D6AFF0188D)

3. 点击"OK"。 指定目录下生成对应对象类型的Server Model文件，后续您便可以在代码中方便地引用该Server Model 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/St-Hn2unQT6XG9YtGPD4pQ/zh-cn_image_0000002179498268.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F10A42B4F799274BDA21427A51AD94098218FA79E7DBEAC0F970D923A154941)
4. 在云对象"id-generator"目录的package.json文件中引入@hw-agconnect/cloud-server依赖。

   ```typescript
   "dependencies": {
     "@hw-agconnect/cloud-server": "latest"
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/9AyewmGOS4-ELub91j_kQg/zh-cn_image_0000002308906729.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF152C2878979BCAAC442DA33CFBCA955CEEB78F080412DCD9B47CCCC5F69A52)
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

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Client Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/3qU6vFzeR-Cnvx0vv0SGNw/zh-cn_image_0000002214858901.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4B7AA507024EEB17C2FDCE1B257927DE66F0FB492EBFB4784E29821BA4A9B65)

2. 选择生成的Client Model文件存放的端侧目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/WkIjyIJjQ_OMulGNVrXwfQ/zh-cn_image_0000002214858897.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=86FBD11EAD6CEC1917FB7482BEBB6C4004CEC66C137647307F989B02DE1F2119)

3. 点击"OK"。 指定目录下生成对应对象类型的Client Model文件，后续您便可以在端侧代码中方便地引用该Client Model，具体可参考端云一体化工程初始化代码中的Client Model示例（"ets/pages/CloudDb/Post.ts"）在CloudDb.ets以及DbInset.ets中的引用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/iWiRi_yaSY2pZ2tV8c2AGA/zh-cn_image_0000002179338564.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A5F82693A674092195E8F2F8198207BFDE6CEC497EE20DE55F3DE567024399E)


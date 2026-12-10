# (可选）一键生成Model Class

云数据库支持从端侧或者云侧云函数（含云对象）访问云数据库，代码涉及调用云数据库时，需引入对应云数据库对象类型的Model Class。当前支持为对象类型一键生成Server Model与Client Model，供您在端侧及云侧云函数（含云对象）开发时引用。

## 生成Server Model

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Server Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/7NlslSFPTLi6oSSwbAIDaA/zh-cn_image_0000002214704509.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FF196DCE35E4BFAF9ED28105A8CC4EE482FC79E825B44293C7EB08F036145F8)

2. 选择生成的Server Model文件存放的云函数（或云对象）目录，以"id-generator"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/8nZ4_0kmT4y3EIFpNnaouQ/zh-cn_image_0000002214704513.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6993ADB6346B60FC728D59B944E4A79D37B4B4BE9D7F5F38B210551E73A52473)

3. 点击"OK"。 指定目录下生成对应对象类型的Server Model文件，后续您便可以在代码中方便地引用该Server Model 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/MT6sldZFSWKUlylnd7Auuw/zh-cn_image_0000002179498268.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B5B6D1E4AED5BF18257CB62EFD5B76DC95AE1714BFA5BEE97973DCE7732ECDE)
4. 在云对象"id-generator"目录的package.json文件中引入@hw-agconnect/cloud-server依赖。

   ```typescript
   "dependencies": {
     "@hw-agconnect/cloud-server": "latest"
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/GjjN9y3DQFGiTiTJ5n3R_A/zh-cn_image_0000002308906729.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A65E7495BE29D4BC9CCD501440682B02521C40BB53989C3134764F04864206A0)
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

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Client Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/_xphGO0cQfexZUKiuvledQ/zh-cn_image_0000002214858901.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=D25D151AE972F139E405D7BC0EEA6F00D39503BA82E1D84665F5C31F48C99662)

2. 选择生成的Client Model文件存放的端侧目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/_Hao3OvSQp6dkbAociMo3A/zh-cn_image_0000002214858897.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ED75524FC1DB7E80BC12F2847DCBB426545F8EE3E9C8CC3C9DC24113E28EF10)

3. 点击"OK"。 指定目录下生成对应对象类型的Client Model文件，后续您便可以在端侧代码中方便地引用该Client Model，具体可参考端云一体化工程初始化代码中的Client Model示例（"ets/pages/CloudDb/Post.ts"）在CloudDb.ets以及DbInset.ets中的引用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/0CG7PAe8QVKwr0lLEZU5_w/zh-cn_image_0000002179338564.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EE20760EA56787C839CB743E898E8CF5176EFD068D70E2BC4E17BCFDFFD3711)


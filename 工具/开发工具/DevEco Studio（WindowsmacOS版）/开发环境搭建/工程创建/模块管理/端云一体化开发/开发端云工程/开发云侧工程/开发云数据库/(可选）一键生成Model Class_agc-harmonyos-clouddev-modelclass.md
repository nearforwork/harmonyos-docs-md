# (可选）一键生成Model Class

云数据库支持从端侧或者云侧云函数（含云对象）访问云数据库，代码涉及调用云数据库时，需引入对应云数据库对象类型的Model Class。当前支持为对象类型一键生成Server Model与Client Model，供您在端侧及云侧云函数（含云对象）开发时引用。

## 生成Server Model

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Server Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/3s8A-IeWQBag_gOLevhibA/zh-cn_image_0000002214704509.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5008F96189B9726A9E0F1CE05A2298D3C35E97FE7E1DF2A6B6A899B44A30DA0)

2. 选择生成的Server Model文件存放的云函数（或云对象）目录，以"id-generator"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/Bm3Ih4hVRVis7WHFN6eLJg/zh-cn_image_0000002214704513.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B11058751CB8602121CA17F71656835AE133A3F6EF5A6ABAC501AB013CE217A6)

3. 点击"OK"。 指定目录下生成对应对象类型的Server Model文件，后续您便可以在代码中方便地引用该Server Model 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/DjGTHsyCTEGp6j2ecQWfAw/zh-cn_image_0000002179498268.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BBE06DBD48D1667F5F2D38E64EDDD8B8522B8ED05B732062DF2B589D1AC715A)
4. 在云对象"id-generator"目录的package.json文件中引入@hw-agconnect/cloud-server依赖。

   ```typescript
   "dependencies": {
     "@hw-agconnect/cloud-server": "latest"
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/OaMTC94lSf2nqGSR4NWeYQ/zh-cn_image_0000002308906729.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DA74A20C986A5B8B0BA719E9B3B2BFE65CA862EBA43FCB6C5BF1A7E1F141BE3)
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

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Client Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/OgJKawU9SK2yA2ECQ1-8Gg/zh-cn_image_0000002214858901.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC51A27E101A0CD11A10723E6F50AE84697FE1DFC3359D4B2FD32923FFB53429)

2. 选择生成的Client Model文件存放的端侧目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/zvCVY8eiRteXIR8Y903_ow/zh-cn_image_0000002214858897.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D39ACD5801A4DF2732F513C3F8727BAD0625AD2F4C36A264C1DFBB7B16422D65)

3. 点击"OK"。 指定目录下生成对应对象类型的Client Model文件，后续您便可以在端侧代码中方便地引用该Client Model，具体可参考端云一体化工程初始化代码中的Client Model示例（"ets/pages/CloudDb/Post.ts"）在CloudDb.ets以及DbInset.ets中的引用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Yw-AxTgnRaCIIHGTii_pwg/zh-cn_image_0000002179338564.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=053EB4557CF0011784F1F2AFB1F8F4FC2FFC5B148641F273C39AC55CEE409C8F)


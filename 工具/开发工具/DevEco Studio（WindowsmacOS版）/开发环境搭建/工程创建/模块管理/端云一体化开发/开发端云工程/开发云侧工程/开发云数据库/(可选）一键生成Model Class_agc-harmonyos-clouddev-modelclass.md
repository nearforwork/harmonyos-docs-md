# (可选）一键生成Model Class

云数据库支持从端侧或者云侧云函数（含云对象）访问云数据库，代码涉及调用云数据库时，需引入对应云数据库对象类型的Model Class。当前支持为对象类型一键生成Server Model与Client Model，供您在端侧及云侧云函数（含云对象）开发时引用。

## 生成Server Model

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Server Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/VbKHvOs6Q7qIJ5nzo1G2fw/zh-cn_image_0000002214704509.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9006F4C67E26FF97998626465748A5C596FF850EB2C7F96F62BF216580124E14)

2. 选择生成的Server Model文件存放的云函数（或云对象）目录，以"id-generator"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/IvQ1qDu3QOS1EGLpHIKWzA/zh-cn_image_0000002214704513.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA481905A31E84189EACC7C4CB66D42B33815A9E5A3C9CD33BE09229ACAA3139)

3. 点击"OK"。 指定目录下生成对应对象类型的Server Model文件，后续您便可以在代码中方便地引用该Server Model 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/TlvnYhlxQJ67aYJj-doHQw/zh-cn_image_0000002179498268.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=91D8826241D7F203C3CDB543A2B13E663526AA858440C8231D64F315948E895D)
4. 在云对象"id-generator"目录的package.json文件中引入@hw-agconnect/cloud-server依赖。

   ```typescript
   "dependencies": {
     "@hw-agconnect/cloud-server": "latest"
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/7Hn-cEfCTOiDu5oCoWl41Q/zh-cn_image_0000002308906729.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E712A7D1EE3D412147ED68388880E2F15C6F8642487AAE5234D3B8E88B441EBE)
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

1. 右击需要调用的对象类型文件（以"Post.json"为例），选择"Generate Client Model"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/33QTYDhOSCauh2mnyrlqwg/zh-cn_image_0000002214858901.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=809700E5B18E18FC14C55B83762A42EDCDAFDDC69B1A1D0887CB1B0F619ADCE5)

2. 选择生成的Client Model文件存放的端侧目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/yuE1yF26T-SAsZ49ybQyIA/zh-cn_image_0000002214858897.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDF1469A98060435E302BFD09905D80B1EEBD78C20FAB639CA53D2156C57A811)

3. 点击"OK"。 指定目录下生成对应对象类型的Client Model文件，后续您便可以在端侧代码中方便地引用该Client Model，具体可参考端云一体化工程初始化代码中的Client Model示例（"ets/pages/CloudDb/Post.ts"）在CloudDb.ets以及DbInset.ets中的引用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/lwWSe4MiRhmitCXBnsLVcQ/zh-cn_image_0000002179338564.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1674A7C03E51961E57E7CAE791816EB61BD4BD49D4029F9F23F8F9879F59D9E)


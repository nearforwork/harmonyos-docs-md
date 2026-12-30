# ohosTest测试文件引用了entry模块的方法，测试时报cppcrash

**问题现象**

如果ohosTest测试文件引用了entry的方法，并且entry中存在以普通形式（例如"entry/ets/workers/Worker.ets"）加载worker时，测试执行期间会报cppcrash。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/pQE3iOy1QJaJ974ujUbFIA/zh-cn_image_0000002654798189.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE98B8870639271ECA8ACC17DDBB51A60CB9DC772C1F150A5D76A5F529655246)

**解决措施**

修改entry中实例化worker的路径形式为带@标识的路径加载形式或相对路径加载形式，再次执行测试以确保可以正常通过。

* @标识路径加载形式("@entry/ets/workers/Worker.ets")： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/UKLBSEGZTj6J6qktszcMiQ/zh-cn_image_0000002624638728.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=37AB14AAC8237A783ECABC68097927418D83463C5F2C72C77DFB3037C1DAFDE8)

* 相对路径加载形式("../workers/Worker.ets")： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/4CbAPdgUQ2-qzJQKLxha4Q/zh-cn_image_0000002654838145.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D9258882980AB2895758040DF1C2C29DEEE4F4A23D4B766B3EEDD7AE2A28D1A)


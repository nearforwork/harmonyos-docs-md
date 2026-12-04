# HAR包编译脚本编写常见问题

**Q：如何写har包的编译脚本？**

**A**：在har包目录下的hvigorfile.ts文件中编写代码如下：

```ts
import { harTasks } from '@ohos/hvigor-ohos-plugin';

function harTask(): HvigorPlugin {
    return {
        pluginId: 'harTask',
        apply(node: HvigorNode) {
            console.log('hello harTasks!');
        }
    }
}

export default {
    system: harTasks,
    plugins: [harTask()]
}
```


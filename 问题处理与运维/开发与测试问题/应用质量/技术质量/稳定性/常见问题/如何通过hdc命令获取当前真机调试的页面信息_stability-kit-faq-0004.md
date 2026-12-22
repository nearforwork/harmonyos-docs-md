# 如何通过hdc命令获取当前真机调试的页面信息

**Q：如何通过hdc命令获取当前真机调试的页面信息，判断当前是哪一个page页面？**

A：获取当前真机调试的页面信息，操作步骤如下：

1. 执行hdc命令，将在真机的/data/local/tmp目录下生成一个json文件，命令参考如下：

   ```screen
   hdc shell uitest dumpLayout
   ```

2. 通过DevEco Device File Browser查看/data/local/tmp下的layout_xxx.json文件,type为root的attributes属性展示了当前页面对应的应用信息：abilityName、bundleName，以及当前页面对应的页面路径PagePath。


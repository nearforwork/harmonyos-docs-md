# keyboard-accessory

设置input/textarea聚焦时键盘上方cover-view/cover-image工具栏视图。

**起始版本：** 2.0.7

**依赖关系：** HarmonyOS SDK版本≥5.1.0(18)

**约束与限制：**

支持Popover API；视图最大高度为200px。

**示例：**

hxml文件：

```html
<textarea>
  <keyboard-accessory>
    <cover-view>1</cover-view>
    <cover-view>2</cover-view>
  </keyboard-accessory>
</textarea>
```


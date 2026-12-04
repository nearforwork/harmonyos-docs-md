# 预览告警"@Consume/@Link decorated property <propertyName> not initialized"

**问题现象**

启动预览后，预览窗口显示白屏，上方出现错误信息："Preview failed. View details in the PreviewerLog window."

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/RjOb227tTpiOQoB7nP8R2g/zh-cn_image_0000002654797821.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DDB7BA6391A355F72C7BED935288753958B6A0BFD2F39F8BEA2D601895AD829 "点击放大")

此时，PreviewerLog 窗口显示如下告警信息："@Consume/@Link 装饰的属性 _<propertyName>_未初始化。"

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/XiJjJqTaTgaVngukZIuh9Q/zh-cn_image_0000002624638362.png?HW-CC-KV=V1&HW-CC-Date=20261204T072904Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E39FD264385C4D9D9AE7DBCEECBDCE8E23BA6D199E58C3D414C01878FB214D5)

**解决措施**

由于@Consume/@Link装饰的成员需要与父组件建立绑定关系，单独预览时无法完成初始化，因此如果预览包含@Consume（或@Link）装饰的成员的页面或组件，就可能会出现空白屏幕。

建议不要直接预览含有@Consume或@Link装饰的子组件，而应通过预览父组件来查看子组件的预览效果。

示例代码：

```typescript
// Suggest adding @ Preview on ParentComp to preview the preview effect of ChildComp
@Preview
@Component
struct ParentComp {
  // @Provide decoration is provided by the entrance component ParentComp as its descendant component
  @Provide reviewVotes: number = 10;

  build() {
    Column() {
      Button(`reviewVotes(${this.reviewVotes}), give +1`)
        .onClick(() => this.reviewVotes += 1)
      ChildComp()
    }
  }
}

// @Preview is not recommended to directly preview ChildComp
@Component
struct ChildComp {
  // The variable decorated with '@Consume' is bound to the variable decorated with '@Provide' in its ancestor component ParentComp using the same attribute name
  @Consume reviewVotes: number;
  build() {
    Column() {
      Text(`reviewVotes(${this.reviewVotes})`)
      Button(`reviewVotes(${this.reviewVotes}), give +1`)
        .onClick(() => this.reviewVotes += 1)
    }
    .width('50%')
  }
}
```


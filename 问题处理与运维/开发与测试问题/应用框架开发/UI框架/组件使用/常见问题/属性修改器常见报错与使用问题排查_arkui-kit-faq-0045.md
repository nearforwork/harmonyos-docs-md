# 属性修改器常见报错与使用问题排查

**Q：使用attributeModifier时程序崩溃，报错 Error message:Cannot read property observeComponentCreation2 of undefined，该如何解决？**

```ts
class NavigationModifier implements AttributeModifier<NavigationAttribute> {
  applyNormalAttribute(instance: NavigationAttribute): void {
    instance.title({ builder: mainToolbarLayout(), height: 60 }); // 此处入参为CustomBuilder
  }
}

@Builder
function mainToolbarLayout() {
  Row() {
    Text('ceshi');
    Blank();
    Image($r('app.media.startIcon'))
      .width(20)
      .height(20)
      .objectFit(ImageFit.Contain);
  }.padding({ left: 12, right: 12 })
  .height('100%').width('100%');
}
```

**A：**用NavigationAttribute把Navigation的title整理成一个公共的动态属性时，程序报错闪退。

原因：不支持入参或者返回值为CustomBuilder的属性。Navigation的[title](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-navigation#title)方法支持CustomBuilder参数。

修改建议：直接在组件尾部调用属性或使用[@Extend](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-extend)封装。

````screen
```TypeScript-b17961954522412t9-0
    @Component
    struct SceneOne {
      build() {
        Navigation() {
        }
        .title({ builder: mainToolbarLayout(), height: 60 })
        .height('100%')
        .width('100%');
      }
    }
```
````

**Q：使用attributeModifier时程序崩溃，报错 Error message:undefined is not callable，该如何解决？**

```ts
class TextModifier implements AttributeModifier<TextAttribute> {
  applyNormalAttribute(instance: TextAttribute): void {
    instance.hitTestBehavior(HitTestMode.Default)
      .copyOption(CopyOptions.InApp)
      // bindSelectionMenu第二个入参为CustomBuilder
      .bindSelectionMenu(TextSpanType.TEXT, longPressEmptyMenu, TextResponseType.LONG_PRESS);
  }
}

@Builder
function longPressEmptyMenu() {
  // 需要让Menu组件为空，才能达到长按选中但不出现默认菜单的效果
  Column() {
    Menu() {
    };
  };
}
```

**A：**Text组件使用attributeModifier绑定bindSelectionMenu崩溃，程序报错闪退。

原因：不支持入参或者返回值为CustomBuilder的属性。Text的[bindSelectionMenu](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#bindselectionmenu11)方法第二个入参为CustomBuilder类型。

修改建议：直接在组件尾部调用属性或使用[@Extend](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-extend)封装。

```ts
@Component
struct SceneTwo {
  build() {
    Text('hello world')
      .textExt();
  }
}

@Extend(Text)
function textExt() {
  .bindSelectionMenu(TextSpanType.TEXT, longPressEmptyMenu, TextResponseType.LONG_PRESS);
}
```

完整代码如下：

```ts
@Entry
@Component
struct AttributeModifierDemo {
  build() {
    Column() {
      SceneOne();
      SceneTwo();
    };
  }
}

@Component
struct SceneOne {
  build() {
    Navigation() {
    }
    .title({ builder: mainToolbarLayout(), height: 60 })
    .height('100%')
    .width('100%');
  }
}

@Component
struct SceneTwo {
  build() {
    Text('hello world')
      .textExt();
  }
}

@Extend(Text)
function textExt() {
  .bindSelectionMenu(TextSpanType.TEXT, longPressEmptyMenu, TextResponseType.LONG_PRESS);
}

@Builder
function mainToolbarLayout() {
  Row() {
    Text('ceshi');
    Blank();
    Image($r('app.media.startIcon'))
      .width(20)
      .height(20)
      .objectFit(ImageFit.Contain);
  }.padding({ left: 12, right: 12 })
  .height('100%').width('100%');
}

@Builder
function longPressEmptyMenu() {
  // 需要让Menu组件为空，才能达到长按选中但不出现默认菜单的效果
  Column() {
    Menu() {
    };
  };
}
```

**Q：设置HdsNavigation的titleBar时，入参中没有填入CustomBuilder，也会报错"undefined is not callable"，为什么？**

**A：**HdsNavigation的titleBar中包含了类型为CustomBuilder的可选参数，因此不支持在动态属性中使用，即使使用过程中没有填入CustomBuilder也会有相应报错。

**Q：在API19环境下，attributeModifier使用onVisibleAreaChange属性导致闪退，报错Method not implemented。**

**A：**报错Method not implemented，说明该属性当前不支持attributeModifier。从API20开始，onVisibleAreaChange该接口支持在attributeModifier中调用。


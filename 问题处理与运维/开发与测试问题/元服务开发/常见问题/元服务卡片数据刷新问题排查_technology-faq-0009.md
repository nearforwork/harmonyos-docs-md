# 元服务卡片数据刷新问题排查

**Q：元服务如何主动将数据传输到卡片上？**

**A** ：卡片提供方可以使用[formProvider.updateForm](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderupdateform)接口传输数据，卡片UI通过LocalStorageProp接收数据，并用于卡片页面的刷新等，参考：[ArkTS卡片主动刷新](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-active-refresh)。

**Q：ASCF元服务页面更新数据后，如何触发服务卡片刷新？**

**A** ：ASCF元服务页面更新数据后，需要通过桥接机制通知ArkTS Ability侧主动触发卡片刷新。完整链路为：ASCF页面写入数据→调用has.callNativeAsync()通知ArkTS侧→ArkTS Ability调用[formProvider.reloadForms](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderreloadforms22)触发刷新→EntryFormAbility的onUpdateForm()中读取最新数据并调用[formProvider.updateForm](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderupdateform)更新卡片视图。

使用formProvider.reloadForms触发刷新。

ASCF页面侧，在按钮点击事件中写入数据后调用桥接方法：

```js
async function generateAndRefresh() {
  const value = Math.floor(Math.random() * 1000000)
  has.setStorageSync('randomNumber', value)
  await has.callNativeAsync('refreshServiceCard', {
    formName: 'RandomNumberCard'
  })
}
```

ArkTS Ability侧，在onNativeCalledAsync中接收桥接调用并触发卡片刷新：

```ts
import { formProvider } from '@kit.FormKit';
import { common, UIAbility } from '@kit.AbilityKit';

export default class EntryAbility extends UIAbility {
  async onNativeCalledAsync(method: string, params?: Record<string, Object>): Promise<string> {
    if (method === 'refreshServiceCard') {
      const context = this.context as common.UIAbilityContext;
      await formProvider.reloadForms(
        context,
        'entry',
        'EntryFormAbility',
        'RandomNumberCard'
      );
      return JSON.stringify({ success: true });
    }
    return JSON.stringify({ success: false, message: 'unknown method' });
  }
}
```

EntryFormAbility的onUpdateForm中读取最新数据并更新卡片：

```ts
import { formBindingData, FormExtensionAbility, formProvider } from '@kit.FormKit';
import { preferences } from '@kit.ArkData';
import { BusinessError } from '@kit.BasicServicesKit';

const STORE_PATH = '/data/storage/el2/base/haps/random_store';

export default class EntryFormAbility extends FormExtensionAbility {
  async onUpdateForm(formId: string): Promise<void> {
    const pref = await preferences.getPreferences(this.context, STORE_PATH);
    const randomNumber = await pref.get('randomNumber', 0) as number;
    const formData = formBindingData.createFormBindingData({
      randomNumber: String(randomNumber)
    });
    try {
      await formProvider.updateForm(formId, formData);
    } catch (err) {
      console.error(`updateForm failed: ${JSON.stringify(err as BusinessError)}`);
    }
  }
}
```

使用formId列表直接更新卡片。

当当前API版本不支持reloadForms或无法获取合适的UIAbilityContext时，可以在onAddForm时将formId持久化保存，ArkTS侧读取所有formId后直接调用[formProvider.updateForm](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderupdateform)逐个更新卡片，绕过onUpdateForm回调。

**Q：设置了元服务卡片周期性刷新，元服务卡片不能刷新，是什么原因？**

**A** ：检查resources/base/profile/目录下的配置文件[form_config.json](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-configuration#配置文件字段说明)的配置信息，属性updateEnabled是否设置为true，服务卡片默认是关闭自动刷新的。

**Q：修改Preferences中的数据后，卡片为什么没有自动刷新？**

**A**：Preferences只是共享存储，修改其中的数据不会触发卡片的onUpdateForm回调。需要在修改数据后，主动调用formProvider.updateForm()或formProvider.reloadForms()触发卡片刷新。


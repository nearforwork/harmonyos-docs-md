# 获取书籍信息

在导入本地书籍到书架时，开发者需通过[DocumentViewPicker](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-file-picker#documentviewpicker)先将书籍文件导入到[应用沙箱目录](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-sandbox-directory)，然后利用解析能力获取书籍信息，包括书封、书名及作者等，以完成书架内容的展示。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/IXsKQcr6QByRC_Mw6DSQyw/zh-cn_image_0000002801148400.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=25A5D432D7A863DEC94A55BB2B04D2366E4AF57F4241D92AB5898A9ECA6BAC61)

## 接口说明

获取书籍信息共涉及3个接口，具体API说明请参考下表。

|接口名|描述|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------|
|[getDefaultHandler](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/reader-book-parser#getdefaulthandler)(path: string): Promise<BookParserHandler>|获取书籍默认解析器。|
|[getBookInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/reader-book-parser#getbookinfo)(): BookInfo|获取书籍信息。|
|[getResourceContent](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/reader-book-parser#getresourcecontent)(spineIndex: number, filePath: string): ArrayBuffer|获取书籍内容资源。|

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { common } from '@kit.AbilityKit';
   import { bookParser } from '@kit.ReaderKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { image } from '@kit.ImageKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```

2. 通过提前导入到[应用沙箱目录](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-sandbox-directory)中的书籍文件，初始化书籍解析器。

   ```typescript
   private defaultHandler: bookParser.BookParserHandler | null = null;

   aboutToAppear(): void {
     this.init().then(() => {
     }).catch((error: BusinessError) => {
       hilog.error(0x0000, 'ReaderLog', `init failed, Code: ${error.code}, message: ${error.message}`);
     });
   }

   private async init() {
     let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
     let path: string = `${context.filesDir}/abc.epub`;
     try {
       this.defaultHandler = await bookParser.getDefaultHandler(path);
     } catch (error) {
       hilog.error(0x0000, "ReaderLog", `getDefaultHandler failed, Code: ${error.code}, message: ${error.message}`);
     }
   }
   ```

3. 获取书名、作者、书封信息并进行展示。

   ```typescript
   @State bookCover: PixelMap | null = null;
   @State bookTitle: string = '';
   @State author: string = '';

   aboutToAppear(): void {
     this.init().then(() => {
       this.getBookInfo();
     }).catch((error: BusinessError) => {
       hilog.error(0x0000, 'ReaderLog', `init or getBookInfo failed, Code: ${error.code}, message: ${error.message}`);
     });
   }

   private async getBookInfo() {
     let imageSource: image.ImageSource | null = null;
     try {
       let bookInfo: bookParser.BookInfo | undefined = this.defaultHandler?.getBookInfo();
       if (bookInfo) {
         this.bookTitle = bookInfo.bookTitle || '';
         this.author = bookInfo?.bookCreator || '';
         let buffer = this.defaultHandler?.getResourceContent(-1, bookInfo.bookCoverImage);
         if (buffer) {
           imageSource = image.createImageSource(buffer);
           this.bookCover = await imageSource.createPixelMap();
         }
         hilog.info(0x0000, 'ReaderLog', 'getBookInfo bookInfo is: ' + JSON.stringify(bookInfo));
       }
     } catch (error) {
       hilog.error(0x0000, 'ReaderLog', `getBookInfo failed, Code: ${error.code}, message: ${error.message}`);
     } finally {
       if (imageSource) {
         imageSource.release();
       }
     }
   }

   build() {
     Column() {
       Text('书名：' + this.bookTitle)
         .fontSize(20)
         .fontColor("#E6000000")
         .margin({ top: 50 })
       Text('作者：' + this.author)
         .fontSize(20)
         .fontColor("#E6000000")
         .margin({ top: 10 })
       Image(this.bookCover)
         .width(200)
         .aspectRatio(3 / 4)
         .borderRadius(5)
         .margin({ top: 10 })
     }
     .alignItems(HorizontalAlign.Start)
     .margin({ left: 10, right: 10 })
   }
   ```


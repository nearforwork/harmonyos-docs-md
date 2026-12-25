# 文件解压缩解决方案

## 概述

文件解压缩是工具类应用的实用场景：应用常需要将沙箱内的目录打包为 zip（如文件导出、数据备份），或将已有的 zip 包解压到沙箱目录后使用（如下载的附件、离线资源包）。解压是 CPU/IO 密集型操作，大文件直接在主线程解压会造成 UI 卡顿；当压缩对象扩大到数十上百 MB 的日志与离线资源包时，还需要进度可见、可随时取消以及更高的吞吐性能。

本方案覆盖两条实现路径：轻量场景直接在 ArkTS 层使用 zlib 模块（含 Worker 线程解压）；高性能场景使用 API 26 新增的 Archive 压缩解压缩 Native 框架，通过 N-API 封装提供归档、流式、缓冲区三类压缩解压能力，并支持进度回调与任务取消。

本文围绕以下场景展开：

* **zlib 文件压缩解压**：使用 @ohos.zlib 在 ArkTS 层完成目录压缩、直接解压、Worker 线程解压与批量解压，适合轻量、快速接入的压缩解压诉求。
* **Archive 高性能压缩解压缩**：使用 API 26 新增的 Archive Native 框架（liboharchive.so）封装 N-API 接口，提供归档、流式、缓冲区三类高性能压缩解压能力，支持进度回调与任务取消，适合大文件与性能敏感场景。

## zlib 文件压缩解压

### 场景描述

将应用沙箱内的目录打包为 zip（如文件导出、数据备份），或将已有的 zip 包解压到沙箱目录后使用（如下载的附件、离线资源包）。页面以文件列表展示两个待解压的 zip 包：点击列表项由 Worker 线程解压，解压期间 UI 不卡顿；点击底部按钮一次性批量解压全部条目并即时刷新完成标记。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/9WEcr4kxRpebYwIBvo7Y1Q/zh-cn_image_0000002809788258.png?HW-CC-KV=V1&HW-CC-Date=20261225T032900Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDAFFD2B5526023742748B2A09CA036ADDF173ACB7C6A597B413CF77CD9C4FCA "单击放大")

### 实现原理

本场景使用 [@ohos.zlib（Zip 模块）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-zlib)完成压缩与解压，四个能力的适用场景与解决方案如下：

|能力|适用场景|解决方案|
|:----------|:--------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------|
|文件压缩|将应用沙箱内的目录打包为 zip，如文件导出、数据备份|主线程调用 [zlib.compressFile](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-zlib#zlibcompressfile9) 直接压缩|
|直接解压|小体积、低频次的 zip 解压，追求实现简单|主线程调用 [zlib.decompressFile](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-zlib#zlibdecompressfile9) 直接解压|
|Worker 线程解压|大体积压缩包解压，要求解压期间 UI 不卡顿|[ThreadWorker](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-worker) 创建子线程 + zlib.decompressFile，解压在 worker 线程执行|
|批量解压|一次解压多个压缩包，如批量导入离线资源|依次调用 zlib.decompressFile 逐个解压并同步更新条目状态|

### 开发步骤

1. 文件压缩：通过 zlib.compressFile 将沙箱内的源目录压缩为 zip 文件，输出路径与压缩级别（level/memLevel/strategy）均可通过 zlib.Options 配置。本示例在页面 aboutToAppear 中先创建源目录与测试文件，再调用压缩，为解压场景准备数据。

   ```ts
   /**
    * Compresses the source folder into a zip file under the cache directory via zlib.
    */
   function compressFile(context: Context, name: string, path: string): void {
     // Output zip file placed in the application cache directory
     const outFile: string = `${context.cacheDir}/${name}.zip`;
     // Compression options: level, memory usage and strategy all use the defaults
     const options: zlib.Options = {
       level: zlib.CompressLevel.COMPRESS_LEVEL_DEFAULT_COMPRESSION,
       memLevel: zlib.MemLevel.MEM_LEVEL_DEFAULT,
       strategy: zlib.CompressStrategy.COMPRESS_STRATEGY_DEFAULT_STRATEGY
     };
     try {
       zlib.compressFile(path, outFile, options, (errData: BusinessError) => {
         if (errData !== null) {
           hilog.info(0x0000, 'testTag', `errData is errCode:${errData.code}  message:${errData.message}`);
         }
       });
     } catch (errData) {
       const err = errData as BusinessError;
       hilog.info(0x0000, 'testTag', `errData is errCode:${err.code}  message:${err.message}`);
     }
   }
   ```

2. 直接解压：主线程调用 zlib.decompressFile，传入 zip 文件路径与解压目标目录，回调中根据 errData 判定解压结果并通过 PromptAction 提示用户。适用于小体积、低频次的解压场景。

   ```ts
   /**
    * Decompresses the zip file directly on the main thread via zlib and shows the result in a toast.
    * Suitable for small and low-frequency decompression tasks.
    */
   function decompressZlib(context: Context, name: string, promptActionDecompress: PromptAction): void {
     // Target directory for the decompressed files
     const outFileDir: string = `${context.cacheDir}/${name}_unzipped`;
     // Source zip file in the application cache directory
     const inFile: string = `${context.cacheDir}/${name}.zip`;
     const options: zlib.Options = {
       level: zlib.CompressLevel.COMPRESS_LEVEL_DEFAULT_COMPRESSION
     };
     try {
       zlib.decompressFile(inFile, outFileDir, options, (errData: BusinessError) => {
         if (errData !== null) {
           hilog.info(0x0000, 'testTag', `errData is errCode:${errData.code}  message:${errData.message}`);
           promptActionDecompress.showToast({
             message: $r('app.string.failed')
           });
           return;
         }
         // Decompression succeeded, notify the user with a toast
         promptActionDecompress.showToast({
           message: $r('app.string.success')
         });
       });
     } catch (errData) {
       const err = errData as BusinessError;
       hilog.info(0x0000, 'testTag', `errData is errCode:${err.code}  message:${err.message}`);
     }
   }
   ```


3. Worker 线程解压：解压大文件时为避免阻塞主线程，宿主线程创建 ThreadWorker 实例，通过 postMessage 将解压任务（目标目录 + zip 路径）下发给 Worker 线程。

   ```ts
   /**
    * Decompresses the zip file on a worker thread and shows the localized result in a toast.
    * The decompression runs in a separate thread so the UI stays responsive.
    */
   function decompressWorker(context: Context, name: string, promptActionDecompress: PromptAction): void {
     // Create a ThreadWorker instance; the script path is relative to the module src/main directory
     const workerInstance: worker.ThreadWorker = new worker.ThreadWorker('entry/ets/work/Worker.ets');
     // ...
     // Send the decompression task to the worker thread
     const task: UnzipTaskMessage = {
       pathDir: `${context.cacheDir}/${name}_unzipped`,
       rawfileZipName: `${context.cacheDir}/${name}.zip`
     };
     workerInstance.postMessage(task);
   }
   ```

   Worker 线程收到消息后在子线程中执行 zlib.decompressFile，并通过 workerPort.postMessage 将解压结果回传宿主线程；宿主线程在 onmessage 回调中提示结果并调用 terminate() 释放 Worker。

   ```ts
   // Handle the decompression request sent by the host thread.
   // This handler is executed in the worker thread, so the decompression never blocks the UI.
   WORKERPORT.onmessage = (e: MessageEvents) => {
     let pathDir: string = e.data.pathDir; // Sandbox directory for the decompressed files
     let rawfileZipName: string = e.data.rawfileZipName; // Name of the compressed file with the .zip suffix

     let options: zlib.Options = {
       level: zlib.CompressLevel.COMPRESS_LEVEL_DEFAULT_COMPRESSION
     };

     try {
       zlib.decompressFile(rawfileZipName, pathDir, options, (errData: BusinessError) => {
         if (errData !== null) {
           hilog.info(0x0000, 'testTag', `errData is errCode:${errData.code}  message:${errData.message}`);
         }
         // The worker thread reports the decompression result to the host thread.
         WORKERPORT.postMessage(errData === null);
       });
     } catch (errData) {
       let code = (errData as BusinessError).code;
       let message = (errData as BusinessError).message;
       hilog.info(0x0000, 'testTag', `errData is errCode:${code}  message:${message}`);
     }
   };
   ```


4. 批量解压：点击底部按钮一次解压列表中的多个压缩包，依次调用 decompressZlib 并同步更新条目状态（isFinish），列表项即时显示解压完成标记。

   ```ts
   decompressZlib(this.context, LISTCOMPONENT[0].fileName, this.promptAction);
   LISTCOMPONENT[0].isFinish = true;
   decompressZlib(this.context, LISTCOMPONENT[1].fileName, this.promptAction);
   LISTCOMPONENT[1].isFinish = true;
   ```

## Archive 高性能压缩解压缩

### 场景描述

当压缩对象从几 MB 的附件扩大到数十上百 MB 的日志与离线资源包时，压缩解压除"正确完成"外还需满足三点：吞吐性能足够高、进度对用户可见、大任务可随时取消。API 26 新增的 Archive 压缩解压缩模块（liboharchive.so）面向高性能场景提供文件归档、流式、缓冲区三类 Native 接口。本场景通过 N-API 将其封装为 libentry.so，在页面提供三个可直接运行的子场景：

* 归档压缩解压：将指定沙箱目录文件压缩为 zip 归档，再整体解压还原，过程实时显示进度百分比，支持中途取消。
* 流式压缩解压：将日志文件分块送入流式压缩器，边读取边压缩，完成后展示输入/输出数据量，支持进度与取消。
* 缓冲区压缩解压：将文件整块读入内存一次性压缩、解压，接口最简、操作快捷。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/MVu6Gs-pSW6QVCEx9vILLQ/zh-cn_image_0000002838029839.png?HW-CC-KV=V1&HW-CC-Date=20261225T032900Z&HW-CC-Expire=31536000000&HW-CC-Sign=B133C52A73D6B9310B33E8BF25D0813CD9945D768D84BF5D697BCD7625158F82 "单击放大")

### 实现原理

Archive 模块与 zlib 模块的定位差异（引自[压缩解压缩概述](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/archive-overview)）：

|模块|Archive 模块|zlib 模块|
|:---|:---------------------------------------|:---------------------------|
|本质|面向高性能场景的自研压缩框架|zlib C 库的 ArkTS 封装及少量高层文件接口|
|适用场景|使用 Native 接口开发，对性能有要求，需要进度回调和取消操作，大数据流场景|仅使用 ArkTS 开发，需使用 zlib 全套底层能力|

Archive 提供三类压缩解压方式，本场景用到的核心接口如下：

|方式|核心接口|特点|
|:----|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------|
|文件归档类|OH_Archive_Writer_OpenFile / SetCompressMethod / SetProgressHandlerWithData / Add / Close；OH_Archive_Reader_OpenFile / SetProgressHandlerWithData / ExtractAllFile / Close|多文件/目录打包为 zip 归档或整体解压，保留目录结构，支持进度回调|
|流式|OH_Archive_StreamWrite_Create / SetCompressLevel / Start / Update / End / Destroy；OH_Archive_StreamRead_Create / Start / Update / End / Destroy|连续数据分块输入输出，内存占用可控，适合日志、网络流等边产生边处理的场景|
|缓冲区|OH_Archive_BufferWriteCompressBound / BufferWrite；OH_Archive_BufferRead|内存整块数据一次性压缩解压，接口简单，适合小体量完整数据|

由于接口为 Native 形态，本场景使用 N-API 将三类能力封装为 libentry.so 暴露给 ArkTS：JS 线程只做参数解析与回调转发，压缩任务通过 napi_create_async_work 排入 native 工作线程执行，进度经 napi_create_threadsafe_function 跨线程回传 JS 线程刷新 UI，任务结束后在 JS 线程回调结果并释放资源。

### 实现约束

* Archive 模块自 API Version 26 起支持。
* 需要 C/C++ Native 开发环境，通过 CMake 链接系统库 liboharchive.so。

### 开发步骤

1. 链接 Archive 动态库。在 entry/src/main/cpp/CMakeLists.txt 中为 native 模块链接 N-API 运行时与 Archive 能力库，并在源文件中引入头文件 <filemanagement/archive/oh_archive.h> 与 <filemanagement/archive/oh_archive_errcode.h>：

   ```cmake
   # N-API runtime required by every napi module
   target_link_libraries(entry PUBLIC libace_napi.z.so)

   # Link the Archive compression/decompression capability (API 26)
   target_link_libraries(entry PUBLIC liboharchive.so)
   ```

2. 声明并注册 ArkTS 侧接口。在 entry/src/main/cpp/types/libentry/index.d.ts 中声明任务结果 ArchiveResult（含 errCode、totalIn、totalOut 三个字段）与进度回调 OnProgress、完成回调 OnComplete 两个类型，并在 entry/oh-package.json5 的 dependencies 中通过 "libentry.so": "file:./src/main/cpp/types/libentry" 接入类型声明，页面即可使用 import { archiveCompress, ... } from 'libentry.so' 调用。随后在 napi_init.cpp 中把三类能力封装为 archiveCompress、archiveExtract、streamCompress、streamDecompress、bufferCompress、bufferDecompress、cancelArchiveWork 七个接口注册到 entry 模块。 七个接口共享同一异步任务模式：JS 线程解析入参并持有进度、完成两个回调，通过 napi_create_async_work 把耗时任务排入 native 工作线程后立即返回；进度经 napi_create_threadsafe_function 跨线程回传 JS 线程，任务结束后在 JS 线程释放资源并调用完成回调。

3. 实现归档压缩与进度回调。先注册进度回调，回调把进度百分比回传 JS 线程，返回值决定任务继续还是取消：

       // Progress handler shared by archive compression and extraction.
       // Reports the percentage to JS and decides whether the task continues
       OH_Archive_ProgressType OnArchiveProgress(int32_t progress, void *userData)
       {
           auto *task = static_cast<ArchiveTask *>(userData);
           if (task != nullptr && task->progressTsfn != nullptr) {
               napi_call_threadsafe_function(task->progressTsfn,
                   reinterpret_cast<void *>(static_cast<intptr_t>(progress)), napi_tsfn_nonblocking);
           }
           // Returning the cancel type stops the ongoing compression/decompression
           return g_cancelRequested.load() ? OH_ARCHIVE_PROGRESS_CANCEL : OH_ARCHIVE_PROGRESS_CONTINUE;
       }

   随后以 CREATE 模式打开 ZIP 归档写入器，设置 DEFLATE 压缩算法与压缩级别，添加源目录后关闭写入器完成压缩：

       // Compresses the input file/directory into a ZIP archive with DEFLATE level 6
       void ArchiveCompressExecute(napi_env /*env*/, void *data)
       {
           auto *task = static_cast<ArchiveTask *>(data);
           // Create the archive writer in CREATE mode with ZIP format
           OH_Archive_Writer_Ctx writer =
               OH_Archive_Writer_OpenFile(task->outFile.c_str(), OH_ARCHIVE_OPEN_MODE_CREATE, OH_ARCHIVE_FMT_ZIP);
           if (writer == nullptr) {
               task->errCode = OH_ARCHIVE_OPEN_ERROR;
               return;
           }
           OH_Archive_ErrCode ret = OH_Archive_Writer_SetCompressMethod(writer, OH_ARCHIVE_COMPRESS_DEFLATE, COMPRESS_LEVEL);
           // Progress callback reports the percentage and may cancel the task
           ret = OH_Archive_Writer_SetProgressHandlerWithData(writer, OnArchiveProgress, task);
           const char *srcFile = task->inFile.c_str();
           ret = OH_Archive_Writer_Add(writer, &srcFile, 1);
           task->errCode = ret;
           // Close flushes pending data and releases the writer resources
           ret = OH_Archive_Writer_Close(writer);
           if (task->errCode == OH_ARCHIVE_OK) {
               task->errCode = ret;
           }
       }

4. 实现归档解压。解压流程与压缩对称：OH_Archive_Reader_OpenFile 打开 ZIP → OH_Archive_Reader_SetProgressHandlerWithData 注册进度回调 → OH_Archive_Reader_ExtractAllFile 整体解压到目标目录并保持归档内目录结构 → OH_Archive_Reader_Close 释放资源。由于解压不覆盖已存在的同名文件，重复解压会累积副本，页面在每次解压前先清空输出目录。
5. 实现流式压缩。先初始化流式配置，blockSize 取 64 KB（DEFLATE 要求不小于 32768 字节），压缩与解压两侧配置必须一致：

       // Stream config shared by compression and decompression; both sides must use the same values
       void InitStreamConfig(OH_Archive_Stream_Config &config)
       {
           config.blockSize = STREAM_BLOCK_SIZE;
           config.threadNum = STREAM_THREAD_NUM;
           config.method = OH_ARCHIVE_COMPRESS_DEFLATE;
           config.checksum = OH_ARCHIVE_CRC32;
       }

   压缩产物通过输出回调 WriteToFile 追加写入输出文件。任务主体先写入 8 字节原始大小文件头（便于解压侧分配缓冲区，该文件布局为示例自定义约定，非 Archive 接口要求），创建流式压缩器后按 64 KB 分块读取源文件送入压缩器，同时在分块边界检查取消标志：

       fseek(fin, 0, SEEK_END);
       uint64_t totalIn = static_cast<uint64_t>(ftell(fin));
       fseek(fin, 0, SEEK_SET);
       // 8-byte header with the original size for the decompression side
       fwrite(&totalIn, sizeof(uint64_t), 1, fout);

       OH_Archive_Stream_Config config = {0};
       InitStreamConfig(config);
       OH_Archive_StreamWrite_Ctx ctx = OH_Archive_StreamWrite_Create(config);
       // ...
       OH_Archive_ErrCode ret = OH_Archive_StreamWrite_SetCompressLevel(ctx, COMPRESS_LEVEL);
       // Compressed bytes are appended to the output file by the handler
       ret = OH_Archive_StreamWrite_Start(ctx, WriteToFile, fout);

       std::vector<uint8_t> buffer(FILE_CHUNK_SIZE);
       uint64_t fed = 0;
       bool cancelled = false;
       while (ret == OH_ARCHIVE_OK && fed < totalIn) {
           size_t toRead = static_cast<size_t>(totalIn - fed < FILE_CHUNK_SIZE ? totalIn - fed : FILE_CHUNK_SIZE);
           size_t read = fread(buffer.data(), 1, toRead, fin);
           if (read == 0) {
               ret = OH_ARCHIVE_READ_ERROR;
               break;
           }
           if (g_cancelRequested.load()) {
               // Cancel the stream compression requested by the JS side
               ret = OH_Archive_StreamWrite_Cancel(ctx);
               cancelled = true;
               break;
           }
           ret = OH_Archive_StreamWrite_Update(ctx, buffer.data(), static_cast<uint64_t>(read));
           fed += read;
           ReportProgress(task, fed, totalIn);
       }
       OH_Archive_StreamInfo info = {0, 0, 0};
       // In cancel scenarios the result info is not fetched
       ret = OH_Archive_StreamWrite_End(ctx, cancelled ? nullptr : &info);
       OH_Archive_StreamWrite_Destroy(ctx);

6. 实现流式解压。与流式压缩对称：OH_Archive_StreamRead_Create 创建解压器（配置与压缩侧一致）→ OH_Archive_StreamRead_Start 挂载输出回调 → 循环调用 OH_Archive_StreamRead_Update 逐块送入压缩数据 → OH_Archive_StreamRead_End / OH_Archive_StreamRead_Destroy 收尾并获取输入/输出字节数；取消时在分块边界调用 OH_Archive_StreamRead_Cancel。
7. 实现缓冲区压缩与解压。整块数据一次处理，压缩前先用 OH_Archive_BufferWriteCompressBound 预留输出上限，再一次调用 OH_Archive_BufferWrite 完成：

       // Upper bound of the compressed size, used to allocate the output buffer
       uint64_t bound = OH_Archive_BufferWriteCompressBound(OH_ARCHIVE_COMPRESS_DEFLATE, srcSize);
       std::vector<uint8_t> dst(static_cast<size_t>(bound));
       uint64_t dstSize = bound;
       // One-shot compression of the memory block, DEFLATE level 6
       OH_Archive_ErrCode ret = OH_Archive_BufferWrite(dst.data(), &dstSize, src.data(), srcSize,
           OH_ARCHIVE_COMPRESS_DEFLATE, COMPRESS_LEVEL);

   解压与之对称：读取产物头部 8 字节原始大小后，调用 OH_Archive_BufferRead 一次还原整块数据。
8. 实现任务取消与页面调用。ArkTS 侧调用 cancelArchiveWork 置位原子取消标志：归档任务在下一次进度回调处停止（进度回调返回 OH_ARCHIVE_PROGRESS_CANCEL），流式任务在下一个分块边界调用 Cancel 接口停止：

       // Asks the running task to cancel at the next progress callback / chunk boundary
       napi_value CancelArchiveWork(napi_env /*env*/, napi_callback_info /*info*/)
       {
           g_cancelRequested.store(true);
           return nullptr;
       }

   页面在 aboutToAppear 中准备演示文件，按钮点击后调用对应接口；进度回调直接刷新 @Local 状态驱动进度条，taskRunning 保证同一时刻只有一个任务在运行。以归档压缩为例：

   ```ts
   private onArchiveCompress(): void {
     // Reentry guard: only one task at a time, concurrent tasks would interleave writes on the same files
     if (this.taskRunning) {
       return;
     }
     this.taskRunning = true;
     this.archiveProgress = 0;
     // Compress the source folder into a zip archive; progress is reported by the native side
     archiveCompress(this.archiveSrcDir, this.archiveZip,
       (progress: number): void => {
         this.archiveProgress = progress;
       },
       (result: ArchiveResult): void => {
         this.taskRunning = false;
         this.handleResult(result);
         // The framework may report its last progress below 100; clamp on success
         if (result.errCode === 0) {
           this.archiveProgress = 100;
           this.archiveZipValid = true;
         } else if (result.errCode === ERR_CANCELLED) {
           // A cancelled compression leaves a truncated zip that cannot be extracted
           this.archiveZipValid = false;
         }
       });
   }
   ```

   归档解压的页面调用与之类似，差异有三点：启动前校验压缩产物完整性（取消产生的截断 zip 不能解压）；调用 archiveExtract 前先通过 cleanDir 清空输出目录，避免重复运行时同名文件副本累积；完成后将进度校正为 100%。流式与缓冲区子场景的调用方式同理（streamCompress / streamDecompress 携带进度回调，bufferCompress / bufferDecompress 仅携带完成回调），完整实现见工程 entry/src/main/ets/pages/ArchivePage.ets。

> 说明
>
> * 文件归档类压缩解压缩当前仅支持 ZIP 格式归档文件。
> * 流式压缩配置中，DEFLATE 算法要求 blockSize 不小于 32768 字节（本示例取 64 KB）；压缩与解压两侧的 blockSize、threadNum、method、checksum 配置必须一致。

## 环境准备

* 本方案基于DevEco Studio 26.0.0 Release 版本进行编译运行。
* 本方案基于 API Version 26 Release 版本进行开发与验证。
* 支持设备类型：直板机/平板/PC/2in1。

## 示例代码

* [文件解压缩解决方案示例代码](https://gitcode.com/scenario_samples/UnzipCompressedFileDemo)


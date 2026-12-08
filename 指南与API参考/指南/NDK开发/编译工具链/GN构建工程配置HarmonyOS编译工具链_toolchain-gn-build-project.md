# GN构建工程配置HarmonyOS编译工具链

## 概述

本文将介绍如何在GN工程中配置HarmonyOS工具链，然后通过HarmonyOS工具链编译出可以在HarmonyOS环境下使用的三方库。

HarmonyOS编译子系统是以GN和Ninja构建为基座，对构建和配置粒度进行部件化抽象、对内建模块进行功能增强、对业务模块进行功能扩展的系统，该系统提供以下基本功能：

* 以部件为最小粒度拼装产品和独立编译。
* 支持轻量、小型、标准三种系统的解决方案级版本构建，以及用于支撑应用开发者使用DevEco Studio开发的SDK开发套件的构建。
* 支持芯片解决方案厂商的灵活定制和独立编译。

**Ninja：** 是一个专注于快速编译的小型构建系统。

**GN：** Generate Ninja的缩写，用于产生Ninja文件。

## 编译环境配置

1. Linux编译环境搭建（如果已有对应版本的Linux开发环境，可跳过Linux环境搭建过程）：详细指导见以下链接。

   [使用 WSL 在 Windows 上安装 Linux](https://learn.microsoft.com/zh-cn/windows/wsl/install)。

   [Ubuntu分发版本获取及安装说明](https://learn.microsoft.com/zh-cn/windows/wsl/install-manual)。

   编译环境目前主要支持Ubuntu18.04和Ubuntu20.04。
2. HarmonyOS SDK镜像下载：

   从HarmonyOS官网门户选择Linux版本的Command Line Tools下载即可。

   [下载链接](https://developer.huawei.com/consumer/cn/download/)。
3. 安装构建工具depot_tools并添加到环境变量。

   任意位置创建工作目录depot_tools，cd到自己创建的目录，拉取工具（需要网络环境）：

   ```bash
   mkdir depot_tools
   cd depot_tools
   git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
   ```

   将depot_tools的路径加到环境变量中：

   编辑.bashrc文件将depot_tools路径信息加到最后一行。

   ```bash
   vi ~/.bashrc
   ```

   在.bashrc文件的最后添加下面一行代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Yt5XvzWgSY-ureFbRrW8og/zh-cn_image_0000002829748461.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=C18B0EFBB0FCFE2A20E6B6753D05C7EF583BCD87BD64BBAE8422755D6F597DFE)

   ```bash
   export PATH="$PATH:/xxx/depot_tools"
   ```

   此处需配置绝对路径信息，例如这里创建的本地路径是/mnt/d/my_code/depot_tools，故此处配置如上图。

   刷新环境变量使其生效：

   ```bash
   source ~/.bashrc
   ```

4. 使用GN需要Python环境，安装Python环境。

   ```bash
   sudo apt update
   sudo apt install python
   ```

   直接输入指令sudo apt install python可能会安装失败，需要先输入sudo apt update更新一下可用包的最新列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/dhPMRpzpRHi5iIxlO3s54Q/zh-cn_image_0000002801308606.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCD3873175F8402081DE66136C7A2F86E318E4D3926F544A0EA1A49E4ED7F605)

   判断python是否安装成功：

   输入python显示python版本即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/UrNAEjTpQ-24SAV7hKVKLQ/zh-cn_image_0000002801148664.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA0D21B1A80BF2CE2EBCF92CD9C95923795FB998A712A2D23D153C8EC7AEE525)

## GN构建工程适配流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/0OfQXVMzQAuAUJv0tkj4EQ/zh-cn_image_0000002829708519.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=E90646AA80E78F9F269FD875D72877208B51C28CCFD0F8E8CA9F058247D33D20)

1. 新增HarmonyOS平台的宏定义。
2. 配置HarmonyOS平台的工具链核心信息，涵盖clang工具链路径，sysroot系统根目录以及clang版本等关键参数。
3. 在toolchain目录下，为各架构分别配置对应的ohos_clang_toolchain。
4. 扩充gcc_toolchain模版功能，补充HarmonyOS启动引导程序所需的.o文件相关配置。
5. 设置HarmonyOS编译参数，重点配置基础编译选项、宏定义等核心内容。
6. 在BUILD.gn文件的各架构平台分支逻辑中，新增HarmonyOS平台对应的分支配置；对于暂未适配HarmonyOS的三方库，可暂时沿用Linux分支的编译配置。

## webRTC适配案例

本文将通过webRTC的GN构建工程案例来对上一章节的流程进行实操讲解。WebRTC (Web Real-Time Communications) 是一项实时通讯技术，它允许网络应用或者站点，在不借助中间媒介的情况下，建立浏览器之间点对点（Peer-to-Peer）的连接，实现视频流和（或）音频流或者其他任意数据的传输。下面了解下如何通过GN构建工程将webRTC适配到HarmonyOS系统上。

三方库获取地址：[下载链接](https://gitee.com/openharmony/build)。

### 适配流程

1. **添加HarmonyOS平台宏定义**

   这里主要在build/config/BUILDCONFIG.gn文件中适配HarmonyOS的default_compiler_configs和_default_toolchain。在GN工程里面，BUILDCONFIG.gn是第一位被解析的，里面定义的变量相当于全局变量，可以被后续所有的.gn文件使用。编译过程中可能会配置一些编译选项以及一些头文件搜索路径。default_compiler_configs指向的文件里面会包括一些默认的编译选项以及头文件搜索路径等等。_default_toolchain指向了一个工具链相关的函数。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/Uhf619x9T2CsHLRWKUJs2g/zh-cn_image_0000002829748463.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B87C9432204976AC205C9F83A69365D475DAE826E36C1DAF1F3DF122A25B014)
2. **设置HarmonyOS平台clang工具链相关路径**

   不同平台的工具链会有一些差别，所以需要使用HarmonyOS的工具链。这里主要修改config/clang/clang.gni文件。.gni文件类似于GN的头文件，会被import到各个.gn文件中使用其定义的一些变量。该文件中的核心修改点在于配置指向HarmonyOS SDK的工具链路径。另外还需修改clang_use_chrome_plugins的值为false，HarmonyOS中默认clang_use_chrome_plugins值为false，不设置可能会报错find-bad-constructs文件找不到。

   此处ohos_sdk_native_root的值需要对应修改为自己本地HarmonyOS SDK中的native的路径。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/nPxqi5VKSQuvZTl4FSnevw/zh-cn_image_0000002801308608.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F26BADD18D680EAE4FF7A9DF948C7EABF41C7ECCCBA81E7EB70D4A928DD35C38)
3. **设置HarmonyOS平台sysroot路径**

   这里主要修改build/config/sysroot.gni文件，sysroot里面包含了许多头文件搜索路径，配置了sysroot之后，编译过程中会去该目录下搜索需要的头文件。SDK里面会提供大量的头文件，这些头文件都会放在sysroot目录下，所以需要引入HarmonyOS对应的sysroot。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/yREGKty3Tiyu6Cf-6yjKIw/zh-cn_image_0000002801148666.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=54A21E84D5066A4D74F0F6820CF5307CA580E29DD6B1AAB94EF8570E9AA3BA40)
4. **修改HarmonyOS平台clang版本**

   这里主要修改build/toolchain/toolchain.gni文件，在该文件中配置HarmonyOS对应的clang版本号。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/ZIu-KJgwTKqAI4F3guB_ZQ/zh-cn_image_0000002829708521.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DA0D813AF25DF83F739A7090A5684AAD1BA86C856E5A1D0B367F1D138AC88C2)
5. **设置各个架构的ohos_clang_toolchain**

   这里主要是在build/toolchain路径下新建一个ohos/BUILD.gn文件，用于配置ohos_clang_toolchain，里面主要配置了HarmonyOS用于启动引导程序的.o文件。同时设置HarmonyOS不同架构(主要包括ohos_clang_arm、ohos_clang_arm64、ohos_clang_x86_64)的ohos_clang_toolchain配置信息。具体添加内容如下：

   ```cpp
   import("//build/config/sysroot.gni")
   import("//build/toolchain/gcc_toolchain.gni")

   declare_args() {
     # Whether unstripped binaries, i.e. compiled with debug symbols, should be
     # considered runtime_deps rather than stripped ones.
     ohos_unstripped_runtime_outputs = true
     ohos_extra_cflags = ""
     ohos_extra_cppflags = ""
     ohos_extra_cxxflags = ""
     ohos_extra_asmflags = ""
     ohos_extra_ldflags = ""
   }

   # The ohos clang toolchains share most of the same parameters, so we have this
   # wrapper around gcc_toolchain to avoid duplication of logic.
   #
   # Parameters:
   #  - toolchain_root
   #      Path to cpu-specific toolchain within the ndk.
   #  - sysroot
   #      Sysroot for this architecture.
   #  - lib_dir
   #      Subdirectory inside of sysroot where libs go.
   #  - binary_prefix
   #      Prefix of compiler executables.
   template("ohos_clang_toolchain") {
     gcc_toolchain(target_name) {
       assert(defined(invoker.toolchain_args),
              "toolchain_args must be defined for ohos_clang_toolchain()")
       toolchain_args = invoker.toolchain_args
       toolchain_args.current_os = "ohos"

       # Output linker map files for binary size analysis.
       enable_linker_map = true

       ohos_libc_dir =
           rebase_path(invoker.sysroot + "/" + invoker.lib_dir, root_build_dir)
       libs_section_prefix = "${ohos_libc_dir}/Scrt1.o"
       libs_section_prefix += " ${ohos_libc_dir}/crti.o"
       libs_section_postfix = "${ohos_libc_dir}/crtn.o"

       if (invoker.target_name == "ohos_clang_arm") {
         abi_target = "arm-linux-ohos"
       } else if (invoker.target_name == "ohos_clang_arm64") {
         abi_target = "aarch64-linux-ohos"
       } else if (invoker.target_name == "ohos_clang_x86_64") {
         abi_target = "x86_64-linux-ohos"
       }

       clang_rt_dir =
           rebase_path("${clang_lib_path}/${abi_target}/nanlegacy",
                       root_build_dir)
       print("ohos_libc_dir :", ohos_libc_dir)
       print("clang_rt_dir :", clang_rt_dir)
       solink_libs_section_prefix = "${ohos_libc_dir}/crti.o"
       solink_libs_section_prefix += " ${clang_rt_dir}/clang_rt.crtbegin.o"
       solink_libs_section_postfix = "${ohos_libc_dir}/crtn.o"
       solink_libs_section_postfix += " ${clang_rt_dir}/clang_rt.crtend.o"

       _prefix = rebase_path("${clang_base_path}/bin", root_build_dir)
       cc = "${_prefix}/clang"
       cxx = "${_prefix}/clang++"
       ar = "${_prefix}/llvm-ar"
       ld = cxx
       readelf = "${_prefix}/llvm-readobj"
       nm = "${_prefix}/llvm-nm"
       if (!is_debug) {
         strip = rebase_path("${clang_base_path}/bin/llvm-strip", root_build_dir)
         use_unstripped_as_runtime_outputs = ohos_unstripped_runtime_outputs
       }
       extra_cflags = ohos_extra_cflags
       extra_cppflags = ohos_extra_cppflags
       extra_cxxflags = ohos_extra_cxxflags
       extra_asmflags = ohos_extra_asmflags
       extra_ldflags = ohos_extra_ldflags
     }
   }

   ohos_clang_toolchain("ohos_clang_arm") {
     sysroot = "${sysroot}"
     lib_dir = "usr/lib/arm-linux-ohos"
     toolchain_args = {
       current_cpu = "arm"
     }
   }

   ohos_clang_toolchain("ohos_clang_arm64") {
     sysroot = "${sysroot}"
     lib_dir = "usr/lib/aarch64-linux-ohos"
     toolchain_args = {
       current_cpu = "arm64"
     }
   }

   ohos_clang_toolchain("ohos_clang_x86_64") {
     sysroot = "${sysroot}"
     lib_dir = "usr/lib/x86_64-linux-ohos"
     toolchain_args = {
       current_cpu = "x86_64"
     }
   }
   ```

6. **扩充原本的gcc_toolchain模版功能**

   主要修改/build/toolchain/gcc_toolchain.gni文件。GN工程里面默认会配置gcc_toolchain，里面会包括一些tool，例如tool("cc")、tool("cxx")、tool("tolink")等等，编译不同的内容时调用其对应的配置项。这里主要是需要修改tool("solink")、tool("solink_module")中的rspfile_content配置以及tool("link")中的link_comand配置。需要在gcc_toolchain.gni中template("gcc_toolchain")下添加几个参数（libs_section_prefix、libs_section_postfix 、solink_libs_section_prefix、solink_libs_section_postfix ）的识别。这几个参数是指向了上一步骤中配置的用于启动引导程序的.o文件。这些参数会在需要修改的rspfile_content、link_comand参数中用到。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/IV0fWmdyT0GISzMQ3BBVAw/zh-cn_image_0000002829748465.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0C1FEC018A8FA2F13642F1BA23F4FF424ECB9AFCBFD3C8F99C9485E62E650E4)

   修改tool("solink")和tool("solink_module")中的rspfile_content为rspfile_content = "-Wl,--whole-archive {{inputs}} {{solibs}} -Wl,--no-whole-archive $solink_libs_section_prefix {{libs}} $solink_libs_section_postfix"，这里需要用到刚刚定义的参数信息。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/y4cE-lsDShaFDP_aOMIxIQ/zh-cn_image_0000002801308610.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D413A310AE6FC24A882F98D1AE57CC3205BAA90B47B835048DFC1F025190991)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/wMv9BNkoSCKX2CfVC0VqhQ/zh-cn_image_0000002801148668.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=83C634F4CC379C0036B500C6AE352C7F54D91DB7D00948BAD35B85405AD24283)

   修改tool("link")中link_command为link_command = "$ld {{ldflags}}${extra_ldflags} -o \"$unstripped_outfile\" $libs_section_prefix $start_group_flag @\"$rspfile\" {{solibs}} {{libs}} $end_group_flag $libs_section_postfix"，这里需要用到刚刚定义的参数信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/2fVHuoXWQg6YJN7Gra0kBg/zh-cn_image_0000002829708523.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=88D135329B608BEE4733D17BC3F1E5C1CF8110B47D254789D0C6454B36AA1AEE)
7. **设置HarmonyOS的一些编译参数，将其加入到BUILDCONFIG.gn中**

   这里需要在build/config路径下新建一个ohos/BUILD.gn文件，该文件主要是定义了一个config("compiler")，该config会被注册到所有的编译目标，该config里面主要设置了基础的编译选项、宏定义等。

   此处ohos_clang_base_path 的值需要对应修改为自己本地HarmonyOS SDK中的llvm的路径。具体添加内容如下：

   ```cpp
   import("//build/config/sysroot.gni")
   assert(is_ohos)

   ohos_clang_base_path = "/mnt/d/ohos/ohos-sdk/linux/native/llvm"
   ohos_clang_version = "15.0.4"

   if (is_ohos) {
     if (current_cpu == "arm") {
       abi_target = "arm-linux-ohos"
     } else if (current_cpu == "x86") {
       abi_target = ""
     } else if (current_cpu == "arm64") {
       abi_target = "aarch64-linux-ohos"
     } else if (current_cpu == "x86_64") {
       abi_target = "x86_64-linux-ohos"
     } else {
       assert(false, "Architecture not supported")
     }
   }

   config("compiler") {
     cflags = [
       "-ffunction-sections",
       "-fno-short-enums",
       "-fno-addrsig",
     ]

     cflags += [
       "-Wno-unknown-warning-option",
       "-Wno-int-conversion",
       "-Wno-unused-variable",
       "-Wno-misleading-indentation",
       "-Wno-missing-field-initializers",
       "-Wno-unused-parameter",
       "-Wno-c++11-narrowing",
       "-Wno-unneeded-internal-declaration",
       "-Wno-undefined-var-template",
       "-Wno-implicit-int-float-conversion",
     ]
     defines = [
       # The NDK has these things, but doesn't define the constants to say that it
       # does. Define them here instead.
       "HAVE_SYS_UIO_H",
     ]

     defines += [
       "OHOS",
       "__MUSL__",
       "_LIBCPP_HAS_MUSL_LIBC",
       "__BUILD_LINUX_WITH_CLANG",
       "__GNU_SOURCE",
       "_GNU_SOURCE",
     ]

     ldflags = [
       "-Wl,--no-undefined",
       "-Wl,--exclude-libs=libunwind_llvm.a",
       "-Wl,--exclude-libs=libc++_static.a",

       # Don't allow visible symbols from libraries that contain
       # assembly code with symbols that aren't hidden properly.
       # http://crbug.com/448386
       "-Wl,--exclude-libs=libvpx_assembly_arm.a",
     ]

     cflags += [ "--target=$abi_target" ]
     include_dirs = [
       "${sysroot}/usr/include/${abi_target}",
       "${ohos_clang_base_path}/lib/clang/${ohos_clang_version}/include",
     ]

     ldflags += [ "--target=$abi_target" ]

     # Assign any flags set for the C compiler to asmflags so that they are sent
     # to the assembler.
     asmflags = cflags
   }
   ```

8. **build/config/compiler/BUILD.gn中增加对is_ohos的判断**

   保证可以正确走HarmonyOS支持的编译分支。这里主要是为了防止clang版本号校验失败导致异常。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/pe0G5Sf8SLWlQOjS7DlZtA/zh-cn_image_0000002829748467.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=0736F28DF39191569288CEC37C0C44CE25AB65AD2E2E0456E1E56A805768E3EB)
9. **未适配HarmonyOS的三方库走linux编译配置**

   当前部分三方库还未适配HarmonyOS，涉及到时可以先走linux的编译配置，例如：需要获取config.h文件时。

   修改modules/video_capture的BUILD.gn。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/wwTKnG12SJylpY2AFxzdpw/zh-cn_image_0000002801308612.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=01A4C0ACDF6D11E3F1846C006BEDD17DD3EA0692A3F625BF8E60D2130EB663DA)

   修改third_party/zlib的BUILD.gn。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/Ib5FtnK7TICPWF1uon_zlQ/zh-cn_image_0000002801148670.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F11C2C79AD834E76C4B4C09784BC162789D6162378127DE03A19520B9D23C7C1)

   修改third_party/libevent中的BUILD.gn。HarmonyOS SDK中没有queue.h头文件，需要使用compat dir目录下的queue.h头文件。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/t9RIDOcSSyG-xC__CieEXA/zh-cn_image_0000002829708525.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=938C602ED5EC2AF9164B1BDBBF17748D192E874D206FA750E39ABB6CAA888361)
10. **编译**

    先通过GN命令生成对应的ninja文件，然后使用ninja编译命令进行编译。

    ```bash
    gn gen ../out/xxx --args='is_clang=true target_os="ohos" target_cpu="arm64" xxx'
    ninja -v -C ../out/xxx ${target_name} -j16
    ```

    可以根据需要在编译指令中添加对应参数信息。

    查看具体编译命令：

    可以在gn gen命令中添加--ninja-args="-v -dkeeprsp"用于查看具体编译命令，这个命令将会在编译过程中打印详细的编译命令，并且保留编译过程中生成的rsp文件。

    查看一个目标被谁依赖：

    例如gn refs out/intermediate/arm64_72 //pc:rtc_pc_base。这个命令将显示与目标//pc:rtc_pc_base相关的所有依赖项并列出所有引用了该目标的其他目标或文件。

### 常见问题总结

在对webRTC的GN工程进行HarmonyOS工具链适配过程中，遇到了一些常见问题场景。下面针对这些问题做一个具体分析。

1. **Assertion failed. Unsupported ARM OS**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/UoWcsIrORFKys7dfqfxOIA/zh-cn_image_0000002829748469.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB62D1D4F3547DC577DDA5FB12B37E6544CAB3B40A00492F0468610277144E3D)

   **问题原因/解决措施：**

   三方库内部没有做对is_ohos的判断，导致走到错误分支。当前很多业务模块还未适配HarmonyOS，暂时可以走linux分支以保证正常编译。

   **具体修改：**

   修改third_party/zlib的BUILD.gn文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/f_XUKuhtTH2Z9-SjAxFCuw/zh-cn_image_0000002801308614.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=E76553F93244B8A44F35434D1B6FCF9990F4FF9E7D428F980686D86349467ED5)
2. **python找不到pkg-config文件：No such file or directory: 'pkg-config'**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/f7qK0D7ZQriLChLW76nQ-A/zh-cn_image_0000002801148672.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E3E60D3CB68D04B89878F7FE9CBFD7FB7C7DA4F08C4F403F079861985465E1B)

   **问题原因/解决措施：**

   缺少pkg-config插件，安装该插件。

   **具体指令：**

   ```bash
   sudo apt-get install pkg-config
   ```

3. **Unknown command line argument '-split-threshold-for-reg-with-hint=0'**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/nBJULtGZSS-U-xff7mguXw/zh-cn_image_0000002829708527.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=07F8466B1C5E2057034BA9E903272A27CBAF1F277BC780789BF27A211EDCEF54)

   **问题原因/解决措施：**

   编译过程中会提示部分配置不识别，需要将这些配置项删除。

   **具体修改：**

   在build/config/compiler/BUILD.gn中删除以下配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/6BKLWjb6TuyY-dd_X6x7nw/zh-cn_image_0000002829748471.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=62AED20F53E689B4AF84EB5E0A7AB0AAD11DC25274D1FF8185DCBCF3CEBA0D07)
4. **WARN类型导致的ERROR**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/kNRGGoe9QI6kr8tMzlp_aw/zh-cn_image_0000002801308616.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A481F4E13E8186509BA7DE21CA281FCD895D717AB7201B7E7CBDD9743AC7885)

   **问题原因/解决措施：**

   编译器驱动程序有时（很少）会在调用之前发出警告。实际的链接器需要确保这些警告是否也被视为致命错误。为了避免编译中出现因警告而造成出错，可以添加编译参数treat_warnings_as_errors = false，或者去除config(treat_warnings_as_errors)中配置的"-Werror"，详情如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/F3-oTi2RTWWJUtGPyxFOSQ/zh-cn_image_0000002801148674.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=342B64AFC2B245DFBB64BDAB24320FAB631058A2DA74033FA5D4704D9E009B86)

   **具体修改：**
   * 添加编译指令配置项treat_warnings_as_errors （建议使用）

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/xzZVZrsTQfGOPjr7lZZ_zg/zh-cn_image_0000002829708529.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=512A15F560A3D718D24306B690C820ECE42952F1C032DD2F5E4085619085E1F0)
   * 修改源代码，在build/config/compiler/BUILD.gn中删除以下配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/K0MDLuGSTsSmZS7kWcrjFw/zh-cn_image_0000002829748473.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=7540A1EF594809DDBF4CB942B13114ABB950926CD0A6ADD08BF2EA2F00BF8807)
5. **error: reinterpret_cast from 'pthread_t' (aka 'unsigned long') to 'rtc::PlatformThreadId' (aka 'int') is not allowed**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/ThRwdwUORYq1baOmicMC9g/zh-cn_image_0000002801308618.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AA4CAF87746227DD65049618194174B5508AB4312D1C119DD343B632BB45F81)

   **问题原因/解决措施：**

   rtc_base/platform_thread_types.cc未识别到is_ohos导致内部走错分支导致异常。目前HarmonyOS支持的接口是gettid()，rtc_base/platform_thread_types.cc需要识别到is_ohos然后调用gettid()。由于当前很多业务模块还未进行识别，暂时需要走linux分支，故需要保留linux的定义。

   **具体修改：**
   * 首先需要在根目录的BUILD.gn中配置识别HarmonyOS系统的变量is_ohos：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/sVxa3bSlQVeb8im-Ph6b6g/zh-cn_image_0000002801148676.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2A8DB5A9CA565DF98D43EBF24DC04721A3A41A88BE349CEC9E754F5BE802502)
   * 修改rtc_base/platform_thread_types.cc业务代码：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/qmr5HKAtSjC1VpJe3MGqrw/zh-cn_image_0000002829708531.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=984A677230FFCA7012CF94C43162B6E2F380B75F5934F956F0CCD2353E0609DD)
6. **fatal error: 'config.h' file not found**

   **fatal error: 'sys/queue.h' file not found**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/Dq-3sl0rSNKC_rXyiM7Jiw/zh-cn_image_0000002829748475.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B2E16013E3DB8E18B8DDD787D781FD09E7B0C056313CA76B401B1276A604C5B)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/d3d0jondRMCEkCurUbBTXw/zh-cn_image_0000002801308620.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=201C624BFCFBA34ED04654BBE38A5B8FD82BE98B61A15401AFB2D896D74F03FD)

   **问题原因/解决措施：**

   找不到config.h头文件，libevent尚未适配HarmonyOS，需要添加is_ohos的判断并走linux的文件路径寻找config.h。

   找不到'sys/queue.h'文件，HarmonyOS SDK中没有queue.h头文件，需要使用compat dir目录下的queue.h头文件。

   **具体修改：**

   修改third_party/libevent中的BUILD.gn。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/TCTbPhJhT2GjEBXTrQ8J4w/zh-cn_image_0000002801148678.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=8607770B56740DAA1F753CE77DA6C7E5E6CA30CFA9C49361DC0765F121E0639C)


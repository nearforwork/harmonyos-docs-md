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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/AUk99YwaTA6yPjlWrBdscQ/zh-cn_image_0000002815579530.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4873EBD918D268C4F9398FC87E5B3A9A2526D0217A0BEA84DADCE3C3EA5AE93)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/Uoc3Ga1ERqyiunXllMCJmQ/zh-cn_image_0000002843859273.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=1874FFB7C0C9DB95BBF92CA6CD2CE6F91EFD364E9789F443DE33100E325ACC67)

   判断python是否安装成功：

   输入python显示python版本即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/CuZQ3XaSQvC2H64Dw2pQug/zh-cn_image_0000002843779293.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=936091B19F07C8D7DE26413597F06C79675E6A780C38F102F609DD6DD8957085)

## GN构建工程适配流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/5X24pouiS1mmxn04iZDnqQ/zh-cn_image_0000002815739502.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C2975CDF65A5A317DFE6BA9470CA178034CF475A9FBBD3B4B583F96855D2ACE)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/V7rtIZdjREmL4rVwGuw32Q/zh-cn_image_0000002815579532.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=08F2EA0FA09358DBA5F280FE3FBA712BA30F416BC723F76A303446F980F654D8)
2. **设置HarmonyOS平台clang工具链相关路径**

   不同平台的工具链会有一些差别，所以需要使用HarmonyOS的工具链。这里主要修改config/clang/clang.gni文件。.gni文件类似于GN的头文件，会被import到各个.gn文件中使用其定义的一些变量。该文件中的核心修改点在于配置指向HarmonyOS SDK的工具链路径。另外还需修改clang_use_chrome_plugins的值为false，HarmonyOS中默认clang_use_chrome_plugins值为false，不设置可能会报错find-bad-constructs文件找不到。

   此处ohos_sdk_native_root的值需要对应修改为自己本地HarmonyOS SDK中的native的路径。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/MuHuFk0ET5uHdhI1RtUDiw/zh-cn_image_0000002843859275.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBD3E9E5F7451252126341A587663237289521AFD0D82D531C483ED54C723FC7)
3. **设置HarmonyOS平台sysroot路径**

   这里主要修改build/config/sysroot.gni文件，sysroot里面包含了许多头文件搜索路径，配置了sysroot之后，编译过程中会去该目录下搜索需要的头文件。SDK里面会提供大量的头文件，这些头文件都会放在sysroot目录下，所以需要引入HarmonyOS对应的sysroot。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/ZZ1S3rwxQuuzXtmEfNtLHQ/zh-cn_image_0000002843779295.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6261BFB166F46BC560AD55AF6CA7917A0C0CB7219410D4522381EBE416420FF)
4. **修改HarmonyOS平台clang版本**

   这里主要修改build/toolchain/toolchain.gni文件，在该文件中配置HarmonyOS对应的clang版本号。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/GOzG13xFSWCrpXLUtcjR6g/zh-cn_image_0000002815739504.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=2276E17764B89F4BC52227795B0130910D3838A3FE071B41042D2F8FF34258A1)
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

   主要修改/build/toolchain/gcc_toolchain.gni文件。GN工程里面默认会配置gcc_toolchain，里面会包括一些tool，例如tool("cc")、tool("cxx")、tool("tolink")等等，编译不同的内容时调用其对应的配置项。这里主要是需要修改tool("solink")、tool("solink_module")中的rspfile_content配置以及tool("link")中的link_command配置。需要在gcc_toolchain.gni中template("gcc_toolchain")下添加几个参数（libs_section_prefix、libs_section_postfix 、solink_libs_section_prefix、solink_libs_section_postfix ）的识别。这几个参数是指向了上一步骤中配置的用于启动引导程序的.o文件。这些参数会在需要修改的rspfile_content、link_command参数中用到。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/F3grrY0pSA6a2YequlT6Wg/zh-cn_image_0000002815579534.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=98A1620DAD8C8209FC3CB7A03A664B0633B29DF592E98808DADBD84E565DC1A3)

   修改tool("solink")和tool("solink_module")中的rspfile_content为rspfile_content = "-Wl,--whole-archive {{inputs}} {{solibs}} -Wl,--no-whole-archive $solink_libs_section_prefix {{libs}} $solink_libs_section_postfix"，这里需要用到刚刚定义的参数信息。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/AV8l_KaeSfOU_VgZ9RcJew/zh-cn_image_0000002843859277.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=82C16D99851591CB36988BCB1CFD47F82DDCA9B66D71A10ED43B1497308DEAF3)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/c2WPaVxGTF6z2jYDK9s_Kw/zh-cn_image_0000002843779297.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=94F4062B092EA6801CE594B69C56EF2FDC52F7B1EE44694D586C190BFD75197B)

   修改tool("link")中link_command为link_command = "$ld {{ldflags}}${extra_ldflags} -o \"$unstripped_outfile\" $libs_section_prefix $start_group_flag @\"$rspfile\" {{solibs}} {{libs}} $end_group_flag $libs_section_postfix"，这里需要用到刚刚定义的参数信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/558YdK24TcaCNNXj8bqNjA/zh-cn_image_0000002815739506.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B08E0F07C394D309C619FDB988C0DCC3C007DD74CA1414FA5036B08A06A20B9)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/FfnXST-dQT6k8yHVWSzS0g/zh-cn_image_0000002815579536.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=155F2C104618EAC8AEF903208CEF7FEC49E44134481F960A160EF55F4574985F)
9. **未适配HarmonyOS的三方库走linux编译配置**

   当前部分三方库还未适配HarmonyOS，涉及到时可以先走linux的编译配置，例如：需要获取config.h文件时。

   修改modules/video_capture的BUILD.gn。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/OYYMk47ZSLanbZ1vQQYgtQ/zh-cn_image_0000002843859279.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=019B7A9933557A241A79569E09B136D106593B15EACF8F9DD84CF7B3A8CAB78B)

   修改third_party/zlib的BUILD.gn。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/80zFXw06Q5qwobJSCLetqQ/zh-cn_image_0000002843779299.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=D782D9370AA1D10B0F747B419E60DBCF006C04454D1E741E2CD7805C889BE632)

   修改third_party/libevent中的BUILD.gn。HarmonyOS SDK中没有queue.h头文件，需要使用compat dir目录下的queue.h头文件。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/mbih2mLZT4C_KWnQ1BBYsw/zh-cn_image_0000002815739508.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=0860997EB8666BC47A3E31716CFD588A1D7EC19D33F1F31DB7A7570F362D4596)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/IXz2d3-USumnwVetcJ-lFQ/zh-cn_image_0000002815579538.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=5549408D8A53EEA81822EA58AFD06BBAD9C9BED164B8725C0C5D21E13D8DCB1C)

   **问题原因/解决措施：**

   三方库内部没有做对is_ohos的判断，导致走到错误分支。当前很多业务模块还未适配HarmonyOS，暂时可以走linux分支以保证正常编译。

   **具体修改：**

   修改third_party/zlib的BUILD.gn文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/MGVZf3NjRlSNwn1rdR2t-g/zh-cn_image_0000002843859281.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=0839AD6D7113BC0E851DA0160B845AC832788BBE522E5E2F884F30976CB27E99)
2. **python找不到pkg-config文件：No such file or directory: 'pkg-config'**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/ZB61whXTQ0WqXdHWnVn0bg/zh-cn_image_0000002843779301.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=44CFB9044CEEB0ED451F217FAE28AE760E10D38B8B5F94E66E42424CA4431EF6)

   **问题原因/解决措施：**

   缺少pkg-config插件，安装该插件。

   **具体指令：**

   ```bash
   sudo apt-get install pkg-config
   ```

3. **Unknown command line argument '-split-threshold-for-reg-with-hint=0'**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/RRn1l04mT9yZZ6wc6__Zsg/zh-cn_image_0000002815739510.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=06BEE53A02CF0AC5492282C8CF10D920AC345BB4A9BBFFAB1B2E96C036527706)

   **问题原因/解决措施：**

   编译过程中会提示部分配置不识别，需要将这些配置项删除。

   **具体修改：**

   在build/config/compiler/BUILD.gn中删除以下配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/WGX5VYxKSNqVWK8Zx1vGYQ/zh-cn_image_0000002815579540.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6D45950BB97C467C696ADAB0C2DC395E58218B84A720D86D21578C6ED846A45)
4. **WARN类型导致的ERROR**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/nqx9ey0JSHm1z-oDjHaFBg/zh-cn_image_0000002843859283.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C789C4F4EDA9F54DDCE610A51CA046077E6D03AB5D09DEFE939A97422E21784)

   **问题原因/解决措施：**

   编译器驱动程序有时（很少）会在调用之前发出警告。实际的链接器需要确保这些警告是否也被视为致命错误。为了避免编译中出现因警告而造成出错，可以添加编译参数treat_warnings_as_errors = false，或者去除config(treat_warnings_as_errors)中配置的"-Werror"，详情如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/wb8YvEOURtuMbGEyRYlfGg/zh-cn_image_0000002843779303.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=D91FA8F048EA8ACDB8907052595500D92E50E8AE06A09EA3724D075567DAFCC5)

   **具体修改：**
   * 添加编译指令配置项treat_warnings_as_errors （建议使用）

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qPetk3wxQzm7o-Aj5hJ4HA/zh-cn_image_0000002815739512.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF74653FF3291999E3534324E2F85ECB8E672B88A51540C892C835D16D32963C)
   * 修改源代码，在build/config/compiler/BUILD.gn中删除以下配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/H5tqaLUlQw2S1dU7REG78w/zh-cn_image_0000002815579542.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3E4B38D9313C31EF9188C843EF6E8D94BBACF9BFB1545D6905034D300D67D90)
5. **error: reinterpret_cast from 'pthread_t' (aka 'unsigned long') to 'rtc::PlatformThreadId' (aka 'int') is not allowed**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/VsLucz35RkWQcf9878cY5g/zh-cn_image_0000002843859285.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7C6802AC811C077610BFAAFED909DCFF00BDD7E67367EBD5C87B564926651B)

   **问题原因/解决措施：**

   rtc_base/platform_thread_types.cc未识别到is_ohos导致内部走错分支导致异常。目前HarmonyOS支持的接口是gettid()，rtc_base/platform_thread_types.cc需要识别到is_ohos然后调用gettid()。由于当前很多业务模块还未进行识别，暂时需要走linux分支，故需要保留linux的定义。

   **具体修改：**
   * 首先需要在根目录的BUILD.gn中配置识别HarmonyOS系统的变量is_ohos：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/9naFEee7R6K6GCPrehKO1A/zh-cn_image_0000002843779305.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F0F230550344D583DF5AC55BDB773ED960AF758B997FA3CDA4737E5B9D5C088)
   * 修改rtc_base/platform_thread_types.cc业务代码：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/2XaHymGlTxSEWFK8C18urw/zh-cn_image_0000002815739514.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=2382F3B2C65C5B5BF939035012EC6AF2DFAA011DFC66706A81348032675F3569)
6. **fatal error: 'config.h' file not found**

   **fatal error: 'sys/queue.h' file not found**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/WmqGb6TVRsSxWDjfQQltzg/zh-cn_image_0000002815579544.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5CADF1CD71098C31B01CC9D275583EE87197429F6B7B725B455CEF16DB2EE5A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Huf6esAoQEa5JS6HUv49AQ/zh-cn_image_0000002843859287.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE43C937F1122B709D2AF4A6754E8AE40696032186D239E2E2949F6B4EBB3942)

   **问题原因/解决措施：**

   找不到config.h头文件，libevent尚未适配HarmonyOS，需要添加is_ohos的判断并走linux的文件路径寻找config.h。

   找不到'sys/queue.h'文件，HarmonyOS SDK中没有queue.h头文件，需要使用compat dir目录下的queue.h头文件。

   **具体修改：**

   修改third_party/libevent中的BUILD.gn。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/zS1Ur-eSRsy5_mSIpniccw/zh-cn_image_0000002843779307.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC8265754D5C360364111A453EDB2D4F80D9A467CCA94EB822FF21F92B86B3AD)


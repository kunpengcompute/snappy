# 快速入门

本文档介绍Snappy使能ARM64优化的方法，适用于需要在ARM64环境编译并使用高性能Snappy压缩库的开发者。

## 环境要求

| 项目 | 版本要求 | 说明 |
| ------ | ---------- | ------ |
| 硬件配置 | ARM64处理器（aarch64） | 支持NEON SIMD指令集 |
| 操作系统 | openEuler 24.03 / openEuler 22.03 / Debian 12 | Linux发行版 |
| 编译器 | GCC 10.3.1版本及以上 | 支持C++11标准，ARM64需支持NEON |
| CMake | 3.10版本及以上 | 构建工具 |
| Git | 2.0版本及以上 | 版本控制 |

## 使能ARM64优化

针对ARM64处理器，本仓库提供了性能优化补丁`snappy-1.2.2-opt.patch`，可进一步提升压缩、解压缩性能。该补丁主要针对ARM64处理器进行了以下优化。

- 哈希表大小优化，平衡压缩率和性能。
- 快速匹配阶段额外插入哈希表，提升匹配效率。
- 增加哈希匹配次数和跳过步长，优化查找逻辑。
- NEON SIMD指令优化，提升数据处理速度。
- 缓存预取优化，减少内存访问延迟。

可通过以下两种方式获取优化版Snappy源码。

### 方式一：直接获取优化版源码（dev-1.2.2分支）

`dev-1.2.2`分支已包含优化代码，无需手动应用补丁。

   ```bash
   git clone https://gitcode.com/boostkit/snappy.git -b dev-1.2.2
   cd snappy
   ```

### 方式二：拉取Snappy原版源码并应用补丁（master分支）

`master`分支仅包含文档和补丁文件，需先拉取Snappy原版源码，再应用补丁。

1. 拉取Snappy原版源码（1.2.2标签）。

   ```bash
   git clone --branch 1.2.2 --single-branch https://github.com/google/snappy.git
   cd snappy
   ```

2. 获取优化补丁。

   ```bash
   git clone https://gitcode.com/boostkit/snappy.git snappy-patch -b master
   ```

3. 应用补丁。

   ```bash
   git apply --check snappy-patch/snappy-1.2.2-opt.patch
   git apply snappy-patch/snappy-1.2.2-opt.patch
   ```

构建后的主要目录结构（`build`目录和公共头文件由构建过程生成）：

   ```text
   snappy/
   ├── build/                        # 编译输出目录
   │   ├── snappy-stubs-public.h     # CMake生成的公共头文件
   │   ├── libsnappy.so              # 动态库
   │   ├── libsnappy.so.1            # 符号链接
   │   └── libsnappy.so.1.2.2        # 动态库版本文件
   ├── CMakeLists.txt                # CMake配置文件（已优化）
   ├── snappy.cc                     # 核心压缩算法（已优化）
   ├── snappy-sinksource.cc          # 数据源实现（已优化）
   ├── snappy-stubs-internal.cc      # 内部辅助函数
   ├── snappy-c.cc                   # C接口封装
   ├── snappy.h                      # 头文件
   ├── snappy-sinksource.h           # 数据源头文件
   ├── snappy-stubs-internal.h       # 内部定义头文件
   ├── snappy-c.h                    # C接口头文件
   └── README.md                     # 项目介绍
   ```

文档和补丁位于本仓库的 `master` 分支，主要目录如下：

   ```text
   ├── snappy-1.2.2-opt.patch
   └── docs/
       ├── LICENSE
       └── zh/
           ├── api_reference.md
           ├── installation_guide.md
           ├── quick_start.md
           ├── release_notes.md
           └── menu_snappy.md
   ```

## 使用示例（使用lzbench进行性能测试）

以下按动态库方式构建Snappy，编译产物在`build`文件夹下；命令从源码根目录执行。

lzbench是独立的开源压缩测试工具，来源为 [inikep/lzbench](https://github.com/inikep/lzbench)，获取与构建方法见其 [构建说明](https://github.com/inikep/lzbench/blob/master/BUILD.md)。本文测速需要链接外部Snappy动态库的lzbench；默认构建可能使用自带的Snappy，不能仅靠设置 `LD_LIBRARY_PATH`替换。

1. 编译优化版Snappy。

   ```bash
   mkdir -p build && cd build
   cmake .. -DCMAKE_BUILD_TYPE=Release
   make -j
   cd ..
   ```

2. 获取并构建 lzbench。将 [lzbench](https://github.com/inikep/lzbench) 源码放在与 `snappy` 同级的 `lzbench` 目录。默认构建使用自带的 Snappy；要链接外部动态库，先修改 `lzbench/mk/snappy.mk`：

   将 `SNAPPY_OBJS := $(addprefix lz/snappy/, snappy-sinksource.o snappy-stubs-internal.o snappy.o)` 改成 `SNAPPY_OBJS :=`，并在文件末尾加入：

   ```makefile
   LDFLAGS += -L../snappy/build -lsnappy
   ```

   其中 `../snappy/build` 是优化版动态库目录。然后构建：

   ```bash
   cd ../lzbench  # 进入 lzbench 目录
   make -j
   test -x ./lzbench && echo 'lzbench is ready'
   ```

3. 使用lzbench进行性能测试。

   1. 设置动态库路径。

      ```bash
      export LD_LIBRARY_PATH=../snappy/build:$LD_LIBRARY_PATH
      ```

   2. 确认lzbench加载的是 `../snappy/build` 目录下的 `libsnappy.so.1`；若没有该依赖或路径不符，先修正lzbench链接配置。

      ```bash
      ldd ./lzbench | grep snappy
      ```

   3. 运行测试（4 KB 块大小，压缩和解压各至少 20 秒）。[Silesia 数据集](https://sun.aei.polsl.pl/~sdeor/index.php?page=silesia) 需另行下载，将各文件解压并打包为 `silesia.tar`，放在 `snappy` 的父目录；工具参数以 `lzbench -h` 为准。

      ```bash
      ./lzbench -esnappy -b4 -t20u20 ../silesia.tar
      ```

   测试结果示例：

   ```output
   Compressor name         Compress. Decompress. Compr. size  Ratio Filename
   snappy 2020-07-11         458 MB/s  1293 MB/s   123243361  58.14 silesia.tar
   ```

## 使用示例（包含头文件使能方法示例）

本节提供基本压缩、解压缩使用样例。

1. 编辑样例代码如下。

   ```cpp
   #include "snappy.h"
   #include <iostream>
   #include <string>

   int main() {
       std::string input = "This is a test string for snappy compression. "
                          "Snappy is a fast compression/decompression library.";
       
       std::string compressed;
       snappy::Compress(input.data(), input.size(), &compressed);
       
       std::string decompressed;
       snappy::Uncompress(compressed.data(), compressed.size(), &decompressed);
       
       std::cout << "Original size: " << input.size() << " bytes" << std::endl;
       std::cout << "Compressed size: " << compressed.size() << " bytes" << std::endl;
       std::cout << "Compression ratio: " 
                 << (100.0 * compressed.size() / input.size()) << "%" << std::endl;
       std::cout << "Decompressed matches: " 
                 << (input == decompressed ? "Yes" : "No") << std::endl;
       
       return 0;
   }
   ```

2. 执行编译命令。

   ```bash
   g++ -I./ -I./build -std=c++11 -O3 test_snappy.cpp -L./build -lsnappy -o test_snappy
   ```

3. 运行测试。

   ```bash
   export LD_LIBRARY_PATH=./build:$LD_LIBRARY_PATH
   ./test_snappy
   ```

   运行结果：

   ```output
   Original size: 97 bytes
   Compressed size: 90 bytes
   Compression ratio: 92.7835%
   Decompressed matches: Yes
   ```

## 验证优化效果

可以使用 lzbench 对比原版和优化版的性能。先准备好优化版 Snappy、lzbench 和测试数据集，目录关系如下；以下步骤从父目录开始，按顺序执行。

```text
父目录/
├── snappy-original/        # Google Snappy 原版，步骤 1 下载
│   └── build/              # 原版构建目录及动态库
├── snappy/                 # 优化版
│   └── build/              # 优化版构建目录及动态库
├── lzbench/                # lzbench 源码及可执行文件
└── silesia.tar             # 测试数据集，需提前准备
```

1. 编译原版Snappy。

   > ![note](./public_sys-resources/icon-note.gif) **说明：** 若使用 Google Snappy 1.2.2 原版，需将 `CMakeLists.txt`中的 `BUILD_SHARED_LIBS`由 `OFF`改为 `ON`；仅构建库时，将 `SNAPPY_BUILD_TESTS`和 `SNAPPY_BUILD_BENCHMARKS`由 `ON`改为 `OFF`。当前优化补丁已包含这些设置，也可用同名CMake `-D`参数覆盖默认值。

   ```bash
   git clone --branch 1.2.2 --single-branch https://github.com/google/snappy.git snappy-original
   cd snappy-original
   mkdir -p build && cd build
   cmake .. -DCMAKE_BUILD_TYPE=Release
   make -j
   ```

2. 编译优化版Snappy。

   ```bash
   cd ../../snappy  # 进入优化版 Snappy 源码目录
   mkdir -p build && cd build
   cmake .. -DCMAKE_BUILD_TYPE=Release
   make -j
   ```

3. 构建 lzbench 并对比性能。

   按前文“获取并构建 lzbench”的方法先配置外部动态库链接。进入 lzbench 目录并构建：

   ```bash
   cd ../../lzbench
   make -j
   test -x ./lzbench && echo 'lzbench is ready'
   ```

   以下测试在 `lzbench` 目录下执行。每次运行前确认 `ldd` 输出指向对应动态库。

   - 测试原版

     ```bash
     export LD_LIBRARY_PATH=../snappy-original/build:$LD_LIBRARY_PATH
     ldd ./lzbench | grep snappy
     ./lzbench -esnappy -b4 -t20u20 ../silesia.tar
     ```

   - 测试优化版

     ```bash
     export LD_LIBRARY_PATH=../snappy/build:$LD_LIBRARY_PATH
     ldd ./lzbench | grep snappy
     ./lzbench -esnappy -b4 -t20u20 ../silesia.tar
     ```

## 常见问题

常见问题解答请参见《安装指南》中的[常见问题](installation_guide.md#常见问题)章节，包括确认优化版本、编译找不到snappy.h、运行时找不到libsnappy.so等问题的解决方法。

## 修订记录

|文档版本|发布日期|修改说明|
|--|--|--|
|01|2026-06-30|第一次正式发布。|

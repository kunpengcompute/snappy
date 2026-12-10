# API 参考

本文档介绍 Snappy 已优化函数的 API 参考，涵盖 Compress、Uncompress、CompressFromIOVec、RawUncompressToIOVec 四个函数的定义、参数与返回值说明，以及对应的 C 接口，适用于需要使用 Snappy 进行数据压缩与解压缩的开发者。

## 函数说明

Snappy 已优化函数如[**表 1** Snappy 已优化函数列表](#Snappy已优化函数列表)所示。

**表 1** Snappy 已优化函数列表<a id="Snappy已优化函数列表"></a>

|名称|说明|
|--|--|
|Compress|将输入数据压缩为 Snappy 格式，支持任意大小的数据压缩。|
|Uncompress|将 Snappy 格式的压缩数据解压缩为原始数据。|
|CompressFromIOVec|从分散的 IOVec 结构压缩数据，返回压缩后数据长度。|
|RawUncompressToIOVec|将压缩数据解压缩到分散的 IOVec 结构中。|

## 函数定义

### Compress

**函数功能**

将输入数据压缩为 Snappy 格式。Snappy 使用 LZ77 算法的变种，通过哈希表查找重复字符串，实现高速压缩。

**函数定义**

```cpp
size_t Compress(const char* input, size_t input_length, std::string* compressed);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|input|指向待压缩原始数据的指针。|非空指针，指向至少 input_length 字节的有效数据|输入|
|input_length|输入数据的长度（字节数）。|大于 0 的整数|输入|
|compressed|指向 std::string 对象的指针，用于存储压缩后的数据。原始内容会被覆盖。|非空指针，指向一个有效的 std::string 实例|输出|

**返回值**

返回压缩后数据的长度（字节数）。压缩后的数据会写入 compressed 指向的字符串中。

>![note](./public_sys-resources/icon-note.gif) **说明：**
> 压缩后的数据大小通常比原始数据小，但如果数据已经高度压缩或随机性强，压缩后可能会更大。Snappy 设计目标是速度而非压缩率。

**示例**

```cpp
#include <iostream>
#include <string>
#include "snappy.h"

int main() {
    std::string input = "This is a test string that will be compressed. "
                       "Repeated data: test test test test test";
    
    std::string compressed;
    snappy::Compress(input.data(), input.size(), &compressed);
    
    std::cout << "Original size: " << input.size() << " bytes" << std::endl;
    std::cout << "Compressed size: " << compressed.size() << " bytes" << std::endl;
    std::cout << "Compression ratio: " 
              << (100.0 * compressed.size() / input.size()) << "%" << std::endl;
    
    return 0;
}
```

运行结果：

```output
Original size: 86 bytes
Compressed size: 85 bytes
Compression ratio: 98.84%
```

### Uncompress

**函数功能**

将 Snappy 格式的压缩数据解压缩为原始数据。

**函数定义**

```cpp
bool Uncompress(const char* compressed, size_t compressed_length, std::string* uncompressed);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|compressed|指向压缩数据的指针。|非空指针，指向有效的 Snappy 压缩数据|输入|
|compressed_length|压缩数据的长度。|大于 0 的整数|输入|
|uncompressed|指向 std::string 对象的指针，用于存储解压后的原始数据。|非空指针，指向一个有效的 std::string 实例|输出|

**返回值**

- 成功：返回 true，解压成功，`*uncompressed` 中包含原始数据
- 失败：返回 false（例如数据损坏、格式错误、长度不匹配或缓冲区不足）。此时 uncompressed 指向的字符串内容未定义（可能为空或部分数据，不建议依赖）。

>![note](./public_sys-resources/icon-note.gif) **说明：**
> 解压缩时需要确保压缩数据是完整的 Snappy 格式数据。如果数据损坏或格式错误，函数会返回 false。

**示例**

```cpp
#include <iostream>
#include <string>
#include "snappy.h"

int main() {
    std::string original = "This is test data for compression and decompression.";
    
    // 压缩
    std::string compressed;
    snappy::Compress(original.data(), original.size(), &compressed);
    
    // 解压缩
    std::string decompressed;
    bool success = snappy::Uncompress(compressed.data(), compressed.size(), &decompressed);
    
    if (success) {
        std::cout << "Decompression successful!" << std::endl;
        std::cout << "Original matches: " 
                  << (original == decompressed ? "Yes" : "No") << std::endl;
    } else {
        std::cout << "Decompression failed!" << std::endl;
    }
    
    return 0;
}
```

运行结果：

```output
Decompression successful!
Original matches: Yes
```

### CompressFromIOVec

**函数功能**

从分散的 IOVec 结构压缩数据，适用于分散的数据源。

**函数定义**

```cpp
size_t CompressFromIOVec(const struct iovec* iov, size_t iov_cnt,
                         std::string* compressed);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|iov|指向 iovec 结构体数组的指针，每个元素描述一个数据缓冲区的起始地址和长度。|有效的 iovec 数组指针|输入|
|iov_cnt|IOVec 数组元素数量。|大于 0 的整数|输入|
|compressed|指向 std::string 对象的指针，用于存储压缩后的数据。|非空指针，指向一个有效的 std::string 实例|输出|

**返回值**

返回压缩后数据的长度。

### RawUncompressToIOVec

**函数功能**

将压缩数据解压缩到分散的 IOVec 结构中，适用于避免数据拷贝的零拷贝场景。

**函数定义**

```cpp
bool RawUncompressToIOVec(const char* compressed, size_t compressed_length,
                           const struct iovec* iov, size_t iov_cnt);
```

**参数说明**

|参数名|描述|取值范围|输入/输出|
|--|--|--|--|
|compressed|指向压缩数据的指针。|非空指针，指向有效的 Snappy 压缩数据|输入|
|compressed_length|压缩数据的长度。|大于 0 的整数|输入|
|iov|指向 iovec 结构体数组的指针，每个元素描述一个输出缓冲区的起始地址和长度。其累积大小必须至少等于解压缩后的数据长度。|有效的 iovec 数组指针|输出|
|iov_cnt|IOVec 数组元素数量。|大于 0 的整数|输入|

**返回值**

- 成功：返回 true
- 失败：返回 false

## C 接口

snappy 也提供 C 语言接口，用于非 C++ 环境。调用前需包含头文件 `snappy-c.h`，并链接 Snappy 库。以下长度和容量的单位均为字节，`size_t` 是无符号整数类型。

本节接口处理 Snappy 原始压缩块（raw 格式），不负责解析 Snappy framed 流或文件封装。原始块的长度头最多表示 `2^32 - 1` 字节的未压缩数据；单次压缩输入及解压后的原始数据均受此限制，同时还受 `size_t` 可表示范围和实际可用内存限制。

### snappy_status

**类型说明**

表示 C 接口的操作结果。

**类型定义**

```c
typedef enum {
    SNAPPY_OK = 0,
    SNAPPY_INVALID_INPUT = 1,
    SNAPPY_BUFFER_TOO_SMALL = 2
} snappy_status;
```

**取值说明**

|返回码|数值|含义|
|--|--|--|
|SNAPPY_OK|0|调用成功，输出数据和实际输出长度有效。|
|SNAPPY_INVALID_INPUT|1|压缩数据格式无效、被截断或无法正确解码；本节的 `snappy_uncompress` 可返回此值。|
|SNAPPY_BUFFER_TOO_SMALL|2|调用者提供的输出容量小于接口要求的容量。|

以上状态码不覆盖无效指针、伪造的缓冲区容量或内存分配失败等所有调用错误。调用者必须保证指针有效、长度未越界、输入和输出缓冲区不重叠；不能依赖传入 `NULL` 后得到 `SNAPPY_INVALID_INPUT`。输入可以包含 `\0`，长度由长度参数指定，不使用 `strlen` 推断；输出不保证以 `\0` 结尾。

### snappy_compress

**函数功能**

将 `input` 中的原始数据压缩为 Snappy 原始压缩块，写入调用者提供的 `compressed` 缓冲区。函数不会替调用者分配或扩展输出缓冲区。

**函数定义**

```c
snappy_status snappy_compress(const char* input, size_t input_length,
                              char* compressed, size_t* compressed_length);
```

**参数说明**

|参数名|类型|描述|取值范围与约束|输入/输出|
|--|--|--|--|--|
|input|const char*|待压缩原始数据的起始地址。|有效的非 NULL 指针，可读范围至少为 `input_length` 字节。允许压缩空输入，此时可传入空字符串 `""`。|输入|
|input_length|size_t|待压缩原始数据的实际长度。|`0` 至 `2^32 - 1`，且不得超过输入缓冲区的有效范围；对应容量上界也必须能由 `size_t` 表示并可实际分配。|输入|
|compressed|char*|用于接收压缩数据的缓冲区起始地址。|有效的非 NULL 可写指针，实际已分配容量不得小于传入的 `*compressed_length`；输入、输出缓冲区不得重叠。|输出|
|compressed_length|size_t*|指向输出容量/实际输出长度的变量。调用前填写 `compressed` 的可用容量，成功后被更新为实际压缩字节数。|有效的非 NULL 可读写指针；成功调用要求传入的 `*compressed_length` 至少等于 `snappy_max_compressed_length(input_length)`。即使预估实际压缩结果更小，也不能降低此容量要求。|输入/输出|

**返回值**

返回 `snappy_status`，各取值在本函数中的含义如下。

|返回码|数值|返回条件与输出状态|
|--|--|--|
|SNAPPY_OK|0|压缩成功。`compressed` 的前 `*compressed_length` 字节为有效压缩块，`*compressed_length` 为实际压缩长度。空输入也可成功压缩，其压缩块仍包含长度头。|
|SNAPPY_BUFFER_TOO_SMALL|2|调用前 `*compressed_length < snappy_max_compressed_length(input_length)`。函数在压缩前返回，不写入压缩数据，`*compressed_length` 保持原值，也不会自动填写所需容量。|
|SNAPPY_INVALID_INPUT|1|当前实现的 `snappy_compress` 不返回此值；不满足指针、输入长度等前置约束时，不能依赖该返回码处理错误。|

**调用说明**

先调用 `snappy_max_compressed_length(input_length)` 获得容量上界，检查内存分配是否成功，将该容量写入长度变量，再将变量地址传给本函数。成功后只读取返回的实际压缩长度，不把整个预分配容量当作有效数据长度。重复使用缓冲区时，每次调用前都要重新填写可用容量。

### snappy_uncompress

**函数功能**

将 `compressed` 中的 Snappy 原始压缩块解压到调用者提供的 `uncompressed` 缓冲区。函数不会替调用者分配或扩展输出缓冲区。

**函数定义**

```c
snappy_status snappy_uncompress(const char* compressed, size_t compressed_length,
                                char* uncompressed, size_t* uncompressed_length);
```

**参数说明**

|参数名|类型|描述|取值范围与约束|输入/输出|
|--|--|--|--|--|
|compressed|const char*|待解压的压缩块起始地址。|有效的非 NULL 指针，可读范围至少为 `compressed_length` 字节；成功解压要求数据为完整、有效的 Snappy 原始压缩块。|输入|
|compressed_length|size_t|压缩块的实际长度。|不得超过输入缓冲区的有效范围；有效压缩块至少包含长度头，长度必须大于 `0`。传入 `0` 表示没有长度头，返回 `SNAPPY_INVALID_INPUT`；压缩后的空原文也不是零字节压缩块。|输入|
|uncompressed|char*|用于接收原始数据的缓冲区起始地址。|有效的非 NULL 可写指针，实际已分配容量不得小于传入的 `*uncompressed_length`；输入、输出缓冲区不得重叠。若原始长度为 `0`，仍可提供一个有效的占位缓冲区。|输出|
|uncompressed_length|size_t*|指向输出容量/实际输出长度的变量。调用前填写 `uncompressed` 的可用容量，成功后被更新为实际解压字节数。|有效的非 NULL 可读写指针；成功调用要求传入的容量不小于压缩块长度头声明的原始长度。合法原始长度为 `0` 至 `2^32 - 1`，并受 `size_t` 和实际内存限制。|输入/输出|

**返回值**

返回 `snappy_status`，各取值在本函数中的含义如下。

|返回码|数值|返回条件与输出状态|
|--|--|--|
|SNAPPY_OK|0|长度头和压缩内容均解码成功，解压字节数与长度头一致。`uncompressed` 的前 `*uncompressed_length` 字节为有效原始数据，`*uncompressed_length` 为实际解压长度，可以为 `0`。|
|SNAPPY_INVALID_INPUT|1|无法解析原始长度头，或后续压缩内容无效，例如数据截断、非法 COPY 偏移、实际解码长度与声明长度不匹配。`*uncompressed_length` 保持调用前的值；若失败发生在实际解码阶段，输出缓冲区可能已写入部分数据，不得当作成功结果使用。|
|SNAPPY_BUFFER_TOO_SMALL|2|长度头有效，但调用前 `*uncompressed_length` 小于头部声明的原始长度。函数在实际解码前返回，不写入解压数据；`*uncompressed_length` 保持原值，不会自动更新为所需容量。|

**调用说明**

先调用头文件中声明的 `snappy_uncompressed_length(compressed, compressed_length, &required_length)` 查询原始长度；只有返回 `SNAPPY_OK` 后，才检查长度是否符合应用自身的内存上限、分配输出缓冲区，并以实际可用容量初始化 `*uncompressed_length`。原始长度为 `0` 时，可使用一个有效的占位缓冲区并将容量设为 `0`。

`snappy_uncompressed_length` 只解析长度头，成功不代表压缩内容一定完整有效，仍须检查 `snappy_uncompress` 的返回值。对于“头部有效、输出容量不足、压缩内容又损坏”的输入，当前实现先检查容量，因此可能先返回 `SNAPPY_BUFFER_TOO_SMALL`；提供足够容量后，才会进一步检测内容错误。

Snappy 原始压缩块不自带校验和。`SNAPPY_OK` 表示格式解码成功，应用若需要确认数据与期望原文一致，仍需在自己的协议或文件格式中校验。

### snappy_uncompressed_length

**函数功能**

读取 Snappy 原始压缩块的长度头，获取解压后的长度；不验证整个压缩块。

**函数定义**

```c
snappy_status snappy_uncompressed_length(const char* compressed,
                                         size_t compressed_length,
                                         size_t* result);
```

**参数说明**

|参数名|类型|描述|取值范围与约束|输入/输出|
|--|--|--|--|--|
|compressed|const char*|压缩块起始地址。|有效的非 NULL 指针，可读范围至少为 `compressed_length` 字节。|输入|
|compressed_length|size_t|压缩块长度，单位为字节。|不得超过输入缓冲区的可读范围；为 `0` 时无法解析长度头。|输入|
|result|size_t*|成功时接收解压后的长度，单位为字节。|有效的非 NULL 可写指针；得到的长度为 `0` 至 `2^32 - 1`，还受 `size_t` 范围限制。|输出|

**返回值**

|返回码|数值|含义|
|--|--|--|
|SNAPPY_OK|0|长度头解析成功，`*result` 为声明的解压后长度；不代表整个压缩块有效。|
|SNAPPY_INVALID_INPUT|1|无法解析长度头。|

指针无效或长度超出实际缓冲区属于调用错误，不能依赖返回 `SNAPPY_INVALID_INPUT`。

### snappy_validate_compressed_buffer

**函数功能**

检查 Snappy 原始压缩块是否有效，不输出解压数据。

**函数定义**

```c
snappy_status snappy_validate_compressed_buffer(const char* compressed,
                                                size_t compressed_length);
```

**参数说明**

|参数名|类型|描述|取值范围与约束|输入/输出|
|--|--|--|--|--|
|compressed|const char*|压缩块起始地址。|有效的非 NULL 指针，可读范围至少为 `compressed_length` 字节。|输入|
|compressed_length|size_t|压缩块长度，单位为字节。|不得超过输入缓冲区的可读范围；为 `0` 时不是有效压缩块。|输入|

**返回值**

|返回码|数值|含义|
|--|--|--|
|SNAPPY_OK|0|压缩块可以解码。|
|SNAPPY_INVALID_INPUT|1|压缩块无效或不完整。|

指针无效或长度超出实际缓冲区属于调用错误，不能依赖返回 `SNAPPY_INVALID_INPUT`。原始压缩块没有校验和，验证成功不代表与预期原文一致。

### snappy_max_compressed_length

**函数功能**

计算给定原始数据长度对应的压缩输出容量上界，用于为 `snappy_compress` 预分配缓冲区；它不执行压缩，也不返回实际压缩长度。

**函数定义**

```c
size_t snappy_max_compressed_length(size_t source_length);
```

**参数说明**

|参数名|类型|描述|取值范围与约束|输入/输出|
|--|--|--|--|--|
|source_length|size_t|计划压缩的原始数据长度。|用于上述压缩接口时为 `0` 至 `2^32 - 1`；还必须保证容量上界计算不会超出 `size_t` 可表示范围。|输入|

**返回值**

返回类型为 `size_t`，表示压缩输出缓冲区所需的容量上界，单位为字节；不是 `snappy_status`。当前实现按 `32 + source_length + source_length / 6` 计算，调用者必须在调用前保证该表达式不发生整数溢出。本函数不分配内存，也不提供单独的参数错误返回码。

## 修订记录

|文档版本|发布日期|修改说明|
|--|--|--|
|01|2026-06-30|第一次正式发布。|

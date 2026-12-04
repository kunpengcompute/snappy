# API Reference

## Functions

[**Table 1** Optimized Snappy functions](#optimized-snappy-functions) lists the optimized functions of Snappy.

**Table 1** Optimized Snappy functions<a id="optimized-snappy-functions"></a>

|Name|Description|
|--|--|
|Compress|Compresses input data into the Snappy format, supporting data compression of any size.|
|Uncompress|Decompresses Snappy-formatted compressed data into the original data.|
|CompressFromIOVec|Compresses data from a scattered IOVec structure and returns the compressed data length.|
|RawUncompressToIOVec|Decompresses compressed data into a scattered IOVec structure.|

## Function Definitions

### Compress

**Function Usage**

Compresses input data into the Snappy format. Snappy utilizes a variant of the LZ77 algorithm, using a hash table to look up duplicate strings to achieve high-speed compression.

**Function Syntax**

```cpp
size_t Compress(const char* input, size_t input_length, std::string* compressed);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|input|Pointer to the original data to be compressed.|A non-null pointer pointing to valid data of at least `input_length` bytes.|Input|
|input_length|Length of the input data, in bytes.|An integer greater than 0.|Input|
|compressed|Pointer to a `std::string` object used to store the compressed data. The original content will be overwritten.|A non-null pointer pointing to a valid `std::string` instance.|Output|

**Return Value**

Returns the length of the compressed data, in bytes. The compressed data is written into the string pointed to by `compressed`.

> **NOTE:**
> The size of the compressed data is typically smaller than that of the original data. However, if the input data is already highly compressed or exhibits high randomness, the compressed data size may exceed the original size. Snappy is designed for fast speeds rather than high compression ratios.

**Example**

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

Output:

```text
Original size: 86 bytes
Compressed size: 85 bytes
Compression ratio: 98.84%
```

### Uncompress

**Function Usage**

Decompresses Snappy-formatted compressed data into the original data.

**Function Syntax**

```cpp
bool Uncompress(const char* compressed, size_t compressed_length, std::string* uncompressed);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|compressed|Pointer to the compressed data.|A non-null pointer pointing to valid Snappy-compressed data.|Input|
|compressed_length|Length of the compressed data.|An integer greater than 0.|Input|
|uncompressed|Pointer to a `std::string` object used to store the decompressed original data.|A non-null pointer pointing to a valid `std::string` instance.|Output|

**Return Value**

- Success: Returns `true`. The decompression succeeded, and `*uncompressed` contains the original data.
- Failure: Returns `false` (e.g., due to data corruption, format errors, length mismatches, or insufficient buffer space). In this case, the content of the string pointed to by `uncompressed` is undefined (it may be empty or contain partial data, and should not be relied upon).

> **NOTE:**
> During decompression, you must ensure that the compressed data is complete Snappy-formatted data. If the data is corrupted or malformed, the function will return `false`.

**Example**

```cpp
#include <iostream>
#include <string>
#include "snappy.h"

int main() {
    std::string original = "This is test data for compression and decompression.";
    
    // Compression
    std::string compressed;
    snappy::Compress(original.data(), original.size(), &compressed);
    
    // Decompression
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

Output:

```text
Decompression successful!
Original matches: Yes
```

### CompressFromIOVec

**Function Usage**

Compresses data from a scattered IOVec structure, making it ideal for non-contiguous data sources.

**Function Syntax**

```cpp
size_t CompressFromIOVec(const struct iovec* iov, size_t iov_cnt,
                         std::string* compressed);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|iov|Pointer to an `iovec` array. Each element defines the start address and length of a data buffer.|A pointer to a valid `iovec` array.|Input|
|iov_cnt|Number of elements in the `iovec` array.|An integer greater than 0.|Input|
|compressed|Pointer to a `std::string` object used to store the compressed data.|A non-null pointer pointing to a valid `std::string` instance.|Output|

**Return Value**

Returns the length of the compressed data.

### RawUncompressToIOVec

**Function Usage**

Decompresses compressed data into a scattered IOVec structure, which is ideal for zero-copy scenarios to avoid data copy overhead.

**Function Syntax**

```cpp
bool RawUncompressToIOVec(const char* compressed, size_t compressed_length,
                           const struct iovec* iov, size_t iov_cnt);
```

**Parameters**

|Parameter|Description|Value Range|Input/Output|
|--|--|--|--|
|compressed|Pointer to the compressed data.|A non-null pointer pointing to valid Snappy-compressed data.|Input|
|compressed_length|Length of the compressed data.|An integer greater than 0.|Input|
|iov|Pointer to an `iovec` array. Each element defines the start address and length of an output buffer. The cumulative size must be at least equal to the length of the decompressed data.|A pointer to a valid `iovec` array.|Output|
|iov_cnt|Number of elements in the `iovec` array.|An integer greater than 0.|Input|

**Return Value**

- Success: Returns `true`.
- Failure: Returns `false`.

## C APIs

Snappy provides C interfaces for non-C++ environments. Include `snappy-c.h` and link against the Snappy library. All lengths and capacities below are in bytes. `size_t` is an unsigned integer type.

These interfaces operate on raw Snappy compressed blocks, not framed streams or file containers. A raw block stores an uncompressed length of at most `2^32 - 1` bytes. Lengths and buffer capacities must also fit in `size_t` and the available address space.

### snappy_status

**Type Description**

Represents the result of a C interface operation.

**Type Definition**

```c
typedef enum {
    SNAPPY_OK = 0,
    SNAPPY_INVALID_INPUT = 1,
    SNAPPY_BUFFER_TOO_SMALL = 2
} snappy_status;
```

**Values**

|Status|Value|Meaning|
|--|--|--|
|SNAPPY_OK|0|The operation succeeded.|
|SNAPPY_INVALID_INPUT|1|The compressed input cannot be decoded correctly. This status can be returned by `snappy_uncompress`.|
|SNAPPY_BUFFER_TOO_SMALL|2|The supplied output capacity is smaller than the capacity required by the function.|

Callers must provide valid pointers and accurate buffer lengths. Input and output buffers must not overlap. These status codes do not provide general validation of pointers, actual allocation sizes, or memory allocation failures; passing `NULL` does not guarantee `SNAPPY_INVALID_INPUT`. Data may contain `\0` bytes, so use explicit lengths rather than `strlen`. Output is not guaranteed to be null-terminated.

### snappy_compress

**Function Usage**

Compresses the input into a raw Snappy block in a caller-provided output buffer. The function does not allocate or resize that buffer.

**Function Syntax**

```c
snappy_status snappy_compress(const char* input, size_t input_length,
                              char* compressed, size_t* compressed_length);
```

**Parameters**

|Parameter|Type|Description|Value Range and Constraints|Input/Output|
|--|--|--|--|--|
|input|const char*|Start of the original data.|A valid non-null pointer with at least `input_length` readable bytes. Empty input is supported; use a valid pointer such as `""` with length `0`.|Input|
|input_length|size_t|Actual length of the original data.|`0` to `2^32 - 1`, within the readable input buffer. The corresponding maximum compressed length must fit in `size_t` and be allocatable.|Input|
|compressed|char*|Buffer receiving the compressed block.|A valid non-null writable pointer. The allocated capacity must be at least the supplied `*compressed_length`. Must not overlap the input buffer.|Output|
|compressed_length|size_t*|Before the call, the available output capacity; on success, the actual compressed length.|A valid non-null pointer to a readable and writable `size_t`. Success requires an initial value of at least `snappy_max_compressed_length(input_length)`, even if the actual compressed result would be smaller.|Input/Output|

**Return Value**

Returns `snappy_status`:

|Status|Value|Condition and Output State|
|--|--|--|
|SNAPPY_OK|0|Compression succeeded. The first `*compressed_length` bytes of `compressed` contain the compressed block, and `*compressed_length` is the actual output length. Empty input also produces a block containing a length header.|
|SNAPPY_BUFFER_TOO_SMALL|2|The initial `*compressed_length` is less than `snappy_max_compressed_length(input_length)`. No compressed data is written, and `*compressed_length` remains unchanged; it is not updated to the required capacity.|
|SNAPPY_INVALID_INPUT|1|Not returned by the current implementation of this function. Invalid pointers or unsupported input lengths must not be handled by relying on this status.|

**Usage Notes**

Call `snappy_max_compressed_length(input_length)` to obtain the required capacity, allocate the buffer and check allocation success, then initialize the length variable with that capacity. After success, use the returned actual length. Before each subsequent call using the buffer, reset the length variable to the available capacity.

### snappy_uncompress

**Function Usage**

Decompresses a raw Snappy block into a caller-provided output buffer. The function does not allocate or resize that buffer.

**Function Syntax**

```c
snappy_status snappy_uncompress(const char* compressed, size_t compressed_length,
                                char* uncompressed, size_t* uncompressed_length);
```

**Parameters**

|Parameter|Type|Description|Value Range and Constraints|Input/Output|
|--|--|--|--|--|
|compressed|const char*|Start of the compressed block.|A valid non-null pointer with at least `compressed_length` readable bytes. Successful decompression requires a complete, valid raw Snappy block.|Input|
|compressed_length|size_t|Actual length of the compressed block.|Must not exceed the readable input buffer. A valid block has a length greater than `0`, including a length header. A value of `0` returns `SNAPPY_INVALID_INPUT`; a compressed representation of empty original data is not a zero-byte block.|Input|
|uncompressed|char*|Buffer receiving the original data.|A valid non-null writable pointer. The allocated capacity must be at least the supplied `*uncompressed_length`. Must not overlap the input buffer. For an original length of `0`, a valid placeholder buffer can be used.|Output|
|uncompressed_length|size_t*|Before the call, the available output capacity; on success, the actual uncompressed length.|A valid non-null pointer to a readable and writable `size_t`. Success requires capacity at least equal to the original length declared in the block header. The original length is `0` to `2^32 - 1`, subject to `size_t` and available memory limits.|Input/Output|

**Return Value**

Returns `snappy_status`:

|Status|Value|Condition and Output State|
|--|--|--|
|SNAPPY_OK|0|The block was decoded successfully and the decoded length matches the header. The first `*uncompressed_length` bytes of `uncompressed` contain the original data. `*uncompressed_length` is updated to the actual length, which may be `0`.|
|SNAPPY_INVALID_INPUT|1|The length header cannot be parsed, or decoding the block fails, for example because of truncation, an invalid COPY offset, or a mismatch between the declared and decoded lengths. `*uncompressed_length` remains unchanged. If failure occurs during decoding, the output buffer may already contain partial data and must not be used as a successful result.|
|SNAPPY_BUFFER_TOO_SMALL|2|The length header is valid, but the supplied output capacity is smaller than the declared original length. No decompressed data is written, and `*uncompressed_length` remains unchanged; it is not updated to the required capacity.|

**Usage Notes**

First call `snappy_uncompressed_length(compressed, compressed_length, &required_length)`, declared in `snappy-c.h`. If it returns `SNAPPY_OK`, check that the reported length meets the application's memory limits, allocate the output buffer, and initialize `*uncompressed_length` to its available capacity. For an original length of `0`, a valid placeholder buffer with a declared capacity of `0` can be used.

`snappy_uncompressed_length` parses only the length header; success does not establish that the entire block is valid. Always check the return value of `snappy_uncompress`. The current implementation checks the header, then output capacity, then the compressed contents. Therefore, a block with a valid header, insufficient output capacity, and corrupt contents can return `SNAPPY_BUFFER_TOO_SMALL` before the content error is detected.

Raw Snappy blocks do not include a checksum. Successful decoding alone does not establish that the data matches the expected original contents; applications requiring integrity verification must provide it separately.

### snappy_uncompressed_length

**Function Usage**

Reads the length header of a raw Snappy block to obtain its uncompressed length. It does not validate the entire block.

**Function Syntax**

```c
snappy_status snappy_uncompressed_length(const char* compressed,
                                         size_t compressed_length,
                                         size_t* result);
```

**Parameters**

|Parameter|Type|Description|Value Range and Constraints|Input/Output|
|--|--|--|--|--|
|compressed|const char*|Start of the compressed block.|A valid non-null pointer with at least `compressed_length` readable bytes.|Input|
|compressed_length|size_t|Compressed block length in bytes.|Must not exceed the readable input buffer; `0` provides no length header to parse.|Input|
|result|size_t*|Receives the uncompressed length in bytes on success.|A valid non-null writable pointer. The reported length is `0` to `2^32 - 1`, subject to the range of `size_t`.|Output|

**Return Value**

|Status|Value|Meaning|
|--|--|--|
|SNAPPY_OK|0|The length header was parsed; `*result` contains the declared uncompressed length. This does not validate the entire block.|
|SNAPPY_INVALID_INPUT|1|The length header cannot be parsed.|

Invalid pointers or lengths beyond the actual buffer are caller errors; do not rely on `SNAPPY_INVALID_INPUT` for these cases.

### snappy_validate_compressed_buffer

**Function Usage**

Checks whether a raw Snappy block is valid without returning uncompressed data.

**Function Syntax**

```c
snappy_status snappy_validate_compressed_buffer(const char* compressed,
                                                size_t compressed_length);
```

**Parameters**

|Parameter|Type|Description|Value Range and Constraints|Input/Output|
|--|--|--|--|--|
|compressed|const char*|Start of the compressed block.|A valid non-null pointer with at least `compressed_length` readable bytes.|Input|
|compressed_length|size_t|Compressed block length in bytes.|Must not exceed the readable input buffer; `0` is not a valid compressed block.|Input|

**Return Value**

|Status|Value|Meaning|
|--|--|--|
|SNAPPY_OK|0|The block can be decoded.|
|SNAPPY_INVALID_INPUT|1|The block is invalid or incomplete.|

Invalid pointers or lengths beyond the actual buffer are caller errors; do not rely on `SNAPPY_INVALID_INPUT` for these cases. Raw blocks have no checksum, so successful validation does not establish that the data matches the expected original.

### snappy_max_compressed_length

**Function Usage**

Calculates an upper bound on the compressed size for output buffer allocation. It does not compress data or return the actual compressed size.

**Function Syntax**

```c
size_t snappy_max_compressed_length(size_t source_length);
```

**Parameters**

|Parameter|Type|Description|Value Range and Constraints|Input/Output|
|--|--|--|--|--|
|source_length|size_t|Length of the original data to be compressed.|For use with `snappy_compress`, `0` to `2^32 - 1`. The calculated bound must also fit in `size_t` without integer overflow.|Input|

**Return Value**

Returns a `size_t` capacity bound in bytes, not a `snappy_status`. The current implementation calculates `32 + source_length + source_length / 6`. The caller must ensure that this calculation does not overflow `size_t` before calling the function. This function does not allocate memory or provide a separate error status.

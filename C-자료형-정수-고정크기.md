고정크기 정수형
==============================

C언어의 정수형 자료형은  char, short, long, long long 등 다양한데, CPU가 16비트, 32비트, 64비트 등으로 발전하면서 운영체제의 정수형 자료형 크기가 달라졌다. 그래서 이를 확실하게 하기 위해 C99 표준부터는 `<stdint.h>` 헤더 파일이 추가되었음.

> [[stdint.h|C-stdint.h]] | [[inttypes.h|C-inttypes.h]]
```
type       min         max         description
---------------------------------------------
int8_t     INT8_MIN    INT8_MAX    1바이트(8비트)
int16_t    INT16_MIN   INT16_MAX   2바이트(16비트)
int32_t    INT32_MIN   INT32_MAX   4바이트(32비트)
int64_t    INT64_MIN   INT64_MAX   8바이트(64비트)
uint8_t    0           UINT8_MAX   1바이트(8비트)
uint16_t   0           UINT16_MAX  2바이트(16비트)
uint32_t   0           UINT32_MAX  4바이트(32비트)
uint64_t   0           UINT64_MAX  8바이트(64비트)
---------------------------------------------
```
```c
#include <stdio.h>
#include <stdint.h> /* 고정정수타입 및 최대최소값 정의 */

int main(int argc, char *argv[]) {
    printf("int8_t: %zu,  int16_t: %zu,  int32_t: %zu,  int64_t: %zu\n",
        sizeof(int8_t), sizeof(int16_t), sizeof(int32_t), sizeof(int64_t)
    );

    printf("uint8_t: %zu, uint16_t: %zu, uint32_t: %zu, uint64_t: %zu\n\n",
        sizeof(uint8_t), sizeof(uint16_t), sizeof(uint32_t), sizeof(uint64_t)
    );

    // 최대최소값
    printf("int8    : %d, %d\n", INT8_MIN, INT8_MAX);
    printf("int16   : %d, %d\n", INT16_MIN, INT16_MAX);
    printf("int32   : %d, %d\n", INT32_MIN, INT32_MAX);
    printf("int64   : %lld, %lld\n\n", INT64_MIN, INT64_MAX);

    // uint 계열의 최소값은 당연히 0이다.
    printf("uint8    : %u\n", UINT8_MAX);
    printf("uint16   : %u\n", UINT16_MAX);
    printf("uint32   : %u\n", UINT32_MAX);
    printf("uint64   : %llu\n", UINT64_MAX);

    return 0;
}

// int8_t: 1,  int16_t: 2,  int32_t: 4,  int64_t: 8
// uint8_t: 1, uint16_t: 2, uint32_t: 4, uint64_t: 8
// int8    : -128, 127
// int16   : -32768, 32767
// int32   : -2147483648, 2147483647
// int64   : -9223372036854775808, 9223372036854775807

// uint8    : 255
// uint16   : 65535
// uint32   : 4294967295
// uint64   : 18446744073709551615

```
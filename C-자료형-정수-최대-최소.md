정수의 최대최소값
==============================

> [[limits.h|C-limits.h]] ~ 정수형 자료형의 최대최소값 정의 헤더
```
type                min         max
---------------------------------------------
char                CHAR_MIN    CHAR_MAX
short               CHAR_MIN    SHRT_MAX
int                 INT_MIN     INT_MAX
long                LONG_MIN    LONG_MAX
long long           LLONG_MIN   LLONG_MAX
unsigned char       0           UCHAR_MAX
unsigned short      0           USHRT_MAX
unsigned int        0           UINT_MAX
unsigned long       0           ULONG_MAX
unsigned long long  0           ULLONG_MAX
```
```c
#include <stdio.h>
#include <limits.h> /* 정수형 자료형의 최대최소값 */

int main(int argc, char *argv[]) {
    printf("multi byte  : %d\n", MB_LEN_MAX);
    printf("char bit    : %d\n", CHAR_BIT);

    printf("char        : %d, %d\n", SCHAR_MIN, SCHAR_MAX);
    printf("char        : %d, %d\n", CHAR_MIN, CHAR_MAX);
    printf("u char        : %d\n", UCHAR_MAX);

    printf("short       : %d, %d\n", SHRT_MIN, SHRT_MAX);
    printf("u short       : %d\n", USHRT_MAX);

    printf("int         : %d, %d\n", INT_MIN, INT_MAX);
    printf("u int         : %u\n", UINT_MAX);

    printf("long        : %ld, %ld\n", LONG_MIN, LONG_MAX);
    printf("long long   : %lld, %lld\n", LLONG_MIN, LLONG_MAX);

    printf("u long      : %lu\n", ULONG_MAX);
    printf("u long long : %llu\n", ULLONG_MAX);

    return 0;
}

// multi byte  : 6
// char bit    : 8
// char        : -128, 127
// char        : -128, 127
// u char        : 255
// short       : -32768, 32767
// u short       : 65535
// int         : -2147483648, 2147483647
// u int         : 4294967295
// long        : -9223372036854775808, 9223372036854775807
// long long   : -9223372036854775808, 9223372036854775807
// u long      : 18446744073709551615
// u long long : 18446744073709551615
```
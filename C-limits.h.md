정수타입 관련 매크로 상수를 정의한 헤더

# Macro
* **[[CHAR_BIT|C-Macro-CHAR-BIT]]**     ~ char의 비트 수. 즉 1바이트를 몇 비트로 정의했는가.
* **`MB_LEN_MAX`**   ~ 멀티바이트 문자의 최대 바이트 수
* **`SCHAR_MIN`**    ~ 최소값(signed char)
* **`SCHAR_MAX`**    ~ 최대값(signed char)
* **`UCHAR_MAX`**    ~ 최대값(unsigned char)
* **`CHAR_MIN`**     ~ 최소값(char): `SCHAR_MIN` 또는 `0`
* **`CHAR_MAX`**     ~ 최대값(char): `SCHAR_MAX` 또는 `UCHAR_MAX`
* **`SHRT_MIN`**     ~ 최소값(short)
* **`SHRT_MAX`**     ~ 최대값(short)
* **`USHRT_MAX`**    ~ 최대값(unsigned short)
* **`INT_MIN`**      ~ 최소값(int)
* **`INT_MAX`**      ~ 최대값(int)
* **`UINT_MAX`**     ~ 최대값(unsigned int)
* **`LONG_MIN`**     ~ 최소값(long)
* **`LONG_MAX`**     ~ 최대값(long)
* **`ULONG_MAX`**    ~ 최대값(unsigned long)
* **`LLONG_MIN`**    ~ 최소값(long long)
* **`LLONG_MAX`**    ~ 최대값(long long)
* **`ULLONG_MAX`**   ~ 최대값(unsigned long long)

절대로 8비트 = 1바이트라고 가정해서는 안 된다. 비트와 바이트를 변환할 때는 상수 8 대신에 `CHAR_BIT`를 써야 한다.

```c
#include <stdio.h>
#include <limits.h> /* 정수형 자료형의 최대최소값 */

int main(int argc, char *argv[]) {
    printf("multi byte  : %d\n", MB_LEN_MAX);
    printf("char bit    : %d\n", CHAR_BIT);

    printf("char        : %d, %d\n", SCHAR_MIN, SCHAR_MAX);
    printf("char        : %d, %d\n", CHAR_MIN, CHAR_MAX);
    printf("u char      : %d\n", UCHAR_MAX);

    printf("short       : %d, %d\n", SHRT_MIN, SHRT_MAX);
    printf("u short     : %d\n", USHRT_MAX);

    printf("int         : %d, %d\n", INT_MIN, INT_MAX);
    printf("u int       : %u\n", UINT_MAX);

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
// u char      : 255
// short       : -32768, 32767
// u short     : 65535
// int         : -2147483648, 2147483647
// u int       : 4294967295
// long        : -9223372036854775808, 9223372036854775807
// long long   : -9223372036854775808, 9223372036854775807
// u long      : 18446744073709551615
// u long long : 18446744073709551615
```

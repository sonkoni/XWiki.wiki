> [[limits.h|C-limits.h]]

CHAR_BIT
====================
char의 비트 수. 즉 1바이트를 몇 비트로 정의했는가. 대부분 8로 정의되어 있다.
```c
#define CHAR_BIT    8
```
1바이트가 8비트인 것을 추정하면 안 된다. 이미지/음성/비디오/암호화 등 비트 단위 조작에서는 반드시 이를 호출해야 한다.
```c
printf("sizeof(char)     : %zuByte, %zuBit\n", sizeof(char), sizeof(char) * CHAR_BIT);
printf("sizeof(int)      : %zuByte, %zuBit\n", sizeof(int), sizeof(int) * CHAR_BIT);
// sizeof(char)     : 1Byte, 8Bit
// sizeof(int)      : 4Byte, 32Bit
```
데이터 모델
==============================

C 언어의 정수 자료형은 OS/CPU에 따라 자료형의 비트가 달라진다.

| model | char | short | int | long | long long | pointer | OS                           |
| ----- | ---- | ----- | --- | ---- | --------- | ------- | ---------------------------- |
| LP32  | 8    | 16    | 16  | 32   |           | 32      |                              |
| ILP32 | 8    | 16    | 32  | 32   | (64)      | 32      | 32bit: Unix, Linux, OSX, Win |
| LP64  | 8    | 16    | 32  | 64   | 64        | 64      | 64bit: Unix, Linux, OSX      |
| LLP64 | 8    | 16    | 32  | 32   | 64        | 64      | 64bit: Win                   |

* Mac OS X는 프로그래밍 데이터 모델로 ILP32와 LP64를 채용한다.
* LP64는 long형과 pointer형이 64비트라는 걸 뜻한다.
* ILP32는 int형, long형, pointer형이 32비트라는 걸 뜻한다. long long형이 정해져 있지 않지만 Mac OS X에서는 64비트를 이용할 수 있다.
* MacOS 는 이제 32비트가 없다.

```c
/* stdio.h / limits.h */
printf("sizeof(char)     : %zuByte, %zuBit\n", sizeof(char), sizeof(char) * CHAR_BIT);
printf("sizeof(short)    : %zuByte, %zuBit\n", sizeof(short), sizeof(short) * CHAR_BIT);
printf("sizeof(int)      : %zuByte, %zuBit\n", sizeof(int), sizeof(int) * CHAR_BIT);
printf("sizeof(long)     : %zuByte, %zuBit\n", sizeof(long), sizeof(long) * CHAR_BIT);
printf("sizeof(long long): %zuByte, %zuBit\n", sizeof(long long), sizeof(long long) * CHAR_BIT);
printf("sizeof(void *)   : %zuByte, %zuBit\n", sizeof(void *), sizeof(void *) * CHAR_BIT);

// 맥 64비트에서는 다음과 같이 결과가 나온다.
// sizeof(char)     : 1Byte, 8Bit
// sizeof(short)    : 2Byte, 16Bit
// sizeof(int)      : 4Byte, 32Bit
// sizeof(long)     : 8Byte, 64Bit
// sizeof(long long): 8Byte, 64Bit
// sizeof(void *)   : 8Byte, 64Bit
```
> [[Operator|C-Operator]] | [[Precedence|C-Operator-Precedence]] | sizeof | [[Bitwise|C-Operator-Bitwise]]

sizeof
====================
```
sizeof 표현식  sizeof(자료형)  sizeof(표현식)
```
자료형이 몇 Byte 인지 [[size_t|C-Type-size-t]] 형으로 반환한다. \
시스템에 따라 1 Byte 는 `CHAR_BIT` 로 정의한다. 일반적으로 8비트가 1바이트이다.

sizeof 는 연산자이다. 함수 모양을 하고 있지만 연산자가 맞다. 함수가 실행시점에서 호출되는 것과는 달리 sizeof 는 연산자이기 때문에 컴파일시점에서 연산된다.

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    
    short x;
    // type argument:
    printf("sizeof(float)          = %zu\n", sizeof(float));
    printf("sizeof(void(*)(void))  = %zu\n", sizeof(void(*)(void)));
    printf("sizeof(char[10])       = %zu\n", sizeof(char[10]));
    
    // expression argument:
    printf("sizeof 'a'             = %zu\n", sizeof 'a');       // type of 'a' is int
    printf("sizeof &main           = %zu\n", sizeof &main);
    printf("sizeof \"hello\"         = %zu\n", sizeof "hello"); // type is char[6]
    printf("sizeof x               = %zu\n", sizeof x);         // type of x is short
    printf("sizeof (x+1)           = %zu\n", sizeof(x+1));      // type of x+1 is int
    
    return 0;
}
// sizeof(float)          = 4
// sizeof(void(*)(void))  = 8
// sizeof(char[10])       = 10
// sizeof 'a'             = 4
// sizeof &main           = 8
// sizeof "hello"         = 6
// sizeof x               = 2
// sizeof (x+1)           = 4
```
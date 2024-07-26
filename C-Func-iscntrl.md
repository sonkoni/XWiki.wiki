> [[ctype.h|C-ctype.h]]

iscntrl
==============================
제어문자인지 검사
```c
int  iscntrl(int ch);
// 제어문자 범위에 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (iscntrl('\n')) {
        printf("제어문자이다.\n");
    }
    return 0;
}
```

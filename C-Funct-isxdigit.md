> [[ctype.h|C-ctype.h]]

isxdigit
==============================
16진수 숫자인지 검사(`0~9, a~f, A~F`)
```c
int  isdigit(int ch);
// 0~9, a~f, A~F
// 이 범위에 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (isxdigit('F')) {
        printf("16진수 표현 기호이다.\n");
    }
    return 0;
}
```

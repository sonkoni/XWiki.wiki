> [[ctype.h|C-ctype.h]]

ispunct
==============================
특수기호인지 검사(영문 알파벳, 숫자, SPCAE 아닌 문자 중 화면에 출력할 수 있는 문자)
```c
int  ispunct(int ch);
// 특수기호면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (ispunct('^')) {
        printf("특수기호다.\n");
    }
    return 0;
}
```

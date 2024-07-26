> [[ctype.h|C-ctype.h]]

islower
==============================
영문 소문자 알파벳인지 검사
```c
int  islower(int ch);
// 영문 소문자이면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (islower('j')) {
        printf("영문 소문자.\n");
    }
    return 0;
}
```

> [[ctype.h|C-ctype.h]]

isalnum
==============================
알파벳 또는 숫자인지 검사
```c
int  isalnum(int ch);
// 체크 digits (0123456789)
//     uppercase letters (ABCDEFGHIJKLMNOPQRSTUVWXYZ)
//     lowercase letters (abcdefghijklmnopqrstuvwxyz)
// 이 범위에 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (isalnum('a') && isalnum('1')) {
        printf("알파벳 또는 숫자가 맞다");
    }
    return 0;
}
// 알파벳 또는 숫자가 맞다
```

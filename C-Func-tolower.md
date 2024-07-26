> [[ctype.h|C-ctype.h]]

tolower
==============================
영문 대문자면 소문자를 반환
```c
int  tolower(int ch);
// ABCDEFGHIJKLMNOPQRSTUVWXYZ => abcdefghijklmnopqrstuvwxyz
// 영문이 대문자이면 소문자를 반환, 그렇지 않으면 입력했던 값을 반환.
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    printf("영문 J => %c\n", (char)tolower('J'));
    printf("영문 j => %c\n", (char)tolower('j'));
    return 0;
}
// 영문 J => j
// 영문 j => j
```

## 참고
*  **[[toupper|C-Func-toupper]]**     ~ 영문 소문자면 대문자를 반환
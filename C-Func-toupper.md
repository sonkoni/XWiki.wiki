> [[ctype.h|C-ctype.h]]

tolower
==============================
영문 소문자면 대문자를 반환
```c
int  tolower(int ch);
// abcdefghijklmnopqrstuvwxyz => ABCDEFGHIJKLMNOPQRSTUVWXYZ 
// 영문이 소문자이면 대문자를 반환, 그렇지 않으면 입력했던 값을 반환.
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    printf("영문 J => %c\n", (char)toupper('J'));
    printf("영문 j => %c\n", (char)toupper('j'));
    return 0;
}
// 영문 J => J
// 영문 j => J
```

## 참고
*  **[[tolower|C-Func-tolower]]**     ~ 영문 대문자면 소문자를 반환
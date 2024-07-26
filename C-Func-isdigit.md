> [[ctype.h|C-ctype.h]]

isdigit
==============================
숫자인지 검사
```c
int  isdigit(int ch);
// digits (0123456789)
// 이 범위에 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (isdigit('9')) {
        printf("아스키 숫자 영역에 있다");
    }
    return 0;
}
// 아스키 숫자 영역에 있다
```

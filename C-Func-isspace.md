> [[ctype.h|C-ctype.h]]

isspace
==============================
공백 검사(`SPACE, \f, \n, \r, \t, \v`)
```c
int  isspace(int ch);
// 공백 검사(SPACE, \f, \n, \r, \t, \v)
// 범위에 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (isspace('\n')) {
        printf("공백이다.\n");
    }
    return 0;
}
```

## 참고
*  **[[isblank|C-Func-isblank]]**     ~ 공백 검사(`SPACE, \t`)
> [[ctype.h|C-ctype.h]]

isblank
==============================
공백 검사(`SPACE, \t`)
```c
int  isblank(int ch);
// 공백 검사(SPACE, \t)
// 범위에 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (isblank('\t')) {
        printf("공백이다.\n");
    }
    return 0;
}
```

## 참고
*  **[[isspace|C-Func-isspace]]**     ~ 공백 검사(`SPACE, \f, \n, \r, \t, \v`)

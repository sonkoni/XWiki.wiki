> [[ctype.h|C-ctype.h]]

isprint
==============================
출력할 수 있는지 검사(SPACE 포함)
```c
int  isprint(int ch);
// 화면에 출력할 수 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (isprint(' ')) {
        printf("프린트 된다.\n");
    }
    return 0;
}
```

## 참고
*  **[[isgraph|C-Func-isgraph]]**     ~ 화면에 출력할 수 있는지 검사(`SPACE 제외`)

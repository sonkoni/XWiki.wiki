> [[ctype.h|C-ctype.h]]

isgraph
==============================
화면에 출력할 수 있는지 검사(SPACE 제외)
```c
int  isgraph(int ch);
// 화면에 출력할 수 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>

int main(int argc, char *argv[]) {
    if (isgraph('a')) {
        printf("화면에 표시된다.\n");
    }
    return 0;
}
```

## 참고
*  **[[isprint|C-Func-isprint]]**     ~ 출력할 수 있는지 검사(`SPACE 포함`)

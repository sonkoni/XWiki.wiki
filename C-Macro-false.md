> [[stdbool.h|C-stdbool.h]]

false
==========
거짓이다. `0`이 저장된다.
```c
#define false  0
```
```c
#include <stdio.h>
#include <stdbool.h>

int main(int argc, char *argv[]) {
    bool isTrue0 = 0;
    if (isTrue0 == false) {
        printf("=> %d\n", isTrue0);
    }
}
// => 1
```

## 참고
*  **[[bool|C-Macro-bool]]**     ~ [`_Bool`](C-Type-Bool) 래핑 매크로
*  **[[true|C-Macro-true]]**       ~ 참 1
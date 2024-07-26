> [[stdbool.h|C-stdbool.h]]

true
==========
참이다. `1`이 저장된다.
```c
#define true 1
```

```c
#include <stdio.h>
#include <stdbool.h>

int main(int argc, char *argv[]) {
    bool isTrue1 = 0.5f;
    if (isTrue1 == true) {
        printf("=> %d\n", isTrue1);
    }
}
// => 1
```

## 참고
*  **[[bool|C-Macro-bool]]**     ~ [`_Bool`](C-Type-Bool) 래핑 매크로
*  **[[false|C-Macro-false]]**     ~ 거짓 0
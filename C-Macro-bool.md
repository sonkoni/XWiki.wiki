> [[stdbool.h|C-stdbool.h]]

bool
==========
[_Bool](C-Type-Bool) 래핑 매크로.
```c
#define bool _Bool
```
`1` 과 `0`으로 표현되며 1바이트를 차지한다. 일반적으로 C에서는 거짓을 `0`으로, 참은 `0이 아닌 수`로 정의하는데 불린은 이용하면 좀더 명확하게 표현 가능하다.
```c
#include <stdio.h>
#include <stdbool.h>

int main(int argc, char *argv[]) {
    _Bool isTrue0 = 0;
    _Bool isTrue1 = 0.5f;
    _Bool isTrue2 = 7;
    _Bool isTrue3 = -4;
    _Bool isTrue4 = 1;
    printf("=> %d\n", isTrue0);
    printf("=> %d %d %d %d\n", isTrue1, isTrue2, isTrue3, isTrue4);
}
// => 0
// => 1 1 1 1
```

## 참고
*  **[`_Bool`](C-Type-Bool)**      ~ 불 타입
*  **[[true|C-Macro-true]]**       ~ 참 1
*  **[[false|C-Macro-false]]**     ~ 거짓 0
*  **[`__bool_true_false_are_defined`](C-Macro-bool-true-false-are-defined)**     ~ 불린이 정의되어 있는지 여부
불린 타입 매크로
*  **[[bool|C-Macro-bool]]**     ~ [`_Bool`](C-Type-Bool) 래핑 매크로
*  **[[true|C-Macro-true]]**     ~ 참 1
*  **[[false|C-Macro-false]]**     ~ 거짓 0
*  **[`__bool_true_false_are_defined`](C-Macro-bool-true-false-are-defined)**     ~ 불린이 정의되어 있는지 여부

불린은 원래 C 에 없다가 C99 에 추가되면서 [`_Bool`](C-Type-Bool) 로 지정되었고, 이를 [[bool|C-Macro-bool]] 로 편하게 쓰기 위한 매크로이다.
```c
#ifndef __STDBOOL_H
#define __STDBOOL_H

/* Don't define bool, true, and false in C++, except as a GNU extension. */
#ifndef __cplusplus
#define bool _Bool
#define true 1
#define false 0
#elif defined(__GNUC__) && !defined(__STRICT_ANSI__)
/* Define _Bool as a GNU extension. */
#define _Bool bool
#if __cplusplus < 201103L
/* For C++98, define bool, false, true as a GNU extension. */
#define bool  bool
#define false false
#define true  true
#endif
#endif

#define __bool_true_false_are_defined 1

#endif /* __STDBOOL_H */
```

```c
#include <stdio.h>
#include <stdbool.h>

int main(int argc, char *argv[]) {
    printf("__bool_true_false_are_defined : %d\n", __bool_true_false_are_defined);
    printf("true  : %d\n", true);
    printf("false : %d\n", false);
    printf("bool size : %zu Byte\n", sizeof(bool));
    return 0;
}
// __bool_true_false_are_defined : 1
// true  : 1
// false : 0
// bool size : 1 Byte
```
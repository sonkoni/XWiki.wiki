> [[stdbool.h|C-stdbool.h]]

`__bool_true_false_are_defined`
==============================
불 정의 확인 매크로. [[stdbool.h|C-stdbool.h]] 를 받았으면 항상 1이다.
```c
#define __bool_true_false_are_defined    1
```
```c
#include <stdio.h>
#include <stdbool.h>

int main(int argc, char *argv[]) {
#if __bool_true_false_are_defined == 1
    printf("sizeof(bool): %zu\n", sizeof(bool));
#endif
    return 0;
}
// sizeof(bool): 1
```
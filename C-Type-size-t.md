> [[stddef.h|C-stddef.h]] | [[stdio.h|C-stdio.h]] | [[stdlib.h|C-stdlib.h]] | [[string.h|C-string.h]] | [[time.h|C-time.h]] | uchar.h | [[wchar.h|C-wchar.h]]

size_t
====================
sizeof 연산자의 반환형으로 unsigned integer type 으로 빠진다. [[printf|C-Func-printf]] 에서 `%zu` 로 받는다.

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    
    size_t s = sizeof(int);
    printf("-> %zu", s);    // -> 4
    
    return 0;
}
```
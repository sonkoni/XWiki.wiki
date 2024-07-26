> [[stdio.h|C-stdio.h]]

EOF(End of File)
====================
int 형 `-1`로 정의되어 있다. 더이상 값을 읽을 수 없는 상태를 나타낸다. 또한 파일의 끝을 의미하기도 한다.

콘솔에서는 다음 키를 EOF 로 정해두었다.
* Windows = `Ctrl` + `Z`
* Unix = `Ctrl` + `D`

```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char c1 = getchar();
    printf("%d\n", c1);
    return 0;
}
// ^D 를 입력한다
// INPUT: -1
// EOF: -1
```

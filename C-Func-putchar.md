> [[stdio.h|C-stdio.h]]

putchar
==============================
아웃스트림으로 char를 기록한다.(char 하나 출력)
```c
int  putchar(int ch);
// 성공하면 기록한 문자를 반환. 실패하면 EOF(-1) 반환.
// printf("%c", ch); 와 동일하다. 줄바꿈하지 않는다.
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char c1 = 'h';
    putchar(c1);
    return 0;
}
// h
```
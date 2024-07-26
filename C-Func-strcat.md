> [[string.h|C-string.h]]

strcat
====================
문자열을 붙여넣는다.
```c
char *strcat(char *restrict dest, const char *restrict src);
// dest, src: 문자열 포인터
// src의 문자열을 dest로 붙여넣고, dest의 포인터를 반환
// dest의 크기는 자신의 문자열과 src의 문자열을 다 수용할만큼 커야 한다.
```
STRing conCATenate 에서 따왔다. 문자열을 서로 붙인다.

```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char s1[] = "World";
    char s2[15] = "Hello"; // 뒤에 붙일 것이므로 크게 만듦
    char *ss = strcat(s2, s1);
    printf("%s\n", s2);
    printf("%p, %p", ss, s2);
    return 0;
}
// HelloWorld
// 0x7ff7bbe815b9, 0x7ff7bbe815b9
```
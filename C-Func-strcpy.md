> [[string.h|C-string.h]]

strcpy
====================
문자열을 복사한다.
```c
char *strcpy(char *restrict dest, const char *restrict src);
// dest, src: 문자열 포인터
// src의 문자열을 dest로 복사하고, dest의 포인터를 반환
// dest의 크기는 src보다 크거나 같아야 한다.
```
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char s1[] = "Hello";
    char s2[20];
    
    char s3 = strcpy(s2, s1);
    printf("%s, %s\n", s1, s2);
    printf("%p, %p\n", s2, s3);
    
    return 0;
}
// Hello, Hello
// 0x7ff7be3d55b0, 0x7ff7be3d55b0
```

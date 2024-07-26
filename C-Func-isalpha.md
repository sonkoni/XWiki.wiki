> [[ctype.h|C-ctype.h]]

isalpha
==============================
영문 알파벳인지 검사
```c
int  isalpha(int ch);
// uppercase letters (ABCDEFGHIJKLMNOPQRSTUVWXYZ)
// lowercase letters (abcdefghijklmnopqrstuvwxyz)
// 이 범위에 있으면 `0이 아닌 수` 반환, 거짓이면 `0` 반환
```
```c
#include <stdio.h>
#include <ctype.h>
#include <locale.h>

int main(int argc, char *argv[]) {
    if (isalpha('a')) {printf("알파벳이다\n");}
    
    unsigned char c = '\xdf'; // 독일어
    printf("isalpha('\\xdf') in default C locale returned %d\n", !!isalpha(c));
    setlocale(LC_CTYPE, "de_DE"); // 로케일 설정
    printf("isalpha('\\xdf') in ISO-8859-1 locale returned %d\n", !!isalpha(c));
    return 0;
}
// 알파벳이다
// isalpha('\xdf') in default C locale returned 0
// isalpha('\xdf') in ISO-8859-1 locale returned 1
```

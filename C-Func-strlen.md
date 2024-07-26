> [[string.h|C-string.h]]

strlen
====================
문자열 길이를 반환한다.
```c
size_t strlen(const char *str);
// str: 문자배열 혹은 문자열포인터
// 문자열 길이 반환(count. 글자 갯수)
```
STRing LENgth 에서 따왔다. 포인터 중에서 null-terminated 처리된 것이 `문자배열` 혹은 `문자열포인터`이다. C언어는 문자열 길이를 저장하지 않는다. 대신 끝에 NUL(`\0`)을 넣으며, 이를 만나면 문자열 처리를 종료한다.

```c
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    const char str[] = "Hello World!!";
    printf("count: %zu\n", strlen(str));
    printf("bytes: %zu\n", sizeof(str));
    
    return 0;
}
// count: 13
// bytes: 14
```
```
index  0  1  2  3  4  5  6  7  8  9  10 11 12 13
      ╔══╦══╦══╦══╦══╦══╦══╦══╦══╦══╦══╦══╦══╦══╗
      ║h ║e ║l ║l ║o ║  ║W ║o ║r ║l ║d ║! ║! ║\0║
      ╚══╩══╩══╩══╩══╩══╩══╩══╩══╩══╩══╩══╩══╩══╝
count  1  2  3  4  5  6  7  8  9  10 11 12 13
bytes  1  2  3  4  5  6  7  8  9  10 11 12 13 14
```
NUL은 글자의 len에 포함되지 않지만 size 는 차지한다.
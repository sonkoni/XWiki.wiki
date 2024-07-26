> [[string.h|C-string.h]]

strrchr
====================
문자열에서 문자 검색(왼쪽←오른쪽)
```c
char *strrchr(const char *str, int ch);
// str: 대상문자열
// ch : 찾을 문자(int 지만 char 로 캐스팅됨)
// 문자를 찾았으면, 문자로 시작하는 문자열의 포인터를 반환. 없으면 NULL 반환
```
문자열을 역으로 탐색하며 `문자`를 검색한다. 문자열 처음까지 오면 종료한다.

대소문자를 구별한다. 검색 원리가 아스키 비교이기 때문이다.
```c
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char string[30] = "A Garden Diary";
    
    char *ptr = strrchr(string, 'a');
    if (ptr) {
        printf("%s\n", ptr);
    }
    return 0;
}
// ary
```

## 참고
*  **[[strchr|C-Func-strchr]]**   ~ 문자열에서 문자 검색(왼쪽→오른쪽)


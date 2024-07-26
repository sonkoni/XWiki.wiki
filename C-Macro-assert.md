> [[assert.h|C-assert.h]]

assert
===================
조건이 거짓(false)일 때 프로그램 중단. 참(true)이면 진행.
```c
#ifdef NDEBUG
#define assert(condition) ((void)0)
#else
#define assert(condition) /*implementation defined*/
#endif

// assert(표현식)
```
NDEBUG 매크로가 정의되어 있으면 assert 는 무시된다.

#### 포인터가 NULL 이면 프로그램 중단하기
```c
#include <stdio.h>
#include <string.h>
#include <assert.h>

void copy(char *dest, char *src) {
    assert(dest != NULL);  // dest 가 NULL 이면 중단
    assert(src != NULL);   // src 가 NULL 이면 중단
    strcpy(dest, src);     // 문자열 복사
}

int main(int argc, char *argv[]) {
    char s1[100];
    char *s2 = "Hello, World!!";
    
    copy(s1, s2);  // 정상동작
    copy(NULL, s2); // 에러
    
    return 0;
}

//Assertion failed: (dest != NULL), function copy, file Untitled2.c, line 6.
```
문자열 검색하기
====================
```c
string.h 에 정의
문자검색 순방향
    char *strchr(대상문자열, 검색할문자);
    // (대소문자구별) 찾은 문자의 포인터 반환. 없으면 NULL 반환
문자검색 역방향
    char *strrchr(대상문자열, 검색할문자);
    // (대소문자구별) 찾은 문자의 포인터 반환. 없으면 NULL 반환
문자열 검색
    char *strstr(대상문자열, 검색할문자열);
    // (대소문자구별) 문자열을 찾았으면, 문자열로 시작하는 문자열의 포인터를 반환. 없으면 NULL 반환
```

## 문자열 내에서 문자 찾기(왼쪽→오른쪽)
```c
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char string[20] = "A Garden Diary";
    
    char *ptr = strchr(string, 'a');  // 문자열을 검색해 처음 만나는 a의 포인터를 반환
    
    while (ptr != NULL) {             // 검색된 게 없을 때까지 반복
        printf("%s\n", ptr);
        ptr = strchr(ptr + 1, 'a');   // (포인터연산) 포인터에 1을 더하여 a 다음부터 검색
    }
    
    return 0;
}
// arden Diary
// ary
```
```
    strchr =====>                            ┌▷ *ptr
                                             ===========
           ┌──┬──┬──╔══╗──┬──┬──┬──┬──┬──┬──╔══╗──┬──┬──┬──┬──┬──┬──┬──┐
string[20] │A │  │G ║a ║r │d │e │n │  │D │i ║a ║r │y │\0│\0│\0│\0│\0│\0│
           └──┴──┴──╚══╝──┴──┴──┴──┴──┴──┴──╚══╝──┴──┴──┴──┴──┴──┴──┴──┘
                     ===================================
                     └▷ *ptr
```

## 문자열 내에서 역순으로 문자 찾기(왼쪽←오른쪽)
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
```
                                                                 <===== strrchr
           ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──╔══╗──┬──┬──┬──┬──┬──┬──┬──┐
string[20] │A │  │G │a │r │d │e │n │  │D │i ║a ║r │y │\0│\0│\0│\0│\0│\0│
           └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──╚══╝──┴──┴──┴──┴──┴──┴──┴──┘
                                             ===========
                                             └▷ *ptr
```

## 문자열 내에서 문자열 검색하기(왼쪽→오른쪽)

```c
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char string[20] = "A Garden Diary";

    char *ptr = strstr(string, "den");
    if (ptr) {
        printf("%s\n", ptr);
    }
    return 0;
}
// den Diary
```
```
     strstr ====>
           ┌──┬──┬──┬──┬──╔══╦══╦══╗──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
string[20] │A │  │G │a │r ║d ║e ║n ║  │D │i │a │r │y │\0│\0│\0│\0│\0│\0│
           └──┴──┴──┴──┴──╚══╩══╩══╝──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
                           =============================
                           └▷ *ptr
```

while 을 통해 계속 검색 가능
```c
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char string[100] = "A Garden Diary. hue sjiden ddjia. Semm isden kkoma.";
    
    char *ptr = strstr(string, "den");
    while (ptr != NULL) {
        printf("%s\n", ptr);
        ptr = strstr(ptr + 1, "den");
    }
    return 0;
}
// den Diary. hue sjiden ddjia. Semm isden kkoma.
// den ddjia. Semm isden kkoma.
// den kkoma.
```

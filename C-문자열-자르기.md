문자열 자르기
====================
```c
char *strtok(대상문자열, 기준문자열);
// str: 대상문자열
// delim : 기준문자열
// (대소문자 구별)왼쪽부터 문자를 검사해서 기준문자(미포함)를 `\0` 으로 대치시키고 반환. 더 검사할 문자가 없으면 없으몀 NULL 반환
```
STRing TOKenize 이다. 문자열에서 처음 만나는 토큰문자를 NUL(`\0`)로 대치시킨 다음 반환하며, 원본을 훼손하며 내부에서 토큰 대치 지점(`\0`)을 static 변수로 저장하고 있다.

```c
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char string[25] = "The Little Prince Guy";
    char *ptr = strtok(string, " ");  // 토큰을 문자열로 입력받기 때문에 ' ' 로 묶으면 안 된다.
    while (ptr != NULL) {
        printf("%s\n", ptr);
        ptr = strtok(NULL, " "); // NULL 을 넣으면 기존에 잘린 문자열만큼 다음 문자로 이동한 뒤 문자열을 자른다.
    }
    return 0;
}
// The
// Little
// Prince
// Guy
```
```
           ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
string[25] │T │h │e │  │L │i │t │t │l │e │  │P │r │i │n │c │e │  │G │u │y │\0│\0│\0│\0│
           └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘

           ┌──┬──┬──╔══╗──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
string[25] │T │h │e ║\0║L │i │t │t │l │e │  │P │r │i │n │c │e │  │G │u │y │\0│\0│\0│\0│
           └──┴──┴──╚══╝──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
            └▷ *ptr

           ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──╔══╗──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
string[25] │T │h │e │\0│L │i │t │t │l │e ║\0║P │r │i │n │c │e │  │G │u │y │\0│\0│\0│\0│
           └──┴──┴──┴──┴──┴──┴──┴──┴──┴──╚══╝──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
                     == └▷ NULL pass *ptr

           ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──╔══╗──┬──┬──┬──┬──┬──┬──┐
string[25] │T │h │e │\0│L │i │t │t │l │e │\0│P │r │i │n │c │e ║\0║G │u │y │\0│\0│\0│\0│
           └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──╚══╝──┴──┴──┴──┴──┴──┴──┘
                                          == └▷ NULL pass *ptr
                                                                           ┌▶ strtok 검사할 문자 없으므로 NULL 반환
           ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬┴─┬──┬──┬──┐
string[25] │T │h │e │\0│L │i │t │t │l │e │\0│P │r │i │n │c │e │\0│G │u │y │\0│\0│\0│\0│
           └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
                                                               == └▷ NULL pass *ptr
```

## 문자열 포인터 자르기
strtok 는 원본을 훼손시키기 때문에 릴터럴 상수 문자열에는 사용할 수 없다. 따라서 문자열을 복사해서 사용하고 버려야 한다.
```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    char *string = "The Little Prince Guy"; // 리터럴 문자열 포인터로 선언. 읽기전용
    
    char *sPtr = malloc(sizeof(char) * 25);
    strcpy(sPtr, string); // string 을 sPtr 에 복사
    
    char *ptr = strtok(sPtr, " ");
    while (ptr != NULL) {
        printf("%s\n", ptr);
        ptr = strtok(NULL, " "); // NULL 을 넣으면 기존에 잘린 문자열만큼 다음 문자로 이동한 뒤 문자열을 자른다.
    }
    
    free(sPtr);
    return 0;
}
// The
// Little
// Prince
// Guy
```

## 토큰열
토큰이 여러개일 때 그냥 나열한다.
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char date[30] = "2022-06-01T15:10:15"; // 표준시
    char *tokens = "-T:"; // 토큰열 `-`, `T`, `:` 를 `\0` 으로 대치할 것이다.
    char *ptr = strtok(date, tokens);
    while (ptr != NULL) {
        printf("%s\n", ptr);
        ptr = strtok(NULL, tokens); // NULL Pass
    }
    
    return 0;
}
// 2022
// 06
// 01
// 15
// 10
// 15
```

## 자른 문자열 보관
포인터배열을 하나 선언해서, `char *` 로 빠지는 strtok 결과를 보관
```c
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char string[25] = "The Little Prince Guy";
    
    char *temp[5] = {0,}; // 크기가 5인 포인터배열(자료형은 char *)
    
    int idx = 0;
    char *ptr = strtok(string, " ");
    while (ptr != NULL) {
        temp[idx] = ptr;
        ptr = strtok(NULL, " ");
        idx++;
    }
    
    for (int i = 0; i < 5; i++) {
        if (temp[i] != NULL) {
            printf("%s\n", temp[i]);
        }
    }
    
    return 0;
}
// The
// Little
// Prince
// Guy
```

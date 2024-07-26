> [[stdlib.h|C-stdlib.h]]

strtol, strtoll
====================
여러 특정 진법 포멧의 문자열을 정수들로 반환
```c
long       strtol(const char *restrict str, char **restrict str_end, int base);
long long  strtoll(const char *restrict str, char **restrict str_end, int base);
// str: 특정 진수포멧 문자열
// str_end: 끝포인터(이중포인터)
// base: 진법(10:10진법, 16:16진법, 8:8진법)
// 특정 진법 포멧의 문자열을 정수로 반환 실패하면 0 반환.
// - 숫자를 변환하다가 알파벳, 영문자, 특수문자 등 문자 만나는 지점에서 중단한다.
// - 처음부터 숫자가 아니면 중단하고 0 반환한다.
// - 중간에 공백을 만나도 종료된다.
// - 처음부터 공백이면 그 공백은 건너뛴다.
```
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *string = "0xaf10";             // 16진법 문자열
    int num = strtol(string, NULL, 16);  // 16진법 문자열을 정수로 변환
    printf("%s, %d", string, num);
    return 0;
}
// 0xaf10, 44816
```
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *string = "0xaf10 42 0x27C 9952"; // 16진법 10진법 16진법 10진법 순서
    int num1, num2, num3, num4;
    char *end; // 이전 숫자의 끝부분을 저장하기 위한 포인터
    
    num1 = strtol(string, &end, 16);
    num2 = strtol(end, &end, 10);

    char **endTwoPtr = &end;
    num3 = strtol(end, endTwoPtr, 16); // 같은 표현

    num4 = strtol(end, NULL, 10);      // 더 변환할 게 없어서 끝포인트를 심을 필요가 없다면 NULL 을 넣어도 된다.
    
    printf("=> %s\n", string);
    printf("=> %d %d %d %d\n", num1, num2, num3, num4);
    printf("=> %d\n", *end);
    
    return 0;
}
// => 0xaf10 42 0x27C 9952
// => 44816 42 636 9952
// => 0
```
```
           ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
*string    │0 │x │a │f │1 │0 │  │4 │2 │  │0 │x │2 │7 │C │  │9 │9 │5 │2 │\0│
           └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
                 ↓
44816 ◀─ strtol(string, &end, 16);
                         └─▶ ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
              ┌───────────── │  │4 │2 │  │0 │x │2 │7 │C │  │9 │9 │5 │2 │\0│
              ▼              └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
42 ◀─ strtol(end, &end, 10);
                    └───────────────▶ ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
               ┌────────────────────  │  │0 │x │2 │7 │C │  │9 │9 │5 │2 │\0│
               ▼                      └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
636 ◀─ strtol(end, &end, 16);
                     └────────────────────────────────▶ ┌──┬──┬──┬──┬──┬──┐
                ┌────────────────────────────────────── │  │9 │9 │5 │2 │\0│
                ▼                                       └──┴──┴──┴──┴──┴──┘
9952 ◀─ strtol(end, &end, 10);
                      │                                                ┌──┐
                      └─────────────────────────────────────────────▶  │\0│
                                                                       └──┘
                   만약 NULL 을 넣으면 &end 에 마지막문자 '\0'을 할당하지 않고 끝낸다.
```

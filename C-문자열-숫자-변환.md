문자열과 숫자를 서로 변환하기
====================
```c
stdlib.h
정수포멧의 문자열을 정수로 변환. 실패하면 0 반환.
    int     atoi(문자열);
실수포멧의 문자열을 실수로 변환. 실패하면 0 반환.
    double  atof(문자열);
여러 실수포멧의 문자열을 실수로 변환. 실패하면 0 반환.
    float       strtof(문자열, 끝포인터);
    double      strtod(문자열, 끝포인터);
    long double strtold(문자열, 끝포인터);
특정 진법 포멧의 문자열을 정수로 반환. 실패하면 0 반환
    long    strtol(문자열, 끝포인터, 진법);
```

## 정수포멧문자열 → 정수
문자열이 정수로 되어 있어야 하며, 알파멧, 영문자, 특수문자 등이 포함되어 있으면 해당 문자부터는 변환되지 않는다. 또한 처음부터 숫자가 아니면 `0`으로 반환된다.
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *str = "283";    // 정수포멧 문자열
    int num = atoi(str);  // 정수로 대치
    printf("%s : %d", str, num);
    return 0;
}
// 283 : 283
```
```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    // 숫자를 변환하다가 문자 만나는 지점에서 중단한다.
    char *str2 = "283hello598";
    int num2 = atoi(str2);
    printf("%s : %d\n", str2, num2);

    // 처음부터 숫자가 아니면 중단하고 0 반환
    char *str3 = "hello283";
    int num3 = atoi(str3);
    printf("%s : %d\n", str3, num3);

    // 중간에 공백을 만나도 종료된다.
    char *str7 = "283 598";
    int num7 = atoi(str7);
    printf("%s : %d\n", str7, num7);

    // 처음부터 공백이면 공백은 건너뛴다.
    char *str8 = "    283";
    int num8 = atoi(str8);
    printf("%s : %d\n", str8, num8);

    return 0;
}
// 283hello598 : 283
// hello283 : 0
// 283 598 : 283
//     283 : 283
```

## 실수포멧문자열 → 실수
문자열이 실수로 되어 있어야 하며, 알파멧, 영문자, 특수문자 등이 포함되어 있으면 해당 문자부터는 변환되지 않는다. 또한 처음부터 숫자가 아니면 `0`으로 반환된다.
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *str = "25.32912849";    // 실수포멧 문자열
    double num = atof(str);       // 실수로 대치
    printf("%s : %.10f", str, num);
    return 0;
}
// 25.32912849 : 25.3291284900
```

## 진수포멧문자열 → 정수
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

여러 개의 문자는 공백으로 구분할 수 있다. 왜냐면 다음 끝포인터에 공백이 잡히는데, strtol 가 돌며 첫 공백은 무시하기 때문이다.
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


## 실수포멧문자열 여러 개 → 실수 여러 개
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    char *string = "3.14 4.25 7.56";
    char *end;
    
    float num1 = strtof(string, &end);
    float num2 = strtof(end, &end);
    float num3 = strtof(end, NULL);
    
    printf("=> %s\n", string);
    printf("=> %f\n", num1);
    printf("=> %f\n", num2);
    printf("=> %f\n", num3);
    
    return 0;
}
// => 3.14 4.25 7.56
// => 3.140000
// => 4.250000
// => 7.560000
```


## 정수를 문자열로 만들기
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char stringInt[10];
    char stringHex[10];
    int num = 283;
    sprintf(stringInt, "%d", num);
    sprintf(stringHex, "0x%x", num);
    printf("=> %s %s\n", stringInt, stringHex);
    return 0;
}
// => 283 0x11b
```

## 실수를 문자열로 만들기
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char stringFloat[10];
    char stringDouble[15];
    char stringLongDouble[20];
    long double num = 3.14159265358979;
    
    sprintf(stringFloat, "%.4Lf", num);
    sprintf(stringDouble, "%.8Lf", num);
    sprintf(stringLongDouble, "%.10Lf", num);
    
    printf("%s\n", stringFloat);
    printf("%s\n", stringDouble);
    printf("%s\n", stringLongDouble);
    
    return 0;
}
// 3.1416
// 3.14159265
// 3.1415926536
```
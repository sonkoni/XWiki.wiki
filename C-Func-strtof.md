> [[stdlib.h|C-stdlib.h]]

strtof, strtod, strtold
====================
여러 실수포멧의 문자열을 실수로 변환.
```c
float        strtof(const char *restrict str, char **restrict str_end);
double       strtod(const char *restrict str, char **restrict str_end);
long double  strtold(const char *restrict str, char **restrict str_end);
// str: 실수포멧 문자열
// str_end: 끝포인터(이중포인터)
// 여러 실수포멧의 문자열을 실수로 변환. 실패하면 0 반환.
// - 숫자를 변환하다가 알파벳, 영문자, 특수문자 등 문자 만나는 지점에서 중단한다.
// - 처음부터 숫자가 아니면 중단하고 0 반환한다.
// - 중간에 공백을 만나도 종료된다.
// - 처음부터 공백이면 그 공백은 건너뛴다.
// - 끝포인터란 이전 숫자의 끝부분을 저장하기 위한 포인터이다. 
//   더 변환할 게 없어서 끝포인트를 심을 필요가 없다면 NULL 을 넣어도 된다.
```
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
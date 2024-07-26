> [[stdlib.h|C-stdlib.h]]

atof
====================
문자를 실수로 변환. (Ascii TO Float)
```c
double atof(const char *str);
// str: 실수포멧 문자열
// 실수포멧의 문자열을 실수로 변환하여 반환. 실패하면 0 반환.
// - 숫자를 변환하다가 알파벳, 영문자, 특수문자 등 문자 만나는 지점에서 중단한다.
// - 처음부터 숫자가 아니면 중단하고 0 반환한다.
// - 중간에 공백을 만나도 종료된다.
// - 처음부터 공백이면 그 공백은 건너뛴다.
```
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
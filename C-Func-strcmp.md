> [[string.h|C-string.h]]

strcmp
====================
두 문자열을 비교한다.
```c
int strcmp(const char *lhs, const char *rhs);
// lhs: rhs: 문자열
// 문자열이 같은지 비교하여 결과를 정수로 반환
      lhs               rhs
  ┌──┬──┬──┬──┐    ┌──┬──┬──┬──┐
  │a │a │b │\0│ <  │a │a │c │\0│ ▶  -  (음수)  아스키 기준 rhs이 클 때
  └──┴──┴──┴──┘    └──┴──┴──┴──┘
  ┌──┬──┬──┬──┐    ┌──┬──┬──┬──┐
  │a │a │a │\0│ == │a │a │a │\0│ ▶  0  (영)  아스키 기준 두 문자열이 같을 때
  └──┴──┴──┴──┘    └──┴──┴──┴──┘
  ┌──┬──┬──┬──┐    ┌──┬──┬──┬──┐
  │a │a │b │\0│ >  │a │a │a │\0│ ▶  +  (양수) 아스키 기준 lhs이 클 때
  └──┴──┴──┴──┘    └──┴──┴──┴──┘
```
strcmp 의 반환값은 C표준 정의대로 `-/0/+` 여부만 판단해야 한다. **반환값을 사용하지 마라.** 반환값이 시스템마다 차이가 있다.

```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char s0[3];
    s0[0] = 'A';
    s0[1] = 'A';
    s0[2] = '\0';
    
    char *s1 = "AA";
    char s2[] = "AB";
    char s3[3] = "AC";
    char s4[3] = "K";
    
    printf("%s <  %s : %d\n", s1, s2, strcmp(s1, s2));  // AA <  AB : -1  음수 반환
    printf("%s == %s : %d\n", s0, s1, strcmp(s0, s1));  // AA == AA : 0   제로 반환
    printf("%s >  %s : %d\n", s3, s0, strcmp(s3, s0));  // AC >  AA : 2   양수 반환
    
    // 왼쪽에서 오른 쪽으로 순차적으로 비교하면서 대소비교 한다.
    // 0이면 다음 수를 비교하교 0이 아니면 반환하는 구조이다.
    printf("%s <  %s  : %d\n", s3, s4, strcmp(s3, s4));  // AC <  K  : -10  음수 반환
    //                                                      └─────┘
    //                                                   A(65) - K(75)
    return 0;
}
```
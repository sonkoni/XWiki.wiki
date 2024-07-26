switch 분기와 break 트릭
====================
switch 구문은 정수타입(char, short, int, long) 변수를 분기한다.

스위치 구문은 내부 캐쉬를 통해 해당 `case` 로 바로 점프하기 때문에 경우가 많은 경우 매우 빠르다. 보통 조건이 10개 이상이면 if 문 대신 사용하지만, 코드의 가독성을 위해 사용하기도 한다. 다만 검사 요건이 `정수 계열만 가능`하다는 점, `default` 를 반드시 써야 한다는 점, `break` 때문에 실수를 하는 경우도 있다는 점이 단점이다.

switch 에서 case 는 1023개로 정의되어 있지만, 보통 메모리 용량이 꽉 찰 때까지 사용할 수 있다.

break 사용 유무 혹은 지역변수 사용 유무에 따라 다음 경우로 사용한다.
```
- 정수 계열 스위칭만 가능
- default 를 반드시 써야 함
- break 가 없으면 하위 case 로 흐름
- case 내에서 지역변수를 사용하려면 {} 로 묶어야 함

switch (정수형변수) {        switch (정수형변수) {        switch (정수형변수) {
  case 정수경우1:              case 정수경우1:             case 정수경우1: {
    코드                      case 정수경우2:               지역변수 + 코드
    break;                     코드                       break;}
  case 정수경우2:                break;                  case 정수경유2: {
    코드                      case 정수경우1:               지역변수 + 코드
    break;                   case 정수경우1:               break;}
  default:                     코드                     default: {
    코드                        break;                    지역변수 + 코드
    break;                   default:                    break;}
}                              코드                   }
                               break;
                          }
```

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    char c1;
    printf("영문자 입력해: ");
    scanf("%c", &c1);
    
    switch (c1) {
        case 'a':
            printf("하하하\n");
            break;
        case 'b':
            printf("호호호\n");
            break;
        default:
            printf("a도 아니도 b도 아닌 문자네\n");
            break;
    }
    
    return 0;
}
```
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    char c1;
    printf("영문자 입력해: ");
    scanf("%c", &c1);
    
    switch (c1) {
        case 'a':
        case 'b': {
            int j = c1 - 32;
            printf("a 혹은 b 이다. 대문자로: %c\n", j);
            break;}
        case 'c':
        case 'd': {
            int k = c1 - 64;
            printf("a 혹은 b 이다. 특수문자로: %c\n", k);
            break;}
        default:
            printf("a도 아니도 b도 아닌 문자네\n");
            break;
    }
    
    return 0;
}
```
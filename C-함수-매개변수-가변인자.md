함수에서 가변인자 사용
====================
함수에서 가변인자를 정의할 때는 고정 매개변수가 한 개 이상 있어야 하며, 고정 매개변수 뒤에 ... 을 붙여 매개변수의 갯수가 정해지지 않았다는 것을 표시해 준다. ... 뒤에는 다른 매개변수는 올 수 없다.
```
#include <stdarg.h>
    va_list     : 가변인자 목록. 가변인자의 메모리 주소를 저장하는 포인터
                  여기에서 int형과 char형, double형과 float형을 같은 메모리 크기로 읽어오게 된다.
                  이 부분은 va_arg 매크로의 size 계산법에 의해 동작하며, 효율을 위해 4바이트 단위의 메모리 사용하는 것으로 보인다.
    va_start    : 가변인자를 가져올 수 있도록 포인터를 설정
    va_arg      : 가변인자 포인터에서 특정 자료형 크기만큼 값을 가져옴.
                  위의 va_list 에서 size 계산에 의해 영향을 받는다.
                  예) char, bool, short, int 형일 때  va_arg(ap, int);
                     float 형일 때 va_arg(ap, double);
    va_end      : 가변인자 처리가 끝났을 때 포인터를 NUL 로 초기화함.

자료형 약칭 (정해진 건 아니지만, 보통 printf 서식자에서 가져와서 아래처럼 쓴다)
    int    : i
    double : d
    char   : c
    char * : s

가변인자 다중 자료형 선언
    반환형 함수이름(char *타입변수명, ...);
```
```c
#include <stdio.h>
#include <stdarg.h>

void printNumbers(int args, ...) {
    va_list ap; // 가변 인자 목록 포인터. argument pointer
    va_start(ap, args);
    for (int i = 0; i < args; i++) {
        int num = va_arg(ap, int);  //  포인터 연산을 해서 값을 반환하고 위치를 기억한다
        printf("%d ", num);
    }
    va_end(ap);
    printf("\n");
}

int main(int argc, char *argv[]) {
    printNumbers(1, 1);
    printNumbers(2, 1, 2);
    printNumbers(3, 1, 2, 3);
    printNumbers(4, 1, 2, 3, 4);
    return 0;
}
// 1
// 1 2
// 1 2 3
// 1 2 3 4
```

## 자료형이 다른 가변인자
```c
#include <stdio.h>
#include <stdarg.h>

void printNumbers(char *types, ...) {
    va_list ap; // 가변 인자 목록 포인터. argument pointer
    int i = 0;
    va_start(ap, types);
    while (types[i] != '\0') {  // 문자열 배열로 들어오기 때문에 `\0`으로 끝을 확인할 수 있음.
        switch (types[i]) {
            case 'i': printf("int(%d)  ", va_arg(ap, int));         break;
            case 'd': printf("double(%f)  ", va_arg(ap, double));   break;
            case 'c': printf("char(%c)  ", va_arg(ap, int));        break; // 자료형이 char이지만 int 크기로 가져온다.
            case 's': printf("char *(%s)  ", va_arg(ap, char *));   break;
            default:break;
        }
        i++;
    }
    va_end(ap);
    printf("\n");
}

int main(int argc, char *argv[]) {
    printNumbers("i", 1);
    printNumbers("ci", 'a', 10);
    printNumbers("dci", 1.2345678, 'a', 10);
    printNumbers("sdci", "Hello, World!", 1.2345678, 'a', 10);
    return 0;
}
// int(1)
// char(a)  int(10)
// double(1.234568)  char(a)  int(10)
// char *(Hello, World!)  double(1.234568)  char(a)  int(10)
```

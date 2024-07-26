매개변수의 가변인자 지원
```c
== Type ==
      va_list  ~ 가변인자 목록타입. 이 타입으로 만든 변수에 가변인자의 메모리 주소를 저장한다.
                 여기에서 int형과 char형, double형과 float형을 같은 메모리 크기로 읽어오게 된다.
                 이 부분은 va_arg 매크로의 size 계산법에 의해 동작하며, 효율을 위해 4바이트 단위의 메모리 사용하는 것으로 보인다.

== Macro ==
void  va_start(va_list ap, args); ~ 변수 ap의 목록을 받아와서 args 변수로 넘기기를 시작한다.
T     va_arg(va_list ap, T);      ~ 위의 args 변수에서 T 타입으로 포인터 연산을 해서 다시 위치를 기억시키고 해당 주소를 반환한다.
void  va_copy(va_list dest, va_list src); ~ dest 로 src 를 복사한다.
void  va_end(va_list ap);         ~ 가변인자 ap 를 끝낸다.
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
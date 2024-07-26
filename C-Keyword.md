```
auto        float       signed      _Alignas      : alignas(stdalign.h)
break       for         sizeof      _Alignof      : alignof(stdalign.h)
case        goto        static      _Atomic       : atomic_*(stdatomic.h)
char        if          struct      _Bool         : bool(stdbool.h)
const       inline      switch      _Complex      : complex(complex.h)
continue    int         typedef     _Generic
default     long        union       _Imaginary    : imaginary(complex.h)
do          register    unsigned    _Noreturn     : noreturn(stdnoreturn.h)
double      restrict    void        _Static_assert: static_assert(assert.h)
else        return      volatile    _Thread_local : thread_local(threads.h)
enum        short       while
extern
```

## sizeof: 자료형의 크기 계산
```
sizeof 표현식  sizeof(자료형)  sizeof(표현식)
```
전용타입 `size_t`를 사용하며, printf 에서 `%zu` 로 받는다.

```c
int num1 = 0;

// sizeof 표현식 : 괄호 없이 쓴다.
size_t size = sizeof num1;
printf("num1의 크기: %zu\n", size);

// sizeof(자료형)
size_t size = sizeof(num1);
printf("num1의 크기: %zu\n", size);

// sizeof(표현식)
size_t size = sizeof(int);
printf("num1의 크기: %zu\n", size);
```

## volatile 변수
변수를 사용할 때 항상 메모리에 접근하게 만든다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int i = 0;          ──────────┐ 컴파일러 최적화를 거치면서 이 부분이 통으로 날아가고
    while (i < 10) {              │ i = 10; 이 바로 할당된다. 
        i++;                      │ 따라서 volatile int i = 0; 이렇게 선언하면
    }                   ──────────┘ 이 부분의 최적화 안 하게 된다. 코드 그대로 남는다.
    printf("n: %d\n", i);
    return 0;
}
```

## restrict 포인터
restrict 포인터는 각 포인터가 서로 다른 메모리 공간을 가리키고 있고, 다른 곳에서 접근하지 않으니 컴파일러가 최적화를 하라는 뜻이다. 
> 따라서 포인터가 가리키는 메모리 공간을 프로그래머가 직접 확인한 뒤 다른 공간을 가리킬 때에만 restrict 을 사용해야 한다. \
> 만약 같은 메모리 공간을 가리키는 포인터에 restrict 을 붙여서 최적화 하게 되면 잘못된 결과가 나오게 나올 수 있다.
```c
void increase(int *a, int *b, int *x) {
    *a += *x;        // 메모리 주소 a, b, x 가 같은 공간일 수도 있으므로 컴파일러는 매번 메모리에 접근하여 값을 가져오게 된다.
    *b += *x;        // 왜냐면 같은 메모리 공간일 경우 이전 명령어 처리 결과 후에 값을 가져와야 하기 때문.
}

void increase(int *restrict a, int *restrict b, int *restrict x) {
    *a += *x;        // 메모리 주소 a, b, x 가 서로 다른 공간임을 알려준다.
    *b += *x;        // 이제 *x 로 값을 한 번 가져와서 *a와 *b 에 할당하게 된다.
}
```

## 조심해야 할 시쿼스포인트
C언어에서는 모든 식의 평가가 완료되는 지점을 `시퀀스 포인트`라고 한다. 대표적인 것이 구문 뒤에 붙는 `;` 가 바로 그 지점이다.
> 모든 시퀀스 포인트 사이에서 식의 값을 한 번만 수정될 수 있다. 두 번 수정되면 잘못된 코드이다.
```c
int i = 0;
i = i++;     /** WRONG **/
```
`i = i++;`는 잘못된 코드이다.
1. `i = i`로 재할당된다.
2. `i++`로 값이 증가한다.
한 번의 시퀀스 코드에서 변수 값이 두 번 수정된 것이다. 컴파일러는 정의되지 않은 행동(Undefined behavior) 경고를 한다.
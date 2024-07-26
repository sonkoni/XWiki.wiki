> Operator | [[Precedence|C-Operator-Precedence]] | [[sizeof|C-Operator-sizeof]] | [[Bitwise|C-Operator-Bitwise]]

C 연산자
====================
## Arithmetic
```
+a          단항 덧셈(양의 부호)
-a          단항 뺄셈(음의 부호)
a + b       덧셈
a - b       뺄셈
a * b       곱셈
a / b       나눗셈
a % b       나머지
~a          비트 NOT
a & b       비트 AND
a | b       비트 OR
a ^ b       비트 XOR
a << b      비트 왼쪽 쉬프트
a >> b      비트 오른쪽 쉬프트
```

## Assignment
할당값을 반환한다.
```
a = b       할당
a += b      a = a + b
a -= b      a = a - b
a *= b      a = a * b
a /= b      a = a / b
a %= b      a = a % b
a &= b      비트연산 a = a & b
a |= b      비트연산 a = a | b
a ^= b      비트연산 a = a ^ b
a <<= b     비트연산 a << b
a >>= b     비트연산 a >> b
```

## Logical
선행이 참이어야 후행도 평가된다.
```
!a          논리 NOT
a && b      논리 AND
a || b      논리 OR
```

## Comparison
불린을 반환한다.
```
a == b      같음
a != b      다름
a < b       a 가 작음
a > b       a 가 큼
a <= b      a 가 b 보다 작거나 같음
a >= b      a 가 b 보다 크가너 같음
```

## Member access
```
a[b]        배열 서브스크립트
*a          포인터 역참조
&a          주소
a.b         구조체/공용체 멤버접근
a->b        포인터로 구조체/공용체 멤버접근
```

## Increment/decrement
```
a++     postfix 구문을 벗어나면, a에 1이 증가한다.
a--     postfix 구문을 벗어나면, a에 1이 감소한다.
++a     prefix  a에 1을 증가시킨 뒤, 구문을 벗어난다.
++b     prefix  a에 1을 감소시킨 뒤, 구문을 벗어난다.
```

## Other
```
func(...)       펑션콜
a, b            컴마 연산
(type)a         타입 캐스트
a ? b : c       삼항연산자
sizeof a        자료형의 크기
_Alignof(type)  타입의 정렬 크기
```

## 주의
### 할당 연산자는 할당값을 반환한다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int a = 10;
    printf("=> %d\n", a += 10);
//              ▲     -------
//              └───────┘ 20
    return 0;
}
// => 20
```

### 논리 연산자는 선행이 참이어야 후행도 평가된다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int a = 0; int b = 1;
//      ┌▶ a가 거짓이므로 b는 평가하지도 않는다.
    if (a && b) {    
        printf("Both True\n");
    }
    return 0;
}
// => 20
```

### 비교 연산자는 불린을 반환한다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int a = 5; int b = 4;
    printf("result: %d, %d", (a == b), (a - 1 == b));
//                           --------   ----------
//                           0 ◀┘       1 ◀┘
    return 0;
}
```
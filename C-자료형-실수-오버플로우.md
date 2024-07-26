실수의 오버플로우 언더플로우
==============================

* C 에서는 실수 언더플로우를 0 또는 쓰레기 값으로 처리한다.
* 실수 오버플로어는 무한대로 빠진다. 정수의 오버플로우 순환과 다르다.

```
[-inf]........[0]........[inf]
      underflow <-      -> overflow
```

```c
#include <stdio.h>
#include <float.h>  /* 실수형 최대최소값 정의 */

int main(int argc, char *argv[]) {
    float num1 = FLT_MIN;
    float num2 = FLT_MAX;

    // 아래 경우 아주 작은 값이 되면서 언더플로우가 발생함
    num1 = num1 / 10000000000.f;  // -> 0.000000e+00

    // 자료형보다 더 큰 수가 되면서 오버플로우 발생
    num2 = num2 * 1000.f;         // -> inf: 무한대로 빠진다.

    printf("%e, %e\n", num1, num2);
    return 0;
}

//
// 0.000000e+00, inf
//
```
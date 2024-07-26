## 비교연산자
```
비교연산자 : 연산 결과로 Bool -> true(1)/false(0) 를 반환한다.
  ==  같음
  !=  다름
  <   작음
  <=  작거나 같음
  >   큼
  >=  크거나 같음
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    printf("== %d\n", (1 == 1));   // == 1
    printf("== %d\n", (1 == 5));   // == 0
    printf("== %d\n", (1 < 5));   // < 0
    printf("== %d\n", (8 < 5));   // < 0

    int num = 5;
    int result = (num == 6);
    printf("=> %d\n", result); // ==> 0

    // 제어문에서 참거짓 판별에 쓰인다.
    if (num < 10) {
        printf("10보다 작은 값: %d\n", num);
    }
    // 10보다 작은 값: 5

    return 0;
}
```

## 논리연산자
```
논리연산자: 연산 결과로 Bool -> true(1)/false(0) 를 반환한다.
   !   논리 NOT : 아니다
   &&  논리 AND : 둘다 참이면 참. (주의)왼쪽이 참이어야 오른쪽도 평가한다.
   ||  논리 OR  : 둘 중 하나만 참이어도 참. (주의)왼쪽이 참이면 오른쪽은 평가하지 않는다.
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    printf("AND %d\n", (1 && 1));   // AND 1
    printf("AND %d\n", (1 && 0));   // AND 0
    printf("AND %d\n", (0 && 1));   // AND 0
    printf("AND %d\n", (0 && 0));   // AND 0
    printf("AND %d\n", (2 && 3));   // AND 1
    printf("AND %d\n", (2 && 0));   // AND 0

    printf("OR %d\n", (1 || 1));    // OR 1
    printf("OR %d\n", (1 || 0));    // OR 1
    printf("OR %d\n", (0 || 1));    // OR 1
    printf("OR %d\n", (0 || 0));    // OR 0
    printf("OR %d\n", (2 || 3));    // OR 1
    printf("OR %d\n", (3 || 0));    // OR 1

    int a = 7;
    printf("NOT a: %d\n", !a);   // NOT a: 0
    int b = 0;
    printf("NOT b: %d\n", !b);   // NOT b: 1

    return 0;
}

```

### 논리연산자의 단락평가의 특성을 이용한 에러 방지
다음 예제처럼 0으로 나누면 에러가 발생하기 때문에 && 를 이용하여 단락평가를 이용해 a가 0일 경우 `(a / b) < 20` 가 실행되지 않게 한다.
```c
    int a = 0;
    int b = 10;

    if ((a != 0) && (a / b) < 20) {
     // -------- 이 부분이 거짓이면 && 오른쪽은 평가하지 않음
        printf("True\n");
    } else {
        printf("False\n");
    }
//
// False
```
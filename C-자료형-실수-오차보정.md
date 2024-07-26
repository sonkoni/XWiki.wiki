실수형 오차보정
==============================
어떤 실수를 가장 가까운 부동소수점 실수로 반올림하였을 때 상대 오차는 항상 머신 엡실론보다 작거나 같다면, 두 실수는 같은 값이라 판단할 수 있다.
```c
#include <stdio.h>
#include <float.h> /* FLT_EPSILON */
#include <math.h> /* fabsf */

int main(int argc, char *argv[]) {
    float num1 = 0.0f;
    float num2 = 0.1f;
    
    // 0.1 을 10번 더함
    for (int i = 0; i < 10; i++) {
        num1 += num2;
    }
    
    // num1 은 1.0000001192092
    if (fabsf(num1 - 1.0f) <= FLT_EPSILON) {
        printf("true\n");
    } else {
        printf("false\n");
    }
    
    return 0;
}
// true
```
연산한 값과 비교할 값의 차이를 구한 뒤 FLT_EPSILON 보다 작거나 같은지 판단하면 된다.
## 자료형 확장 축소

서로 다른 자료형끼리 연산하면 더 큰 자료형으로 바뀐다.

* 컴파일러는 암시적 형변환을 한다(implicit type conversion)
* 형 확장: 연산 결과값이 보존된다.(type promotion)
* 형 축소: 연산 결과값이 보존되지 못한다.(type demotion) - 매우 조심해야 한다. 애매하면 캐스팅을 해서 연산하라.

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    // 자료형 확장(type promotion)
    // 무조건 두 연산 수 중 큰 쪽으로 확장됨
    printf("I + F   : %f\n", 2 + 1.4f);    // 정수 + 실수 = 실수.
    printf("I - F   : %f\n", 2 - 1.4f);    // 정수 - 실수 = 실수
    printf("I * F   : %f\n", 2 * 1.4f);    // 정수 * 실수 = 실수
    printf("I / F   : %f\n", 2 / 1.4f);    // 정수 / 실수 = 실수

    // 자료형 축소(type demotion)
    // 두 연산 수의 자료형이 같아면 결과 자료형은 동일하다.
    // 이런 이유로, 정수 연산 결과가 실수가 될 경우 demotion 으로 인해 값 손실이 발생함.
    // 캐스팅을 해야 한다.
    printf("I / I   : %d\n", 11 / 5);        // 정수 * 정수 = 정수. (주의)소수 0.2는 버려진다.
    printf("I / I   : %f\n", (float)11 / 5); // 캐스팅하면 결과 자료형이 실수로 프로모션 되면서 값이 보존된다.

    return 0;
}

// I + F   : 3.400000
// I - F   : 0.600000
// I * F   : 2.800000
// I / F   : 1.428571
// I / I   : 2
// I / I   : 2.200000
```

## 캐스팅
자료형을 지정하여 변환하는 것을 명시적 자료형 변환(explicit type conversion, type casting)이라고 한다. 변수나 값 앞에 변환할 자료형을 붙인 뒤 `( )`로 묶어주면 된다.
캐스팅은 해당 자료형으로 변하는 것이 아니라, 해당 자료형으로 해석하겠다는 뜻이다. 따라서 할당되는 값은 해당 자료형으로 할당되나 원본에는 손상이 없다.

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    int num = 5;
    printf("%f\n", (float)num); // int num을 float 으로 변환하여 해석

    float rs = (float)num / 2;  // int num을 float 으로 변환하여 해서
    printf("%f\n", rs);         // 2.5
    return 0;
}

// 5.000000
// 2.500000
```

```c
float fnum = 4.5f;
int inum = (int)fnum;  // 0.5가 손실되어 정수로 할당된다.
printf("fnum: %f\n", fnum);
printf("imun: %f\n", (float)inum); // 다시 float 으로 캐스팅해서 살펴봐라. 원본손실이 일어남
//
//fnum: 4.500000
//imun: 4.000000
```
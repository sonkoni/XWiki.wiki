실수의 최대최소값
==============================

> [[float.h|C-float.h]] - 실수형 자료형의 최대최소값 정의 헤더
```
type               min          max
---------------------------------------------
float              FLT_MIN      FLT_MAX
double             DBL_MIN      DBL_MAX
long double        LDBL_MIN     LDBL_MAX
---------------------------------------------
```
```c
// stdio.h, float.h

float num1 = FLT_MIN;
float num2 = FLT_MAX;
double num3 = DBL_MIN;
double num4 = DBL_MAX;
long double num5 = LDBL_MIN;
long double num6 = LDBL_MAX;

printf("%.40f\n", num1);
printf("%.2f\n", num2);
printf("%e %e\n", num3, num4);
printf("%Le %Le\n", num5, num6);

//
// 0.0000000000000000000000000000000000000118
// 340282346638528859811704183484516925440.00
// 2.225074e-308 1.797693e+308
// 3.362103e-4932 1.189731e+4932
```

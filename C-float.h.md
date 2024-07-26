부동소수 관련 매크로 상수를 정의한 헤더

## Macro
* **`FLT_RADIX`**        ~ 실수 기수. 2 로 정의되어 있다. 로그에 사용.
* **`DECIMAL_DIG`**      ~
* **`FLT_DECIMAL_DIG`**  ~
* **`DBL_DECIMAL_DIG`**  ~
* **`LDBL_DECIMAL_DIG`** ~
* **`FLT_MIN`**          ~ 실수 최소값(float)
* **`DBL_MIN`**          ~ 실수 최소값(double)
* **`LDBL_MIN`**         ~ 실수 최소값(long double)
* **`FLT_TRUE_MIN`**     ~ 실수 최소값(float). `FLT_MIN`에 비해 쓰레기 수 부분이 더 작다.
* **`DBL_TRUE_MIN`**     ~ 실수 최소값(double). `DBL_MIN`에 비해 쓰레기 수 부분이 더 작다.
* **`LDBL_TRUE_MIN`**    ~ 실수 최소값(long double). `LDBL_MIN`에 비해 쓰레기 수 부분이 더 작다.
* **`FLT_MAX`**          ~ 실수 최대값(float)
* **`DBL_MAX`**          ~ 실수 최대값(double)
* **`LDBL_MAX`**         ~ 실수 최대값(long double)
* **`FLT_EPSILON`**      ~ 실수 입실론(float)
* **`DBL_EPSILON`**      ~ 실수 입실론(double)
* **`LDBL_EPSILON`**     ~ 실수 입실론(long double)
* **`FLT_DIG`**          ~ 실수 정밀도(float)
* **`DBL_DIG`**          ~ 실수 정밀도(double)
* **`LDBL_DIG`**         ~ 실수 정밀도(long double)
* **`FLT_MANT_DIG`**     ~
* **`DBL_MANT_DIG`**     ~
* **`LDBL_MANT_DIG`**    ~
* **`FLT_MIN_EXP`**      ~
* **`DBL_MIN_EXP`**      ~
* **`LDBL_MIN_EXP`**     ~
* **`FLT_MIN_10_EXP`**   ~
* **`DBL_MIN_10_EXP`**   ~
* **`LDBL_MIN_10_EXP`**  ~
* **`FLT_MAX_EXP`**      ~
* **`DBL_MAX_EXP`**      ~
* **`LDBL_MAX_EXP`**     ~
* **`FLT_MAX_10_EXP`**   ~
* **`DBL_MAX_10_EXP`**   ~
* **`LDBL_MAX_10_EXP`**  ~
* **`FLT_ROUNDS`**       ~
* **`FLT_EVAL_METHOD`**  ~
* **`FLT_HAS_SUBNORM`**  ~
* **`DBL_HAS_SUBNORM`**  ~
* **`LDBL_HAS_SUBNORM`** ~

```
== 참고: flat 표현 ~ 4바이트(32비트) ==
  ┌ sign. 1비트. 부호
  ▣ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ . ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩ ▩
 31              23  22                                           0
    └─────┬───────┘   └──────────────────────┬────────────────────┘
    지수. 8비트. 정수부분                가수. 23비트. 소수부분
```

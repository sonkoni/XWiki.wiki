일반적인 수학함수를 정의한 헤더

## Func
#### 기본 함수
*  **[[fabs, fabsf, fabsl|C-Func-fabs]]**      ~ 실수 절대값(|x|)
*  **[[fmod, fmodf, fmodl|C-Func-fmod]]**      ~ 실수 나머지
*  **[[remainder, remainderf, remainderl|C-Func-remainder]]**
*  **[[remquo, remquof, remquol|C-Func-remquo]]**
*  **[[fma, fmaf, fmal|C-Func-fma]]**
*  **[[fmax, fmaxf, fmaxl|C-Func-fmax]]**
*  **[[fmin, fminf, fminl|C-Func-fmin]]**
*  **[[fdim, fdimf, fdiml|C-Func-fdim]]**
*  **[[nan, nanf, nanl|C-Func-nan]]**
#### 지수 함수
*  **[[exp, expf, expl|C-Func-exp]]**               ~ (eⁿ)
*  **[[exp2, exp2f, exp2l|C-Func-exp2]]**           ~ (2ⁿ)
*  **[[expm1, expm1f, expm1l|C-Func-expm1]]**       ~ (eⁿ ~ 1)
*  **[[log, logf, logl|C-Func-log]]**               ~ 자연로그 (ln(x) == logₑX)
*  **[[log10, log10f, log10l|C-Func-log10]]**       ~ 상용로그 (log₁₀X)
*  **[[log2, log2f, log2l|C-Func-log2]]**           ~ 이진로그 (log₂X)
*  **[[log1p, log1pf, log1pl|C-Func-log1p]]**       ~ (ln(1 + x) == logₑ(1 + x)
#### 제곱 함수
*  **[[pow, powf, powl|C-Func-pow]]**               ~ 실수 거듭제곱(xⁿ)
*  **[[sqrt, sqrtf, sqrtl|C-Func-sqrt]]**           ~ 실수 루트(√x)
*  **[[cbrt, cbrtf, cbrtl|C-Func-cbrt]]**           ~ 실수 큐브루트(∛(x))
*  **[[hypot, hypotf, hypotl|C-Func-hypot]]**       ~ 삼각형 빗변 계산(√(x² + y²))
#### 삼각 함수
*  **[[sin, sinf, sinl|C-Func-sin]]**
*  **[[cos, cosf, cosl|C-Func-cos]]**
*  **[[tan, tanf, tanl|C-Func-tan]]**
*  **[[asin, asinf, asinl|C-Func-asin]]**
*  **[[acos, acosf, acosl|C-Func-acos]]**
*  **[[atan, atanf, atanl|C-Func-atan]]**
*  **[[atan2, atan2f, atan2l|C-Func-atan2]]**
#### 쌍곡선 함수
*  **[[sinh, sinhf, sinhl|C-Func-sinh]]**
*  **[[cosh, coshf, coshl|C-Func-cosh]]**
*  **[[tanh, tanhf, tanhl|C-Func-tanh]]**
*  **[[asinh, asinhf, asinhl|C-Func-asinh]]**
*  **[[acosh, acoshf, acoshl|C-Func-acosh]]**
*  **[[atanh, atanhf, atanhl|C-Func-atanh]]**
#### 에러 및 감마 함수
*  **[[erf, erff, erfl|C-Func-erf]]**
*  **[[erfc, erfcf, erfcl|C-Func-erfc]]**
*  **[[tgamma, tgammaf, tgammal|C-Func-tgamma]]**
*  **[[lgamma, lgammaf, lgammal|C-Func-lgamma]]**
#### 정수근접 부동소수 연산 함수
*  **[[ceil, ceilf, ceill|C-Func-ceil]]**
*  **[[floor, floorf, floorl|C-Func-floor]]**
*  **[[trunc, truncf, truncl|C-Func-trunc]]**
*  **[[round, roundf, roundl,|C-Func-round]]<br>
     [[lround, lroundf, lroundl,|C-Func-round]]<br>
     [[llround, llroundf, llroundl|C-Func-round]]**            ~ 
*  **[[nearbyint, nearbyintf, nearbyintl|C-Func-nearbyint]]**  ~
*  **[[rint, rintf, rintl,|C-Func-rint]]<br>
     [[lrint, lrintf, lrintl,|C-Func-rint]]<br>
     [[llrint, llrintf, llrintl|C-Func-rint]]**
#### 부동소수 취급 함수
*  **[[frexp, frexpf, frexpl|C-Func-frexp]]**
*  **[[ldexp, ldexpf, ldexpl|C-Func-ldexp]]**
*  **[[modf, modff, modfl|C-Func-modf]]**
*  **[[scalbn, scalbnf, scalbnl,|C-Func-scalbn]]<br>
     [[scalbln, scalblnf, scalblnl|C-Func-scalbn]]**
*  **[[ilogb, ilogbf, ilogbl|C-Func-ilogb]]**
*  **[[logb, logbf, logbl|C-Func-logb]]**
*  **[[nextafter, nextafterf, nextafterl,|C-Func-nextafter]]<br>
     [[nexttoward, nexttowardf, nexttowardl|C-Func-nextafter]]** ~
*  **[[copysign, copysignf, copysignl|C-Func-copysign]]**        ~
#### 비교 매크로 함수
*  **[[fpclassify|C-Macro-fpclassify]]**
*  **[[isfinite|C-Macro-isfinite]]**
*  **[[isinf|C-Macro-isinf]]**      ~ 실수 무한대 검사
*  **[[isnan|C-Macro-isnan]]**      ~ 실수 NaN 검사
*  **[[isnormal|C-Macro-isnormal]]**
*  **[[signbit|C-Macro-signbit]]**
*  **[[isgreater|C-Macro-isgreater]]**
*  **[[isgreaterequal|C-Macro-isgreaterequal]]**
*  **[[isless|C-Macro-isless]]**
*  **[[islessequal|C-Macro-islessequal]]**
*  **[[islessgreater|C-Macro-islessgreater]]**
*  **[[isunordered|C-Macro-isunordered]]**

## Type
*  **[[div_t|C-Type-div-t]]<br> 
     [[ldiv_t|C-Type-div-t]]<br> 
     [[lldiv_t|C-Type-div-t]]<br> 
     [[imaxdiv_t|C-Type-div-t]]**         ~ (struct)
*  **[[float_t|C-Type-float-double-t]]<br>
     [[double_t|C-Type-float-double-t]]**     ~ (struct)

## Macro constant
*  **[[HUGE_VALF|C-Macro-HUGE-VAL]]<br>
     [[HUGE_VAL|C-Macro-HUGE-VAL]]<br>
     [[HUGE_VALL|C-Macro-HUGE-VAL]]**          ~
*  **[[INFINITY|C-Macro-INFINITY]]**           ~ 실수 inf 상수값. float 이다.
*  **[[NAN|C-Macro-NAN]]**                     ~ 실수 NaN 상수값. float 이다.
*  **[[FP_FAST_FMAF|C-Macro-FP-FAST-FMA]]<br>
     [[FP_FAST_FMA|C-Macro-FP-FAST-FMA]]<br>
     [[FP_FAST_FMAL|C-Macro-FP-FAST-FMA]]**    ~
*  **[[FP_ILOGB0|C-Macro-FP-ILOGB0]]<br>
     [[FP_ILOGBNAN|C-Macro-FP-ILOGB0]]**       ~
*  **[[MATH_ERRNO|C-Macro-MATH-ERRNO]]<br>
     [[MATH_ERREXCEPT|C-Macro-MATH-ERRNO]]**   ~
*  **[[FP_NORMAL|C-Macro-FP-NORMAL]]<br>
     [[FP_SUBNORMAL|C-Macro-FP-NORMAL]]<br>
     [[FP_ZERO|C-Macro-FP-NORMAL]]<br>
     [[FP_INFINITE|C-Macro-FP-NORMAL]]<br>
     [[FP_NAN|C-Macro-FP-NORMAL]]**            ~

## GCC
gcc 에서 컴파일 할 때 math.h 관련 에러가 날 수 있다. 그럴 때는 이렇게 `-lm` 을 해서 math를 link 하겠다고 해야 한다.
```bash
$ gcc distance.c - o distance.c -lm
```
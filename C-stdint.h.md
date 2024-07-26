고정 정수형 타입 및 최대최소값 정의 헤더. 이 헤더는 [[inttypes|C-inttypes.h]]에 포함되어 있다.

## Type
```
== 정확한 너비 유형 타입 ==
 int8_t          int16_t         int32_t         int64_t
uint8_t         uint16_t        uint32_t        uint64_t

== 최소 너비 정수 타입: 최소 몇 비트를 만족하면 된다는 뜻 ==
 int_least8_t    int_least16_t   int_least32_t   int_least64_t
uint_least8_t   uint_least16_t  uint_least32_t  uint_least64_t

== 최고속 초소폭 데이터 타입: 최소 몇 비트를 만족하면서 CPU에서 가장 빠른 성능을 내는 자료형 ==
 int_fast8_t     int_fast16_t    int_fast32_t    int_fast64_t
uint_fast8_t    uint_fast16_t   uint_fast32_t   uint_fast64_t

== 가장 큰 너비 정수 데이터 타입 ==
intmax_t        uintmax_t

== 포인터를 담을 수 있는 크기의 정수 타입 ==
intptr_t        uintptr_t
```

## 최대최소 Macro
```
 INT8_MIN        INT16_MIN         INT32_MIN         INT64_MIN
 INT8_MAX        INT16_MAX         INT32_MAX         INT64_MAX
UINT8_MAX       UINT16_MAX        UINT32_MAX        UINT64_MAX

 INT_FAST8_MIN     INT_FAST16_MIN    INT_FAST32_MIN    INT_FAST64_MIN
 INT_FAST8_MAX     INT_FAST16_MAX    INT_FAST32_MAX    INT_FAST64_MAX
UINT_FAST8_MAX    UINT_FAST16_MAX   UINT_FAST32_MAX   UINT_FAST64_MAX

 INT_LEAST8_MIN   INT_LEAST16_MIN   INT_LEAST32_MIN   INT_LEAST64_MIN
UINT_LEAST8_MAX  UINT_LEAST16_MAX  UINT_LEAST32_MAX  UINT_LEAST64_MAX

INTPTR_MIN      INTPTR_MAX        UINTPTR_MAX

INTMAX_MIN      INTMAX_MAX        UINTMAX_MAX
```

## Macro
```
PTRDIFF_MIN
PTRDIFF_MAX
SIZE_MAX
SIG_ATOMIC_MIN
SIG_ATOMIC_MAX
WINT_MIN
WINT_MAX

WCHAR_MIN           wchar.h, stdint.h
WCHAR_MAX           wchar.h, stdint.h
```

## 리터럴 Function macro
```
  INT8_C      INT16_C     INT32_C     INT64_C
 UINT8_C     UINT16_C    UINT32_C    UINT64_C
INTMAX_C    UINTMAX_C
```
```c
uint64_t hello = UINT64_C(0x123); // 0x123(10진법으로 291)을 리터럴 0x123ULL 또는 0x123UL 으로 바꾼다.
printf("%llu\n", hello);
```
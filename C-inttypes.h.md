고정정수형의 입출력 포멧 매크로 헤더. [[stdint.h|C-stdint.h]] 를 포함하고 있다.

## Func
* strtoimax, strtoumax
* wcstoimax, wcstoumax

## Output Format macro
`PRI` 로 시작하는 형태로서, [[printf|C-Func-printf]] 계열에서 출력 포멧으로 사용된다. \
여기서 `♦`는 비트 수이다. 예를 들어 `int64_t`를 출력하는 포멧은 `PRId64` 이다.

```
   (u)int♦_t  (u)int_least♦_t  (u)int_fast♦_t  (u)intmax_t  (u)intptr_t
-- ---------- ---------------- --------------- ------------ ----------
d   PRId♦      PRIdLEAST♦       PRIdFAST♦       PRIdMAX      PRIdPTR
i   PRIi♦      PRIiLEAST♦       PRIiFAST♦       PRIiMAX      PRIiPTR
u   PRIu♦      PRIuLEAST♦       PRIuFAST♦       PRIuMAX      PRIuPTR
o   PRIo♦      PRIoLEAST♦       PRIoFAST♦       PRIoMAX      PRIoPTR
x   PRIx♦      PRIxLEAST♦       PRIxFAST♦       PRIxMAX      PRIxPTR
X   PRIX♦      PRIXLEAST♦       PRIXFAST♦       PRIXMAX      PRIXPTR
```

## Input Format macro
`SCN` 로 시작하는 형태로서, [[scanf|C-Func-scanf]] 계열에서 입력 포멧으로 사용된다. \
여기서 `♦`는 비트 수이다. 예를 들어 `int64_t`를 입력하는 포멧은 `SCNd64` 이다.
```
   (u)int♦_t  (u)int_least♦_t  (u)int_fast♦_t  (u)intmax_t  (u)intptr_t
-- ---------- ---------------- --------------- ------------ ----------
d   SCNd♦      SCNdLEAST♦       SCNdFAST♦       SCNdMAX      SCNdPTR
i   SCNi♦      SCNiLEAST♦       SCNiFAST♦       SCNiMAX      SCNiPTR
u   SCNu♦      SCNuLEAST♦       SCNuFAST♦       SCNuMAX      SCNuPTR
o   SCNo♦      SCNoLEAST♦       SCNoFAST♦       SCNoMAX      SCNoPTR
x   SCNx♦      SCNxLEAST♦       SCNxFAST♦       SCNxMAX      SCNxPTR
```

## 예시
```c
#include <stdio.h>
#include <inttypes.h>

int main(int argc, char *argv[]) {
    printf("%zu\n", sizeof(int64_t));
    printf("%s\n", PRId64);
    printf("%+"PRId64"\n", INT64_MIN);
    printf("%+"PRId64"\n", INT64_MAX);
    
    int64_t n = 7;
    printf("%+"PRId64"\n", n);
    
    return 0;
}

// 8
// lld
// -9223372036854775808
// +9223372036854775807
// +7
```
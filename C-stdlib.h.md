### Common mathematical
*  **[[abs, labs, llabs|C-Func-abs]]**  ~ 정수 절대값(|x|)
*  **[[div, ldiv, lldiv|C-Func-div]]**  ~ 정수 나누기 연산의 몫과 나머지 계산

### Dynamic memory management
*  **[[malloc|C-Func-malloc]]**      ~ 동적 메모리 확보
*  **[[calloc|C-Func-calloc]]**      ~ 동적 메모리 확보하며 초기화
*  **[[realloc|C-Func-realloc]]**    ~ 동적 메모리 재할당
*  **[[free|C-Func-free]]**          ~ 동적 메모리 해제
*  **aligned_alloc**

### Program termination
*  abort
*  exit
*  quick_exit
*  _Exit
*  atexit
*  at_quick_exit

### Environment
*  system
*  getenv

### Conversions to numeric format
*  **[[atof|C-Func-atof]]**               ~ 실수포멧의 문자열을 실수로 변환
*  **[[atoi, atol, atoll|C-Func-atoi]]**  ~ 정수포멧의 문자열을 정수로 변환
*  **[[strtol, strtoll|C-Func-strtol]]**  ~ 여러 특정 진법 포멧의 문자열을 정수들로 반환
*  strtoul, strtoull
*  **[[strtof, strtod, strtold|C-Func-strtof]]**  ~ 여러 실수포멧 문자열을 실수들로 변환

### Wide character
*  mblen
*  mbtowc
*  wctomb
*  mbstowcs
*  wcstombs

### Algorithm
*  qsort
*  bsearch

### Random
*  **[[rand|C-Func-rand]]**      ~ 랜덤 숫자 반환
*  **[[srand|C-Func-srand]]**    ~ 랜덤 씨드 설정

## Types
*  wchar_t     ~ stddef.h, stdlib.h, wchar.h

## Macro
*  RAND_MAX
*  EXIT_SUCCESS
*  EXIT_FAILURE

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    printf("RAND_MAX      : %d\n", RAND_MAX);
    printf("EXIT_SUCCESS  : %d\n", EXIT_SUCCESS);
    printf("EXIT_FAILURE  : %d\n", EXIT_FAILURE);
    
    return 0;
}

// RAND_MAX      : 2147483647
// EXIT_SUCCESS  : 0
// EXIT_FAILURE  : 1
```
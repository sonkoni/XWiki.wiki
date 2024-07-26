> [[stdio.h|C-stdio.h]]

printf, fprintf, sprintf, snprintf
==============================
버퍼나 파일 스트림으로 서식 출력
```c
// 터미널로 서식 출력
int printf(const char *restrict format, ...);

// 파일로 서식 출력
int fprintf(FILE *restrict stream, const char *restrict format, ...);

// 문자열버퍼로 서식출력
int sprintf(char *restrict buffer, const char *restrict format, ...);
int snprintf(char *restrict buffer, size_t bufsz, const char *restrict format, ...);
```
성공하면 문자열의 길이를 반환, 실패하면 음수를 반환한다. `Hello` 를 출력했다면 5가 반환되는 식이다.

#### 포멧 지정자에 맞게 대치
사용: `%[플래그][폭][.정밀도][길이]서식지정자` 형태
```
== 서식지정자 ==
-----------------------------------------------------------------
%     : `%`를 기호를 출력하려면 `%%`로 써야 한다
d, i  : signed integer - 부호 있는 10진 정수
u     : 부호 없는 10진 정수
o     : 부호 없는 8진 정수
x     : 부호 없는 16진 정수(소문자)
X     : 부호 없는 16진 정수(대문자)
f     : 실수를 소수점으로 표기(소문자)
F     : 실수를 소수점으로 표기(대문자)
e     : 실수 지수 표기법 사용(소문자)
E     : 실수 지수 표기법 사용(대문자)
a     : 실수를 16진법으로 표기(소문자)
A     : 실수를 16진법으로 표기(대문자)
g     : 실수 `%f`와 `%e` 중에서 짧은 것을 사용(소문자)
G     : 실수 `%F`와 `%E` 중에서 짧은 것을 사용(대문자)
c     : 문자(character)
s     : 문자열(string)
p     : 포인터의 메모리 주소
n     : 갯수. `%n` 부분에 int 포인터를 넣으면 출력한 문자 개수를 변수에 꽂아줌

== 플래그 ==
-----------------------------------------------------------------
-     : 왼쪽 정렬
+     : 양수일 때는 + 부호, 음수일 때는 - 부호 출력
SPACE : 양수일 때는 부호를 출력하지 않고 공백으로 표시, 음수 일 때는 - 부호 출력
#     : 진법에 맞게 숫자 앞에 0, 0x, 0X를 붙임
0     : 출력하는 폭의 남는 공간에 0으로 채움


== 폭 ==
-----------------------------------------------------------------
숫자   : 지정한 숫자만큼 폭을 지정하여 출력, 실수는 .(점), e+까지 폭에 포함됨


== 정밀도 ==
-----------------------------------------------------------------
.숫자  : 지정한 숫자만큼 소수점 아래 자리 출력


== 서식 지정자 길이 ==
    d i         u o x X              f F e E a A g G    c        s         p        n
-----------------------------------------------------------------------------------------------
    int         unsigned int         float, double      int      char *    void *   int *
hh  char        unsigned char                                                       char *
h   short       unsigned short                                                      short int *
l   long        unsigned long        double             wint_t   wchar_t *          long int *
ll  long long   unsigned long long                                                  long long *
j   intmax_t    uintmax_t                                                           intmax_t *
z   size_t      size_t                                                              size_t *
t   ptrdiff_t   ptrdiff_t                                                           ptrdiff_t *
L                                    long double
-----------------------------------------------------------------------------------------------
```

#### 포멧출력과 갯수반환
```c
int count = printf("Hello");
// Hello 를 출력하고 count 에는 5가 담긴다.
```

#### 많이 사용하는 서식 형태
```
              type    printf     literal
-----------------------------------------
              char    %c %d
     unsigned char    %c %u
     char *           %s
-----------------------------------------
             short    %d
               int    %d
              long    %ld        l, L
         long long    %lld       ll, LL
-----------------------------------------
    unsigned short    %u         u, U
      unsigned int    %u         u, U
     unsigned long    %lu        ul, UL
unsigned long long    %llu       ull, ULL
-----------------------------------------
             float    %f, %e     f, F    소수요효  6(FLT_DIG)
            double    %f, %e             소수요효 15(DBL_DIG)
       long double   %Lf, %Le    l, L    소수요효 18(LDBL_DIG)
-----------------------------------------
            size_t    %zu
           pointer    %p
```
```c
long long num1 = 123456789123456789LL;
float num2 = 123.123456f;
printf("num1 long long : %lld\n", num1);
printf("num2 float     : %f\n", num2);
printf("num2 float     : %e\n", num2);

// num1 long long : 123456789123456789
// num2 float     : 123.123459
// num2 float     : 1.231235e+02
```
```c
// 6칸에 맞춰 출력
printf("%6d\n", 20);
printf("%6d\n", 200000);
// ␣␣␣␣20
// 200000

// 6칸에 맞추고, 여백은 0으로 채우기
printf("%06d\n", 20);
// 000020

// 부호 무조건 출력
printf("%+d\n", 10);
printf("%+d\n", -10);
// +10
// -10

// 소수점 둘째자리까지 출력
printf("%.2f\n", 3.141592);
// 3.14

// 8진수로 출력
printf("%#o (%d)\n", 0721, 0721); // 8진수 입력값이라면 앞에 0 붙임
// 0721

// 16진수로 출력
printf("%#x (%d)\n", 0xf1, 0xf1); // 16진수 입력값이라면 앞에 0x 붙임
// 0xf1
```

#### 서식에 `*` 를 붙여 자릿수 정하기
```c
#include <stdio.h>
#include <float.h>
int main(int argc, char *argv[]) {

    // printf("%*d", 자릿수, 출력글자);
    printf("%5d\n", 123);    // %5d 는 %+5d 와 동일함. 오른쪽 정렬됨.
    printf("%*d\n", 5, 123); // 서식에 * 를 쓰고, 자릿수 인자를 받는다.
    // 5자리에 맞춰 출력된다.
    // ␣␣123
    // ␣␣123

    printf("%.*f\n", FLT_DIG, 3.123456789123456789f);
    printf("%.*f\n", DBL_DIG, 3.123456789123456789);
    printf("%.*Lf\n", LDBL_DIG, 3.123456789123456789l);
    // 실수의 자릿수 정밀도에 따라 출력할 수 있다.
    // 3.123457
    // 3.123456789123457
    // 3.123456789123456789

    return 0;
}
```

## sprintf 문자열버퍼로 서식출력
특정 서식으로 문자열을 만들 수 있다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char buffer[20];
    sprintf(buffer, "Hello, %s", "World");
    //      ====== 문자열 포인터을 지정하면 서식으로 저장된다.
    printf("%s\n", buffer);
    return 0;
}
// Hello, World
```

## 참고
* [[scanf, fscanf, sscanf|C-Func-scanf]]

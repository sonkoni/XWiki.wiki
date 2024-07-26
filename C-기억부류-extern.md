전역변수 전역함수 extern
====================
```
키워드        저장장소                        범위           초기값         수명주기
------------------------------------------------------------------------------
extern      데이터(초기화O), BSS(초기화X)      프로그램        0             프로그램 종료 시까지
static      데이터(초기화O), BSS(초기화X)      프로그램/파일    0             프로그램 종료 시까지
auto        스택                           블록           초기화안됨       블록 끝까지
register    CPU레지스터                     블록           초기화안됨       블록 끝까지
```

함수 밖에 선언하여 프로그램 전체에서 공유하는 변수다. 잘 사용하지 않는다. 왜냐면 어떤 함수가 전역변수의 값을 고쳤는지 알기 힘들고 전역변수와 지역변수 이름이 겹치게 된다면 C 는 해당 스코프레 있는 지역변수를 먼저 선택하기 때문에 의도치 않는 결과가 나올 수 있기 때문이다. 그래서 전역변수는 프로그램 전체에서 공유하는 읽기전용 값이나, 아주 제한된 영역에서만 사용하는 용도로만 정의된다.

```c
#include <stdio.h>

int num = 10;  // 전역변수

int main(int argc, char *argv[]) {
    printf("=> %d\n", num); // 전역변수 출력
    {
        int num = 20; // 지역변수
        printf("--> %d\n", num); // 지역변수 출력
    }
    printf("=> %d\n", num); // 전역변수 출력
    return 0;
}
// => 10
// --> 20
// => 10
```

## extern 으로 어딘가에 확실히 존재하는 전역변수 혹은 전역함수 호출
함께 컴파일 된다면 `extern` 키워드로 어딘가에 있을 전역변수나 전역함수를 호출할 수 있다. extern 으로 전역변수를 불러오는 경우는 잘 안 쓰지만, extern 으로 전역함수를 호출하는 것은 빈번하게 쓰인다.
* `extern`을 사용한다는 것은 어딘가에 있다는 것만 알려줄 뿐, 실제로 선언하는 것은 아니다.
* `extern`은 다른 파일에 있는 것뿐만이 아니라 동일 소스코드의 하단에 선언된 전역변수 전역함수를 알려주는 역할도 한다.
```c
/** print.c **/
#include <stdio.h>
int num = 10;

void printNumber(void) {
    printf("PRINT: %d\n", num);
}
```
```c
/** main.c **/
#include <stdio.h>
// 다른 파일에 있는 전역 변수/함수 알려주기
extern int num;
extern void printNumber(void);

// 같은 파일의 하위에 있는 전역변수 알려주기
extern int val;

int main(int argc, char *argv[]) {
    printf("MAIN: %d\n", num);
    printNumber();
    printf("MAIN: %d\n", val);
    return 0;
}
// 어떤 이유에서 전역변수가 사용함수 아래에 있을 경우
// 제일 윗부분에 extern 으로 전역변수가 있다고 알려주면 된다.
int val = 20;


// MAIN: 10
// PRINT: 10
// MAIN: 20
```

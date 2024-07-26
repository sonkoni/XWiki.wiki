매크로 조건부 헤더포함
====================
```c
// 파일 포함하기
#include <시스템경로파일>  /* 기본 라이브러리나 컴파일 옵션에서 지정한 헤더파일 경로를 기준으로 포함 */
#include "임의경로파일"   /* 현재 소스파일을 기준으로 헤더파일 포함 */
    "msg.h"         현재소스와 같은 폴더에 있음
    "inc/msg.h"     현재폴더 하위 inc 디렉토리에 msg.h 가 있음
    "../msg.h"      현재폴더 상위 폴더에 msg.h 가 있음


소스파일 포함 시 중복 피하기
test.h / test.c 파일을 만든다고 할 때,
test.h 파일은 다음과 같이 구성해야 한다.

#ifndef 헤더이름                          #ifndef Test_h
#define 헤더이름                          #define Test_h
코드                                     #include <stdio.h>
                                        typedef struct _DATA {
                                            int a, b;
                                         } DATA;
#endif /* 헤더이름 */                      void GloHelloFunc (void);
                                        #endif /* Test_h */
```

## 샘플 예제
// 헤더파일을 만들면 반드시 아래와 같이 처리해줘야 한다. C의 include 는 ObjC 의 import
```c
/** test.h **/
#ifndef Test_h
#define Test_h

#include <stdio.h>
void tst_hello(void);
void tst_world(int n);

#endif /* Test_h */
```
```c
/** test.c **/
#include "Test.h"

void tst_hello(void) {
    printf("Hello!!\n");
}
void tst_world(int n) {
    printf("World: %d\n", n);
}
```
```c
/** main.c **/
#include <stdio.h>
#include "Test.h"

int main(int argc, char *argv[]) {
    tst_hello();
    tst_world(17);
    return 0;
}
//Hello!!
//World: 17
```


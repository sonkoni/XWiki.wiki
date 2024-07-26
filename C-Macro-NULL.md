> [[stddef.h|C-stddef.h]] | [[string.h|C-string.h]] | [[wchar.h|C-wchar.h]] | [[time.h|C-time.h]] | [[locale.h|C-locale.h]] | [[stdio.h|C-stdio.h]] | [[stdlib.h|C-stdlib.h]]

NULL
====================
제로(0)를 가리키는 포인터
```c
#define NULL   (void*) 0
```
NULL은 여러 곳에 정의되어 있다. 제로포인터. objc에서 `nil`(`Nil`)과 같다.

`char *ptr = NULL` 과 `char *ptr = 0` 는 같은 의미이다. NULL의 의미는 a 변수에 주소값 0 을 넣는 것을 의미한다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    
    // 아스키 0번(NUL)을 가리키는 포인터 주소 0을 넣는다는 것을 의미
    char *ptr1 = 0;
    char *ptr2 = NULL;
    printf("-> %p, %s\n", ptr1, ptr1);
    printf("-> %p, %s\n", ptr2, ptr2);
    // -> 0x0, (null)
    // -> 0x0, (null)
    
    
    // 정수 스토리지에 아스키 0번(NUL)을 넣는 것을 의미
    char a = 0;
    char b = '\0';   // ''는 문자 공간에서 찾는데 \를 넣으면 아스키 번호로 들어간다.
    char c[1] = "";  // ""에는 끝에 '\0' 이 포함된다.
    printf("-> %d, %c\n", a, a);
    printf("-> %d, %c\n", b, b);
    printf("-> %d, %s\n", c[0], c);
    // 해당 문자가 없기 때문에 %c 로 표현되지 않는다(제어문자이기 때문에 표현할 수 없다)
    // -> 0,
    // -> 0,
    // -> 0,
    
    
    // 정수 스토리지에 아스키 48번(숫자 0)을 저장한다는 의미
    char c = '0';
    printf("-> %d, %c\n", c, c);
    // -> 48, 0
    
    return 0;
}
```

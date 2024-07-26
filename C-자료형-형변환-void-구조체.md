void 포인터와 구조체 포인터의 형변환
==============================
```c
== void 포인터를 다른 자료형으로 변환 후 역참조 ==
*(자료형 *)보이드포인터

== 특정 구조체 포인터로 변환 ==
(struct 구조체이름 *)포인터
(구조체별칭 *)포인터
(구조체별칭포인터)포인터

== 특정 구조체 포인터로 변환 후 멤버에 접근 ==
(struct 구조체이름 *)포인터->멤버
(구조체별칭 *)포인터->멤버
(구조체별칭포인터)포인터->멤버

== 구조체 포인터 별칭 ==
typedef struct 구조체이름 {
    자료형 멤버1;
    자료형 멤버2;
} 구조체별칭, *구조체포인터별칭;
           ------------ 별표를 띄어쓰기 없이 별칭과 붙여야 한다.
```


## void 포인터 변환
void 포인터는 자료형이 정해져있지 않기 때문에 역참조 연산을 할 수 없다. 그래서 역참조 하고 싶으면 먼저 구체적인 자료형 포인터로 캐스팅을 해야 한다.
```c
#include <stdio.h>

int main(int argc, const char * argv[]) {
    int num1 = 10;
    void *ptr;
    
    ptr = &num1;  // num1 주소를 void 포인터 ptr 에 저장
    // printf("%d\n", *ptr);      /*** WRONG: 컴파일 에러. void 포인터는 역참조 불가 */
    printf("%d\n", *(int *)ptr);  // void 포인터를 int 포인터로 캐스팅한 수 역참조.
    
    return 0;
}

// 10
```


## 구조체 포인터 변환
```c
#include <stdio.h>
#include <stdlib.h>

struct data_t {
    char ch;
    int num;
};

int main(int argc, const char * argv[]) {
    struct data_t *d1 = malloc(sizeof(struct data_t));
    void *ptr;
    
    d1->ch = 'a';
    d1->num = 10;
    ptr = d1;      // void * 로 d1 을 캐스팅 해본다.
    
    printf("==> %c\n", ((struct data_t *)ptr)->ch);   // void * 를 struct Data * 로 변환한 뒤 ch 멤버 접근
    printf("==> %d\n", ((struct data_t *)ptr)->num);  // void * 를 struct Data * 로 변환한 뒤 num 멤버 접근
    //                 ---------------------- 괄호 필수
    free(d1);
    return 0;
}
// a
// 10
```

## 구조체 포인터 별칭 사용하기
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct data_t {
    char ch;
    int num;
    float weight;
} Data, *PData;

int main(int argc, const char * argv[]) {
    PData d1 = malloc(sizeof(Data));
    void *ptr;
    
    d1->ch = 'a';
    d1->num = 10;
    d1->weight = 4.5;
    ptr = d1;      // void * 로 d1 을 캐스팅 해본다.
    
    printf("==> %c\n", ((struct data_t *)ptr)->ch);   // void * 를 struct Data * 로 변환한 뒤 ch 멤버 접근
    printf("==> %d\n", ((Data *)ptr)->num);           // void * 를 struct Data * 로 변환한 뒤 num 멤버 접근
    printf("==> %f\n", ((PData)ptr)->weight);         // void * 를 struct Data * 로 변환한 뒤 weight 멤버 접근
    free(d1);
    return 0;
}
// a
// 10
// 4.500000
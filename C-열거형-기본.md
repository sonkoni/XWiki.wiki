열거형
====================
```c
마지막 쉼표는 원래는 안 붙여야 하지만, C99부터는 있어도 상관없다.
연속되지 않은 값을 넣으려면 = 로 넣어주면 된다. 안 넣어주면 전 요소에서 +1 된다.
초깃값을 지정하지 않으면 0 부터 시작한다.
== 정의 ==
enum 열거형이름 {
    값1 = 초깃값(정수형),
    값2,
    값3
};

== 정의하는 동시에 변수 선언 ==
enum 열거형이름 {
    값1 = 초깃값(정수형),
    값2
} 변수이름;

== 선언 ==
enum 열거형이름 변수이름;

== 별칭 ==
열거형이름과 별칭을 동일하게 하면 편하다.
typedef enum 열거형이름 {
    값1 = 초깃값(정수형),
    값2
} 열거형별칭;

== 애플에서는 이렇게 ==
typedef NS_매크로(자료형, 열거형이름및별칭) {
    ...
}

typedef NS_ENUM(NSInteger, UITableViewCellStyle) {
    UITableViewCellStyleDefault,
    UITableViewCellStyleValue1,
    UITableViewCellStyleValue2
};

typedef NS_OPTIONS(NSInteger, MyOption) {
    MyOption0 = 1 << 0, // bits: 0001
    MyOption1 = 1 << 1, // bits: 0010
    MyOption2 = 1 << 2  // bits: 0100
};
```

## 열거형을 switch 에 사용하기
```c
#include <stdio.h>

enum DayOfWeek {
    Sunday = 0,
    Monday = 5,
    Tueday,       // 6
    Wednesday,    // 7
    Thursday,     // 8
    Friday = 15,
    Saturday = 20
};

int main(int argc, char *argv[]) {
    enum DayOfWeek day;  // 열거형 변수 선언. 변수 day 는 DayOfWeek 이넘타입 자료형이 된다.
    day = Monday; // 변수에 이넘 할당
    
    switch (day) {
        case Sunday:
        case Monday:
        case Tueday:
            printf("와우, 좋은 날이네\n");
            break;
        default:
            printf("그저 그런 날이네\n");
            break;
    }
    return 0;
}
// 와우, 좋은 날이네
```

## 열거형을 for 에서 사용하기
* for 에서 돌리려면 일정한 증가법칙이 있어야 한다. 이넘을 연속된 수나 규칙적으로 증가하는 수로 설정.
* enum 은 갯수를 따로 저장하지 않으니 트릭으로 count 항목도 만들어준다.
```c
#include <stdio.h>

typedef enum DayOfWeek {
    Sunday = 0,
    Monday,     // 
    Tueday,     // for 에서 열거형을 이용하려면
    Wednesday,  // 웬만하는 연속된 수나
    Thursday,   // 일정한 연산 법칙으로 증가되는 수로
    Friday,     // 지정하는 것이 좋다.
    Saturday,   // 
    DayOfWeekCount    // 열거형의 갯수를 나타내는 카운트 추가
} DayOfWeek;

int main(int argc, char *argv[]) {
    for (DayOfWeek i = Sunday; i < DayOfWeekCount; i++) {
        printf("%d, ", i);
    }
    
    return 0;
}
// 0, 1, 2, 3, 4, 5, 6, 
```

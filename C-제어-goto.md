goto 구문은 잘못하면 스파게티 코드를 만들어낸다. 웬만하면 안 쓰는 게 좋다. 그러나 에러 제어의 경우 꼭 필요하다.
```
goto 레이블;   // 세미콜론을 붙여 마감
레이블:        // 콜론을 붙여 레이블임을 표시
```
레이블은 점프를 위한 태그이기 때문에 C의 직선 흐름에 영향을 미치지 않는다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
ONE:
    printf("원이다.\n");
TWO:
    printf("투이다.\n");
EXIT:
    return 0;
}
// 원이다.
// 투이다.
```
그러나 goto 구문은 그 지점으로 바로 점프한다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int num;
    printf("정수: ");
    scanf("%d", &num);          ───┐ 1을 입력했을 때
    if (num == 1) {        ◀───────┘
        goto ONE;          ────────┐ ONE 레이블로 점프
    } else if (num == 2) {         │
        goto TWO;                  │
    } else {                       │
        goto EXIT;                 │
    }                              │
                                   │
ONE:                   ◀───────────┘
    printf("One.\n");
    goto EXIT;         ────────┐ EXIT 레이블로 점프
TWO:                           │
    printf("Two.\n");          │
    goto EXIT;                 │
EXIT:              ◀───────────┘
    return 0;
}

// 정수: 1
// One
```

## 중첩 루프 빠져나오기
```c
// JJJI
// JJJI
// JJJI
// JJI
// -- 10 : END --

#include <stdio.h>
#include <stdbool.h>
int main(int argc, char *argv[]) {
    int num = 0;
    bool isExitAllLoop = false; // 모든 루프 빠져나올지 여부
    for (int i = 0; i < 5; i++) {
        for (int j = 0; j < 3; j++) {
            printf("J");
            if (num == 10) {
                isExitAllLoop = true;
                break;
            }
            num++;
        }
        printf("I\n");
        if (isExitAllLoop) {
            break;
        }
    }
    printf("-- %d : END --\n", num);
    return 0;
}


#include <stdio.h>
int main(int argc, char *argv[]) {
    int num = 0;
    for (int i = 0; i < 5; i++) {
        for (int j = 0; j < 3; j++) {
            printf("J");
            if (num == 10) {  // 만약 이 상황이 에러발생 코드라면
                goto EXIT;    // 불필요하게 중첩 루프를 벗어나는 로직없이 바로 EXIT 로 빠질 수 있다.
            }                 // goto 를 안 쓴 코드보다 이 경우는 goto 를 쓰는 게 깔끔하다.
            num++;
        }
        printf("I\n");
    }
    
EXIT:
    printf("\n-- %d : END --\n", num);
    return 0;
}
```


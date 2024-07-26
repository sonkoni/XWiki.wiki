> [[stdio.h|C-stdio.h]]

fputs
==============================
파일로 문자를 쓴다. 줄내림 없이 바로 쓰고 파일포인터를 순방향으로 이동시킨다.
```c
int fputs(const char *restrict str, FILE *restrict stream);
// (문자열, 파일포인터)
// 문자열 쓰기. 성공하면 음수가 아닌 값 반환. 실패하면 EOF(-1) 반환.
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    FILE *fp = fopen("Hello.txt", "w+");
    fputs("HELLO WORLD", fp);
    fclose(fp);
    return 0;
}

// Hello.txt
// HELLO WORLD█
              └▶ 파일포인터
```

## 입력버퍼에서
```c
#include <stdio.h>

void clearInputBuffer(void) {
    while (getchar() != '\n'); // 입력버퍼에서 문자를 계속 꺼내서 `\n` 까지 꺼내면 종료.
}

int main(int argc, char *argv[]) {
    char phoneNum[10];
    char name[10];
    
    fputs("전화번호: ", stdout);
    scanf("%s", phoneNum);   
    
    // scanf 로 입력받은 다음에 전화번호는 phoneNum에 저장됐다. 하지만 \n 는 그대로 남아있다.
    // 입력받을 때 scanf 만 사용하면 문제가 없지만
    // 아래처럼 scanf 다음에 fgets 로 사용하게 되면 입력버퍼의 \n 까지 가져오게 되므로
    // 다음 입력이 그냥 끝나버리게 된다.
    // 그래서 아래처럼 입력버퍼를 비워준다.
    clearInputBuffer();
    
    fputs("이름: ", stdout);
    fgets(name, sizeof(name), stdin);
    
    
    // 출력
    printf("=> 폰번호: %s\n", phoneNum);
    printf("=> 이름: %s\n", name);
    
    return 0;

// 전화번호: 010-1234-1568
// 이름: john
// => 폰번호: 010-1234-1568
=> 이름: john
}


```
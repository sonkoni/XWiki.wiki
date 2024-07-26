> [[stdio.h|C-stdio.h]]

scanf, fscanf, sscanf
==============================
버퍼나 파일 스트림에서 서식 읽기
```c
int scanf(const char *restrict format, ...);
int fscanf(FILE *restrict stream, const char *restrict format, ...);
int sscanf(const char *restrict buffer, const char *restrict format, ...);
// 입력받은 글자를 저장할 스토리지 주소를 인자로 넣어줘야 한다.
// 성공하면 가져온 값의 갯수 반환, 실패하면 EOF(-1) 반환
```

## 많이 사용하는 서식 형태
```
      Type    printf    scanf
----------------------------
       char :      %c
     char * :      %s
----------------------------
      short :      %d
        int :      %d
       long :     %ld
  long long :     %lld
----------------------------
      float :      %f
     double :  %f       %lf    <=== 주의
long double :      %Lf
```
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    int num1, num2;
    printf("정수 두 개 띄어서 넣어: ");
    int count = scanf("%d %d", &num1, &num2);
    printf("(%d), (%d) => %d\n", num1, num2, count);
    return 0;
}

// 정수 두 개 띄어서 넣어: 5 7
// (5), (7) => 2
```

## 공백까지 포함하여 입력받기
scanf 에는 특별하게 `[^ ]`로 된 포멧이 있다. \
이 중에서 `[^\n]`를 이용하면 엔터(`\n`)가 입력되기 전까지 모두 받는다. 즉 space 로 입력받을 수 있다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char str[30];
    printf("공백 포함 문자열 입력: ");
    scanf("%[^\n]s", str); // s는 현재 배열이다. 배열은 포인터이다. 그러므로 &를 안 붙인다.
    printf("==> %s\n", str);
    return 0;
}
// 공백 포함 문자열 입력: hello world
// ==> hello world
```

## 숫자와 문자를 함께 입력받을 때
숫자와 문자를 2개 연달아 입력받을 때 엔터로 인해 문자의 첫글자에 `\0`가 들어가면서 문자입력에 실패하게 된다. 이때는 buffer 변수를 하나 잡아서 해결하면 된다.
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    int age;
    char name[30];
    char temp;                // `\0`를 저장할 임시변수
    
    printf("Enter age: ");
    scanf("%d",&age);
    printf("Enter name: ");
    scanf("%c",&temp);       // 임시변수에 `\0`이 들어간다.
    scanf("%[^\n]",name);
    
    printf("==> Name is: %s, age is: %d\n",name,age);
    return 0;
}
// Enter age: 23
// Enter name: Alex Thomas
// ==> Name is: Alex Thomas, age is: 23
```

## 참고
* [[printf, fprintf, sprintf, snprintf|C-Func-printf]]
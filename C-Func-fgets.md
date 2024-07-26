> [[stdio.h|C-stdio.h]]

fgets
==============================
파일에서 문자열를 읽어온다.
```c
char *fgets(char *restrict str, int count, FILE *restrict stream);
// (버퍼, 버퍼크기, 파일포인터)
// 문자열 읽기. 성공하면 읽은 문자열의 포인터 반환. 실패하면 NULL 반환.
```
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
    char buffer[20];
    FILE *fp = fopen("World.txt", "rt");  // 파일포인터 생성(동적 메모리 할당) - 읽기전용 텍스트 모드
    fgets(buffer, sizeof(buffer), fp);    // fp에서 읽어와 buffer 로 사이즈만큼 심는다
    printf("%s\n", buffer);
    fclose(fp);                           // 파일포인터 닫기(동적 메모리 해제)
    return 0;
}
// Hello, World!!
```

## 참고
*  **[[fread|C-Func-fread]]**     ~ 파일을 특정 바이트만큼 읽기

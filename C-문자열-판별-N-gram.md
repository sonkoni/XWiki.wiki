회문 판별과 N-gram
====================
이건 그냥 문자열 활용 관련 연습문제이다.

## 회문판별
회문은 뒤로 읽어도 똑같은 단어와 문장을 말한다. 다음은 회문이다.
```
┌┬─┬┐  ┌┬┬─┬┬┐  ┌─┐  ┌┬┬┐
level, rotator, SOS, NOON
왼쪽과 오른쪽 문자가 같다.
```
```c
#include <stdio.h>
#include <stdbool.h>
#include <string.h>

int main(int argc, char *argv[]) {
    char word[30];
    int length;
    bool isPalindrome = true;
    printf("word: ");
    scanf("%s", word);
    length = strlen(word);

    // 문자열 길이의 절반만큼 루프
    for (int i = 0; i < length / 2; i++) {
        // 왼쪽 문자와 오른쪽 문자 대칭 비교(제일 마지막 문자 인덱스: length - 1)
        if (word[i] != word[length - 1 - i]) {
            isPalindrome = false;
            break;
        }
    }

    printf("%s\n", isPalindrome ? "YES" : "NO");
    return 0;
}
// word: noon
// YES
```

## N-Gram
문자열에서 N 개의 연속된 요소를 추출하는 방법이다. 만약 Hello 라면 `He`, `el`, `ll`, `lo` 가 된다.

#### 글자단위
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char *word = "Hello";
    int length = strlen(word);
    for (int i = 0; i < length - 1; i++) {
        printf("%c%c\n", word[i], word[i + 1]);
    }
    return 0;
}
// He
// el
// ll
// lo
```

#### 단어단위
```c
#include <stdio.h>
#include <string.h>
int main(int argc, char *argv[]) {
    char text[100] = "Hello is World and Haha";
    char *token[30] = {0,};
    int count = 0;

    // 띄어쓰기 되는 곳에서 단어를 잘라서 토큰에 보관할 거임.
    char *ptr = strtok(text, " ");
    while (ptr != NULL) {
        token[count] = ptr;
        count++;
        ptr = strtok(NULL, " ");
    }

    // 토큰에 보관된 것은 출력하며 마지막 인덱스 직전에 루프 종료
    for (int i = 0; i < count - 1; i++) {
        printf("%s %s\n", token[i], token[i + 1]);
    }

    return 0;
}
// Hello is
// is World
// World and
// and Haha
```

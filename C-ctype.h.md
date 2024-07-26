char 타입으로 들어오는 문자가 아스키 테이블의 어디에 있는지를 검사하는 헤더

*  **[[iscntrl|C-Func-iscntrl]]**     ~ 제어문자인지 검사
*  **[[isspace|C-Func-isspace]]**     ~ 공백 검사(`SPACE, \f, \n, \r, \t, \v`)
*  **[[isblank|C-Func-isblank]]**     ~ 공백 검사(`SPACE, \t`)
*  **[[isgraph|C-Func-isgraph]]**     ~ 화면에 출력할 수 있는지 검사(`SPACE 제외`)
*  **[[isprint|C-Func-isprint]]**     ~ 출력할 수 있는지 검사(`SPACE 포함`)
*  **[[ispunct|C-Func-ispunct]]**     ~ 특수기호인지 검사
*  **[[isdigit|C-Func-isdigit]]**     ~ 숫자인지 검사
*  **[[isxdigit|C-Funct-isxdigit]]**  ~ 16진수 숫자인지 검사(`0~9, a~f, A~F`)
*  **[[isalnum|C-Func-isalnum]]**     ~ 알파벳 또는 숫자인지 검사
*  **[[isalpha|C-Func-isalpha]]**     ~ 영문 알파벳인지 검사
*  **[[islower|C-Func-islower]]**     ~ 영문 소문자 알파벳인지 검사
*  **[[tolower|C-Func-tolower]]**     ~ 영문 대문자면 소문자를 반환
*  **[[isupper|C-Func-isupper]]**     ~ 영문 대문자 알파벳인지 검사
*  **[[toupper|C-Func-toupper]]**     ~ 영문 소문자면 대문자를 반환
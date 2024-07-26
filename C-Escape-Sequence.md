```
ES         | Description            | Representation
----------------------------------------------------------------------
\'         | single quote          | byte 0x27(ASCII)   작은따옴표
\"         | double quote          | byte 0x22(ASCII)   큰따옴표
\?         | question mark         | byte 0x3f(ASCII)   물음표
\\         | backslash             | byte 0x5c(ASCII)   경고(비프, 벨): 안씀.
\a         | audible bell          | byte 0x07(ASCII)   백슬래시
\b         | backspace             | byte 0x08(ASCII)   백스페이스
\f         | form feed: new page   | byte 0x0c(ASCII)   폼피드(안씀)
\n         | line feed: new line   | byte 0x0a(ASCII)   새 줄
\r         | carriage return       | byte 0x0d(ASCII)   복귀. 새줄
\t         | horizontal tab        | byte 0x09(ASCII)   수평탭
\v         | vertical tab          | byte 0x0b(ASCII)   수직탭(안씀)
\nnn       | octal value           | byte nnn           8진법
\xnn       | hexadecimal value     | byte nn            16진법
\unnnn     | Unicode character     | code point U+nnnn  유니코드
\Unnnnnnnn | Unicode character     | code point U+nnnnnnnn 유니코드
```
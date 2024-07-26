출력하기
====================
```
== 기본출력 ==                 == 사이 문자(Separator) ==
print(값1, 값2, 값3)          print(값1, 값2, sep='문자또는문자열')
print(변수1, 변수2, 변수3)      print(변수1, 변수2, sep='문자또는문자열')
                            print(변수1, 변수2, sep='\n')  # 줄바꿈
== end 사용하기 ==
print(변수1, 변수2, end='문자또는문자열')
```
```py
print(1, 2, 3, sep=',')
## 1,2,3

print(1, 2, 3, sep='\n')
## 1
## 2
## 3

print('1\n2\n3')
## 1
## 2
## 3

print(1, end='.')
print(2, end='.')
print(3, end='.')
## 1.2.3.
```

## 따옴표로 문자열 만들기
```py
# 문자열은 큰 따옴표든 작은 따옴표는 한 줄에 한 방법으로만
a = "Hello World"
b = 'hello world'

print(a, b, sep=', ')
## Hello World, hello world

# 여러 줄 문자열
c = """hello world
haha hoho"""
print(c)
## hello world
## haha hoho

# 문자열 안에 작은 따옴표나 큰 따옴표 포함하기
d = "Python isn't difficult"
e = 'He said "Python is easy"'
print(d, e, sep=', ')
## Python isn't difficult, He said "Python is easy"
```
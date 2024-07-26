변수에 입력하기
====================
```
== 변수입력 input ==             == 정수입력 input ==
input()                       변수 = int(input())
변수 = input()                 변수 = int(input('문자열'))
변수 = input('문자열')

== 나눠서 변수에 할당 ==                         == 맵을 사용하여 변환 ==
변수1, 변수2 = input().split()                 변수1, 변수2 = map(int, input().split())
변수1, 변수2 = input().split('기준문자열')        변수1, 변수2 = map(int, input().split('기준문자열'))
변수1, 변수2 = input('문자열').split()           변수1, 변수2 = map(int, input('문자열').split())
변수1, 변수2 = input('문자열').split('기준문자열')  변수1, 변수2 = map(int, input('문자열').split('기준문자열'))
```

### input 으로 변수에 할당하기
```py
x = input()
y = input()
print('--->> x:', x, 'y:', y)
## hello
## world
## --->> x: hello y: world
```

### 서식입력 input
```py
x = input('첫째: ')
y = input('둘째: ')
print('--->> x:', x, 'y:', y)
## 첫째: hello
## 둘째: world
## --->> x: hello y: world
```

### 입력값을 수로 변환
```py
x = int(input('첫째 정수: '))
y = float(input('둘째 실수: '))
print('합계:', x + y )
## 첫째 정수: 5
## 둘째 실수: 3.14
## 합계: 8.14
```

### 입력값을 변수 두 개에 저장하기
```py

# 다음 식은 안 먹는다. int(input().split())
# 할당한 다음 분리해야 한다.
a, b = input('두 정수: ').split(',')
print('합:', int(a) + int(b))
print(type(a))
## 두 정수: 10, 20
## 합: 30
## <class 'str'>

# 재할당되면 재할당되는 자료형이 바뀐다.
# 여기서는 원래 문자형이었다가 정수형으로 바뀌는 것이다.
# 자료형 없이 간편하게 쓰려고 했다가 똥 밟을 듯. 매우 위험한 언어 설계이다.
a = int(a)  
b = int(b)
print('합:', a + b)
print(type(a))
## 합: 30
## <class 'int'>
```

### 맵을 사용하여 정수로 변환
```py
a, b = map(int, input('숫자 2개 입력: ').split())
print(a, b)
# >>> 숫자 2개 입력: 5 6
# >>> 5 6
```
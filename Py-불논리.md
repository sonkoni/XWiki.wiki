불과 비교, 논리 연산자
====================
```
bool : True, False -> bool 타입(클래스)이다.
값 자체의 비교(비교연산자) : ==, !=, <=, >=, <, >
오브젝트 비교(포인터비교) : is, is not
포인터 주소 출력 : id(객체) -> int 타입(클래스)으로 반환된다.
논리연산자 : not, and, or

다음은 불린에서 False 로 취급한다.
- None
- False
- 0인 숫자들 ==> 0 이나 0.0 이나 0j
- 비어있는 문자열, 리스트 튜플, 딕셔너리, 세트 =>> '', "", [], (), {}, set()
- 클래스 인스턴스의 __bool__(), __len__() 메서드가 0 또는 False 로 반환할 때
```
```py
a = 3 > 1
print(a)
print(type(a))
## True
## <class 'bool'>
```

### 숫자와 문자의 비교
값 비교는 C 와 동일하다.
```py
a = 10 == 10
b = 10 <= 11
print(a)  ## True
print(b)  ## True

c = 'hello' == 'Hello'
d = 'hello' != 'Hello'
print(c) ## False
print(d) ## True
```

### 객체의 비교
```py
a:float = 1.0
b:int = 1

valueCmp = a == b
print(valueCmp)  ## True : 값이 동일하다

objCmp = a is b
print(objCmp)    ## False : 객체 포인터가 다르다.

## 서로 포인터가 다르다
print(id(a))  ## 4396568816
print(id(b))  ## 4457122096
```

## 논리 연사자
```py
print(True and True)    ## True
print(True and False)   ## False
print(False and True)   ## False
print(False and False)  ## False
print(True or True)     ## True
print(True or False)    ## True
print(False or True)    ## True
print(False or False)   ## False
print(not True)         ## False
print(not False)        ## True

# 논리 연산자는 not and or 순으로 판단함
print(not True and False or not False)        ## True
print(((not True) and False) or (not False))  ## True: 위와 동일하다. 괄호 쳤다.
```

## 논리 연산자의 단락평가
단락평가란 첫째 값이 확실할 때 둘째 값을 평가하지 않는 것을 말한다.
```py
 
print(False and True)   ## False
#      ------- : 첫째 값이 거짓이므로 둘째 값은 확인하지 않음.
print(False and False)  ## False
```
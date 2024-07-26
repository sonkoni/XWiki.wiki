while 조건식:
====================
조건식이 참일 때 반복한다.
```
# 반복할 횟수가 정해져 있지 않을 때 반복하기
초기식
while 조건식:
    반복할 코드
    조건식의 결과에 영향을 주는 코드(변화식)

# 반복문 끝내기/건너띄기
while 조건식1:
    if 조건식2:
        break       # 반복문 자체를 끝냄
        continue    # 아래 코드를 건너띄고 다시 루프
    코드
```
```py
i = 0                   # 초기값
while i < 5:            # 조건식
    print('hello:', i)  # 반복코드
    i += 1              # 변화식(주의)
# >>> hello: 0
# >>> hello: 1
# >>> hello: 2
# >>> hello: 3
# >>> hello: 4

count = int(input('횟수: '))
i = 0
while i < count:
    print('world:', i)
    i += 1
# >>> 횟수: 3
# >>> world: 0
# >>> world: 1
# >>> world: 2
```
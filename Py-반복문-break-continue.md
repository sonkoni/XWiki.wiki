```py
import random

# 무한루프
while True:
    i = random.randint(0, 5)
    if (i == 0):
        print('넘김')
        continue
    print(i)
    if (i == 3):
        break
    
print('종료')

# >>> 5
# >>> 넘김
# >>> 넘김
# >>> 1
# >>> 4
# >>> 3
# >>> 종료
```
```py
# 입력한 횟수만큼 홀수 출력
count = int(input('횟수: '))       count = int(input('횟수: '))
                                  i = 0
for i in range(count):            while i < count:
    if i % 2 == 0:                    i += 1
        continue                      if i % 2 == 0:    
    print(i)                              continue
                                      print(i)
# >>> 횟수: 10
# >>> 1
# >>> 3
# >>> 5
# >>> 7
# >>> 9
```

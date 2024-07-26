```py

import turtle				# 모듈 불러오기
t = turtle.Turtle()			# 객체생성
t.shape('turtle')			# 커서모양(turtle, arrow, circle, square, triangle classic)

### 설정
turtle.bgcolor("white")		        # 배경색 white, red, purple, blue, green, yellow, orange
t.pencolor("red")			# 선 색상
t.speed(3)				# 속도
t.width(3)				# 선 굵기

### 이동
t.forward(100)				# 전진, 길이 = t.fd(100)
t.backward(200)				# 후진, 길이 = t.bd(100)
t.right(90)				# 우회전, 각도 = t.rt(90)
t.left(90)				# 좌회전, 각도 = t.lt(90)
t.circle(100)				# 원, 반지름
t.penup()				# 펜 올리기 = 그리지 않기 = t.up()
t.pendown()				# 펜 내리기 = 그리기 = t.down()
t.goto(0, 0)				# 좌표 이동
t.heading()				# 현재 방향을 반환
t.position()				# 현재 위치를 반환
t.dot()					# 현재 위치에 점 찍기

### 윈도우 창
string = turtle.textinput("", "숫자를 입력하세요")  # 텍스트 입력
t.write(string)

### 색상
t.goto(50, 50)
t.fillcolor("yellow")			# 채우기 색상
t.begin_fill()				# 채우기 시작
t.circle(100)
t.end_fill()				# 채우기 종료

### 커서 그래픽 추가
screen = turtle.Screen()    		# 스크린 싱글톤
image = "cur.gif"			# 추가할 이미지. 
screen.addshape(image)			# 이미지 추가
t.shape(image)				# 이미지 설정
t.stamp()				# 이미지 찍기
t.goto(0, 0)

turtle.mainloop()			# 기다려
```
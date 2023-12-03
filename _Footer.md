# 모델
서블릿 : Java코드에 특화
Jsp : HTMP에 특화

모델이란 두가지를 나누어서 사용하는 방법을 말합니다.

## 모델1
로직, 화면 모두 Jsp에서 실행

## 모델2
로직, 화면을 나누어서 개발

로직 : Servlet
화면 : Jsp

## 모델3

# Jsp 내장 객체
- request
- response
- session

# 태그
- <% 코드 %> : 자바 모드
- <%= {변수} %> : 치환
- form : post전송시사용
  - input : 한줄만 받는다.
  - textarea : 여러줄 받는다.

## tip
- Form으로 전송할때는 Servlet doPost를 상속받아 doGet을 사용해야 한다. (25강?) 
   - Form으로 Post전송을 해야 바디값을 받을 수 있음
![image](https://github.com/ReadnThink/jsp_board/assets/103480627/c21edfa4-fba4-4d93-93a5-612e878376fe)

- 매번 DB연결하고 닫는게 너무 불편하다 다른 방법이 없나...?
- 매번 객체를 new하고 있다 즉, DI를 하지 않고 있다. 

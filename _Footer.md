Jsp 개발 순서
1. {기능}서블릿 구현
2. Jsp 구현 -> do{기능}전송
3. do{기능}구현

Emmet을 알게됨!
```HTML
div{$}*10 + tab
```

- Jsp는 사용하면서 서블릿을 직접 다루고 프론트 컨트롤러를 구현하며 스프링을 더 자세하게 이해할 수 있었고,<br/> 
UI를 사용하는것은 tymeleaf와 비슷하다고 느꼈다.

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

## FrontController (디스패처 서블릿) 도입
- 최전방에서 HTTP 프로토콜로 들어오는 모든 요청을 받아 적합한 컨트롤러에 위임하는 프론트 컨트롤러
- URI를 분석하여 해당 Controller에 전송
- 공통 작업 (세션, DB 커넥션 등 DispacherServlet에서 진행하여 중복코드를 제거할 수 있다.)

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

## 배운점
### Form으로 전송할때는 Servlet doPost를 상속받아 doGet을 사용해야 한다. (25강?) 
- Form으로 Post전송을 해야 바디값을 받을 수 있음
![image](https://github.com/ReadnThink/jsp_board/assets/103480627/c21edfa4-fba4-4d93-93a5-612e878376fe)

### 매번 DB연결하고 닫는게 너무 불편하다 다른 방법이 없나...?
### 매번 객체를 new하고 있다 즉, DI를 하지 않고 있다. 
### WEB-INF는 jsp파일의 보안을 높여준다?
   - 사용자가 URL로 접근이 가능하기 떄문이다. ex?) article/modiy.jsp
   - WEB-INF는 URL접근이 불가능하다.

### SQL 프로시저로 대량 insert
```sql
CREATE Table article (
                         id bigint(20) not null auto_increment,
                         createDate datetime not null,
                         updateDate datetime not null,
                         title varchar(200) not null,
                         content longtext not null,
                         primary key(id)
);

-- while문 
DROP procedure IF EXISTS `loopInsert`;
DELIMITER $$
CREATE PROCEDURE loopInsert()
BEGIN
	DECLARE i INT DEFAULT 1;
    WHILE (i<=1000) 
    DO
		INSERT INTO article(createDate, updateDate, title, content) 
        VALUES(now(),now(), CONCAT('제목-', i), CONCAT('내용-',i));
	SET i=i+1;
END WHILE;
END $$
DELIMITER ;
CALL loopInsert();
``` 

### [location.href 와 location.replace() 의 차이](https://blogpack.tistory.com/592)
- location.replace() : 뒤로가기 흔적은 남기지 않음
- location.href = '' : 뒤로가기 흔적을 남김


항목 | location.href | location.replace()
-- | -- | --
타입 | 속성 | 메써드(함수)
웹브라우저 히스토리 | 저장됨 | 저장안됨
브라우저 뒤로가기 | "location.href" 를 호출한 페이지로 이동 | 웹브라우저 히스토리에 있는 가장 최근 이전 페이지로 이동.뒤로가기로 "location.replace()" 를 호출한 페이지로 갈 수 없음.
사용방법 | location.href = 'page.html'; | location.replace('page.html');
용도 | URL을 이동하는 대부분의 경우에 사용 | 뒤로가기로 이전 페이지로 가는 것을 차단하거나, 방문 히스토리를 남기지 않아야 하는 경우에만 사용.

### [[JSP] forward와 sendRedirect의 차이](https://mangobab.tistory.com/16)

forward 방식 | sendRedirect 방식
-- | --
JSP 액션 태그이다. | JSP 내장 객체이다. (response)
HttpServletRequest, HttpServletResponse 요청 정보가 유지된다. | (Servlet초기화) 새로운 요청이 수행된다.
URL이 변화하지 않는다. | URL이 변화한다.
객체를 재사용한다. | 객체를 재사용하지 않는다. (새로운 요청)
시스템 변화가 생기지않는 요청에 적합 (검색 등의 단순 조회) | 시스템 변화가 생기는 요청에 적합 (로그인, 글쓰기 등)



# **Coding Convention** <br> for Markup Languages (Microsoft SQL Server)

### 목차

* [용어](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#1-%EC%9A%A9%EC%96%B4)
* [주석](https://github.com/noir1986/guide-web-development/wiki/Microsoft-SQL-Server-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD-(%EC%A3%BC%EC%84%9D))

## 이름 지정 규칙 (Naming Rule)

* 데이터베이스, 테이블, 뷰, 프로그래밍 기능(저장 프로시저, 함수등...)은 Pascal Case로 표현한다.
* 변수는 카멜 케이스(Camel Case)로 표현한다.
* 키, 제약 조건, 트리거, 인덱스는 스네이크 케이스로 표현한다.
* SQL Server 에이전트는 한글로 표현한다.
* 공백을 허용하지 않는다.
* 예약어를 사용하지 않는다. (SELECT, INSERT, UPDATE, DELETE...)
* 대문자 약어는 대문자 그대로 사용한다. (HTML, JSON)

* 잘못된 예
```javascript
// 숫자, 문자, 불린, 객체, 정규식
var CAT = "rusian blue"; // 대문자 사용
var Age = 6; //파스칼 케이스 사용
var varNeutralization = true; // 예약어 사용
var regex_number = /[0-9]/; // 언더바 사용
var privateObjectName = "cat"; // Private 변수
```

* 올바른 예
```javascript
// 숫자, 문자, 불린, 객체, 정규식
var CAT = "rusian blue"; // 대문자 사용
var Age = 6; //파스칼 케이스 사용
var varNeutralization = true; // 예약어 사용
var regex_number = /[0-9]/; // 언더바 사용
var privateObjectName = "cat"; // Private 변수
```

>****\
>#베베쿡
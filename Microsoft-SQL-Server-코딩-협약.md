# **Coding Convention** <br> for Markup Languages (Microsoft SQL Server)

자바스크립트는 다른 언어에 비해 유연한 문법 구조를 가지고 있어 좀 더 엄격한 코딩 스타일 규약이 필요하다. 
아무리 작은 프로젝트라 하더라도 이후 유지 보수 및 추가 개발 등의 관리 이슈가 여전히 존재하기 때문에 코딩 스타일 규약은 반드시 필요하다. 

## 목차

* [1. 용어](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#1-%EC%9A%A9%EC%96%B4)
* [2. 네이밍](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#2-%EB%84%A4%EC%9D%B4%EB%B0%8D)
* [3. 기본 규칙](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#3-%EA%B8%B0%EB%B3%B8-%EA%B7%9C%EC%B9%99)
* [4. 들여쓰기](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#4-%EB%93%A4%EC%97%AC%EC%93%B0%EA%B8%B0)
* [5. 빈줄](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#3-%EA%B8%B0%EB%B3%B8-%EA%B7%9C%EC%B9%99)
* [6. 인코딩](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#3-%EA%B8%B0%EB%B3%B8-%EA%B7%9C%EC%B9%99)
* [7. 주석](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#7-%EC%A3%BC%EC%84%9D)
* [8. 블록 구문](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#8-%EB%B8%94%EB%A1%9D-%EA%B5%AC%EB%AC%B8)
* [9. 데이터형 확인](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#9-%EB%8D%B0%EC%9D%B4%ED%84%B0%ED%98%95-%ED%99%95%EC%9D%B8)
* [10. 조건 확인](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#10-%EC%A1%B0%EA%B1%B4-%ED%99%95%EC%9D%B8)
* [11.반환](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#11-%EB%B0%98%ED%99%98)

## 1. 용어

### 1.1 예약어 (Reserved Keyword)

[SQL Server 2017 예약어](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/reserved-keywords-transact-sql?view=sql-server-2017)

### 1.2 변수 (Variable)

### 1.3 테이블 (Table) 


### 1.4 뷰 (View) 

### 1.5 저장 프로시저 (Stored Procedure)

### 1.6 함수 (Function) 

**1.5.1 테이블 반환 함수**

**1.5.2 스칼라 반환 함수**

**1.5.3 집계 함수**

**1.5.3 시스템 함수**

### 1.7 SQL Server 에이전트

[목차 돌아가기](https://github.com/noir1986/guide-web-development/wiki/Microsoft-SQL-Server-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#%EB%AA%A9%EC%B0%A8)

## 2. 네이밍

* 데이터베이스, 테이블, 뷰, 프로그래밍 기능(저장 프로시저, 함수등...)은 Pascal Case로 표현한다.
* 변수는 카멜 케이스(Camel Case)로 표현한다.
* 키, 제약 조건, 트리거, 인덱스는 스네이크 케이스로 표현한다.
* SQL Server 에이전트는 한글로 표현한다.
* 공백을 허용하지 않는다.
* 예약어를 사용하지 않는다. (SELECT, INSERT, UPDATE, DELETE...)
* 대문자 약어는 대문자 그대로 사용한다. (HTML, JSON)

[목차 돌아가기](https://github.com/noir1986/guide-web-development/wiki/Microsoft-SQL-Server-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#%EB%AA%A9%EC%B0%A8)
# **Coding Convention** <br> for Markup Languages (Microsoft SQL Server)

### 목차

* [용어](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#1-%EC%9A%A9%EC%96%B4)
* [주석](https://github.com/noir1986/guide-web-development/wiki/Javascript-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#2-%EB%84%A4%EC%9D%B4%EB%B0%8D)

## 주석 (Comments)

주석은 코드의 이해를 돕기 위한 보조문이다. 주석에는 한 줄 주석과 여러 줄 주석 두 가지가 있다. 주석은 설명하려는 구문에 맞춰 들여쓰기한다. 문장의 끝에 주석을 작성할 경우, 한 줄 주석을 사용하며 공백을 추가한다. [한 줄 주석]

### 일반 주석 (단일 행)

### 일반 주석 (복수 행)

### File Header
```
/*============================================================================
  File:       sample.sql

  Summary:    샘플입니다.  

  Dependancy: > [master].[sys].[databases]
              < [AdventureWorks].[dbo].[DatabaseLog]
  
  Example:    EXEC [dbo].[StoredProcedure] 'a', 1000

  Version:    1.01.0
  Author:     [팀] 이름 (직책/직급)
  Date:       2019-02-26
  Updated:    2019-02-26

------------------------------------------------------------------------------
  이 파일은 Microsoft SQL Server 코드 샘플의 일부입니다.

  이 코드 샘플에 대한 자세한 내용은 자료를 참조하십시오.
============================================================================*/

>**참고**\
>Microsoft AdventureWorks 샘플을 참고 하였습니다. 
>https://docs.microsoft.com/ko-kr/sql/samples/adventureworks-install-configure?view=sql-server-2017
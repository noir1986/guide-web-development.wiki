# **Coding Convention** <br> for Markup Languages (Microsoft SQL Server)

Microsoft AdventureWorks 샘플을 참고 하였습니다. 

https://docs.microsoft.com/ko-kr/sql/samples/adventureworks-install-configure?view=sql-server-2017


## 주석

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
```
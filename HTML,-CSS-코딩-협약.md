# **Coding Convention** <br> for Markup Languages (HTML/CSS)

코딩 컨벤션은 읽고, 관리하기 쉬운 코드를 작성하기 위한 일종의 코딩 스타일 규약이다. 특히 자바스크립트는 다른 언어에 비해 유연한 문법 구조를 가지고 있어 좀 더 엄격한 코딩 스타일 규약이 필요하다. 아무리 작은 프로젝트라 하더라도 이후 유지 보수 및 추가 개발 등의 관리 이슈가 여전히 존재하기 때문에 코딩 스타일 규약은 반드시 필요하다. 아래 가이드는 프로그램의 성능을 해치지 않은 범위 내에서 가독성과 관리 용이성을 우선시하여 작성하였으며, jsHint와 같은 linter를 사용한다는 가정하에 linter로 검출할 수 없는 모호한 부분을 가이드 한다.

## 목차
* [용어](https://github.com/noir1986/guide-web-development/wiki/HTML,-CSS-%EC%BD%94%EB%94%A9-%ED%98%91%EC%95%BD#%EC%9A%A9%EC%96%B4)
* [들여쓰기](https://github.com/noir1986/guide-web-development/wiki/_Sidebar/_edit)

## 용어
### 요소 (Element)
### 속성 (Attribute)
### 선택자 (Selector)
* 공통 선택자:  어떤 요소와도 일치함.
<pre><code>*</code></pre>
* 타입 선택자: 해당 요소와 일치함.
<pre><code>div</code></pre>
* 하위 선택자: 해당 요소의 하위의 모든 요소와 일치함.
<pre><code>div p</code></pre>
* 자식 선택자: 해당 요소의 자식 요소와 일치함.
<pre><code>div > p</code></pre>
* class 선택자: 해당 요소의 class 애트리뷰트값과 일치함.
<pre><code>div.class</code></pre>
* id 선택자: 해당 요소의 id 애트리뷰트값과 일치함.
<pre><code>div.class</code></pre>
### 성질 (Property)
### 값 (Value)
### 약속어 

## 네이밍
### 일반 규칙
이름은 영문 소문자, 숫자, 하이픈(-)로 작성한다.
### 시작 이름
이름은 영문 소문자로만 시작할 수 있다.
단, CSS 주석문은 영문 대문자를 허용한다. (예: /* BBK DEV PJH 171221 */)

| 잘못된 예| 올바른 예 |
| ------------- |------------- |
| Btn      | btn |
| 2Btn      | btn2      |
| _btn  | btn     |
| btn_ | btn     |

### 영문 소문자, 숫자, 하이픈(-) 조합
* 영문 소문자, 숫자, 하이픈(-) 만 사용할 수 있다.
* 하이픈(-)은 단어와 단어 조합할 때만 사용한다.
* 하이픈(-)이 포함된 약속어는 숫자, 영문 소문자와 조합하여 사용할 수 있다.

| 기본형 | 잘못된 예 | 올바른 예 |
| ------------- | ------------- |------------- |
| section | sectionList | section-list | 
| number | - | no1, no2, no3 | 

## 들여쓰기
절대 space와 tab을 섞어서 사용하지 않는다.
프로젝트를 시작할 때 반드시 space와 tab 둘 중 하나를 선택해야 한다.
이는 프로젝트의 성격에 따라 선택이 가능한 부분이며, space를 사용할 경우 2문자 또는 4문자를 사용한다.
들여쓰기에 대한 규칙이 합의되면 편집기의 들여쓰기 설정을 규칙대로 설정 해놓고 사용할 것을 권장한다.

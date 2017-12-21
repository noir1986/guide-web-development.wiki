# **Coding Convention** <br> for Markup Languages (HTML/CSS)

코딩 컨벤션은 읽고, 관리하기 쉬운 코드를 작성하기 위한 일종의 코딩 스타일 규약이다. 특히 자바스크립트는 다른 언어에 비해 유연한 문법 구조를 가지고 있어 좀 더 엄격한 코딩 스타일 규약이 필요하다. 아무리 작은 프로젝트라 하더라도 이후 유지 보수 및 추가 개발 등의 관리 이슈가 여전히 존재하기 때문에 코딩 스타일 규약은 반드시 필요하다. 아래 가이드는 프로그램의 성능을 해치지 않은 범위 내에서 가독성과 관리 용이성을 우선시하여 작성하였으며, jsHint와 같은 linter를 사용한다는 가정하에 linter로 검출할 수 없는 모호한 부분을 가이드 한다.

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
### 속성(Property)
### 값(Value)
### 약속어 
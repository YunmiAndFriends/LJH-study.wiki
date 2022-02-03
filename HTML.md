# HTML 정리 목록
1. [하이퍼텍스트와 속성](#N1)
2. [태그의 중첩과 목록](#N2)
3. [문서의 구조](#N3)
4. [변천사와 통계](#N4)
5. [자주 사용하는 태그](#N5)
6. [표 만들기](#N6)
7. [meta 태그](#N7)
8. [의미론적인 태그](#N8)

## 하이퍼텍스트와 속성<a id="N1"></a>
### a(anchor) 태그 : a 태그 안이 링크임을 알려주는 태그 -> a 태그만으로는 정보 불충분

### 속성으로 부족한 정보 보완: href, target, title
- href="주소" : 같은 페이지 주소로 이동
- target="_blank" : 새로운 탭이 열리고 링크로 이동
- title="내용" : 링크가 걸리는 부분에 마우스 올리면 내용 미리 표시

### 역사
- GML(1960년대 말)
- SGML(꺽쇠 사용 등)
- SGMLguid(17개의 태그 이미 존재)
- HTML (기존의 17개 태그 + 1개 태그(a 태그))

## 태그의 중첩과 목록<a id="N2"></a>
- `<li></li>` 태그 : list 약자, 목록화 해줌
- `<ul></ul>` 태그 : `<li>` 태그로 작성한 목록 그룹핑, unordered list 약자, 순서 x
- `<ol></ol>` 태그 : `<li>` 태그로 작성한 목록 그룹핑,  ordered list 약자, 순서 o

## 문서의 구조<a id="N3"></a>
```html
<!DOCTYPE html><!-- html5 표준-->
 <html>
  <head>
   <title>탭의 제목</title>
   <meta charset="utf-8">
     <!-- 문서 자체를 꾸며주는 역할(부가적인 정보)-->
  </head>
  <body>
    <h1>내용</h1>
     <!-- 본문 내용-->
  </body>
 </html>
```

## 변천사와 통계<a id="N4"></a>
- [HTML 연대기](http://www.martinrinehart.com/frontend-engineering/engineers/html/html-tag-history.html)
- [HTML 통계](https://www.advancedwebranking.com/seo/html-study/)

## 자주 사용하는 태그<a id="N5"></a>
- `<p></p>` : 단락 표시 태그
- `<br>` : 줄바꿈 태그
- `<img>` : HTML2부터 시작

```
<img> 태그 속성
- src : <img src="img.jpg">
- width, height : 이미지의 너비, 높이 표현
- alt : alternative text 약자, 이미지 정보 나타냄
- title : 마우스 올릴 시 작성한 이미지에 대한 정보 나타냄
```

## 표만들기<a id="N6"></a>
- `<table></table>` : 표 만들 때 사용
- `<tr></tr>`
- `<td></td>` : 본문
- `<th></th>` : 제목
- `<thead></thead>, <tbody></tbody>, <tfoot></tfoot>` : 순서대로 가장 위, 중간, 마지막

### `<table> 태그의 속성`
- border : 표의 두께
- rowspan : 가로로 합칠 때 사용
- colspan : 세로로 합칠 때 사용

## meta 태그<a id="N7"></a>
`<meta>` 태그 : 글의 본문에는 표현 x, 웹페이지 설명하는 중요한 정보 포함

## 의미론적인 태그<a id="N8"></a>
- `<header></header>` : 기능 x, 화면의 상단
- `<footer></footer>` : 화면의 하단
- `<nav></nav>` : 문서의 내비게이션 항목을 정리
- `<article></article>` : 본문, 역할 분명
- `<section></section>` :  역할 불분명, 문서의 구획들을 정의
# CSS 정리 목록
1. [CSS 소개](#N1)
2. [HTML과 CSS가 만나는 방법](#N2)
3. [선택자 종류](#N3)
4. [속성](#N4)

## CSS 소개<a id="N1"></a>
- HTML = 정보 
- CSS = 디자인
- 디자인 분리
  - CSS가 더 효율적임
  - 정보에 집중(전념)
- `<style></style>` 사이에 css 문법 작성

## HTML과 CSS가 만나는 방법<a id="N2"></a>
- `<h1 style="color: red">Hello World</h1>`
- ` <style>h2{color:blue}</style>`

## 선택자 종류<a id="N3"></a>
1. [css cheat sheet](https://www.10bestdesign.com/blog/extensive-css-cheat-sheet--beginners-can-code-like-the-pros/)
2. 선택자와 선언 : 코드 확인
3. 아이디 선택자
   - 딱 하나만 사용
   - `<style>` 태그 안에 #id값 형식
   - `#select{font-size: 50px;}`
   - `<li id="select">CSS</li>` 형식
4. 클래스 선택자
   - 같은 클래스 모두 사용 가능
   - 다른 태그도 그룹핑 해서 묶기 가능
   - `<style>` 태그 안에 .id값 형식
   - `.deactive{text-decoration: line-through;}`
   - `<li class="deactive">HTML</li>`, `<h1 class="deactive">수업의 순서</h1>` 형식
5. 부모 자식 선택자
   - 묶고 싶은 태그만 묶을 때 사용
   - `<style>` 태그 안에 ul li, #lecture>li, ul,ol 등으로 표현 가능
   - ul li : 부모와 자손 관계 
   - #lecture>li : ol 바로 밑에 있는 li에 대해서만, 부모와 자식 관계
   - ul,ol : 대등한 위치(관계)
6. 가상클래스 선택자
   -  클래스처럼 동작하는 것, 맥락적으로 되는 것(각각의 element의 상태에 따라 선택자가 선택 되거나 되지 않는 것)
   - 동급인 경우 css는 뒤쪽에 있는 선언부터 적용
   - 태그:link{} 링크일 때 적용
   - 태그:visited{} 방문한 링크에 적용
   - 태그:hover{} 마우스 올렸을 때 적용
   - 태그:active{} 선택되었을 때 적용
   - 태그:focus{} 선택되었을 때 적용, 맨 밑에 작성

## 속성<a id="N4"></a>
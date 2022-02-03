# CSS 정리 목록
1. [CSS 소개](#N1)
2. [HTML과 CSS가 만나는 방법](#N2)
3. [선택자 종류](#N3)
4. [속성](#N4)
5. [타이포그래피](#N5)
6. [상속](#N6)
7. [캐스케이딩](#N7)
8. [box model](#N8)
9. [포지션](#N9)
10. [flex](#N10)


## CSS 소개<a id="N1"></a>
- HTML = 정보 
- CSS(Cascading Style Sheet) = 디자인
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
- [중요 속성](https://opentutorials.org/module/2367/13357)
- 타이포 그라피, 색상, 박스모델(부피와 관련된 것) 순서대로 가장 많이 사용되는 속성

## 타이포그래피<a id="N5"></a>
1. font-size
   - 단위 : px, em, rem
   - px : 크기 고정, 사용자가 브라우저의 글꼴 크기를 키웠을 때 바뀌지 x
   - em, rem : 크기 가변적, 사용자의 브라우저 설정에 따라 바뀜(글꼴 크기를 키웠을 때 변화 o)
   - rem을 사용 : 폰트크기를 조정할 수 있는 사용자의 권리 존중을 위해
2. color
   - color 방식 : name(green), rgb(0,255,0), hex(#00FF00)
3. text-align
   - 텍스트 위치 지정
   - center, left, right, justify
   - text-align: justify; : 양 옆 간격 균등하게 분배
4. font
   - [font](https://opentutorials.org/module/2367/13361)
   - 5rem/2 -> / : line-height
5. 웹폰트

## 상속<a id="N6"></a>
- 어떤 element의 속해 있는 하위의 element가 그 성질(속성)을 이어 받는 것
- [상속되는 것과 상속되지 않는 것](https://www.w3.org/TR/CSS21/propidx.html)

## 캐스케이딩<a id="N7"></a>
- 사용자, 저자, 웹브라우저 모두 자신이 원하는 디자인 요구 시 우선순위 필요
- 우선순위 : 웹브라우저 < 사용자 < 저자
- 포괄적인 규칙 : 우선순위가 밀림
- !important : 우선순위가 가장 높아짐, 좋은 방법은 x
- 우선순위 : 코드 확인

## box model<a id="N8"></a>
- `border: 10px solid red;`와 같이 한 번에 표현 가능
- padding : box 안쪽 부분
- margin : box 바깥쪽 부분
- width, height는 inline 방식에서는 무시
- box-sizing
  - box-sizing: content-box; : 기본값, content의 크기만큼 너비, 높이 지정
  - box-sizing: border-box; : border의 두께가 다르더라도 border의 경계의 크기 동일 
- `*` : 웹페이지의 등장하는 모든 태그 선택자
- margin 겹침 : 두 margin값 중 더 큰 값이 두 개의 태그 사이의 간격이 됨

## 포지션<a id="N9"></a>
- 각각의 element의 위치를 지정하는 방식
- static
  - offset 무시
  - 원래 있어야하는 곳에 정적으로 존재
- relative
  - 상대적인 위치에 존재
  - position type: relative 지정 시 offset 사용 가능
- absolute
  - html을 기준으로 위치 지정
  - 부모와 별개(부모의 자식이 아닌것처럼) -> 크기 등 직접 지정해줘야함
  - 부모의 position type이 static이면 무시하다가 static이 아닌 position type이 나오면 그 부모의 위치를 기준으로 offset값을 지정
- fixed
  - absolute와 비슷
  - 부모가 없어지기 때문에 자기 content 크기가 됨
  - 부모 element의 크기는 자식 element의 크기를 포함하지 x

## flex<a id="N10"></a>
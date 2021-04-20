# 오늘
- 간단히 JavaScript로 주간모드와 야간모드를 적용시키는 실습을 했다. 이미 만들어두었던 동요 웹페이지 예제에 덧붙여 만들었는데 CSS가 말썽이었다.
- 버튼의 위치 때문에 CSS로 border를 그어놓은 부분이 꼬이게 되고 이것을 고치려고 시도하다가 선택자를 잘못 건들여서 이전에 만들어두었던 것들까지 꼬이는 문제가 발생했다.
# TIL
- JavaScript로 CSS의 선택자를 지정
  - document.querySelector('선택자') : 단순히 번역한다면 문서에 선택자를 질문한다 정도가 된다, 괄호 안에는 반드시 작은 따옴표가 들어가야 한다.(큰 따옴표로 했더니 안됐다.)
---
- JavaScript로 CSS의 style을 지정
  - document.querySelector('선택자').style : CSS를 시작한다는 의미의 ```<style>``` 태그와 같은 역할
---
-  JavaScript로 CSS의 속성을 지정
    - document.querySelector('선택자').style.color='...' : CSS에서와 같이 폰트의 색상은 color로 쓴다, 마찬가지로 반드시 작은 따옴표로 색상을 적어주어야 한다.
    - document.querySelector('선택자').style.backgroundColor='...' : CSS에서는 background-color이지만 JavaScript에서는 다르게 쓰인다, 마찬가지로 작은 따옴표를 사용해야 한다.
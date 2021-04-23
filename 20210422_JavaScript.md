# 오늘
- 오늘은 JavaScript의 함수, 메소드, 객체에 대하여 공부했다. 객체에 대한 내용은 내일 마무리 지어 한 번에 정리할 예정이다.
# TIL
- 함수
  - 의의 : 코드의 재사용과 유지 보수에 유용하다. 또한 중복의 제거에도 효과적이다.
  - 함수의 선언 : ```<head>``` 안에 ```<script>``` 태그를 적은 뒤 그 안에 선언해야 한다.
  - function 함수명(매개변수){...}: 함수를 선언하기 위해서는 함수명 앞에 function을 적어주어야 한다. 매개변수는 0개 이상일 수 있으며 매개변수 간의 구분은 콤마로 한다.
  - return : 결과값을 되돌려준다.
---
- 메소드
  - 의미 : 어떠한 객체 아래에 있는 함수를 메소드라 일컫는다.
---
- JavaScript의 this와 self
  - this : 현재 자기 자신을 참조하기 위한 속성이다.
  - self : 전역 객체를 참조하기 위한 속성이다.
---
- 함수 예시
  - ```
    <script>
    function 함수명(매개변수) {
      var bodyTarget = document.querySelector('body')
      bodyTarget.style.backgroundColor=매개변수;
    }
    </script>
    ```
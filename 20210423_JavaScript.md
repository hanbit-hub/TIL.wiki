# 오늘
- 객체에 대하여 공부했다. 객체는 배열과 다르게 순서 없이 데이터를 저장한다는 점이 인상 깊었다.
# TIL
- 객체
  - Property : 객체에 소속된 변수
  - Method : 객체에 소속된 함수
---
- 객체에 변수를 지정
  - ```
    <script>
      var 객체명 = {
        "key값" : "data값",
        "key값" : "data값"
      };
    </script>
    ```
---
- 객체에 변수를 추가하는 방법
  - ```객체명.key값 = "data값";``` : key값에 띄어쓰기가 없을 경우
  - ```객체명["key값"] = "data값";``` : key값에 띄어쓰기가 있을 경우
---
-Iterate(객체의 반복문)
  - ```
    <script>
      for<var key in 객체명> {
        document.write(key+'<br>');    //객체 안의 key값들을 나열
        document.write(객체명[key]+'<br>');    //객체 안의 data값들을 나열(객체명이 적혀있기 때문에 하드코딩)
      }
    </script>
    ```
---
- 객체에 함수를 지정
  - ```
    <script>
      var 객체명.함수명 = function(){
        for <var key in this>{
          document.write(key + ' : ' + this[key] + '<br>');    //객체명이 수정될 경우를 대비하여 객체명 대신 this를 사용
        }
      }
    </script>
    ```
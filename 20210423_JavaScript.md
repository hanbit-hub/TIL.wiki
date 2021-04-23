# 오늘
- 객체에 대하여 공부했다. 객체는 배열과 다르게 순서 없이 데이터를 저장한다는 점이 인상 깊었다.
# TIL
- 객체 사용법
  - ```
    <script>
      var 객체명 = {
        "key값" : "data값",
        "key값" : "data값"
      };
    </script>
    ```
---
- 객체를 추가하는 방법
  - ```객체명.key값 = "data값";``` : key값에 띄어쓰기가 없을 경우
  - ```객체명["key값"] = "data값";``` : key값에 띄어쓰기가 있을 경우
---
-Iterate(객체의 반복문)
  - ```
    <script>
      for<var key in 객체명> {
        document.write(key+'<br>');    //객체 안의 key값들을 나열
        document.write(객체명[key]+'<br>');    //객체 안의 data값들을 나열
      }
    </script>
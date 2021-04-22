# 오늘
- 배열과 반복문에 대하여 공부했다.
# TIL
- while문
  - ```while(조건){반복할 내용}``` : 조건에는 횟수가 들어가며 조건이 충족되는 한 반복이 이루어진다.
---
- 배열
  - ```배열명.length``` : 해당 배열의 길이를 숫자로 알려준다.
  - 주의 : 배열의 인덱스는 0부터 시작하기 때문에 마지막 인덱스는 length-1이다.
---
- JavaScript
  - ```document.querySelectorAll('...')``` : '...'에 부합하는 선택자를 모두 가져온다.(배열과 흡사한 형태로 가져옴)
  - ```document.querySelector('...')``` : '...'에 부합하는 선택자 중 0번째 인덱스를 가져온다.
---
- while문, 배열, if문의 활용 예시
  - ```
    i = 0;
    aTag = document.querySelectorAll('a')
    while(i < aTag.length) {
      if(i === 0) {
        aTag[i].style.color=head;
        i++;
      }
      else {
        aTag[i].style.color=list;
        i++;
      }
    ```
# 주제: absolute는 “부모”가 아니라 “기준점(anchor)”을 찾는다

## ❌ 문제 상황

배지를 카드 우측 상단에 붙이고 싶어서 `position: absolute; top/right`를 줬다.  
그런데 배지가 카드가 아니라 페이지 구석(또는 예상 밖 위치)으로 튄다.

## ❓ 생각해볼 것

- absolute의 top/right는 “무엇을 기준으로” 계산되는가?
- “부모”가 기준이 아니라는 말은 무슨 뜻인가?

## ✅ 해결

absolute는 “가장 가까운 positioned(= position이 static이 아닌) 조상”을 기준으로 좌표를 계산한다.  
기준이 없다면 더 위(최종적으로는 viewport/초기 컨테이닝 블록)까지 올라가서 기준을 잡는다.

그래서 카드에 `position: relative`를 부여해 기준점(anchor)을 만든다.

## 🧠 정리

- absolute는 “부모”가 아니라 “기준점이 되는 조상”을 찾는다.
- relative는 이동이 목적이 아니라 기준점 선언으로 자주 쓰인다.
- position 문제는 결국 “좌표의 기준이 무엇인가” 문제다.

### 참고: relative는 왜 필요할까?

`position: relative`를 주어도  
top/left를 지정하지 않으면 요소는 눈에 보이게 움직이지 않는다.

하지만 이 선언만으로도  
해당 요소는 **absolute 요소의 좌표 기준점(anchor)**이 된다.

그래서 relative는  
“이동 속성”이라기보다 **기준점 선언**으로 자주 사용된다.

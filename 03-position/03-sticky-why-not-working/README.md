# 주제: sticky는 왜 안 붙는가

## ❌ 문제 상황

`position: sticky; top: 0`을 줬는데,
요소가 스크롤 시 전혀 고정되지 않는다.

## ❓ 생각해볼 것

- sticky는 viewport 기준일까?
- 이 요소는 어떤 스크롤 컨테이너 안에 있는가?

## ✅ 해결

sticky는 viewport가 아니라
**가장 가까운 스크롤 컨테이너**를 기준으로 동작한다.

부모나 조상 요소에 `overflow: hidden`이 있으면,
sticky는 기준을 잡지 못하고 동작하지 않는다.

그래서 sticky가 안 될 때는
position보다 먼저 overflow를 확인해야 한다.

## 🧠 정리

- sticky는 “조건부 fixed”다.
- 기준은 viewport가 아니라 스크롤 컨테이너다.
- overflow는 sticky의 동작을 차단할 수 있다.

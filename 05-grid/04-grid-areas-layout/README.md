# 주제: grid-template-areas로 레이아웃을 선언하기

## ❌ 문제 상황

Grid를 좌표(grid-row/grid-column)로 배치하면 동작은 한다.
하지만 레이아웃이 “한 눈에 읽히지 않는다”.

## ❓ 생각해볼 것

- 이 레이아웃을 지금 처음 보는 사람이 이해할 수 있을까?
- 수정할 때 실수할 여지가 큰 방식은 무엇일까?

## ✅ 해결

Grid는 영역(areas)을 선언할 수 있다.

```css
grid-template-areas:
  "header  header"
  "sidebar main"
  "footer  footer";
```

그리고 각 요소는 이름으로 배치한다.

```css
.header {
  grid-area: header;
}
```

## 🧠 정리

- 좌표 배치는 동작하지만 “읽기”가 어렵다
- areas는 레이아웃을 문서처럼 선언한다

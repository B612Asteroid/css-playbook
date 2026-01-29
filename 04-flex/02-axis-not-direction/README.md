# 주제: Flex는 방향이 아니라 축(axis)으로 정렬한다

## ❌ 문제 상황

세로 가운데 정렬을 하고 싶어서 `justify-content: center`를 줬는데,
세로 가운데 정렬이 되지 않는다.

## ❓ 생각해볼 것

- 지금 main axis는 무엇인가?
- `justify-content`는 어떤 축을 정렬하는가?

## ✅ 핵심 개념

Flex의 정렬은 “왼쪽/오른쪽/위/아래”가 아니라:

- main axis (주축)
- cross axis (교차축)

을 기준으로 동작한다.

## ✅ 해결

- `justify-content`는 main axis 정렬
- `align-items`는 cross axis 정렬

```css
.container {
  display: flex;
  justify-content: center; /* main axis */
  align-items: center; /* cross axis */
}
```

## 🧠 정리

- Flex는 방향이 아니라 축으로 사고해야 한다
- justify/align은 역할이 다르다 (주축 vs 교차축)
- 축은 flex-direction에 따라 바뀐다

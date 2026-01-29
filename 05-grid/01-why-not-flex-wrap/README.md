# 주제: flex-wrap은 왜 그리드가 될 수 없는가

## ❌ 착각

flex-wrap으로 줄이 생기면
그리드처럼 배치된다고 생각한다.

## 실제로 벌어지는 일

- flex는 줄(line) 단위로만 사고한다
- 행(row)이라는 개념이 없다
- 한 줄의 높이가 다음 줄 배치에 영향을 준다

즉, **2차원 관계가 없다**.

## ✅ Grid의 접근

Grid는 요소를 정렬하지 않는다.
컨테이너를 먼저 격자(행/열)로 나눈다.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}
```

## 🧠 정리

- flex-wrap은 “줄 바꿈”이지 “그리드”가 아니다
- 그리드는 행/열의 관계를 선언한다
- 레이아웃이 2차원이라면 Grid가 맞다

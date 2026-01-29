# 주제: Flex에서 width는 “보장”이 아니다

## ❌ 문제 상황

flex 컨테이너 안에서 아이템에 `width: 200px`를 줬다.
그런데 실제 렌더링 폭이 200으로 “고정”되지 않는다.

## ❓ 생각해볼 것

- flex item은 공간이 부족할 때 어떤 기본 동작을 하는가?
- width는 flex의 크기 계산에서 어떤 역할을 하는가?

## ✅ 핵심 개념

Flex는 크기를 이렇게 결정한다:

- flex-basis: 기본 크기(계산의 출발점)
- flex-shrink: 공간이 부족할 때 줄어들 수 있는가
- flex-grow: 공간이 남을 때 늘어날 수 있는가

즉, flex는 “분배 시스템”이다.

## ✅ 해결 (고정 폭을 원한다면)

고정 폭이 필요하면 flex 시스템이 이해하는 방식으로 선언한다.

```css
.item {
  flex: 0 0 200px; /* grow=0, shrink=0, basis=200 */
}
```

## 🧠 정리

- Flex에서 width는 힌트처럼 취급될 수 있다
- 실제 크기는 basis/shrink/grow가 결정한다
- 고정 폭은 flex(또는 basis/shrink 설정)로 선언하는 게 정확하다

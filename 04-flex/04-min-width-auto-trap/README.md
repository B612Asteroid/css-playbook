# 주제: Flex에서 ellipsis가 안 먹는 이유 (min-width 트랩)

## ❌ 문제 상황

flex 컨테이너 안에서 텍스트에 ellipsis(…)
설정을 했는데도 기대처럼 줄어들지 않는 것처럼 보인다.

## ❓ 생각해볼 것

- flex item의 기본 `min-width`는 무엇인가?
- “줄어들 수 있다(shrink=1)”와 “줄어들면 안 된다(min-width)”가 충돌하면 누가 이길까?

## ✅ 핵심 개념

flex item은 기본적으로 `min-width: auto`이다.
이 값은 보통 “콘텐츠의 최소 폭”을 최소치로 잡아버려서,
요소가 콘텐츠 폭 이하로 충분히 줄어들지 못하게 만든다.

그래서 ellipsis를 걸어도,
줄어들어야 할 폭 자체가 확보되지 않으면 “…”가 기대처럼 보이지 않는다.

## ✅ 해결

flex item에 `min-width: 0`을 선언해서
“콘텐츠보다 더 줄어들 수 있음”을 허용한다.

```css
.card {
  min-width: 0;
}
```

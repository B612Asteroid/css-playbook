# 07-04 Ellipsis — 말줄임은 “텍스트 기술”이 아니라 “구조 조건”이다

## 문제

ellipsis(…) 3종 세트를 썼는데도
실무에서는 가끔 “…”가 동작하지 않는다.

```css
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
```

### 핵심

ellipsis가 보이려면
텍스트가 “줄어들 공간”을 가져야 한다.

flex 컨텍스트에서는
요소의 기본값 min-width: auto 때문에
줄어들지 못하는 상황이 자주 생긴다.

## 해결

flex item에 min-width: 0을 선언해서
“줄어들 수 있음”을 허용한다.

```css
.flex-item {
  min-width: 0;
}
```

## 정리

- ellipsis 3종 세트는 기본기
- “…”가 안 보이면 텍스트가 아니라 구조를 의심
- flex에서는 min-width: 0이 자주 필요하다

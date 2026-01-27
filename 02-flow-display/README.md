# 02-flow-display — 요소는 어떻게 흘러가는가

이 챕터는 display 속성을 “정렬 옵션”으로 배우지 않는다.  
**브라우저가 요소를 배치하는 기본 흐름**을 이해하는 것이 목적이다.

---

## 이 챕터에서 다루는 것

- inline 요소에 width/height가 왜 안 먹는가
- block 요소가 기본적으로 세로로 쌓이는 이유
- display는 “모양”이 아니라 “배치 규칙”이라는 사실

---

## 핵심 관점

> display는 스타일 옵션이 아니라  
> **이 요소가 레이아웃 계산에 참여하는 방식**을 정의한다.

---

## 읽는 순서

1. `01-inline-width`
   - “width 줬는데 왜 안 바뀌지?”의 정체

2. `02-block-flow-stack`
   - block 요소가 세로로 쌓이는 이유

## HTML 요소의 기본 display 값

HTML 요소는 태그마다 기본 display 값이 정해져 있다.
CSS에서 display를 선언하지 않아도,
브라우저는 이미 이 값을 기준으로 레이아웃을 계산한다.

| 요소    | 기본 display |
| ------- | ------------ |
| div     | block        |
| p       | block        |
| h1 ~ h6 | block        |
| ul / ol | block        |
| li      | list-item    |
| span    | inline       |
| a       | inline       |
| img     | inline       |
| button  | inline-block |
| input   | inline-block |

# 주제: inline 요소에 width가 안 먹는 이유

## ❌ 문제 상황

inline 요소(span)에 width를 줬는데,
요소의 폭이 글자 길이만큼만 잡힌다.

## ❓ 생각해볼 것

- inline 요소는 레이아웃에서 어떤 취급을 받는가?
- 글자와 박스의 차이는 무엇일까?

## ✅ 해결

- span의 기본 display는 inline이다
- inline 요소는 글자 흐름의 일부라 width/height 개념이 없다

`display: inline-block`을 사용하면,
inline 흐름을 유지하면서도 박스 크기를 가질 수 있다.

## 🧠 정리

- inline은 박스가 아니라 “글자”에 가깝다.
- width/height는 박스 개념이 있어야 의미가 있다.
- display는 요소의 배치 참여 방식을 바꾼다.

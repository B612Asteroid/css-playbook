# 07-typography-spacing — 읽히는 UI의 기본

이 파트는 레이아웃을 가르치지 않는다.
컴포넌트를 만들기 전에, 글자와 여백의 기본 규칙을 잡는 구간이다.

- 글자가 읽히려면 어떤 조건이 필요한가
- 여백은 어디서, 어떤 단위로 쌓아야 하는가
- 왜 line-height를 레이아웃 도구로 쓰면 터지는가

여기서 목표는 “예쁘게”가 아니라, 안 깨지는 기본값을 만드는 것.

---

## 이 파트의 핵심 규칙 3개

1. 본문 텍스트는 line-height를 적극적으로 쓴다
   - 읽히는 UI의 핵심
2. 컴포넌트 높이는 line-height로 맞추지 않는다

   - 버튼/뱃지/탭 같은 건 min-height + padding + 정렬로 맞춘다

3. spacing은 ‘스케일(단위)’을 만든다

   - 3px/7px/11px 같은 랜덤 여백을 금지
   - 4/8/12/16/24… 처럼 계단을 만든다

---

## 모듈 구성

1. 01-font-basics
   - font-size, font-weight, line-height 감각
2. 02-line-height-do-not-layout
   - line-height는 “줄 박스”의 높이
   - 레이아웃 맞추는 용도로 쓰면 왜 위험한지
3. 03-spacing-scale
   - margin/padding을 랜덤으로 쓰지 않기
   - spacing scale(예: 4px 단위) 만들기
4. 04-text-truncation-ellipsis
   - 한 줄/여러 줄 말줄임의 기본
   - 언제 ellipsis가 안 먹는지(overflow/min-width 힌트)

---

다음 파트로의 연결

07에서 텍스트/여백의 기본을 잡고 나면,
08(components-patterns)에서 카드/버튼/리스트/모달을 만들 때
매번 같은 고민(여백/글자/높이)을 반복하지 않게 된다.

컴포넌트는 레이아웃보다 먼저
읽히는 기본값이 있어야 버틴다.

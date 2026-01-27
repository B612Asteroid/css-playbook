# 주제: Box Model / border-box

## ❌ 문제 상황

width를 320px로 잡았는데, padding/border 때문에 실제 렌더링 폭이 더 커져서 박스가 삐져나간다.

## ❓ 생각해볼 것 (2개 이하)

- CSS의 `width`는 “어떤 영역(content/padding/border)”을 기준으로 계산될까?
- padding/border가 늘어나면, 최종 박스 크기는 어떻게 변할까?

## ✅ 해결

`box-sizing: border-box`를 사용하면 `width`를 “최종 외곽 크기”로 취급한다.  
즉 padding/border는 width 안쪽으로 포함된다.

## 🧠 정리 (3줄)

- 기본값(`content-box`)에서 width는 content만 의미한다.
- padding/border는 width 바깥으로 더해져 최종 크기가 커진다.
- “딱 맞는 레이아웃”이 필요하면 border-box로 계산 기준을 바꿔라.

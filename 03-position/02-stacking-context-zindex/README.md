# 주제: z-index는 숫자가 아니라 “stacking context” 문제다

## ❌ 문제 상황

z-index를 9999까지 줬는데도,
요소가 다른 요소 뒤에 가려진다.

## ❓ 생각해볼 것

- z-index는 언제 서로 비교될 수 있을까?
- “같은 stacking context”란 무슨 뜻일까?

### stacking context란 무엇인가?

stacking context는
z-index가 서로 비교되는 “범위”다.

같은 stacking context 안에 있는 요소들만
z-index 값을 기준으로 위아래가 결정된다.

서로 다른 stacking context에 속한 요소들은
z-index 숫자가 아무리 커도
서로 직접 비교되지 않는다.

## ✅ 해결

z-index는 **같은 stacking context 안에서만** 의미가 있다.

position, z-index, transform, opacity 등은
새로운 stacking context를 만들 수 있다.
서로 다른 context에 속한 요소들은
숫자가 아무리 커도 직접 비교되지 않는다.

그래서, stacking context를 생성하지 않고, 상위 context를 바라볼 수 있도록
`position: static`; 옵션을 사용해줘야 하는 것이다.

정리하면 다음과 같다.

```text
# position: relative; 상태
wrapper (stacking context)
└─ card (❗ stacking context 생성됨)
   └─ badge (z-index 9999)

# postion: static; 상태
wrapper (stacking context)
├─ overlay (z-index 1)
└─ card (stacking context ❌)
   └─ badge (z-index 2)
```

## 🧠 정리

- z-index는 전역 숫자 우선순위가 아니다.
- stacking context가 다르면 비교 대상이 아니다.
- “z-index가 안 먹는다”는 말의 대부분은
  context를 잘못 만든 문제다.

# CSS Playbook (Broken → Fixed)

이 레포는 CSS를 “암기”가 아니라 “원인-결과 추론”으로 학습하기 위한 예제 교본이다.

## 사용법

- 각 폴더에는 아래 3개 파일이 있다.
  - `broken.html` : 일부러 깨진 예제
  - `fixed.html` : 고친 예제
  - `README.md` : 문제/질문/핵심 정리

## 학습 순서

1. broken을 열고 “왜 깨졌는지”를 말로 설명한다
2. README의 질문에 답을 가설로 세운다
3. 브라우저 등을 열어 CSS를 수정해본다. `(매우 중요)`
4. fixed를 열어 내가 수정한 값과 답이 서로 일치하는지 비교한다. (정답은 없으므로, 어느게 더 상황에 맞는지 생각해본다.)
5. 고친 이유를 3줄로 요약하여 메모한다.

## 규칙

- HTML/CSS만 사용 (JS 금지)
- 한 예제 = 한 메시지 (개념 섞지 말기)
- fixed는 보통 3~10줄 수정으로 끝내기

### 구조 설명

```
css-playbook/
├─ README.md                       # 전체 가이드 + 학습법 + 실행법
├─ _template/                      # 모듈 템플릿(복사해서 쓰기)
│  ├─ broken.html
│  ├─ fixed.html
│  └─ README.md
├─ 00-basics/                      # 브라우저 기본 동작
├─ 01-box-model/
├─ 02-flow-display/
├─ 03-position-stacking/
├─ 04-flex/
├─ 05-grid/
├─ 06-responsive/
├─ 07-typography-spacing/
├─ 08-components-patterns/
└─ 09-debugging-checklist/
```

1. 00-basics/ 내용을 읽고 전체적인 CSS에 대해 파악한다.
2. 01- 부터 진행하며 감을 익히는데 집중한다.
   - 진행 시, 해당 현상이나 CSS 옵션에 대해 이해하지 못할 경우 [https://developer.mozilla.org/ko/docs/Web/CSS](https://developer.mozilla.org/ko/docs/Web/CSS) 를 확인하여 각 옵션에 대한 설명을 이해한다.
3. 현업 CSS를 분석하며(LMS, 지원센터, 문항 등) 진행한다.

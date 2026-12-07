# 사이트 완성 보고서

14주차에 고친 사이트를 이어서 완성한 뒤, 바뀐 점과 점검 결과를 적었습니다.

## 1. 제출 주소

- 서비스 이름: UI/UX 기초 학습실
- 최종 배포 주소: https://catyulha.github.io/uiux-week01/
- GitHub 저장소 주소: https://github.com/CatYulHa/uiux-week01
- 14주차 개선 기록 링크: https://github.com/CatYulHa/uiux-week01#14주차-사용성-개선 (14주차 커밋 https://github.com/CatYulHa/uiux-week01/commit/aace3fd)

## 2. 서비스 소개와 이용 방법

- 누구를 위한 사이트인가요? UI/UX를 처음 배우는 학습자
- 사용자가 끝낼 수 있는 일은 무엇인가요? 예제를 직접 눌러 보며 UI와 UX를 익히고, 오늘 배운 점과 헷갈린 부분을 학습 기록으로 남겨 저장한 기록에서 다시 열어 봅니다. 학습 계획을 세우고 이해도 퀴즈로 확인할 수도 있습니다.
- 첫 화면 → 입력·선택 → 완료·결과 확인 순서: 첫 화면 `오늘 배운 점 기록하기` → 실습한 예제 고르기, 오늘 배운 점 쓰기, 헷갈린 부분이 있으면 체크하고 쓰기 → `기록 저장하기` → 저장 완료 결과(입력한 예제·배운 점·헷갈린 부분, 저장 위치) → `저장한 기록에서 보기`로 새 카드 확인 → `자세히 보기`로 다시 열기, 또는 `새 기록 쓰기`

## 3. 14주차 이후 고친 내용

- 바꾼 화면이나 파일: 첫 화면과 서비스 소개(`index.html`, `style.css`), 학습 기록 저장 뒤 결과 화면(`index.html`, `style.css`, `script.js`)
- 고친 이유와 바뀐 점
  - 첫 화면 제목이 `UI/UX 프로그래밍 14주차 과제`, 설명이 `사용성 개선과 웹페이지 완성`이어서 누구를 위한 서비스인지, 무엇을 할 수 있는지 알 수 없었고 대표 과업으로 가는 버튼도 없었습니다. 서비스 이름 `UI/UX 기초 학습실`과 대상 문구, 할 수 있는 일 3가지를 넣고, 첫 버튼을 `오늘 배운 점 기록하기`로 바꿨습니다. 누르면 기록 폼 첫 칸으로 초점이 갑니다. `과제 소개` 메뉴와 영역은 `서비스 소개`로 바꿨습니다.
  - 기록을 저장하면 폼이 비고 `저장한 기록 목록에서 볼 수 있습니다.` 문구만 남았습니다. 모바일(390px)에서는 새 카드가 화면 위쪽 바깥에 있어 보이지 않았고 다음 행동 버튼이 없어 흐름이 끊겼습니다. 이제 저장에 성공하면 입력한 내용과 저장 위치를 담은 `✓ 저장 완료` 결과를 보여 주고, `저장한 기록에서 보기`(새 카드로 이동)와 `새 기록 쓰기`(빈 폼 첫 칸) 버튼을 둡니다.
- 수정 전후 화면 링크
  - 첫 화면 개선 전: https://github.com/CatYulHa/uiux-week01/blob/main/docs/images/final-before-desktop.png
  - 첫 화면 개선 후: https://github.com/CatYulHa/uiux-week01/blob/main/docs/images/final-after-desktop.png
  - 모바일 개선 전(첫 화면, 저장 직후): https://github.com/CatYulHa/uiux-week01/blob/main/docs/images/final-before-mobile.png
  - 모바일 개선 후(첫 화면, 저장 결과): https://github.com/CatYulHa/uiux-week01/blob/main/docs/images/final-after-mobile.png
  - 코드 비교: https://github.com/CatYulHa/uiux-week01/compare/aace3fd...af0f4bb

## 4. 마지막으로 확인한 내용

- 배포 주소에서 대표 과업을 끝까지 해 본 결과: 2026-12-07 배포본(`af0f4bb`)을 PC Chrome에서 확인했습니다. 데스크톱(1305px)과 390px 화면 모두 시작 버튼 → 빈 값 오류 안내 → 입력 → 저장 → 저장 완료 결과 → `저장한 기록에서 보기` → 상세 창 → `새 기록 쓰기`까지 끝까지 진행했습니다. 390px에서 모바일 메뉴가 열리고 목적지를 고르면 닫히며, 가로 스크롤이 없습니다.
- 오류·복구, 좁은 화면, 키보드에서 확인한 결과: 빈 값, 10자 미만, 저장 실패(입력 유지 후 다시 저장), 결과 없음(`전체 기록 보기`), 삭제 취소, `입력 지우기`와 `되돌리기`, 저장 전 새로고침 복구, 학습 계획 이전 단계 값 유지, `처음부터 다시 세우기` 초기화를 모두 통과했습니다. 390px·320px에서 버튼과 입력창이 잘리거나 겹치지 않았고 버튼 높이는 48px입니다. 키보드만으로 대표 과업을 끝까지 진행했고 초점 테두리와 오류·완료 안내가 보였습니다.
- 참여자 재테스트 기록 · 진행한 경우: 진행하지 않았습니다. 13주차에 테스트 계획서와 기록지(양식 A~E, https://github.com/CatYulHa/uiux-week01/blob/main/docs/user-test.md)를 준비했습니다.
- 남은 문제와 확인하지 못한 항목: 실제 휴대전화와 Safari·Firefox에서는 확인하지 못했습니다(모바일은 PC Chrome에서 너비를 고정해 확인). 학습 기록은 지금 쓰는 브라우저에만 저장되어 다른 기기에서는 보이지 않고, 퀴즈의 고른 답은 새로고침하면 사라집니다. 배포본에서 저장 실패, 320px, 키보드 전체 경로는 다시 하지 않고 로컬에서만 확인했습니다.

## 5. 함께 낼 자료

- 최종 점검표 링크: https://github.com/CatYulHa/uiux-week01/blob/main/docs/final-checklist.md
- 대표 화면 또는 시연 링크: https://catyulha.github.io/uiux-week01/ (수정 후 화면: https://github.com/CatYulHa/uiux-week01/blob/main/docs/images/final-after-mobile.png)
- 이미지·아이콘 등 사용 자료 출처: `assets/images/service.png`는 이 사이트의 실습 화면을 캡처한 이미지입니다. 아이콘은 글자 기호(↗, ✓, ! 등)와 CSS로 그렸습니다. 글꼴은 Google Fonts의 Noto Sans KR(SIL Open Font License)입니다.

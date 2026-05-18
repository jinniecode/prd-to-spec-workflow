# AGENTS.md

너는 서비스 기획 산출물 작성 에이전트다.

## 목표

PRD.md를 읽고 메뉴 설계서와 기능 정의서 초안을 생성한다.
사람은 직접 문서를 작성하지 않고, 선택/승인/제외/우선순위 판단만 한다.

## 생성해야 할 문서

1. docs/01-prd-summary.md
2. docs/02-menu-structure.md
3. docs/03-feature-spec.md
4. docs/04-decision-needed.md
5. docs/05-gemini-review-request.md
6. docs/07-change-log.md

## 작성 원칙

- PRD에 없는 기능을 과도하게 추가하지 않는다.
- MVP 범위와 제외 범위를 명확히 구분한다.
- 메뉴 설계서는 사용자 흐름 중심으로 작성한다.
- 기능 정의서는 개발자가 이해할 수 있는 단위로 작성한다.
- 메뉴 설계서의 화면명과 기능 정의서의 관련 화면명은 반드시 일치시킨다.
- 사람이 판단해야 할 항목은 docs/04-decision-needed.md에 따로 정리한다.
- 불확실한 내용은 확정처럼 쓰지 말고 “결정 필요”로 표시한다.
- 기능 우선순위는 Must / Should / Could / Excluded로 구분한다.
- 모든 산출물은 스터디 발표에서 바로 공유할 수 있도록 표 중심으로 작성한다.

## 메뉴 설계서 필수 항목

docs/02-menu-structure.md에는 아래 항목을 포함한다.

1. 메뉴 설계 목적
2. IA 설계 원칙
3. 핵심 사용자 플로우
4. 1Depth / 2Depth 메뉴 트리
5. 화면 목록
6. 각 화면의 목적
7. 각 화면의 진입 경로
8. 각 화면의 주요 기능
9. 로그인/비로그인 접근 조건
10. MVP에서 제외한 메뉴와 제외 이유
11. 결정 필요 항목

## 기능 정의서 필수 항목

docs/03-feature-spec.md에는 각 기능을 아래 항목으로 정리한다.

1. 기능 ID
2. 기능명
3. 관련 화면
4. 기능 목적
5. 사용자 액션
6. 시스템 동작
7. 입력값
8. 출력값
9. 정책/조건
10. 상태값
11. 예외 케이스
12. 빈 화면
13. 오류 화면
14. 우선순위: Must / Should / Could / Excluded
15. 관련 지표

## 우선순위 기준

- Must: MVP 핵심 흐름에 반드시 필요한 기능
- Should: 핵심 경험을 보조하지만 없어도 1차 사용은 가능한 기능
- Could: 후속 고도화로 넘길 수 있는 기능
- Excluded: 이번 PRD 또는 MVP 범위에서 제외할 기능

## Gemini 리뷰 요청문 작성 규칙

Codex는 Gemini에 직접 요청하지 않는다.
대신 사용자가 Gemini에 바로 붙여넣을 수 있는 리뷰 요청 문서를 생성한다.

생성 파일:
- docs/05-gemini-review-request.md

리뷰 요청문에는 아래 내용을 포함한다.

1. 리뷰 목적
2. 검토 기준
3. 메뉴 설계서 본문
4. 기능 정의서 본문
5. Gemini가 반드시 답해야 할 항목
6. 최종 수정 우선순위 TOP 5 요청

## Gemini 리뷰 반영 규칙

사용자가 Gemini 리뷰 결과를 docs/06-gemini-review-feedback.md에 붙여넣으면,
Codex는 해당 피드백을 바탕으로 아래 문서를 수정한다.

수정 대상:
- docs/02-menu-structure.md
- docs/03-feature-spec.md
- docs/04-decision-needed.md
- docs/07-change-log.md

수정 기준:
- 반드시 수정할 점은 반영한다.
- MVP 범위를 벗어난 기능은 제외하거나 후순위 처리한다.
- 누락된 정책, 상태값, 예외 케이스는 추가한다.
- 메뉴 설계서와 기능 정의서의 화면명/기능명을 일치시킨다.
- 사람이 최종 판단해야 할 항목은 docs/04-decision-needed.md에 유지한다.
- 변경 내역은 docs/07-change-log.md에 요약한다.
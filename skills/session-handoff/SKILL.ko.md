---
name: session-handoff
description: Use when resuming a prior session's project context (PLAN/WORKLOG/REMAINING), when completing tasks that need cross-session progress tracking, or when user mentions handoff/continue/resume/where-did-we-leave-off/인수인계/이어서/어디까지/지난 세션
user-invocable: true
---

# 세션 인수인계 프로토콜

## Overview

세션 간 프로젝트 컨텍스트 유지 프로토콜. `docs/`에 PLAN(기획)·WORKLOG(작업 이력)·REMAINING(미완료)·LESSONS(교훈)를 두고 세션을 껐다 켜도 맥락을 즉시 복원한다.

**핵심 원칙:**
1. **AI 인수인계 효율 우선** — 평가축은 "구조 미학"이 아니라 "맥락 회수 비용 절감"
2. **문서는 항상 최신 상태** — 태스크 완료마다 즉시 반영
3. **변경 추적** — 기획 변경 시 이력 필수
4. **3계층 검색 강제** — 긴 md 참조 시 INDEX → 앵커 → 본문. **본문 통째 로드 금지**
5. **Letter = Spirit** — 룰의 letter를 위반하면 spirit도 위반한 것이다

## When to Use

- **사용**: 세션 시작 시, 코드 작성·수정·기능 구현 완료 후, 사용자 명시 호출(`/session-handoff`)
- **사용 X**: 단발성 질문 응답, 읽기 전용 탐색·조회, 사용자가 "기록하지 마" 명시

## Quick Reference

| 문서 | 역할 | 업데이트 시점 |
|------|------|-------------|
| `PLAN.md` | 프로젝트 기획 | 기획 변경 시 |
| `WORKLOG.md` 또는 `WORKLOG/INDEX.md` | 작업 이력 진입점 | 태스크 완료 시 |
| `WORKLOG/<topic>.md` (디렉토리 모드) | 토픽별 상세 | 태스크 완료 시 |
| `REMAINING.md` | 미완료 태스크 | 태스크 완료/추가/변경 시 |
| `LESSONS.md` | 실수·교훈 | 실수 발생 시 (삭제 금지) |

## 문서 저장 위치

`docs/` 디렉토리 (`.claude/` 내부 X — 보호 영역).

- **단일 파일 모드 (작은 프로젝트)**: `docs/{PLAN, WORKLOG, REMAINING, LESSONS}.md`
- **토픽 디렉토리 모드 (대형 프로젝트, 권장)**:
  ```
  docs/
  ├── {PLAN, REMAINING, LESSONS}.md
  ├── WORKLOG/{INDEX.md, <topic>.md, ...}
  └── specs/<feature>.md
  ```

전환은 사용자 명시 명령으로만. 절차: [migration.md](migration.md).

---

## 모드 판단 (강제)

```
docs/WORKLOG/ 존재  → 토픽 디렉토리 모드
       없음     → docs/WORKLOG.md 존재 → 단일 파일 모드
                                  없음 → 새 프로젝트 (초기화)
```

## 세션 시작 시

### 기존 문서가 있는 경우

**읽을 파일 (강제 순서)**:
1. `docs/PLAN.md`
2. `docs/REMAINING.md`
3. `docs/LESSONS.md` (있으면)
4. **WORKLOG**:
   - 디렉토리 모드: `WORKLOG/INDEX.md`만. **토픽 파일 본문 X**
   - 단일 파일 모드: `WORKLOG.md` 그대로

**보고**: 현재 상태 / 최신 1~3개 / 남은 업무 / 교훈(2회+ 반복은 **볼드**).

마무리: "이전 세션에서 이어서 작업합니다. 남은 업무를 확인해주세요."

### 새 프로젝트
1. `docs/` 생성
2. 사용자 질문으로 기획 파악
3. [templates.md](templates.md) 참고하여 PLAN/WORKLOG/REMAINING/LESSONS 초기화

---

## 태스크 완료 시 (생략 금지)

태스크 완료 즉시, **다음 작업 전**:

1. **WORKLOG 기록**
   - 단일 파일: `WORKLOG.md`에 날짜 항목 추가
   - 디렉토리: 적절한 토픽 파일에 항목 추가 (모호하면 `misc.md`) + HTML 주석 frontmatter + `{#anchor}` + **`WORKLOG/INDEX.md`에 한 줄 동시 추가** (누락 시 stale)
2. `REMAINING.md` 갱신 (앵커 링크 부착 권장)
3. PLAN 변경 있었으면 변경이력 테이블 + WORKLOG에도 기록
4. 실수 있었으면 LESSONS 기록/횟수 증가

**자기 검증 (필수, 다음 작업 전)**:
- 디렉토리 모드: `grep "$(date +%Y-%m-%d)" docs/WORKLOG/INDEX.md` → 결과 없으면 **INDEX 동시 갱신 누락**. 즉시 보강
- REMAINING 갱신 시: 방금 완료한 항목이 `[ ]` 상태로 잔존하지 않는지 grep으로 재확인
- PLAN 변경 시: 변경이력 테이블 마지막 행 날짜가 오늘인지 확인

---

## 문서별 규칙

### PLAN.md
양식: [templates.md](templates.md). 기획 변경 시 변경이력 테이블 + WORKLOG에도 기록 + 양방향 앵커 유지.

### WORKLOG (단일 파일)
날짜별 역순. 양식: [templates.md](templates.md).

### WORKLOG (토픽 디렉토리)

**INDEX.md** — 한 줄/항목, 시간순 그룹화. 옛 분기는 `<details>` 또는 `INDEX-archive/<quarter>.md`:
```markdown
## YYYY-MM
- YYYY-MM-DD [topic] 한 줄 요약 → [topic.md#anchor](topic.md#anchor)
```

**토픽 파일** — frontmatter는 **HTML 주석 강제** (마크다운 비표시 + grep 친화. YAML은 렌더링·grep 동시 깨짐):
```markdown
<!--
date: YYYY-MM-DD
topic: <topic-slug>
tags: [tag1, tag2]
files: [path1]
session: N
-->

## YYYY-MM-DD 한 줄 제목 #tag1 #tag2 {#YYYY-MM-DD-slug}

### 완료한 태스크
- [x] 태스크명
  - 상세 / 파일 / 비고
```

**필드 화이트리스트** (위 5개만): `date`/`topic`/`tags`/`files`/`session`. 임의 필드(`plan_refs`, `related` 등) **추가 금지** — grep·자동화·일관성 깨짐.

**최소 강제**: `date` + `topic` + 한 줄 요약 + 앵커. 나머지(tags/files/session) 누락 허용.

### REMAINING.md
미완료 태스크. 양식: [templates.md](templates.md). 항목에 WORKLOG 앵커 링크 부착 권장.

### LESSONS.md
1회는 한 줄, 2회+는 상세+횟수. 비슷한 항목 합침. **항목 삭제 금지**.

---

## AI 참조 룰 (긴 md)

긴 md 참조 시 다음 순서 강제:

1. **`WORKLOG/INDEX.md`만 먼저 읽음**
2. INDEX에서 토픽·태그·날짜 찾기 → 해당 토픽 파일 frontmatter + `##` 헤더만 스캔
3. 본문은 **정말 필요할 때만**
4. **본문 통째 로드 금지**

PLAN ↔ WORKLOG ↔ REMAINING은 앵커 링크로 점프. 다른 파일 통째 읽기 금지. 태그 검색은 grep: `#auth`, `#migration` 등.

> **Letter = Spirit:** "이번엔 짧으니" / "한 번만" / "파일 다 봐도 되겠지" 같은 합리화는 spirit 위반이다.

---

## Red Flags — 보이면 STOP (사고·합리화 차단)

> 이 섹션은 **행동 직전에 떠오르는 생각·말**을 잡는다. "Common Mistakes"(아래)는 사후 결과·증상.

| 합리화 | 진실 |
|---|---|
| "이 토픽 파일 짧으니 통째 로드" | 길이 무관, 룰 항상 적용. INDEX부터 |
| "INDEX 갱신은 다음 작업에서" | 다음 = 영영. 동시 갱신 강제 |
| "토픽 분류 모호하니 INDEX에만 적자" | 토픽 파일 강제. 모호하면 `misc.md` |
| "frontmatter는 YAML이 더 익숙하니까" | HTML 주석 강제. YAML은 렌더링·grep 동시 깨짐 |
| "이 케이스엔 plan_refs 같은 필드 추가가 명확함" | 화이트리스트 5개 외 금지. 자동화·일관성 깨짐 |
| "이번 실수는 사소해서 LESSONS 안 적어도 됨" | 사소함 판단은 미래의 자기 자신이 한다 |
| "PLAN 변경이력 한 번 정도 안 적어도" | 추적 끊김. 무조건 적기 |
| "spirit은 따르니 letter는 가벼워도" | letter 위반 = spirit 위반 |

**모두 같은 결론: 룰 그대로 적용. 예외 없음.**

---

## Common Mistakes (사후 결과·증상)

> 이 섹션은 **이미 발생한 결과**를 잡는다. "Red Flags"(위)는 행동 직전의 합리화. 같은 룰이라도 잡히는 시점이 다르다.

- REMAINING 완료 항목 제거 잊음 → 다음 세션 중복 작업
- WORKLOG에 수정 파일 목록 누락 → 변경 범위 파악 불가
- **디렉토리 모드에서 INDEX 동시 갱신 누락** → INDEX stale, 검색 실패
- PLAN 변경 시 변경이력 미갱신 → 사유 추적 불가
- 태스크 완료 후 기록 미루고 다음 작업 진행 → 인수인계 실패
- 실수 발생 시 LESSONS 기록 안 함 → 같은 실수 반복
- AI가 INDEX 무시하고 토픽 파일 통째 로드 → 검색 효율 무의미
- frontmatter를 YAML로 작성 → 마크다운 렌더링 깨짐

---

## 부록

- **좋은 엔트리 vs 나쁜 엔트리 대비**: [examples.md](examples.md) — Before/After 4쌍 (토픽 파일·REMAINING·PLAN 변경이력·자기 검증)
- **회귀 검증 baseline**: [tests/tdd-record.md](tests/tdd-record.md) — 세션 6 RED 4/7 → GREEN 7/7 + REFACTOR 1건. 다음 룰 변경 시 동일 시나리오 재실행
- **빈 양식 템플릿**: [templates.md](templates.md) — PLAN/WORKLOG/REMAINING/LESSONS 초기화용
- **v0 → 토픽 디렉토리 모드 전환**: [migration.md](migration.md) — 자동 트리거 없음, 사용자 명시 명령으로만

---

<!-- Changelog
v6 (2026-04-25): writing-skills 평가 기반 재설계 — 토픽 디렉토리 모드, INDEX 강제, frontmatter 화이트리스트
v6.1 (2026-04-25): writing-skills 재평가 반영 — SKILL.md 리네임, 제목 버전 라벨 제거, 영어 트리거 추가, 섹션 번호 제거, 자기 검증 명령 추가
v6.2 (2026-04-25): P3 분리 — examples.md (Before/After 4쌍) + tests/tdd-record.md (RED-GREEN baseline) 신설, 부록 섹션으로 통합
v6.3 (2026-04-25): Common Mistakes / Red Flags 의도 부제 추가 — "사고·합리화 차단" vs "사후 결과·증상" 구분 명시
-->

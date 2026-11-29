# TIL Vault
## Scope
- Java, Spring Boot, Database(MySQL)
- CS (OS, Network, Data Structure & Algorithm)
- 코딩테스트
## Principles
- TIL은 하루 1~2편, 주제 하나, 한 편 15~30분
- 새 내용 : 복습 = 7 : 3
- 자료를 덮고 먼저 쓰고, 빈칸은 나중에 채운다 (보완한 곳은 ==하이라이트==)
- 주 1일은 완전히 쉰다
## Routine
- **Daily**: 학습 → TIL 작성 → 면접 질문 작성 → 커밋 → 하루 끝에 push
- **Every Saturday**: `draft` TIL을 주제 노트로 재구성 (복붙 금지, 자료 덮고 목차부터)
- **Every 4 weeks**: 분야별 면접 질문 20개로 자가 점검, 막힌 비율이 30%를 넘는 분야를 더 배정

## Vault Structure
```
00_Inbox/        일단 던져두는 곳
10_TIL/          날짜별 짧은 기록
20_Notes/        주제별 누적 노트 (java, spring, db, cs)
30_Algorithms/   문제 풀이와 패턴
40_Interview/    면접 질문과 내 답변
90_Templates/    템플릿
attachments/     이미지, PDF
```

## TIL Status
`draft` → `reviewed` → `merged`
- draft: 처음 쓴 TIL
- reviewed: 빈칸 채우고 직접 검증까지 끝남
- merged: 주제 노트로 재구성 완료

현황은 `Dashboard.md`에서 확인한다.

## Commit Convention
`<type>(<scope>): <subject>`

- type: `til` `note` `algo` `interview` `fix` `chore`
- scope: `java` `spring` `db` `cs` `net` `algo`
- TIL 1편 = 1커밋
- 주제 노트 재구성 시 원본 TIL의 `status: merged` 변경을 같은 커밋에 포함
- 자동 커밋은 쓰지 않고 터미널에서 직접 `add`, `commit`, `push`

## TIL Writing

### 만드는 법
지정한 단축키로 TIL 템플릿을 실행 → 분야 선택, 주제 입력 → `10_TIL/날짜 주제.md` 생성

### 작성 흐름
1. 학습한다
2. 자료를 덮고 기억나는 대로 먼저 쓴다
3. 빈칸을 채운다 (보완한 곳은 ==하이라이트==)
4. 코드, 쿼리, 실험으로 직접 검증한다
5. 면접 질문과 내 말로 쓴 답(2~3문장)을 적는다
6. 커밋한다 (TIL 1편 = 1커밋)

### Sections
| Section | 내용 | 필수 |
|---|---|---|
| TL;DR | 한 줄 요약 | ✅ |
| Why It Matters | 배경, 왜 필요한가 | |
| Key Concepts | 핵심 내용 (자료를 덮고 쓴 것) | |
| Hands-on | 직접 해본 코드, 쿼리, 실험 결과 | |
| Open Questions | 헷갈린 점, 아직 모르는 것 | ✅ |
| Interview Q&A | 면접 질문과 내 답변 | ✅ |
| Links | 관련 노트, 참고 자료 | |

### Rules
- 한 편에 주제 하나, 15~30분
- 파일명에 `/`, `:`, `\`는 쓰지 않는다 (예: TCP/UDP → TCP-UDP)
- 검증까지 끝나면 `status: reviewed`, 주제 노트로 재구성하면 `merged`로 바꾼다
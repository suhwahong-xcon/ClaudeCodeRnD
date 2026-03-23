# Claude Code Git 퀵 레퍼런스

> Claude Code CLI에서 Git을 활용하는 모든 패턴 모음.

**버전**: v1.0 | 2026-03-23 | 공식 문서 직접 검증

---

## 기본 원칙

Claude Code에서 Git을 사용하는 방법은 3가지다.

| 방법 | 형태 | 용도 |
|------|------|------|
| **자연어 요청** | `"커밋해줘"` | Claude가 알아서 git 명령 실행 |
| **직접 실행** | `!git status` | 토큰 소비 없이 즉시 실행 |
| **파이핑** | `git diff \| claude -p "..."` | 출력 결과를 Claude에게 전달 |

---

## 커밋

**자연어로 요청**
```
변경사항 커밋해줘
Conventional Commits 형식으로 커밋 메시지 작성해줘
변경 내용 요약하고 커밋해줘
```

**파이핑으로 커밋 메시지 생성**
```bash
git diff --staged | claude -p "Conventional Commits 형식으로 커밋 메시지 작성해줘"
```

**직접 실행**
```bash
!git add -p          # 대화형 스테이징 (Claude 거치지 않음)
!git status          # 변경사항 확인
!git log --oneline   # 커밋 이력 확인
```

---

## 브랜치 & PR

**브랜치**
```
새 브랜치 만들고 작업 시작해줘
feature/auth-refactor 브랜치 만들어줘
```

**PR 생성** — Claude가 `gh pr create` 실행, 세션이 PR에 자동 연결
```
PR 만들어줘
변경사항 요약하고 PR 만들어줘
보안 개선 내용 강조해서 PR 설명 작성해줘
```

**PR 연결 세션 재개** — `gh pr create`로 만든 PR은 세션이 기록됨
```bash
claude --from-pr 123          # PR 번호로 연결 세션 재개
claude --from-pr <PR-URL>     # PR URL로 재개
```

**PR 리뷰 자동화**
```bash
gh pr diff 42 | claude -p "보안 취약점과 코드 품질 문제 리뷰해줘"
gh pr diff 42 | claude -p "리뷰해줘" --output-format json
```

---

## Worktree — 병렬 작업

동일 저장소에서 여러 작업을 동시에 충돌 없이 진행할 때 사용.
경로: `<repo>/.claude/worktrees/<name>/` | 브랜치명: `worktree-<name>`

```bash
claude --worktree feature-auth     # feature-auth 워크트리 생성 + 세션 시작
claude -w feature-auth             # 단축 플래그
claude --worktree bugfix-123       # 별도 워크트리에서 동시 작업
claude --worktree                  # 이름 자동 생성 (예: bright-running-fox)
```

**세션 중 워크트리 요청**
```
워크트리에서 작업해줘
worktree 시작해줘
```

**종료 시 동작**
- 변경사항 없음 → 워크트리·브랜치 자동 삭제
- 변경사항 있음 → 유지/삭제 선택 가능

**서브에이전트 워크트리 격리**
```yaml
# .claude/agents/my-agent.md
---
isolation: worktree   # 서브에이전트가 독립 워크트리에서 실행
---
```

**gitignore 추가 권장**
```
.claude/worktrees/
```

**수동 관리가 필요할 때**
```bash
git worktree add ../project-feature -b feature-a   # 위치 직접 지정
git worktree list
git worktree remove ../project-feature
```

---

## 변경사항 확인 & 롤백

```bash
/diff      # 세션 중 Claude가 변경한 파일 인터랙티브 diff 뷰어
           # ←→ 키: 현재 git diff ↔ 개별 턴별 diff 전환
           # ↑↓ 키: 파일 탐색

/rewind    # 체크포인트 목록 → 코드만 / 대화만 / 둘 다 롤백 선택
```

```bash
# 직접 롤백
!git checkout -- <파일>    # 특정 파일 되돌리기
!git reset HEAD~1          # 마지막 커밋 취소
```

---

## 이슈 & 버그 수정 흐름

```bash
# 에러 로그 → Claude에게 분석 요청
cat error.log | claude -p "이 에러 원인 분석해줘"
npm test 2>&1 | claude -p "실패 테스트 수정해줘"
npm run build 2>&1 | claude -p "빌드 에러 수정해줘"

# 특정 파일 범위로 수정 제한
"src/auth 폴더만 수정해줘"
"이 파일만 건드려줘: @src/auth/login.ts"
```

---

## CI/CD 자동화 (Headless 모드)

> ⚠️ CI 자동화는 반드시 API Key 사용 (OAuth Pro/Max 구독 토큰 사용은 이용약관 위반)

```bash
# 기본 헤드리스
claude -p "변경사항 보안 이슈 요약해줘"

# git diff를 기반으로 린트/리뷰
claude -p "main 대비 변경사항에서 타입 오류 찾아줘"

# 여러 파일 병렬 처리
git diff main --name-only | claude -p "변경된 파일 보안 이슈 검토해줘"

# 도구 제한 (읽기 전용 분석)
claude -p "코드 리뷰" --allowedTools "Read,Grep,Glob"

# 예산 제한
claude -p "보안 분석" --max-budget-usd 1.00

# JSON 출력 (파싱용)
git diff --staged | claude -p "커밋 메시지 작성" --output-format json

# package.json에 lint 스크립트로 등록
# "lint:claude": "claude -p '변경사항 vs main에서 타입 오류 찾아줘. 파일명:줄번호 형식으로만 출력'"
```

---

## 권한 설정 — git 명령 자동 허용

`.claude/settings.json`에서 특정 git 명령을 승인 없이 실행하도록 설정.

```json
{
  "permissions": {
    "allow": [
      "Bash(git log *)",
      "Bash(git diff *)",
      "Bash(git status)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git push *)"
    ],
    "deny": [
      "Bash(git push --force *)"
    ]
  }
}
```

CLI에서 세션별 허용:
```bash
claude --allowedTools "Bash(git log *)" "Bash(git diff *)" "Bash(git status)"
```

---

## 자주 쓰는 프롬프트 패턴

**탐색**
```
인증 모듈 관련 커밋 이력 보여줘
최근 변경된 파일들 요약해줘
main 브랜치와 현재 브랜치 차이 설명해줘
```

**안전한 작업 흐름**
```
수정 전에 먼저 관련 파일 탐색하고 계획 세워줘
src/auth 폴더만 수정해줘
변경 후 테스트 실행해서 기존 기능 안 깨지는지 확인해줘
완료되면 커밋해줘
```

**복잡한 작업 전 계획 수립**
```bash
claude --permission-mode plan
# → "인증 시스템 OAuth2로 마이그레이션 계획 세워줘"
# Ctrl+G 로 계획을 에디터에서 직접 수정 후 승인
```

**병렬 접근 비교**
```bash
# 두 가지 방법을 동시에 시도하고 결과 비교
claude -w approach-a   # 워크트리 A에서 방법 A 시도
claude -w approach-b   # 워크트리 B에서 방법 B 시도
```

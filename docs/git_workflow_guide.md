# Git 워크플로우 가이드 — 실무 기준

> 브랜치 전략부터 PR 병합까지, 개발자가 실제로 사용하는 흐름.

**버전**: v1.0 | 2026-03-24

---

## 기본 흐름 (GitHub Flow)

가장 보편적인 방식. 대부분의 팀에서 사용.

```
main (항상 배포 가능한 상태)
 │
 ├── feature/login ──→ PR ──→ 리뷰 ──→ ✅ main에 병합
 │
 ├── feature/payment ──→ PR ──→ 리뷰 ──→ ✅ main에 병합
 │
 └── fix/auth-bug ──→ PR ──→ 리뷰 ──→ ✅ main에 병합
```

---

## 단계별 실제 작업

### 1단계: main에서 브랜치 생성

```powershell
git switch main                    # main으로 이동
git pull                           # 최신 상태로 업데이트
git switch -c feature/login        # 작업 브랜치 생성
```

### 2단계: 작업 + 커밋 (반복)

```powershell
# 코드 수정 ...
git add .
git commit -m "feat: 로그인 UI 구현"

# 추가 수정 ...
git add .
git commit -m "feat: 로그인 API 연동"
```

### 3단계: 작업 중 main이 업데이트됐을 때

다른 팀원이 main에 병합한 코드를 내 브랜치에 반영해야 충돌을 미리 방지할 수 있다.

```powershell
git fetch origin
git rebase origin/main             # 내 커밋을 최신 main 위로 재배치
# 충돌 발생 시 → 파일 수정 후:
git add <충돌해결파일>
git rebase --continue
# 리베이스 자체를 취소하려면:
git rebase --abort
```

### 4단계: Push + PR 생성

```powershell
git push -u origin feature/login   # 원격에 push (-u는 최초 1회만)
gh pr create --title "로그인 기능 구현"   # PR 생성 (gh CLI)
```

### 5단계: 코드 리뷰

GitHub에서 팀원이 PR을 검토:
- 코드 변경사항 확인
- 코멘트 또는 수정 요청 (Request Changes)
- 승인 (Approve)

### 6단계: 리뷰 피드백 반영

```powershell
# 같은 브랜치에서 수정 후 push → PR에 자동 반영
git add .
git commit -m "fix: 리뷰 피드백 반영 - 에러 핸들링 추가"
git push
```

### 7단계: 병합 + 정리

```
GitHub에서 "Squash and merge" 클릭 (가장 흔한 방식)
```

```powershell
git switch main
git pull                           # 병합된 main 가져오기
git branch -d feature/login        # 로컬 브랜치 정리
git fetch --prune                  # 삭제된 원격 브랜치 정리
```

---

## 병합 방식 3가지

| 방식 | 결과 | 언제 쓰는가 |
|------|------|-------------|
| **Merge commit** | 모든 커밋 이력 보존 + 병합 커밋 1개 추가 | 이력이 중요한 큰 기능 |
| **Squash and merge** | 여러 커밋을 1개로 합쳐서 병합 | **가장 많이 씀**, 깔끔한 이력 |
| **Rebase and merge** | 커밋을 main 위에 일렬로 재배치 | 선형 이력을 선호하는 팀 |

```
# Squash and merge 예시
feature/login 커밋 5개 → main에 커밋 1개로 합쳐짐

  main: A ── B ── C ── [login 기능 구현]  ← 깔끔
```

---

## 브랜치 이름 규칙

```
feature/로그인-구현         # 새 기능
fix/인증-토큰-만료          # 버그 수정
hotfix/결제-오류            # 긴급 수정 (main에서 직접 분기)
refactor/유저-서비스        # 리팩토링
chore/의존성-업데이트       # 잡일 (CI, 빌드 등)
docs/API-문서-추가          # 문서
```

---

## 커밋 메시지 규칙 (Conventional Commits)

```
<타입>: <설명>

feat: 로그인 기능 구현
fix: 토큰 만료 시 자동 갱신 안 되는 문제 수정
docs: API 엔드포인트 문서 추가
refactor: UserService 중복 로직 제거
chore: eslint 설정 업데이트
test: 결제 모듈 단위 테스트 추가
```

| 타입 | 의미 |
|------|------|
| `feat` | 새 기능 |
| `fix` | 버그 수정 |
| `docs` | 문서 변경 |
| `refactor` | 기능 변경 없는 코드 개선 |
| `chore` | 빌드, CI, 의존성 등 잡일 |
| `test` | 테스트 추가/수정 |
| `style` | 포맷팅, 세미콜론 등 코드 의미 변경 없음 |

---

## 팀 규모별 전략

### 소규모 (1~3명): GitHub Flow

```
main ← feature 브랜치에서 바로 PR
```

단순하고 빠름. 대부분의 소규모 프로젝트에 충분.

### 중규모 (4~10명): develop 브랜치 추가

```
main (배포용, 안정)
 └── develop (개발 통합)
      ├── feature/A ──→ PR ──→ develop
      └── feature/B ──→ PR ──→ develop

develop가 안정되면 ──→ main에 병합 ──→ 배포
```

### 대규모 / 정기 릴리즈: Git Flow

```
main (배포)
 └── develop (개발 통합)
      ├── feature/* ──→ develop           (기능 개발)
      ├── release/* ──→ main + develop    (릴리즈 준비, QA)
      └── hotfix/*  ──→ main + develop    (긴급 수정)
```

| 브랜치 | 분기 기준 | 병합 대상 | 역할 |
|--------|----------|-----------|------|
| `feature/*` | develop | develop | 기능 개발 |
| `release/*` | develop | main + develop | 릴리즈 준비, 버전 번호 부여 |
| `hotfix/*` | main | main + develop | 프로덕션 긴급 수정 |

---

## 충돌 해결 흐름

```powershell
# 1. 충돌 발생 (merge 또는 rebase 중)
git status                         # 충돌 파일 확인 (both modified)

# 2. 파일 열어서 마커 편집
<<<<<<< HEAD
현재 브랜치의 코드
=======
합치려는 브랜치의 코드
>>>>>>> feature/other

# 3. 원하는 코드만 남기고 마커 삭제

# 4. 해결 후
git add <파일>
git merge --continue               # merge 충돌이었다면
git rebase --continue              # rebase 충돌이었다면
```

---

## PR 리뷰 체크리스트

리뷰어가 PR을 볼 때 확인하는 항목:

```
□ 코드가 의도한 기능을 수행하는가
□ 엣지 케이스가 처리되어 있는가
□ 테스트가 추가/수정되었는가
□ 기존 테스트가 깨지지 않는가
□ 보안 취약점이 없는가 (인젝션, XSS 등)
□ 불필요한 코드/주석이 없는가
□ 변수/함수 이름이 명확한가
□ 성능상 문제가 될 부분이 없는가
```

---

## 자주 발생하는 상황

### PR 올렸는데 충돌 발생

```powershell
git switch feature/my-branch
git fetch origin
git rebase origin/main             # main 최신 반영
# 충돌 해결 후
git push --force-with-lease        # 리베이스 후에는 force push 필요
```

### 잘못된 브랜치에서 작업했을 때

```powershell
git stash                          # 변경사항 임시 저장
git switch -c correct-branch       # 올바른 브랜치 생성
git stash pop                      # 변경사항 복원
```

### PR에 불필요한 커밋이 너무 많을 때

```powershell
git rebase -i HEAD~5               # 최근 5개 커밋 정리
# 에디터에서 squash 또는 fixup으로 합치기
git push --force-with-lease
```

### 다른 사람의 PR을 로컬에서 테스트하고 싶을 때

```powershell
gh pr checkout 42                  # PR #42를 로컬에서 체크아웃
# 테스트 후
git switch main                    # 원래 브랜치로 복귀
```

---

## 전체 흐름 요약

```
[main에서 pull] → [브랜치 생성] → [작업+커밋] → [push] → [PR 생성]
                                                              │
                                       리뷰 ← 수정 요청 ← 리뷰어
                                         │
                                       승인 → [Squash merge] → [브랜치 정리]
```

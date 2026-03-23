# Git 퀵 레퍼런스 — PowerShell / 콘솔 환경

> 개발자 실무 기준. 자주 쓰는 명령어와 상황별 대처법 중심.

**버전**: v1.0 | 2026-03-23

---

## 최초 설정

```powershell
git config --global user.name "홍길동"
git config --global user.email "hong@example.com"
git config --global core.editor "code --wait"       # VS Code를 기본 에디터로
git config --global core.autocrlf true              # Windows 줄바꿈 자동 변환
git config --global init.defaultBranch main         # 기본 브랜치명 main으로

git config --list                                   # 설정 확인
git config --global --edit                          # 설정 파일 직접 편집
```

---

## 저장소 시작

```powershell
git init                          # 현재 폴더를 git 저장소로 초기화
git init <폴더명>                 # 새 폴더 만들고 초기화

git clone <URL>                   # 원격 저장소 복제
git clone <URL> <폴더명>          # 폴더명 지정해서 복제
git clone --depth 1 <URL>         # 최신 커밋 1개만 (빠른 다운로드)
git clone -b <브랜치명> <URL>     # 특정 브랜치만 복제
```

---

## 일상적인 워크플로우

### 상태 확인
```powershell
git status                        # 변경사항 확인 (가장 자주 씀)
git status -s                     # 짧게 요약
git diff                          # 스테이지 전 변경사항
git diff --staged                 # 스테이지된 변경사항 (커밋 전 최종 확인)
git diff <브랜치A>..<브랜치B>     # 브랜치 간 비교
```

### 스테이징 & 커밋
```powershell
git add <파일>                    # 특정 파일 스테이징
git add .                         # 현재 폴더 전체
git add -p                        # 변경사항 부분 선택해서 스테이징 (대화형)

git commit -m "메시지"            # 커밋
git commit -am "메시지"           # add + commit 동시 (추적 중인 파일만)
git commit --amend                # 마지막 커밋 수정 (메시지 또는 파일 추가)
git commit --amend --no-edit      # 메시지 변경 없이 파일만 추가
```

### 원격 저장소 동기화
```powershell
git push                          # 현재 브랜치 push
git push origin <브랜치명>        # 특정 브랜치 push
git push -u origin <브랜치명>     # 추적 브랜치 설정하면서 push (최초 1회)
git push --force-with-lease       # 강제 push (다른 사람 커밋 덮어쓰기 방지)

git pull                          # fetch + merge
git pull --rebase                 # fetch + rebase (깔끔한 이력 유지)
git fetch                         # 원격 변경사항 가져오기만 (로컬 반영 안 함)
git fetch --prune                 # 삭제된 원격 브랜치 로컬에서도 정리
```

---

## 브랜치

```powershell
git branch                        # 로컬 브랜치 목록
git branch -a                     # 원격 포함 전체 목록
git branch -v                     # 마지막 커밋 포함 목록

git branch <브랜치명>             # 브랜치 생성
git checkout -b <브랜치명>        # 생성 + 이동 (구형)
git switch -c <브랜치명>          # 생성 + 이동 (신형, 권장)
git switch <브랜치명>             # 브랜치 이동

git branch -d <브랜치명>          # 브랜치 삭제 (병합된 것만)
git branch -D <브랜치명>          # 강제 삭제
git push origin --delete <브랜치명>  # 원격 브랜치 삭제

git branch -m <새이름>            # 현재 브랜치 이름 변경
git branch -m <구이름> <새이름>   # 특정 브랜치 이름 변경
```

---

## 병합 & 리베이스

```powershell
git merge <브랜치명>              # 현재 브랜치에 병합
git merge --no-ff <브랜치명>      # 항상 merge commit 생성
git merge --squash <브랜치명>     # 커밋 하나로 합쳐서 병합

git rebase <브랜치명>             # 현재 브랜치를 대상 브랜치 위로 재배치
git rebase -i HEAD~3              # 최근 3개 커밋 대화형 편집 (squash, reword 등)
git rebase --continue             # 충돌 해결 후 재개
git rebase --abort                # 리베이스 취소
```

**rebase -i 주요 명령어**
| 명령 | 의미 |
|------|------|
| `pick` | 커밋 유지 |
| `reword` | 메시지만 수정 |
| `squash` | 이전 커밋에 합치기 (메시지 합침) |
| `fixup` | 이전 커밋에 합치기 (메시지 버림) |
| `drop` | 커밋 삭제 |

---

## 충돌 해결

```powershell
# 충돌 발생 시
git status                        # 충돌 파일 확인 (both modified)
# → 파일 열어서 <<<<<<<, =======, >>>>>>> 마커 직접 편집
git add <파일>                    # 해결된 파일 스테이징
git merge --continue              # 병합 완료
git merge --abort                 # 병합 취소하고 원래 상태로

# VS Code로 충돌 해결
code .                            # VS Code에서 충돌 마커 GUI로 편집 가능
```

---

## 되돌리기 & 복구

### 커밋 전 되돌리기
```powershell
git restore <파일>                # 워킹 디렉토리 변경사항 되돌리기
git restore .                     # 전체 되돌리기
git restore --staged <파일>       # 스테이징 취소 (파일은 유지)
git restore --staged .            # 전체 스테이징 취소
```

### 커밋 후 되돌리기
```powershell
git revert <커밋해시>             # 되돌리는 새 커밋 생성 (이력 보존, 협업 시 권장)
git revert HEAD                   # 마지막 커밋 되돌리기

git reset --soft HEAD~1           # 커밋만 취소 (스테이지 유지)
git reset --mixed HEAD~1          # 커밋 + 스테이징 취소 (파일 유지) [기본값]
git reset --hard HEAD~1           # 커밋 + 파일 모두 되돌리기 ⚠️ 복구 어려움

git reset --hard origin/main      # 원격 기준으로 강제 초기화 ⚠️
```

### 삭제된 커밋 복구
```powershell
git reflog                        # 모든 HEAD 이동 이력 (삭제된 커밋도 보임)
git checkout <해시>               # 특정 시점으로 이동
git branch recover-branch <해시>  # 삭제된 커밋에서 브랜치 복구
```

---

## 이력 조회

```powershell
git log                           # 커밋 이력
git log --oneline                 # 한 줄 요약
git log --oneline --graph --all   # 브랜치 그래프 포함
git log -n 10                     # 최근 10개만
git log --author="홍길동"         # 작성자 필터
git log --since="2026-01-01"      # 날짜 필터
git log --grep="fix"              # 메시지 키워드 검색
git log -S "함수명"               # 특정 코드가 추가/삭제된 커밋 검색
git log -- <파일경로>             # 특정 파일 변경 이력

git show <커밋해시>               # 특정 커밋 상세 내용
git blame <파일>                  # 각 줄이 어느 커밋에서 변경됐는지
```

---

## Stash — 임시 저장

작업 중 갑자기 다른 브랜치로 이동해야 할 때.

```powershell
git stash                         # 현재 변경사항 임시 저장
git stash push -m "설명"          # 이름 붙여서 저장
git stash push -u                 # 추적 안 된 파일도 포함

git stash list                    # stash 목록
git stash pop                     # 가장 최근 stash 꺼내기 + 목록에서 삭제
git stash apply stash@{2}         # 특정 stash 적용 (목록에 유지)
git stash drop stash@{0}          # 특정 stash 삭제
git stash clear                   # 전체 stash 삭제
```

---

## 태그

```powershell
git tag                           # 태그 목록
git tag v1.0.0                    # 가벼운 태그 (lightweight)
git tag -a v1.0.0 -m "릴리즈"    # 주석 태그 (annotated, 권장)
git tag -a v1.0.0 <커밋해시>     # 특정 커밋에 태그

git push origin v1.0.0            # 태그 push
git push origin --tags            # 전체 태그 push

git tag -d v1.0.0                 # 로컬 태그 삭제
git push origin --delete v1.0.0   # 원격 태그 삭제
```

---

## 원격 저장소 관리

```powershell
git remote -v                     # 원격 저장소 목록
git remote add origin <URL>       # 원격 저장소 추가
git remote rename origin upstream # 이름 변경
git remote remove origin          # 원격 저장소 제거
git remote set-url origin <URL>   # URL 변경 (SSH ↔ HTTPS 전환 시 자주 씀)
```

---

## 유용한 Git Alias 설정

```powershell
git config --global alias.st "status -s"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.undo "reset --soft HEAD~1"
git config --global alias.unstage "restore --staged"
```

등록 후 사용:
```powershell
git st       # git status -s
git lg       # 브랜치 그래프 이력
git undo     # 마지막 커밋 취소 (파일 유지)
git unstage  # 스테이징 취소
```

---

## 상황별 대처법

### 커밋 메시지를 잘못 입력했어요
```powershell
git commit --amend -m "올바른 메시지"    # 마지막 커밋만 수정 가능
# ⚠️ 이미 push한 커밋은 수정 후 --force-with-lease 필요
```

### 잘못된 파일을 커밋에 포함했어요
```powershell
git rm --cached <파일>            # 파일을 git 추적에서만 제거 (파일은 유지)
git commit --amend --no-edit      # 커밋 수정
```

### .gitignore에 추가했는데 계속 추적돼요
```powershell
git rm --cached <파일>            # 캐시에서 제거 (파일은 유지)
git rm --cached -r <폴더>         # 폴더 전체
git commit -m "remove cached files"
```

### push가 거부됐어요 (rejected)
```powershell
git pull --rebase                 # 원격 변경사항 먼저 가져와서 내 커밋 위에 올리기
git push                          # 다시 push
```

### 실수로 --hard reset 했어요
```powershell
git reflog                        # 이전 HEAD 해시 찾기
git reset --hard <해시>           # 해당 시점으로 복구
```

### 특정 파일만 다른 브랜치에서 가져오고 싶어요
```powershell
git checkout <브랜치명> -- <파일경로>
git restore --source <브랜치명> <파일경로>   # 신형 명령어
```

### 커밋은 했는데 브랜치를 잘못 선택했어요
```powershell
git log --oneline -3              # 커밋 해시 확인
git reset --soft HEAD~1           # 커밋 취소 (변경사항 유지)
git switch <올바른브랜치>
git commit -m "메시지"
```

### 특정 커밋 하나만 현재 브랜치에 가져오고 싶어요
```powershell
git cherry-pick <커밋해시>        # 특정 커밋만 현재 브랜치에 적용
git cherry-pick <해시A>..<해시B>  # 범위 적용
```

### 이 코드 누가 언제 작성했는지 알고 싶어요
```powershell
git blame <파일> -L 10,20         # 10~20번째 줄 작성자·커밋 확인
git log -S "검색할코드" --all     # 특정 코드가 추가/삭제된 커밋 찾기
```

### 브랜치 간 차이를 파일 목록으로 보고 싶어요
```powershell
git diff --name-only main         # 변경된 파일명만
git diff --name-status main       # 변경 상태 포함 (A/M/D)
git diff --stat main              # 변경 통계
```

---

## PowerShell 팁

**Oh My Posh / posh-git 설치** — 브랜치명, 상태가 프롬프트에 표시됨
```powershell
Install-Module posh-git -Scope CurrentUser
```

**여러 명령 한 줄에 실행**
```powershell
git add . ; git commit -m "메시지" ; git push
git add . && git commit -m "메시지" && git push   # 앞 명령 성공 시에만 다음 실행
```

**출력 결과 파일로 저장**
```powershell
git log --oneline > log.txt
git diff | Out-File diff.txt -Encoding utf8
```

**특정 문자열로 커밋 검색**
```powershell
git log --all --oneline | Select-String "fix"
```

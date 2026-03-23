# Claude Code 퀵 레퍼런스

> 실전 즉시 참조용. 상세 내용은 [claude_code_dev_guide.md](./claude_code_dev_guide.md) 참고.

**버전**: v1.0 | 2026-03-23 | 공식 문서 직접 검증

---

## CLI 시작 명령어

```bash
claude                                        # 새 세션
claude -c                                     # 마지막 세션 이어서
claude --resume <session-id>                  # 특정 세션 재개
claude --resume "세션이름"                    # 이름으로 재개
claude --list-sessions                        # 세션 목록
claude --model opusplan                       # 계획=Opus, 실행=Sonnet 자동 전환
claude --permission-mode plan                 # Plan Mode로 시작
claude --dangerously-skip-permissions         # 승인 프롬프트 전부 생략 (로컬+git 환경만)
claude --worktree <브랜치명>                  # 독립 git worktree 세션
claude -p "질문" --output-format json         # Headless 모드 (CI/자동화용)
claude -p "질문" --allowedTools "Read,Grep"   # Headless + 도구 제한
claude --channels plugin:telegram@claude-plugins-official  # Channels(원격) 활성화
```

---

## 슬래시 명령어

### 컨텍스트 관리
| 명령어 | 설명 |
|--------|------|
| `/clear` | 컨텍스트 완전 초기화 (무관한 작업 전환 시) |
| `/compact [focus on <주제>]` | 대화 요약하여 공간 확보 |
| `/context` | 컨텍스트 사용량 시각화 + 경고 |
| `/cost` | 토큰 사용량·비용 확인 |
| `/btw <질문>` | 히스토리에 남지 않는 임시 질문 |

### 세션
| 명령어 | 설명 |
|--------|------|
| `/rename [이름]` | 세션 이름 붙이기 |
| `/resume [세션]` | 세션 재개 |
| `/diff` | 세션 중 변경사항 인터랙티브 diff 뷰어 |
| `/rewind` | 체크포인트에서 롤백 (코드/대화/둘 다 선택) |
| `/export [파일명]` | 대화 내용 텍스트로 내보내기 |

### 모드 전환
| 명령어 | 설명 |
|--------|------|
| `/model [모델]` | 모델 변경 |
| `/effort [low\|medium\|high\|max\|auto]` | 추론 깊이 설정 |
| `/plan` | Plan Mode 진입 |
| `/sandbox` | 샌드박스 모드 토글 |

### 설정·관리
| 명령어 | 설명 |
|--------|------|
| `/memory` | CLAUDE.md 편집, 자동 메모리 관리 |
| `/hooks` | Hook 설정 확인 |
| `/permissions` | 허용 도구 목록 확인·수정 |
| `/mcp` | MCP 서버 관리 |
| `/agents` | 서브에이전트 생성·편집·목록 |
| `/skills` | 로드된 스킬 목록 |
| `/plugin` | 플러그인 관리 |

### 분석·진단
| 명령어 | 설명 |
|--------|------|
| `/insights` | 세션 패턴 분석 리포트 |
| `/security-review` | 현재 브랜치 변경사항 보안 검토 |
| `/init` | 프로젝트 분석 후 CLAUDE.md 초안 생성 |
| `/doctor` | 설치·설정 진단 |

---

## 키보드 단축키

| 단축키 | 동작 |
|--------|------|
| `Esc` | 실행 중단 (컨텍스트 유지) |
| `Esc` `Esc` | 롤백 메뉴 열기 |
| `Shift+Tab` | Normal → Auto-Accept → Plan Mode 순환 |
| `Ctrl+G` | Plan Mode에서 계획을 에디터로 열어 직접 편집 |
| `Ctrl+B` | 현재 태스크 백그라운드로 전환 |
| `!명령어` | 셸 명령 직접 실행 (토큰 소비 없음) |

---

## 모델 선택 기준

| 작업 유형 | 모델 | 이유 |
|-----------|------|------|
| 파일 탐색, grep, 코드 검색 | **Haiku** | 빠름, 저렴, 읽기 전용 |
| 일반 구현, CRUD, 스크립트 | **Sonnet** | Opus 대비 1.2% 차이, 5배 저렴 |
| 단일 파일 버그 수정 | **Sonnet** | 명확한 패턴은 충분 |
| 멀티파일 의존성 추적 디버깅 | **Opus** | 깊은 가설 추론 필요 |
| 아키텍처 결정, 복잡한 설계 | **Opus** | 제약 기반 트레이드오프 추론 |
| 계획=Opus + 실행=Sonnet | **opusplan** | 공식 하이브리드 에일리어스 |

```bash
/model opus    # 아키텍처 결정 구간
/model sonnet  # 일반 구현으로 복귀
/model opusplan # 계획·실행 자동 전환
```

---

## CLAUDE.md 계층 (우선순위 높음 → 낮음)

```
조직 정책     /Library/Application Support/ClaudeCode/CLAUDE.md  (읽기 전용)
개인 전역     ~/.claude/CLAUDE.md                                 (전 프로젝트 적용)
프로젝트 루트 ./CLAUDE.md                                         (팀 공유, git 커밋)
로컬 개인     ./CLAUDE.local.md                                   (git 제외, 개인 오버라이드)
서브디렉토리  ./src/api/CLAUDE.md                                 (해당 디렉토리 작업 시만 로드)
Rules         ./.claude/rules/*.md                                (경로 패턴 매칭 시만 로드)
```

**루트 CLAUDE.md에 담을 것**: 빌드/테스트 명령어, 절대 규칙, 현재 작업 상태
**담지 말 것**: 코드에서 읽을 수 있는 정보, 특정 파일 전용 규칙, 개인 선호도

---

## Skills frontmatter

```yaml
---
name: my-skill               # /my-skill 슬래시 커맨드로 등록
description: |               # Claude 자동 호출 트리거 조건 (트리거 키워드 작성)
  코드 변경 후 리뷰 필요 시 PROACTIVELY 사용.
model: sonnet                # haiku / sonnet / opus / inherit
context: fork                # 격리 실행 (메인 컨텍스트 보호)
agent: Explore               # context: fork 시 사용할 에이전트 타입
allowed-tools: Read, Grep    # ⚠️ Skills는 allowed-tools (서브에이전트는 tools:)
effort: high                 # low / medium / high / max
disable-model-invocation: true  # true면 수동 호출만 가능 (Claude 자동 호출 비활성)
---
```

**저장 위치**:
- `~/.claude/skills/<name>/SKILL.md` — 개인 전역
- `.claude/skills/<name>/SKILL.md` — 프로젝트

---

## 서브에이전트 frontmatter

```yaml
---
name: debugger
description: 멀티파일 버그 분석. 복잡한 버그에 PROACTIVELY 사용.
model: opus                  # haiku / sonnet / opus / inherit
tools: Read, Grep, Glob, Bash  # ⚠️ 서브에이전트는 tools (Skills는 allowed-tools:)
isolation: worktree          # 독립 git worktree에서 실행
memory: project              # 세션 간 메모리 유지 (user / project / local)
permissionMode: default      # default / acceptEdits / bypassPermissions / plan
---
```

**저장 위치**:
- `~/.claude/agents/<name>.md` — 개인 전역
- `.claude/agents/<name>.md` — 프로젝트

**내장 에이전트**:
| 에이전트 | 모델 | 특징 |
|----------|------|------|
| Explore | Haiku | 읽기 전용 탐색, 메인 컨텍스트 보호 |
| Plan | 상속 | Plan Mode 리서치 전담 |
| general-purpose | 상속 | 탐색 + 수정 복합 작업 |

---

## 컨텍스트 효율 전략

```bash
# 탐색은 서브에이전트에 위임 (메인 컨텍스트 보호)
"서브에이전트로 인증 모듈 구조 파악하고 요약해줘"

# 곁가지 질문은 /btw (히스토리 오염 없음)
/btw 이 함수가 정확히 뭘 반환해?

# 작업 전환 시 컨텍스트 초기화
/clear

# 2번 연속 실패하면 재시작
/clear  →  더 구체적인 프롬프트로 재시작
```

**컨텍스트 오염 주요 원인**:
| 원인 | 해결 |
|------|------|
| 파일 수십 개 탐색 | Explore 서브에이전트 위임 |
| 반복 수정 실패 누적 | 2회 후 `/clear` |
| CLAUDE.md 비대화 | 200줄 이하 유지 |
| MCP 도구 정의 과다 | Tool Search 자동 지연 로딩 확인 |

---

## Hooks 설정 빠른 예시

`.claude/settings.json` 또는 `~/.claude/settings.json`

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{ "type": "command", "command": "prettier --write $CLAUDE_PROJECT_DIR/src" }]
    }],
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{ "type": "command", "command": "jq -r '.tool_input.command' >> ~/.claude/cmd-log.txt" }]
    }],
    "Notification": [{
      "matcher": "",
      "hooks": [{ "type": "command", "command": "osascript -e 'display notification \"Claude 입력 대기 중\"'" }]
    }]
  }
}
```

---

## 입력 파이핑

```bash
cat error.log | claude "이 에러 원인 분석해줘"
npm test 2>&1 | claude "실패 테스트 수정해줘"
npm run build 2>&1 | claude "빌드 에러 수정해줘"
git diff --staged | claude "Conventional Commits 커밋 메시지 작성해줘"
gh pr diff 42 | claude "보안 취약점 리뷰해줘"
```

---

## 자주 쓰는 패턴

**추론 깊이 최대**
```
ultrathink: 이 분산 시스템의 경쟁 조건 원인을 분석해줘
```

**병렬 탐색**
```
3개 서브에이전트를 병렬로 띄워서 인증/DB/API 라우트를 각각 조사하고 요약해줘
```

**TDD 흐름**
```
1. "TDD로 진행. 먼저 실패하는 테스트만 작성해줘 (구현 코드 금지)"
2. 테스트 실패 확인 후 커밋
3. "이제 테스트를 통과하는 코드 작성해줘 (테스트 수정 금지)"
```

**효과적인 프롬프트**
```
"코드 수정 전에 관련 파일 먼저 탐색하고 계획 수립해줘"
"src/auth 폴더만 수정해줘"
"변경 후 테스트 실행해서 기존 기능 깨지지 않음 확인해줘"
```

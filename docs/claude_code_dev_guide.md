# Claude Code 개발 가이드라인

> **출처**: [docs.anthropic.com/en/docs/claude-code](https://docs.anthropic.com/en/docs/claude-code) 및 [code.claude.com](https://code.claude.com) 공식 문서 기준 (2026년 3월)

## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|-----------|
| v1.1 | 2026-03-23 | Skills frontmatter `tools` → `allowed-tools` 수정 (공식 문서 직접 검증) |
| v1.0 | 2026-03-23 | 최초 작성 |

---

## 목차

1. [Agentic Loop (에이전틱 루프)](#1-agentic-loop)
2. [CLAUDE.md (프로젝트 메모리 파일)](#2-claudemd)
3. [Channels (원격 채널)](#3-channels)
4. [Context Window (컨텍스트 윈도우)](#4-context-window)
5. [Hooks (훅)](#5-hooks)
6. [MCP - Model Context Protocol](#6-mcp---model-context-protocol)
7. [Memory (메모리 시스템)](#7-memory)
8. [Permission Mode (권한 모드)](#8-permission-mode)
9. [Plan Mode (계획 모드)](#9-plan-mode)
10. [Slash Commands (슬래시 명령어)](#10-slash-commands)
11. [Skills (스킬)](#11-skills)
12. [Subagents (서브에이전트)](#12-subagents)
13. [Worktrees (워크트리)](#13-worktrees)
14. [모델 라우팅 전략](#14-모델-라우팅-전략)
15. [컨텍스트 효율 전략](#15-컨텍스트-효율-전략)
16. [실전 베스트 프랙티스](#16-실전-베스트-프랙티스)

---

## 1. Agentic Loop

### 개념
Claude Code가 작업을 수행하는 핵심 실행 사이클. 단순한 챗봇과 달리 Claude Code는 파일을 읽고, 명령을 실행하고, 변경을 가하며, 결과를 검증하는 과정을 자율적으로 반복한다.

### 3단계 실행 흐름

| 단계 | 설명 |
|------|------|
| **1. Gather Context** | 관련 파일 탐색, git 상태 확인, 기존 코드 이해 |
| **2. Take Action** | 파일 편집, 명령 실행, 테스트 수행 |
| **3. Verify Results** | 변경 결과 확인, 테스트 통과 여부 검증 |

### Claude Code가 접근할 수 있는 자원

- **프로젝트 파일**: 현재 디렉토리 및 하위 디렉토리의 모든 파일
- **터미널**: 빌드 도구, git, 패키지 매니저 등 CLI에서 실행 가능한 모든 명령
- **Git 상태**: 현재 브랜치, 미커밋 변경사항, 최근 커밋 이력
- **CLAUDE.md**: 프로젝트 설정 및 지침 파일

### 주의사항
- 컨텍스트 윈도우가 채워질수록 성능이 저하된다
- 무관한 작업은 `/clear`로 컨텍스트를 정리한 뒤 새로 시작하는 것이 좋다

---

## 2. CLAUDE.md

### 개념
Claude Code 세션이 시작될 때 자동으로 로드되는 프로젝트 메모리 파일. 모든 에이전트와 세션이 공유하는 "헌법" 역할을 한다.

**핵심 원칙**: 루트 CLAUDE.md는 최소한으로 유지하고, 세부 지침은 계층 구조를 활용해 필요한 시점에만 로드되도록 분산한다. LLM이 신뢰성 있게 따를 수 있는 지침은 약 150~200개가 한계이며, Claude Code 시스템 프롬프트가 이미 50개를 사용한다. 너무 많은 내용을 루트에 몰아넣으면 모든 규칙의 준수율이 동시에 저하된다.

---

### 전체 계층 구조

```
우선순위 (높음 → 낮음)
│
├── 조직 정책  /Library/Application Support/ClaudeCode/CLAUDE.md (macOS)
│              읽기 전용, 팀/기업 단위 강제 규칙
│
├── 개인 전역  ~/.claude/CLAUDE.md
│              모든 프로젝트에 적용되는 개인 선호도
│
├── 프로젝트 루트  ./CLAUDE.md  ← 핵심, git 커밋
│                  팀 전체 공유, 항상 전체 로드
│
├── 로컬 개인 설정  ./CLAUDE.local.md
│                   git 제외(자동 .gitignore), 개인 오버라이드
│
├── 서브디렉토리  ./src/api/CLAUDE.md, ./packages/web/CLAUDE.md
│                 해당 디렉토리 작업 시에만 온디맨드 로드
│
└── Rules 디렉토리  ./.claude/rules/*.md
                    경로 패턴 매칭 시에만 로드 (파일 스코핑)
```

---

### 루트 CLAUDE.md — 최소한으로 유지

세션마다 항상 전체가 로드되므로, "없으면 Claude가 실수하는 것"만 담는다. 삭제해도 Claude가 코드에서 유추할 수 있는 내용은 넣지 않는다.

**담아야 할 것:**
- 빌드/테스트/실행 명령어 (Claude가 추론 불가)
- 절대 규칙 (`/generated/` 수정 금지 등)
- 현재 작업 상태 (멀티 에이전트 협업 시)
- 에이전트별 파일 소유권

**담지 말아야 할 것:**
- Claude가 코드에서 읽을 수 있는 기술 스택 정보
- 특정 파일 유형에만 적용되는 규칙 → `.claude/rules/`로
- 특정 작업에서만 필요한 도메인 지식 → Skills로
- 개인 선호도 → `CLAUDE.local.md`로

```markdown
# 프로젝트명

## 명령어
- `npm run dev`   — 개발 서버
- `npm test`      — 테스트 (단일: `npm test -- auth.test.ts`)
- `npm run build` — 프로덕션 빌드

## 절대 규칙
- /generated/ 폴더 수정 금지
- 결제 관련 코드는 반드시 리뷰 요청

## 커밋 컨벤션
Conventional Commits (feat/fix/docs/refactor/chore)
```

---

### 서브디렉토리 CLAUDE.md — 온디맨드 로드

해당 디렉토리의 파일을 작업할 때만 자동으로 로드된다. 루트를 오염시키지 않고 모듈별 세부 지침을 유지하는 핵심 방법이다.

```
monorepo/
├── CLAUDE.md                    # 공통 명령어, 절대 규칙만 (간결)
├── packages/
│   ├── api/
│   │   └── CLAUDE.md            # API 패키지 전용: 라우트 패턴, 에러 형식
│   ├── frontend/
│   │   └── CLAUDE.md            # 프론트엔드 전용: 컴포넌트 패턴, 스타일 규칙
│   └── shared/
│       └── CLAUDE.md            # 공유 패키지 전용: 타입 컨벤션
```

각 서브 CLAUDE.md는 해당 영역에만 집중한다:
```markdown
# packages/api/CLAUDE.md
## API 패턴
- 모든 엔드포인트에 Zod 입력 검증 필수
- 에러 응답 형식: { error: string, code: number }
- 요청 로깅에 correlation ID 포함
```

---

### .claude/rules/ — 파일 경로 기반 스코핑

특정 파일 패턴에 해당하는 작업을 할 때만 로드되는 규칙 파일. `paths` frontmatter로 활성화 조건을 지정한다.

```
.claude/rules/
├── testing.md           # paths 없음 → 항상 로드 (CLAUDE.md와 동등)
├── security.md          # paths: src/auth/**/* → 인증 코드 작업 시만
├── api-patterns.md      # paths: src/api/**/*.ts → API 파일 작업 시만
└── react-components.md  # paths: src/components/**/*.tsx → 컴포넌트 작업 시만
```

```markdown
---
paths:
  - src/api/**/*.ts
---
# API 개발 규칙
- 모든 엔드포인트에 입력 검증 필수
- 일관된 에러 응답 형식 사용: { error: string, code: number }
- 모든 요청에 correlation ID 로깅
```

> ⚠️ **알려진 버그**: `paths` frontmatter가 일부 버전에서 무시되고 항상 로드되는 버그가 보고됨 (GitHub Issue #16299, #16853). `globs:` 필드가 더 안정적으로 작동한다는 사용자 보고도 있음. `/context` 명령으로 실제 로드 상태를 확인할 것.

**팀 공유 규칙 심링크 패턴:**
```bash
# 조직 공통 규칙을 각 프로젝트에 심링크로 연결
ln -s ~/company-standards/security.md .claude/rules/security.md
```

---

### CLAUDE.local.md — 개인 오버라이드

git에 커밋되지 않는(자동 .gitignore) 개인 설정 파일. 팀에 공유하고 싶지 않은 개인 선호도를 여기에 기록한다.

```markdown
# CLAUDE.local.md (git 제외)
- 내 로컬 PostgreSQL은 포트 54321
- 설명은 간결하게 (시니어 개발자임)
- VS Code 터미널 사용 중, iTerm 명령어 제안 불필요
- 로컬 Supabase 에뮬레이터 사용
```

---

### @import — 상세 문서 참조

CLAUDE.md를 간결하게 유지하면서 필요한 시점에 상세 문서를 로드하는 패턴.

```markdown
# CLAUDE.md

## 참조 문서
- API 개발 시: @docs/api-guidelines.md 참고
- 배포 시: @docs/deployment-sop.md 참고
- DB 마이그레이션 시: @docs/migration-rules.md 참고
```

상세 내용은 별도 파일로 분리하되, Claude가 언제 읽어야 하는지 명시한다.

---

### 초기화 및 진단

```bash
/init      # 프로젝트 분석 후 CLAUDE.md 초안 자동 생성
/memory    # 현재 로드된 모든 메모리 파일 목록 확인
/context   # 컨텍스트 사용량 및 로드된 rules 확인
/insights  # 세션 패턴 분석 → CLAUDE.md 개선 힌트 제공
```

**유지보수 원칙:**
- Claude가 같은 실수를 반복한다 → CLAUDE.md가 너무 길거나 표현이 모호한 것. 짧게 다시 써라
- Claude가 CLAUDE.md에 이미 있는 내용을 질문한다 → 표현이 불명확한 것. 재작성
- 규칙을 강조하고 싶다면 `IMPORTANT`, `YOU MUST`, `NEVER` 접두어 사용
- 한 번 발생한 실수를 규칙으로 추가하기 전에 "이게 보편적으로 적용되는가?" 먼저 물어보라. 그렇지 않다면 Hook이나 스코프 규칙으로 처리

---

## 3. Channels

### 개념
텔레그램(Telegram) 또는 디스코드(Discord) 같은 메신저에서 메시지를 보내면 **로컬 머신에서 실행 중인 Claude Code 세션**으로 직접 전달되는 원격 접근 기능. 2026년 3월 20일 리서치 프리뷰로 출시됐다.

클라우드 환경이 아니라 내 컴퓨터의 세션에 연결되는 구조이므로, 메신저는 터미널 세션을 들여다보는 창(window) 역할을 한다. 파일시스템, git, MCP 등 모든 로컬 자원을 그대로 활용할 수 있다.

### 작동 원리

```
[텔레그램/디스코드] → MCP 서버 → <channel> 이벤트 → Claude Code 세션
                                                           ↓
[텔레그램/디스코드] ← reply 도구 ←─────────────── Claude 응답
```

MCP 서버가 메신저를 폴링하다가 메시지가 오면 활성 세션에 이벤트로 주입하고, Claude가 로컬 환경에서 작업한 뒤 reply 도구로 응답을 돌려보낸다.

### 요구사항

| 항목 | 내용 |
|------|------|
| Claude Code 버전 | v2.1.80 이상 |
| 런타임 | Bun 필수 (`curl -fsSL https://bun.sh/install | bash`) |
| 지원 플랫폼 | 텔레그램, 디스코드 (공식 제공) |

### 텔레그램 설정 — 6단계

**1단계: 봇 생성**
텔레그램에서 `@BotFather` 에게 `/newbot` 전송 → 봇 이름/유저명 설정 → **토큰 발급**
> ⚠️ 토큰은 비밀번호처럼 관리. 절대 공개하지 말 것.

**2단계: 플러그인 설치** (Claude Code 세션 안에서 실행)
```
/plugin install telegram@claude-plugins-official
/reload-plugins
```

**3단계: 토큰 등록**
```
/telegram:configure 123456789:AAHfiqksKZ8...
```
`~/.claude/channels/telegram/.env` 에 저장된다.

**4단계: `--channels` 플래그로 재시작** ← 가장 중요
```bash
# 기존 세션 종료 후
claude --channels plugin:telegram@claude-plugins-official

# 권한 프롬프트 없이 바로 실행하려면
claude --channels plugin:telegram@claude-plugins-official --dangerously-skip-permissions
```
이 플래그 없이 `claude`만 입력하면 봇이 연결되지 않는다.

**5단계: 페어링 (실제 연결)**
1. 텔레그램에서 내 봇에게 아무 메시지나 전송
2. 봇이 **6자리 코드**로 응답
3. Claude Code 터미널에서 입력:
```
/telegram:access pair 받은코드
```
이 순간부터 텔레그램 ↔ Claude Code 연결 완료.

**6단계: 보안 잠금**
페어링 후 모르는 사람의 접근을 차단:
```
/telegram:access policy allowlist
```

### MCP 도구 (봇이 Claude에게 제공하는 기능)

| 도구 | 기능 |
|------|------|
| `reply` | 메시지 전송. 파일 첨부 가능 (최대 50MB), 긴 텍스트 자동 분할 |
| `react` | 이모지 반응 추가 (👍 👎 ❤ 🔥 👀 등 텔레그램 고정 목록만 허용) |
| `edit_message` | 이전에 보낸 봇 메시지 수정 (진행 상황 업데이트에 유용) |

### 접근 제어 정책

| 정책 | 동작 |
|------|------|
| `pairing` (기본값) | 6자리 코드로 페어링한 사용자만 허용 |
| `allowlist` | 사전 등록된 사용자 ID만 허용 (권장) |
| `open` | 누구나 접근 가능 (비권장) |

### 제한사항

| 제한 | 내용 |
|------|------|
| 세션 유지 | 터미널을 닫으면 채널도 끊김 → `tmux`/`screen`으로 백그라운드 실행 필요 |
| 권한 프롬프트 | Claude가 승인 요청 시 터미널에서 직접 처리해야 함 (또는 `--dangerously-skip-permissions`) |
| 메시지 히스토리 | 텔레그램 Bot API 특성상 과거 메시지 조회 불가. 오프라인 중 메시지는 유실 |
| 공식 플러그인만 | 리서치 프리뷰 기간 중 `claude-plugins-official` 플러그인만 허용 |

### 원격 접근 방식 비교

| 방식 | 인터페이스 | 특징 |
|------|-----------|------|
| **Channels** | 텔레그램 / 디스코드 | 해킹 가능한 커스터마이징, MCP 기반 |
| **Remote Control** | Claude 공식 앱 / 웹 | 공식 UI, 설정 간단 |
| **Web Session** | claude.ai/code | 클라우드 실행, 로컬 파일 접근 불가 |

---

## 4. Context Window

### 개념
Claude Code가 하나의 세션에서 처리할 수 있는 최대 토큰 양. 모든 대화 내용, 파일 읽기 결과, 도구 실행 결과가 이 공간을 차지한다.

### 주요 수치

| 항목 | 크기 |
|------|------|
| 전체 컨텍스트 윈도우 | 200,000 토큰 (~150,000 단어) |
| CLAUDE.md 소비 | 500~2,000 토큰 |
| 500줄 파일 | 약 4,000 토큰 |
| 도구 결과 1회 | 200~2,000 토큰 |

### 컨텍스트 구성 비율 (일반적인 세션 기준)
- **80%**: 파일 읽기 및 도구 실행 결과
- **20%**: 대화 메시지 및 Claude 응답

### 컨텍스트 관리 명령어

| 명령어 | 기능 |
|--------|------|
| `/cost` | 현재 토큰 사용량 및 비용 확인 |
| `/compact` | 대화 내용을 요약하여 컨텍스트 절약 |
| `/clear` | 컨텍스트 초기화 (무관한 작업 전환 시 사용) |

### `.claudeignore` 활용
컨텍스트에 불필요한 파일을 제외하여 토큰 절약 (최대 50% 절감 가능):

```
# .claudeignore
node_modules/
*.lock
dist/
build/
*.min.js
*.map
coverage/
```

### 자동 압축 (Auto-compact)
컨텍스트가 약 80% 차면 자동 압축이 트리거된다. `/compact focus on <주제>` 형태로 특정 주제를 유지하며 압축할 수 있다.

---

## 5. Hooks

### 개념
Claude Code의 실행 라이프사이클 특정 시점에 자동으로 실행되는 사용자 정의 셸 명령어. LLM의 판단에 의존하는 것이 아니라 **결정론적으로 (deterministically)** 항상 실행되는 것이 특징이다.

### Hook 이벤트 종류

| 이벤트 | 실행 시점 | 주요 용도 |
|--------|-----------|-----------|
| `PreToolUse` | 도구 호출 전 | 명령 차단, 검증, 로깅 |
| `PostToolUse` | 도구 호출 후 | 자동 포맷팅, 결과 기록 |
| `Notification` | Claude가 입력 대기 시 | 데스크톱 알림 발송 |
| `SessionStart` | 세션 시작/재개 시 | 컨텍스트 주입 |
| `SessionEnd` | 세션 종료 시 | 정리 작업 |
| `UserPromptSubmit` | 사용자 프롬프트 제출 시 | 프롬프트 검증 |

### 설정 위치
`~/.claude/settings.json` (전역) 또는 `.claude/settings.json` (프로젝트)

### 설정 예시

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write $CLAUDE_PROJECT_DIR/src"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.command' >> ~/.claude/command-log.txt"
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

### MCP 도구 매칭 패턴
MCP 도구는 `mcp__<서버명>__<도구명>` 형식으로 매칭한다:
```json
{
  "matcher": "mcp__github__.*"
}
```

### 주요 활용 사례
- **자동 포맷팅**: 파일 편집 후 Prettier, gofmt 자동 실행
- **로깅**: 실행된 Bash 명령어 기록 (감사 추적)
- **보안**: 프로덕션 파일 또는 민감한 디렉토리 수정 차단
- **알림**: Claude가 입력 대기 중일 때 데스크톱 알림

### 보안 주의사항
- 입력값을 무조건 신뢰하지 말 것 (Validate inputs)
- 셸 변수는 반드시 따옴표 처리: `"$VAR"` (not `$VAR`)
- 파일 경로에 `..` 포함 여부 확인 (경로 순회 공격 방어)
- 스크립트 경로는 절대 경로 사용

---

## 6. MCP - Model Context Protocol

### 개념
Claude Code에 외부 서비스와 도구를 연결하는 프로토콜. MCP 서버를 통해 데이터베이스, API, 브라우저 자동화 등 다양한 외부 기능을 Claude Code에서 직접 사용할 수 있다.

### MCP 서버 추가 방법

```bash
# stdio 방식 (로컬 프로세스)
claude mcp add <이름> <명령어> [인수...]

# SSE 방식 (원격 서버)
claude mcp add --transport sse <이름> <URL>

# HTTP 방식
claude mcp add --transport http <이름> <URL>

# 환경 변수 포함
claude mcp add --transport stdio airtable \
  --env AIRTABLE_API_KEY=YOUR_KEY \
  -- npx -y airtable-mcp-server
```

### MCP 서버 관리

```bash
/mcp          # MCP 서버 목록 및 상태 확인
/mcp reconnect  # 서버 재연결
```

### 활용 사례
- **GitHub**: PR 검색, 이슈 생성, 코드 리뷰
- **파일시스템**: 프로젝트 외부 파일 접근
- **데이터베이스**: SQL 쿼리 직접 실행
- **브라우저 자동화**: 웹 스크래핑, E2E 테스트

---

## 7. Memory

### 개념
Claude Code가 세션 간에 정보를 유지하는 메커니즘. 각 세션은 기본적으로 독립적이지만, 메모리 시스템을 통해 중요한 정보를 다음 세션으로 전달할 수 있다.

### 메모리 유형 비교

| 유형 | 위치 | 관리 주체 | 특징 |
|------|------|-----------|------|
| **Project Memory** | `<프로젝트>/CLAUDE.md` | 개발자 작성 | 팀 공유, git 버전 관리 |
| **User Memory** | `~/.claude/CLAUDE.md` | 개발자 작성 | 개인 전용, 전 프로젝트 적용 |
| **Auto Memory** | `~/.claude/projects/.../MEMORY.md` | Claude 자동 생성 | 학습된 패턴, 최대 200줄 |

### Auto Memory (자동 메모리)
Claude가 작업하면서 자동으로 기록하는 메모리:
- 반복적인 패턴 감지
- 수정된 오류 기록
- 사용자 선호도 학습
- 10회 세션 후 평균 30~50줄의 메모

```bash
# 현재 로드된 메모리 파일 확인
/memory
```

### 세션 저장 및 재개

```bash
# 마지막 세션 재개
claude -c

# 특정 세션 재개
claude --resume <session_id>

# 세션 목록 확인
claude --list-sessions
```

### 세션 로컬 저장 구조
- 모든 메시지, 도구 사용, 결과가 로컬에 저장
- 코드 변경 전 파일 스냅샷 생성 (되돌리기 가능)
- 세션은 현재 디렉토리에 연결됨

---

## 8. Permission Mode

### 개념
Claude Code가 파일 수정, 명령 실행 등의 작업을 수행하기 전에 사용자 승인을 요청하는 방식을 제어하는 설정.

### 권한 모드 종류

| 모드 | 설명 | 전환 방법 |
|------|------|-----------|
| **Normal Mode** | 민감한 작업마다 승인 요청 | 기본값 |
| **Auto-Accept Mode** | 편집 작업 자동 승인 | `Shift+Tab` (1회) |
| **Plan Mode** | 실행 없이 계획만 수립 | `Shift+Tab` (2회) |

### 권한 설정 파일

```json
// .claude/settings.json
{
  "permissions": {
    "allow": ["Bash(npm run test)", "Read", "Write"],
    "deny": ["Bash(rm -rf)"]
  }
}
```

### 일괄 허용 도구 설정

```bash
# 배치 작업 시 특정 도구만 허용
claude --allowedTools "Read,Grep,Glob" -p "코드베이스 분석"

# 권한 건너뛰기 (주의: 신뢰할 수 있는 환경에서만 사용)
claude --dangerously-skip-permissions
```

---

## 9. Plan Mode

### 개념
Claude가 실제 코드 변경을 수행하지 않고 작업 계획만 수립하는 모드. 복잡한 작업을 시작하기 전에 접근 방식을 검토할 수 있다.

### 활성화 방법

```bash
# CLI 플래그로 시작
claude --permission-mode plan

# Headless 모드로 계획 수립
claude -p "인증 시스템을 OAuth2로 리팩토링해주세요" --permission-mode plan

# 세션 중 전환
# Shift+Tab 두 번 → ⏸ plan mode on 표시
```

### 활용 흐름
1. Plan Mode로 세션 시작
2. Claude가 현재 구현을 분석하고 상세 계획 수립
3. `Ctrl+G`로 텍스트 편집기에서 계획 직접 수정
4. 계획 승인 후 Claude가 실행으로 전환

### 권장 사용 시점
- 대규모 리팩토링 시작 전
- 복잡한 마이그레이션 작업
- 여러 파일에 영향을 주는 변경사항
- 팀 리뷰가 필요한 아키텍처 결정

---

## 10. Slash Commands

### 개념
Claude Code 세션 내에서 특별한 기능을 실행하는 `/`로 시작하는 명령어.

### 내장 슬래시 명령어

| 명령어 | 기능 |
|--------|------|
| `/help` | 사용 가능한 모든 명령어 표시 |
| `/init` | 프로젝트 분석 후 CLAUDE.md 자동 생성 |
| `/clear` | 대화 기록 초기화 (다른 작업 전환 시) |
| `/compact` | 대화 요약하여 컨텍스트 공간 확보 |
| `/cost` | 토큰 사용량 및 비용 확인 |
| `/model` | 사용 중인 모델 변경 |
| `/hooks` | Hook 설정 브라우저 열기 |
| `/mcp` | MCP 서버 관리 |
| `/memory` | 로드된 메모리 파일 확인 |
| `/agents` | 서브에이전트 관리 인터페이스 |
| `/rename` | 세션 이름 변경 |

### 커스텀 슬래시 명령어 생성

```bash
# 프로젝트 범위 커스텀 명령어
mkdir -p .claude/commands
# 또는 전역 커스텀 명령어
mkdir -p ~/.claude/commands
```

명령어 파일 예시 (`.claude/commands/review-pr.md`):
```markdown
# PR 코드 리뷰

PR #$ARGUMENTS를 검토하여 다음을 확인해주세요:
1. 코드 품질 및 가독성
2. 잠재적 버그
3. 성능 이슈
4. 보안 취약점
```

사용:
```
/review-pr 123
```

### Skills vs Slash Commands 비교

| 구분 | Slash Commands | Skills |
|------|---------------|--------|
| 호출 방식 | 사용자가 직접 입력 | Claude가 자율적으로 선택 |
| 파일 형식 | 단일 `.md` 파일 | 디렉토리 + `SKILL.md` + 스크립트 |
| 복잡도 | 간단한 프롬프트 | 복잡한 워크플로우 |
| 용도 | 빠른 단축키 | 재사용 가능한 역량 |

---

## 11. Skills

### 개념
Claude Code에 특정 도메인의 전문성과 워크플로우를 추가하는 모듈형 역량 파일. Slash Commands와 달리 Claude가 상황에 맞게 자율적으로 호출한다. **이름(name)이 `/슬래시커맨드`로도 자동 등록**되므로 하나의 파일이 자동 호출(스킬)과 수동 호출(커맨드) 양쪽으로 동작한다.

### 파일 구조

```
.claude/skills/
└── my-skill/
    ├── SKILL.md        # 메인 정의 파일 (필수)
    ├── scripts/        # 헬퍼 스크립트 (선택)
    └── references/     # 참조 문서 (선택)
```

### Frontmatter (프론트메터)란?

SKILL.md 파일 맨 위, `---` 마커 사이에 작성하는 YAML 형식의 메타데이터 블록. Claude Code가 스킬을 어떻게 로드하고 실행할지를 제어하는 설정값들이다.

```
---                ← 시작 마커
name: ...          ← 스킬 이름 (슬래시 커맨드명으로도 사용)
description:       ← 자동 호출 트리거 조건
model: ...         ← 이 스킬 실행 시 사용할 모델
context: ...       ← 실행 컨텍스트 방식
allowed-tools: ... ← 허용할 도구 목록 (Skills 전용. 서브에이전트는 `tools:` 사용)
---                ← 종료 마커

본문 (Claude에게 전달할 지침)
```

### 주요 Frontmatter 필드

| 필드 | 설명 | 예시 |
|------|------|------|
| `name` | 스킬 식별자. `/name`으로 수동 호출 가능 | `name: code-review` |
| `description` | Claude가 자동 호출 여부를 판단하는 트리거. "언제 써야 하나"를 모델 관점으로 작성 | `description: 코드 변경 후 리뷰 필요 시` |
| `model` | 이 스킬 전용 모델 (`haiku`, `sonnet`, `opus`, `inherit`) | `model: opus` |
| `context` | 실행 방식. 기본값은 메인 컨텍스트에서 실행. `fork`로 격리 실행 가능 | `context: fork` |
| `agent` | `context: fork` 시 사용할 서브에이전트 타입 | `agent: Explore` |
| `allowed-tools` | 허용 도구 화이트리스트. **Skills 전용 필드명** (서브에이전트는 `tools:` 사용) | `allowed-tools: Read, Grep, Glob` |
| `effort` | 추론 깊이 (`low`, `medium`, `high`) | `effort: high` |

### `context: fork` — 격리 실행

스킬이 **메인 컨텍스트를 오염시키지 않고** 독립된 서브에이전트에서 실행되는 모드. 수십 개 파일을 읽거나 대량 출력이 발생하는 스킬에 필수다.

```markdown
---
name: deep-research
description: |
  코드베이스 탐색 및 분석. 광범위한 파일 탐색이 필요할 때 PROACTIVELY 사용.
context: fork      # 격리된 서브에이전트에서 실행
agent: Explore     # Haiku 기반 읽기 전용 탐색 에이전트
---

$ARGUMENTS 를 철저히 조사하세요:
1. Glob, Grep으로 관련 파일 탐색
2. 코드를 읽고 분석
3. 구체적인 파일 참조와 함께 요약 반환
```

> ⚠️ **`agent:`와 `model:`은 함께 쓰지 않는다.** `agent: Explore`를 지정하면 해당 서브에이전트(Haiku)가 실행 주체가 되므로 `model:` 필드는 의미가 없다. 더 강한 모델로 분석하고 싶다면 `agent:` 없이 `model: opus`만 지정하거나, 아예 서브에이전트(`.claude/agents/`)로 분리하는 것이 권장된다.

> ⚠️ **알려진 버그**: `/스킬명`으로 직접 호출(Skill tool 경유) 시 `context: fork`와 `agent:` 필드가 무시되고 메인 컨텍스트에서 실행되는 버그가 보고돼 있다(GitHub Issue #17283). 완전한 격리가 필요하면 `.claude/agents/`의 서브에이전트로 구성하는 것이 더 확실하다.

**`context: fork` 사용 시 동작 방식:**
- 스킬 본문 전체가 서브에이전트의 프롬프트가 됨
- 메인 대화 히스토리에 접근 불가 (`$ARGUMENTS`로 필요한 정보를 명시적으로 전달)
- 중간 도구 호출·파일 읽기는 서브에이전트 내부에만 머물고 메인에는 최종 요약만 반환
- `agent: Explore` 지정 시 Haiku 기반 읽기 전용 에이전트 사용

### SKILL.md 작성 예시

```markdown
---
name: generating-commit-messages
description: |
  Git diff를 분석하여 Conventional Commits 형식의 커밋 메시지를 생성합니다.
  코드 변경이 완료된 후 PROACTIVELY 사용하세요.
---

당신은 Git 커밋 메시지 작성 전문가입니다.

## 워크플로우
1. `git diff --staged`로 변경사항 확인
2. 변경의 목적과 영향 분석
3. Conventional Commits 형식으로 메시지 작성 (feat/fix/docs/refactor)
```

### 자율 호출 유도
`description`에 다음 문구 포함 시 Claude가 적극적으로 사용:
- `"use PROACTIVELY"` / `"MUST BE USED"` / `"항상 사용"`
- description은 요약이 아니라 **트리거 조건**을 모델 관점으로 기술해야 한다

### 플러그인 마켓플레이스
```bash
/plugin                          # 마켓플레이스 탐색
/plugin marketplace add <URL>    # 플러그인 설치
/skills                          # 현재 로드된 스킬 목록 확인
```

### 커맨드와 스킬의 통합 (v2.1.3 이후)

과거에는 커맨드(`.claude/commands/`)와 스킬(`.claude/skills/`)이 별개 개념이었으나, **v2.1.3에서 통합됐다.** 같은 이름의 파일이 두 위치 중 어디 있든 동일하게 `/이름` 슬래시 커맨드로 등록되고 동일하게 동작한다.

| 구분 | 위치 | 현황 |
|------|------|------|
| 구형 커맨드 | `.claude/commands/deploy.md` | 하위 호환 유지, 계속 동작 |
| 신형 스킬 | `.claude/skills/deploy/SKILL.md` | 권장 방식 |
| 동작 결과 | 둘 다 `/deploy` 생성 | 스킬이 우선순위 높음 |

**핵심 차이**: 스킬은 커맨드가 할 수 없는 추가 기능을 지원한다.

| 기능 | 구형 커맨드(`.claude/commands/`) | 신형 스킬(`.claude/skills/`) |
|------|----------------------------------|------------------------------|
| `/슬래시커맨드` 수동 호출 | ✅ | ✅ |
| Claude 자동 호출(description 기반) | ❌ | ✅ |
| 지원 파일 번들링 (`scripts/`, `references/`) | ❌ | ✅ |
| `context: fork` 격리 실행 | ❌ | ✅ |
| `model:` 모델 지정 | ❌ | ✅ |
| `hooks:` 라이프사이클 훅 | ❌ | ✅ |

**실용 지침**: 기존 `.claude/commands/` 파일은 그대로 동작하므로 강제 마이그레이션 불필요. 신규 작성은 `.claude/skills/`를 사용하고, 위 추가 기능이 필요 없는 단순 프롬프트 단축키라면 구형 커맨드 방식도 충분히 유효하다.

```bash
# 두 방식이 완전히 동일하게 /review 커맨드를 만든다
.claude/commands/review.md          # 구형, 하위 호환
.claude/skills/review/SKILL.md      # 신형, 추가 기능 지원
```

---

## 12. Subagents

### 개념
특정 작업 유형을 전담하는 전문화된 AI 서브에이전트. 메인 세션과 독립적인 컨텍스트 윈도우를 가지며, 메인 세션이 고수준 목표에 집중할 수 있도록 작업을 위임받는다.

**핵심 원리**: 서브에이전트의 중간 도구 호출과 파일 읽기 결과는 서브에이전트 내부에만 머문다. 메인 세션에는 최종 메시지(요약)만 반환된다. 수십 개 파일을 탐색해도 메인 컨텍스트에는 그 내용이 쌓이지 않는다.

### 내장 서브에이전트 (Built-in)

Claude Code가 자동으로 사용하는 빌트인 에이전트들:

| 에이전트 | 모델 | 역할 | 특징 |
|----------|------|------|------|
| **Explore** | Haiku (빠름) | 파일 탐색, 코드 검색 | 읽기 전용. 탐색 결과가 메인 컨텍스트에 쌓이지 않음 |
| **Plan** | Sonnet / Opus(opusplan) | 계획 수립 | Plan Mode에서 코드베이스 리서치 담당 |
| **General-purpose** | Sonnet | 탐색 + 수정 복합 작업 | 모든 도구 접근 가능 |

### 컨텍스트 격리 구조

```
메인 세션 (오케스트레이터)
  │
  ├── "인증 모듈 분석해줘" → Explore 서브에이전트
  │                            ├── auth.ts 읽기 (50k 토큰)
  │                            ├── middleware.ts 읽기 (30k 토큰)
  │                            └── → "요약: JWT 검증은 X, 갱신은 Y" 반환
  │                                   ↑ 메인이 받는 건 이것뿐
  │
  └── 요약 기반으로 구현 진행 (메인 컨텍스트 절약)
```

### 서브에이전트 Frontmatter 주요 필드

| 필드 | 설명 | 예시 |
|------|------|------|
| `name` | 에이전트 식별자 | `name: debugger` |
| `description` | 자동 호출 트리거 조건 | `description: 멀티파일 버그 분석 시` |
| `model` | 전용 모델 (`haiku`/`sonnet`/`opus`/`inherit`) | `model: opus` |
| `tools` | 허용 도구 화이트리스트 | `tools: Read, Grep, Glob` |
| `isolation` | `worktree` 설정 시 독립 git worktree에서 실행 | `isolation: worktree` |
| `permissionMode` | 권한 모드 | `permissionMode: default` |

### 서브에이전트 파일 형식 예시

```markdown
---
name: test-runner
description: |
  테스트 실행 및 실패 수정을 전담합니다.
  코드 변경이 발생하면 PROACTIVELY 테스트를 실행하세요.
model: sonnet
tools: Bash, Read, Write
isolation: worktree
---

당신은 테스트 자동화 전문가입니다.

코드 변경을 감지하면:
1. 관련 테스트를 실행합니다
2. 실패한 테스트를 분석합니다
3. 원래 테스트 의도를 유지하며 수정합니다
4. 수정 후 테스트를 재실행하여 통과를 확인합니다
```

### 서브에이전트 호출 방법

```bash
# 명시적 호출
"test-runner 서브에이전트로 실패하는 테스트를 수정해주세요"
"서브에이전트를 사용해서 인증 모듈이 토큰 갱신을 어떻게 처리하는지 조사해줘"

# /agents 명령어로 관리 (생성/편집/목록)
/agents
```

### 서브에이전트 사용 패턴

**Debugger → Implementer 패턴**: 분석과 구현을 모델별로 분리

```markdown
# .claude/agents/debugger.md
---
name: debugger
description: 멀티파일 버그 분석 전담. 의존성 추적, 비동기 경쟁조건 등 복잡한 버그에 사용.
model: opus
tools: Read, Grep, Glob, Bash
---
가설을 열거하고 근거를 추적한 뒤 원인을 확정하세요.
수정 코드는 작성하지 말고 분석 결과와 수정 방향만 반환하세요.
```

```markdown
# .claude/agents/implementer.md
---
name: implementer
description: debugger의 분석 결과를 받아 실제 코드 수정 담당.
model: sonnet
tools: Read, Write, Edit, Bash
---
전달받은 분석 결과를 바탕으로 코드를 수정하세요.
```

**Writer/Reviewer 패턴**: 작성과 검토 분리 (편향 제거)
```
1. Claude A (Sonnet): 코드 작성
2. Claude B (Opus, 읽기 전용): 작성된 코드를 편견 없이 검토
```

**병렬 탐색 패턴**: 독립적인 영역 동시 분석
```
"3개 서브에이전트를 병렬로 띄워서 인증 모듈, DB 레이어, API 라우트를
각각 조사하고 요약해줘" → 메인은 3개 요약만 수신
```

### 서브에이전트가 역효과인 경우

- **단일 파일 내 명확한 버그**: Sonnet으로 직접 수정이 빠름
- **컨텍스트 게이트키핑 위험**: 전담 에이전트가 너무 세분화되면 메인이 전체 맥락을 잃음
- **순차적 의존 작업**: 이전 결과가 다음 작업에 필요한 경우 직렬 실행이 낫다
- **서브에이전트 중첩 불가**: 서브에이전트는 또 다른 서브에이전트를 생성할 수 없음

---

## 13. Worktrees

### 개념
동일한 git 저장소의 여러 브랜치를 동시에 독립적인 작업 디렉토리에서 작업할 수 있게 하는 git 기능. Claude Code에서는 여러 에이전트가 충돌 없이 병렬로 작업할 때 사용한다.

### 자동 생성 경로
```
<저장소>/.claude/worktrees/<n>/
```
- 브랜치명: `worktree-<n>`
- 기본 원격 브랜치에서 분기

### Worktree 생성 방법

```bash
# Claude에게 요청
"worktree에서 작업해줘"
"worktree를 시작해줘"

# 서브에이전트가 자동 사용하도록 설정
# .claude/agents/my-agent.md의 frontmatter에:
# isolation: worktree
```

### Worktree 종료 시 동작
- **변경사항 없음**: worktree와 브랜치 자동 삭제
- **변경사항 있음**: 유지 또는 삭제 선택 가능

### 활용 시나리오
- 여러 기능을 동시에 개발할 때
- 실험적인 변경을 격리하여 테스트할 때
- Agent Teams에서 병렬 서브에이전트 실행 시

---

## 14. 모델 라우팅 전략

### 개념
서브에이전트의 `model` 필드와 `opusplan` 에일리어스를 활용해 작업 유형에 따라 최적의 모델을 자동 배정하는 전략. 모든 작업에 Opus를 쓰면 비용이 폭발하고, Sonnet만 쓰면 복잡한 추론에서 품질이 떨어진다.

### 모델별 성능·비용 기준 (2026년 3월 기준)

| 모델 | SWE-bench | API 가격(입력/출력) | 속도 | 특징 |
|------|-----------|---------------------|------|------|
| **Opus 4.6** | 80.8% | $15/$75 per 1M | 느림 | 깊은 추론, Agent Teams, 1M 컨텍스트 |
| **Sonnet 4.6** | 79.6% | $3/$15 per 1M | 빠름 | Opus 대비 1.2% 차이, 5배 저렴 |
| **Haiku 4.5** | 73.3% | $1/$5 per 1M | 매우 빠름 | 탐색·검색 전용, 10~15배 저렴 |

> Sonnet 4.6은 Opus 4.6 대비 SWE-bench 점수 1.2점 차이로 일반 구현에서는 품질이 사실상 동등하다.

### 작업 유형별 모델 배정 기준

| 작업 유형 | 추천 모델 | 이유 |
|-----------|-----------|------|
| 파일 탐색, grep, 코드 검색 | **Haiku** | 읽기 전용, 빠름, 저렴 |
| 일반 구현, CRUD, 컴포넌트, 스크립트 | **Sonnet** | 품질 차이 없음, 5배 저렴 |
| 단일 파일 버그 수정 | **Sonnet** | 명확한 패턴의 버그는 Sonnet으로 충분 |
| 멀티파일 의존성 추적 디버깅 | **Opus** | 가설 열거·의존성 추론 깊이가 다름 |
| 아키텍처 결정, 제약 조건 많은 설계 | **Opus** | 트레이드오프를 제약 기반으로 추론 |
| Agent Teams 사용 | **Opus** | Sonnet에서 지원 안 됨 |

### opusplan — 공식 하이브리드 모드

Anthropic이 공식 제공하는 자동 모델 전환 에일리어스:
- **Plan Mode(계획 수립)** → Opus 사용
- **실행(구현) 단계** → Sonnet으로 자동 전환

```bash
# 세션 시작 시
claude --model opusplan

# 또는 세션 중
/model opusplan
```

> ⚠️ **알려진 버그**: opusplan 사용 시 서브에이전트 스폰이 모두 Opus로 라우팅되어 Sonnet 할당량이 소비되지 않는 현상이 보고됨. 정밀한 제어가 필요한 경우 서브에이전트 frontmatter에서 `model` 필드를 직접 지정하는 것이 더 예측 가능하다.

### 서브에이전트 기반 Debugger→Implementer 패턴

분석(Opus)과 구현(Sonnet)을 명시적으로 분리:

```markdown
# .claude/agents/debugger.md
---
name: debugger
description: 멀티파일 버그, 비동기 경쟁조건, 의존성 추적이 필요한 복잡한 버그 분석 전담.
model: opus
tools: Read, Grep, Glob, Bash
context: fork
---
가설을 열거하고 근거를 추적한 뒤 원인을 확정하세요.
수정 코드는 작성하지 말고 분석 결과와 수정 방향만 반환하세요.
```

```markdown
# .claude/agents/implementer.md
---
name: implementer
description: debugger 분석 결과를 바탕으로 코드 수정 담당.
model: sonnet
tools: Read, Write, Edit, Bash
---
전달받은 분석 결과를 바탕으로 코드를 수정하세요.
```

사용 흐름:
```
"debugger 서브에이전트로 이 버그 원인 파악해줘"
  → Opus가 멀티파일 추론, 요약만 메인에 반환
"implementer 서브에이전트로 분석 결과 기반으로 수정해줘"
  → Sonnet이 실제 코드 변경
```

### 세션 중 수동 모델 전환

```bash
/model opus    # 아키텍처 결정 구간 진입 시
/model sonnet  # 일반 구현으로 복귀
/model haiku   # 간단한 탐색 작업 시
```

비용 절감 효과: Opus 전용 대비 **60~80% 절감** 가능.

---

## 15. 컨텍스트 효율 전략

### 왜 메인 컨텍스트를 최소로 유지해야 하는가

컨텍스트 품질 저하는 한계치가 아닌 **20~40% 사용 시점부터** 시작된다. LLM의 어텐션 메커니즘이 컨텍스트 증가에 따라 희석되기 때문이다. 200,000 토큰 중 40,000 토큰만 써도 품질이 떨어지기 시작할 수 있다. 대규모 프로젝트에서 메인 컨텍스트를 "의사결정 레이어"로만 유지하는 것은 품질과 비용 모두에 직결된다.

### 메인 컨텍스트 오염 경로와 해결책

| 오염 원인 | 토큰 소비 | 해결 수단 |
|-----------|-----------|-----------|
| 코드베이스 탐색 (파일 수십 개 읽기) | 매우 높음 | Explore 서브에이전트 위임 |
| 테스트 실행 / 로그 분석 출력 | 높음 | 서브에이전트 위임 |
| 반복 수정 실패 누적 | 중간 | 2회 실패 후 `/clear` + 재시작 |
| MCP 도구 정의 로딩 | 세션 시작 시 최대 33% | MCP Tool Search 자동 지연 로딩 |
| 곁가지 질문과 답변 | 낮지만 누적 | `/btw` 사용 |
| CLAUDE.md 비대화 | 세션마다 500~2,000 토큰 | 200줄 이하로 유지, Hook으로 대체 |

### 계층화 아키텍처 — 메인은 오케스트레이터만

```
메인 컨텍스트 (오케스트레이터)
  │  담당: 목표 설정, 서브에이전트 지시, 최종 결정
  │
  ├── Explore 서브에이전트 (Haiku)
  │   담당: 파일 탐색, 코드 검색
  │   → 수십 개 파일 읽어도 메인에 요약만 반환
  │
  ├── Debugger 서브에이전트 (Opus, context: fork)
  │   담당: 복잡한 버그 원인 분석
  │   → 분석 결과만 반환, 중간 과정 격리
  │
  ├── Implementer 서브에이전트 (Sonnet)
  │   담당: 실제 코드 수정
  │   → 변경 완료 후 결과만 반환
  │
  └── Security Reviewer 서브에이전트 (Opus, 읽기 전용)
      담당: 보안 취약점 검토
      → 리뷰 결과만 반환
```

### 단계별 컨텍스트 격리 워크플로우

대규모 피처 구현 시 권장 흐름:

```
[새 세션 시작]
  ↓
1. 탐색 → "서브에이전트로 인증 모듈 구조 파악해줘"
   (Explore/Haiku, 메인에 요약만 수신)
  ↓
2. 계획 → opusplan 또는 Plan Mode
   (Opus가 계획, Sonnet이 실행)
  ↓
3. 구현 → 좁은 범위로 집중, 파일 5개 이상이면 서브에이전트 고려
  ↓
4. 검증 → "서브에이전트로 보안 검토해줘"
   (별도 컨텍스트에서 신선한 시각으로 검토)
  ↓
5. 다음 태스크 → /clear 또는 새 세션
```

### /btw — 곁가지 질문 격리

Claude Code v2.1.72(2026년 3월 10일)에서 추가된 명령어. 메인 대화 히스토리에 추가되지 않는 임시 질문 채널.

```bash
/btw calculate_metrics 함수가 정확히 뭘 반환해?
/btw 이 접근 방식 vs 다른 방식의 트레이드오프가 뭐야?
```

- 현재 세션의 **프롬프트 캐시를 재사용**하므로 추가 비용 거의 없음
- 답변은 오버레이로 표시되고 닫으면 사라짐 (히스토리에 저장 안 됨)
- **읽기 전용**, 도구 사용 불가
- 일관된 사용 시 세션 토큰 소비 최대 **50% 절감** 가능

### MCP Tool Search — 도구 정의 지연 로딩

MCP 서버 7개 활성화 시 도구 정의만으로 세션 시작 전 **67,300 토큰(33.7%)** 소비. Claude Code는 MCP 도구가 컨텍스트의 10% 이상을 차지하면 Tool Search를 자동 활성화해 최대 **95% 절감**이 가능하다.

```bash
/context    # 현재 컨텍스트 사용량 확인 (Tool Search 적용 여부 포함)
```

### 모노레포 CLAUDE.md 계층화

```
monorepo/
├── CLAUDE.md              # 전체 공통 컨벤션 (항상 로드, 간결하게)
├── packages/
│   ├── api/CLAUDE.md      # API 패키지 전용 (해당 디렉토리 작업 시만 로드)
│   ├── frontend/CLAUDE.md # 프론트엔드 전용
│   └── shared/CLAUDE.md   # 공유 패키지 전용
└── .claude/
    ├── agents/            # 역할별 서브에이전트
    └── skills/            # context: fork 스킬들
```

- 루트 CLAUDE.md: **200줄 이하**, 항상 로드되는 핵심만
- 서브디렉토리 CLAUDE.md: 해당 영역 작업 시에만 로드됨
- AGENTS.md 존재만으로 평균 실행 시간 29% 감소, 출력 토큰 17% 감소 (108,000줄 C# 프로젝트 연구 결과)

### 컨텍스트 관리 명령어 정리

| 명령어 | 사용 시점 | 효과 |
|--------|-----------|------|
| `/btw <질문>` | 곁가지 질문 | 히스토리 오염 없이 답변 |
| `/compact` | 컨텍스트 50% 전 선제적으로 | 대화 요약하여 공간 확보 |
| `/compact focus on <주제>` | 특정 주제 유지하며 압축 | 다음 작업 관련 내용만 보존 |
| `/clear` | 무관한 새 작업 시작 시 | 컨텍스트 완전 초기화 |
| `/context` | 수시로 | 현재 사용량 확인 |
| `/cost` | 세션 종료 전 | 토큰/비용 확인 |

---

## 16. 실전 베스트 프랙티스

### CLI vs IDE Extensions — 역할 구분

Claude Code는 터미널 CLI와 IDE 확장(VS Code, JetBrains 등) 두 가지 방식으로 사용할 수 있다. 두 도구는 경쟁 관계가 아니라 역할이 다르며 동시에 사용할 수 있다.

| 구분 | CLI (`claude`) | IDE Extensions |
|------|---------------|----------------|
| **주 역할** | 메인 개발 도구 | 보조 도구 |
| **컨텍스트** | 전체 프로젝트, 터미널, git, MCP 접근 | 현재 열린 파일 중심 |
| **에이전트 기능** | 서브에이전트, Hooks, Worktree, Channels 풀 지원 | 제한적 |
| **적합한 작업** | 피처 구현, 리팩토링, 디버깅, 테스트, 배포 자동화 | 인라인 자동완성, 빠른 설명, 소규모 편집 |
| **세션 지속성** | 세션 재개, 병렬 세션, Worktree 지원 | 파일 단위 |

**권장 워크플로우**: CLI를 주 작업 인터페이스로 사용하고, IDE Extension은 코드 작성 중 빠른 자동완성이나 인라인 질문용으로 활용한다. 같은 프로젝트에서 충돌 없이 병행 가능하다.

---

### `--dangerously-skip-permissions`

기본 모드에서 Claude Code는 파일 수정, bash 명령 실행 등 민감한 작업마다 사용자 승인을 요청한다. 장시간 자율 작업에서 흐름을 방해하는 이 프롬프트를 **전부 건너뛰는** 플래그다.

```bash
# 기본 사용
claude --dangerously-skip-permissions

# Channels(원격)와 함께 — 자리 비운 사이 자율 실행
claude --channels plugin:telegram@claude-plugins-official --dangerously-skip-permissions

# 별칭 등록으로 편리하게 (예: ~/.zshrc)
alias cc='claude --dangerously-skip-permissions'
```

**안전하게 사용하는 3가지 조건**:

1. **로컬 개발 환경에서만** — 프로덕션 서버, CI 파이프라인에서 사용 금지
2. **git으로 추적되는 프로젝트에서만** — `/rewind` 또는 `git checkout`으로 되돌릴 수 있어야 함
3. **Worktree 격리 환경이면 더 안전** — `claude --worktree feature-x`와 함께 쓰면 메인 브랜치 보호

> 이름이 무섭게 느껴지지만 로컬 개발에서 git 추적만 된다면 실제 위험도는 낮다. 문제가 생기면 `git checkout` 또는 `/rewind`로 복구 가능하다.

**관련 설정**: Permission Mode 섹션(8번), `.claude/settings.json`의 `permissions.allow/deny`로 특정 명령만 허용하는 방식도 참고.

---

### 컨텍스트 관리

**자주 하는 실수와 해결책**:

| 실수 | 해결책 |
|------|--------|
| 관련 없는 작업을 같은 세션에서 처리 | 작업 전환 시 `/clear` 사용 |
| 같은 오류를 반복 수정하다 컨텍스트 오염 | 2번 실패 후 `/clear` + 더 나은 프롬프트로 재시작 |
| CLAUDE.md가 너무 길어 중요 규칙이 묻힘 | Claude가 이미 잘 하는 내용은 삭제, Hook으로 대체 |

---

### TDD (테스트 주도 개발) 워크플로우

```
1. Claude에게 TDD를 할 것을 명시 (mock 구현 방지)
2. 실패하는 테스트 작성 요청
3. 테스트가 실패하는 것 확인 요청 (구현 코드 작성 금지)
4. 만족스러우면 테스트 커밋
5. 테스트를 통과하는 코드 작성 요청 (테스트 수정 금지)
6. 코드 리팩토링
```

---

### 코드베이스 탐색 팁

```bash
# 새 프로젝트 온보딩 시 유용한 질문들
"이 프로젝트의 전체 구조를 설명해줘"
"인증 플로우가 어떻게 구현되어 있어?"
"foo.rs 134번째 줄의 async move { ... }가 뭘 하는 거야?"
"CustomerOnboardingFlowImpl이 처리하는 엣지 케이스가 뭐야?"

# 서브에이전트로 탐색하면 메인 컨텍스트 보호
"서브에이전트를 사용해서 인증 모듈 구조를 파악하고 요약해줘"
```

---

### 세션 관리 치트시트

```bash
# 세션 시작 / 재개
claude                          # 새 세션
claude -c                       # 마지막 세션 이어서
claude --resume <session-id>    # 특정 세션 재개
claude --resume "세션이름"      # 이름으로 재개
claude --list-sessions          # 세션 목록 확인

# 세션 격리
claude --worktree <브랜치명>    # 독립 git worktree 세션 시작

# 세션 중
/rename <이름>                  # 중요한 세션 이름 붙여두기
/cost                           # 현재 토큰 사용량·비용
/context                        # 컨텍스트 사용량 확인
```

---

### 입력 파이핑 활용

CLI 특성을 활용해 외부 명령 출력을 Claude에게 직접 전달할 수 있다. 로그 분석, 테스트 수정, 코드 리뷰 자동화에 유용하다.

```bash
# 에러 로그 분석
cat error.log | claude "이 에러 원인 분석해줘"

# 테스트 실패 수정
npm test 2>&1 | claude "실패하는 테스트 원인 파악하고 수정해줘"

# diff 기반 커밋 메시지 작성
git diff --staged | claude "Conventional Commits 형식으로 커밋 메시지 작성해줘"

# 빌드 에러 수정
npm run build 2>&1 | claude "빌드 에러 수정해줘"

# PR 리뷰 자동화 (gh CLI 필요)
gh pr diff 42 | claude "보안 취약점과 코드 품질 문제를 리뷰해줘"
```

---

### 키보드 단축키

| 단축키 | 동작 |
|--------|------|
| `Esc` | Claude 실행 중단 (컨텍스트 유지) |
| `Esc` + `Esc` | `/rewind` 메뉴 열기 — 체크포인트 목록에서 롤백 선택 |
| `Ctrl+G` | Plan Mode에서 계획을 텍스트 에디터로 열어 직접 편집 |
| `Shift+Tab` | Normal → Auto-Accept → Plan Mode 순환 전환 |
| `Ctrl+B` | 현재 태스크를 백그라운드로 전환 |
| `Shift+Down` | Agent Teams에서 팀메이트 간 전환 |
| `Ctrl+R` | 트랜스크립트 모드 토글 (대화 전체 기록 보기) |
| `!명령어` | 셸 명령 직접 실행 (Claude 거치지 않음, 토큰 절약) |

---

### Headless 모드 — 자동화 / CI 파이프라인

`-p` / `--print` 플래그로 대화 없이 단일 쿼리를 실행하고 결과를 출력한다. 스크립트나 CI/CD에 Claude Code를 통합할 때 핵심이다.

```bash
# 기본 헤드리스 실행
claude -p "이 PR의 보안 이슈를 요약해줘"

# JSON 출력 (파싱 가능)
claude -p "테스트 실패 원인 분석" --output-format json

# 허용 도구 제한 (범위 통제)
claude -p "코드베이스 분석" --allowedTools "Read,Grep,Glob"

# 병렬 실행 — 여러 작업 동시 처리
for file in src/api/*.ts; do
  claude -p "이 파일의 보안 취약점을 찾아줘: $file" &
done
wait

# Plan Mode와 함께 — 실행 없이 계획만
claude -p "인증 시스템을 OAuth2로 마이그레이션하는 계획 수립"   --permission-mode plan
```

> OAuth 구독 계정(Pro/Max)의 토큰을 CI 자동화에 사용하는 것은 이용약관 위반이다. CI/CD 자동화는 반드시 API Key 방식을 사용해야 한다.

---

### 유용한 명령어 모음

**변경사항 확인 및 롤백**
```bash
/diff      # 이번 세션에서 Claude가 변경한 파일 전체 diff 확인 (커밋 전 필수 체크)
/rewind    # 체크포인트 목록 → 코드만 / 대화만 / 둘 다 롤백 중 선택
```

**추론 깊이 조절**
```bash
# 프롬프트에 ultrathink 포함 → 최대 추론 깊이 활성화
"ultrathink: 이 분산 시스템의 경쟁 조건 원인을 분석해줘"
"ultrathink를 사용해서 이 아키텍처의 트레이드오프를 분석해줘"

# effort 레벨로 조절
/effort low     # 빠르고 저렴하게 (단순 작업)
/effort high    # 깊은 추론 (복잡한 문제)
/effort max     # Opus 전용, 제한 없는 추론 깊이
```

**진단 및 분석**
```bash
/insights   # 세션 패턴 분석 HTML 리포트 생성 → CLAUDE.md 개선 힌트
/diff       # 세션 중 변경사항 전체 리뷰
/memory     # 로드된 메모리 파일 목록 확인
/context    # 컨텍스트 사용량 및 로드된 rules 확인
```

**프로젝트 관련**
```bash
/init          # 프로젝트 분석 후 CLAUDE.md 초안 자동 생성
/sandbox       # OS 수준 샌드박스 격리 모드
/permissions   # 특정 명령어 허용 목록 관리
```

---

### 병렬 세션 활용

```bash
# 같은 문제에 대한 실험적 접근
# 세션 1 (Worktree A): 접근 방식 A 시도
claude --worktree approach-a
# 세션 2 (Worktree B): 접근 방식 B 시도
claude --worktree approach-b
# 두 결과를 비교하여 최선의 방법 선택, 나머지 Worktree 삭제
```

---

### 효과적인 프롬프팅

1. **먼저 탐색하고 계획 수립**: "코드를 수정하기 전에 먼저 관련 파일을 찾아보고 계획을 수립해줘"
2. **범위 제한**: "src/auth 폴더만 수정해줘"
3. **검증 포함**: "변경 후 테스트를 실행하여 기존 기능이 깨지지 않음을 확인해줘"
4. **커밋 포함**: "완료 후 변경사항을 커밋해줘"
5. **ultrathink 활용**: 복잡한 문제는 프롬프트에 `ultrathink` 포함으로 깊은 추론 유도

### 멀티 에이전트 메모리 공유

여러 에이전트(서브에이전트, 병렬 세션 등)가 하나의 프로젝트에서 작업할 때 일관성을 유지하는 방법.

**레이어 1 — CLAUDE.md: 모든 에이전트가 공유하는 기반**

모든 에이전트는 세션 시작 시 동일한 CLAUDE.md를 읽는다. 아키텍처 결정, 현재 작업 상태, 에이전트별 담당 영역을 여기에 기록하면 별도 동기화 없이 일관된 행동을 유지할 수 있다.

```markdown
# CLAUDE.md (에이전트 공유 섹션 예시)

## 현재 작업 상태
- API 레이어: 리팩토링 완료 ✅ (backend-agent)
- DB 마이그레이션: 진행 중 🔄 (backend-agent)
- 테스트: 대기 중 ⏳ (test-agent)

## 에이전트별 파일 소유권 (충돌 방지)
- frontend-agent: src/components/, src/pages/
- backend-agent: src/api/, src/services/
- test-agent: tests/

## 아키텍처 결정 로그
- 2026-03-20: JWT 갱신 방식 rotate로 변경
- /generated/ 폴더 절대 수정 금지
```

**레이어 2 — 파일시스템: 상세 상태 공유**

CLAUDE.md는 간결하게 유지하고, 상세한 진행 상태는 별도 파일로 관리한다. 에이전트가 필요할 때만 읽어 컨텍스트 낭비 없이 협력할 수 있다.

```
.planning/
├── progress.md      # 완료/진행/대기 상태 (모든 에이전트가 갱신)
├── decisions.md     # 날짜+이유 포함 아키텍처 결정 로그
└── agent-notes/
    ├── frontend.md  # frontend-agent 전용 메모
    └── backend.md   # backend-agent 전용 메모
```

**레이어 3 — 서브에이전트 전용 MEMORY.md: 학습 누적**

서브에이전트 frontmatter에 `memory: project`를 설정하면 에이전트 전용 MEMORY.md가 `.claude/memory/` 에 생성되고 시스템 프롬프트에 자동 로드된다. `project` 스코프로 설정하면 git으로 팀 전체가 공유할 수 있다.

```markdown
---
name: security-reviewer
model: opus
tools: Read, Grep, Glob
memory: project    # .claude/memory/security-reviewer/MEMORY.md 에 저장
---

PR 검토 전 반드시 메모리를 확인하세요.
완료 후 발견한 패턴을 메모리에 저장하세요.
```

```bash
# 활용 패턴
"security-reviewer 서브에이전트로 이 PR 검토해줘. 이전에 발견한 패턴도 참고해서."
# 작업 완료 후:
"새로 발견한 패턴을 메모리에 저장해줘"
```

---

### Agent Teams (리서치 프리뷰)

> ⚠️ **현재 실험적 기능**으로 기본 비활성화 상태다. 토큰 소모가 표준 세션 대비 **약 7배** 수준으로 크고, Max 플랜($100/월 이상)에서 사용을 권장한다. Pro 플랜에서는 한도가 빠르게 소진된다. 현 시점에서는 서브에이전트 패턴으로 대부분의 요구를 충족할 수 있다.

서브에이전트와의 핵심 차이는 **에이전트 간 직접 소통** 가능 여부다. 서브에이전트는 결과를 메인에게만 보고하지만, Agent Teams는 팀메이트끼리 직접 메시지를 주고받고 공유 태스크 리스트에서 작업을 자가 클레임한다.

| 구분 | 서브에이전트 | Agent Teams |
|------|------------|-------------|
| 에이전트 간 소통 | 메인 경유만 가능 | 직접 메시지 가능 |
| 태스크 조율 | 메인이 수집 | 공유 태스크 리스트 |
| 토큰 비용 | 단일 대비 4~7x | 단일 대비 ~7x |
| 안정성 | 안정 | 실험적 (기본 비활성) |

```json
// 활성화 방법 (settings.json)
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

공식 문서: https://code.claude.com/docs/en/agent-teams

---

## 참고 자료

- **공식 문서**: https://docs.anthropic.com/en/docs/claude-code/overview
- **베스트 프랙티스**: https://code.claude.com/docs/en/best-practices
- **일반 워크플로우**: https://code.claude.com/docs/en/common-workflows
- **Channels 가이드**: https://code.claude.com/docs/en/channels
- **Hooks 가이드**: https://docs.anthropic.com/en/docs/claude-code/hooks-guide
- **서브에이전트**: https://code.claude.com/docs/en/sub-agents
- **Agent Teams**: https://code.claude.com/docs/en/agent-teams
- **모델 설정**: https://code.claude.com/docs/en/model-config
- **Skills 가이드**: https://code.claude.com/docs/en/skills
- **릴리즈 노트**: https://docs.anthropic.com/en/release-notes/claude-code

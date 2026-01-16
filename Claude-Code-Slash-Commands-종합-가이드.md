<!--
@date: 2026-01-16 22:00:00 +0900
@categories: AI, Claude Code
@tags: AI,  claude-code, slash-commands, claude-commands, Claude.write
-->

# Claude Code Slash Commands 종합 가이드 [#](https://claude.ai/public/artifacts/ae3567e1-96d8-474d-be2c-6ebb1ca6c1ff)

##

[**Slash commands**](https://code.claude.com/docs/en/slash-commands)

## 개요

Claude Code의 Slash Commands는 반복적으로 사용하는 프롬프트를 마크다운 파일로 정의하여 간단한 명령어로 실행할 수 있게 해주는 강력한 기능입니다. 이는 개발 워크플로우를 표준화하고, 팀 내에서 일관된 작업 패턴을 공유하며, 자주 사용하는 지시사항을 효율적으로 재사용할 수 있게 합니다.

Slash Commands는 단순히 텍스트 스니펫을 저장하는 것을 넘어, 동적 인자 전달, Bash 명령 실행, 파일 참조, 그리고 특정 도구 권한 설정까지 지원하는 완전한 자동화 도구입니다. 개발자는 프로젝트별 명령어와 개인용 명령어를 분리하여 관리할 수 있으며, 디렉토리 구조를 통한 네임스페이싱으로 명령어를 체계적으로 조직할 수 있습니다.

## Slash Commands와 Skills의 차이점

Claude Code에서 Slash Commands와 Agent Skills는 서로 다른 목적으로 설계되었으며, 각각의 장점을 이해하고 적절히 활용하는 것이 중요합니다.

### Slash Commands를 사용해야 하는 경우

Slash Commands는 빠르고 반복적으로 사용하는 간단한 프롬프트에 최적화되어 있습니다. 한 파일에 담을 수 있는 명확한 지시사항이나 자주 사용하는 템플릿이라면 Slash Commands로 구현하는 것이 효율적입니다. 사용자가 명시적으로 `/command` 형식으로 호출해야 하므로, 언제 실행될지 정확히 제어할 수 있습니다.

예를 들어, 코드 리뷰를 요청하는 `/review` 명령어, 코드를 쉬운 용어로 설명하는 `/explain` 명령어, 성능 문제를 분석하는 `/optimize` 명령어 같은 단순하지만 자주 사용하는 작업들이 이에 해당합니다. 이런 명령어들은 단일 마크다운 파일로 충분하며, 프로젝트 전반에서 일관된 방식으로 활용할 수 있습니다.

### Agent Skills를 사용해야 하는 경우

Agent Skills는 여러 단계로 구성된 복잡한 워크플로우, 스크립트나 유틸리티가 필요한 작업, 여러 파일에 걸쳐 구조화된 지식이 필요한 경우에 적합합니다. Skills는 Claude가 맥락을 파악하여 자동으로 발견하고 활용하므로, 사용자가 명시적으로 호출하지 않아도 필요할 때 자동으로 적용됩니다.

PDF 처리 Skill의 경우 폼 작성 스크립트와 검증 로직을 포함하고, 데이터 분석 Skill은 다양한 데이터 타입별 참조 문서를 제공하며, 문서화 Skill은 스타일 가이드와 템플릿을 함께 관리할 수 있습니다. Skills는 디렉토리 구조 안에 SKILL.md 메인 파일과 함께 관련 리소스, 스크립트, 참조 자료를 모두 포함할 수 있습니다.

### 구조적 차이

Slash Commands는 단일 마크다운 파일(.md)로 구성되며, 프로젝트 범위(`.claude/commands/`)나 개인 범위(`~/.claude/commands/`)에 저장됩니다. 명령어 실행은 사용자가 명시적으로 `/command-name` 형식으로 호출해야 하며, Git을 통해 팀원들과 공유할 수 있습니다.

반면 Agent Skills는 디렉토리 구조로 구성되며, SKILL.md를 중심으로 여러 파일, 스크립트, 템플릿을 포함합니다. `.claude/skills/` 또는 `~/.claude/skills/`에 위치하며, Claude가 대화 맥락을 분석하여 자동으로 발견하고 활용합니다. 복잡한 기능에 대한 풍부한 컨텍스트와 검증 스크립트, 체계적인 참조 자료를 제공할 수 있습니다.

### 선택 가이드라인

동일한 프롬프트를 반복적으로 사용하고, 단일 파일로 충분하며, 실행 시점을 명시적으로 제어하고 싶다면 Slash Commands를 선택하세요. 반대로 Claude가 자동으로 기능을 발견하고 활용해야 하고, 여러 파일이나 스크립트가 필요하며, 검증 단계가 포함된 복잡한 워크플로우를 구현하거나, 팀 전체가 상세한 표준화된 가이드가 필요하다면 Agent Skills를 선택하는 것이 적합합니다.

두 접근 방식은 상호 배타적이지 않으며, 프로젝트에서 필요에 따라 함께 사용할 수 있습니다.

## 내장 Slash Commands

Claude Code는 다양한 내장 명령어를 제공하여 개발 환경을 효율적으로 관리할 수 있게 합니다. 주요 명령어들의 용도는 다음과 같습니다.

프로젝트 관리와 관련된 명령어로는 `/init`(프로젝트를 CLAUDE.md로 초기화), `/add-dir`(추가 작업 디렉토리 지정), `/memory`(CLAUDE.md 메모리 파일 편집)가 있습니다. 대화 관리 명령어로는 `/clear`(대화 기록 삭제), `/compact`(대화 압축), `/rewind`(대화 되돌리기), `/resume`(이전 세션 재개), `/rename`(세션 이름 변경), `/export`(대화 내보내기)가 제공됩니다.

모델 및 설정 관련 명령어로는 `/model`(AI 모델 선택), `/output-style`(출력 스타일 설정), `/theme`(색상 테마 변경), `/config`(설정 인터페이스 열기), `/status`(상태 정보 확인)가 있습니다. 개발 도구 통합을 위해서는 `/agents`(커스텀 AI 서브에이전트 관리), `/mcp`(MCP 서버 연결 관리), `/ide`(IDE 통합 관리), `/hooks`(도구 이벤트 훅 관리), `/plugin`(플러그인 관리)이 제공됩니다.

분석 및 모니터링 명령어로는 `/context`(현재 컨텍스트 사용량 시각화), `/cost`(토큰 사용 통계), `/stats`(일일 사용량, 세션 기록 시각화), `/usage`(플랜 사용 한도 및 rate limit 상태)가 있습니다. 코드 리뷰와 보안을 위해 `/review`(코드 리뷰 요청), `/security-review`(보안 리뷰), `/pr-comments`(풀 리퀘스트 코멘트 보기)가 제공됩니다.

## 커스텀 Slash Commands 생성

### 프로젝트 범위 명령어 생성

프로젝트 범위 명령어는 특정 프로젝트의 `.claude/commands/` 디렉토리에 저장되며, Git을 통해 팀원들과 공유됩니다. `/help` 명령어로 조회할 때 명령어 설명 뒤에 "(project)"가 표시되어 프로젝트 전용 명령어임을 알 수 있습니다.

예를 들어, 코드 최적화를 위한 `/optimize` 명령어를 생성하려면 다음과 같이 진행합니다:

```bash
# 프로젝트 commands 디렉토리 생성
mkdir -p .claude/commands

# optimize.md 파일 생성
cat > .claude/commands/optimize.md << 'EOF'
---
description: 코드를 분석하여 성능 최적화 제안
---

이 코드를 분석하여 성능 문제를 찾아내고 최적화 방안을 제시해주세요:

- 알고리즘 복잡도 분석
- 메모리 사용 패턴 검토
- 불필요한 연산 제거 방안
- 캐싱 기회 식별
- 데이터베이스 쿼리 최적화 (해당되는 경우)
EOF
```

이제 프로젝트 내에서 `/optimize`를 입력하면 이 명령어가 실행됩니다.

### 개인 범위 명령어 생성

개인 범위 명령어는 모든 프로젝트에서 사용할 수 있으며, `~/.claude/commands/` 디렉토리에 저장됩니다. `/help`에서 "(user)"로 표시되어 개인 명령어임을 구분할 수 있습니다.

보안 검토를 위한 개인 명령어를 생성하는 예시입니다:

```bash
# 개인 commands 디렉토리 생성
mkdir -p ~/.claude/commands

# security-review.md 파일 생성
cat > ~/.claude/commands/security-review.md << 'EOF'
---
description: 보안 취약점을 체크하고 개선 방안 제시
---

이 코드의 보안 취약점을 검토해주세요:

- SQL Injection 가능성
- XSS 취약점
- 인증/인가 로직 검증
- 민감 정보 노출 여부
- 입력 검증 및 sanitization
- 암호화 및 해싱 적절성
EOF
```

### 네임스페이싱을 통한 명령어 조직화

서브디렉토리를 사용하여 관련 명령어들을 그룹화할 수 있습니다. 디렉토리 이름은 명령어 설명에 나타나지만 명령어 이름 자체에는 영향을 주지 않습니다.

프론트엔드와 백엔드 명령어를 분리하는 예시:

```bash
# 프론트엔드 명령어
mkdir -p .claude/commands/frontend
cat > .claude/commands/frontend/component.md << 'EOF'
---
description: React 컴포넌트 생성 및 최적화
---

React 컴포넌트를 생성하거나 최적화해주세요. 다음 사항을 고려합니다:

- 함수형 컴포넌트와 Hooks 사용
- Props 타입 정의 (TypeScript)
- 성능 최적화 (useMemo, useCallback)
- 접근성 (a11y) 고려
- 재사용 가능한 구조
EOF

# 백엔드 명령어
mkdir -p .claude/commands/backend
cat > .claude/commands/backend/api.md << 'EOF'
---
description: REST API 엔드포인트 생성 및 검증
---

REST API 엔드포인트를 설계하고 구현해주세요:

- RESTful 원칙 준수
- 에러 핸들링
- 입력 검증 및 sanitization
- 응답 형식 표준화
- API 문서 작성
EOF
```

이렇게 하면 `/component` 명령어는 "(project:frontend)"로, `/api` 명령어는 "(project:backend)"로 표시됩니다.

## 인자(Arguments) 활용

### 전체 인자 캡처 ($ARGUMENTS)

`$ARGUMENTS` 플레이스홀더는 명령어에 전달된 모든 인자를 캡처합니다:

```bash
cat > .claude/commands/fix-issue.md << 'EOF'
---
description: 이슈 번호에 따라 버그 수정
argument-hint: [issue-number] [priority]
---

이슈 #$ARGUMENTS를 우리의 코딩 표준에 따라 수정해주세요:

- 코드 스타일 가이드 준수
- 단위 테스트 작성
- 에러 핸들링 추가
- 커밋 메시지 규칙 준수
EOF
```

사용 예시:

```
> /fix-issue 123 high-priority
# $ARGUMENTS가 "123 high-priority"로 치환됨
```

### 위치 인자 ($1, $2, ...)

개별 인자에 접근하려면 위치 매개변수를 사용합니다:

```bash
cat > .claude/commands/review-pr.md << 'EOF'
---
description: PR을 검토하고 담당자에게 할당
argument-hint: [pr-number] [priority] [assignee]
---

PR #$1을 검토하고, 우선순위 $2로 설정하여 $3에게 할당해주세요.

검토 시 다음 사항을 확인:
- 보안성
- 성능
- 코드 스타일
- 테스트 커버리지
EOF
```

사용 예시:

```
> /review-pr 456 high alice
# $1 = "456", $2 = "high", $3 = "alice"
```

## Bash 명령 실행

명령어가 실행되기 전에 Bash 명령을 수행하고 그 출력을 컨텍스트에 포함할 수 있습니다. `!` 접두사를 사용하며, frontmatter에 허용된 Bash 도구를 명시해야 합니다.

Git 커밋 생성 명령어 예시:

~~~bash
cat > .claude/commands/commit.md << 'EOF'
---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*), Bash(git diff:*), Bash(git branch:*), Bash(git log:*)
description: Git 변경사항을 분석하여 커밋 생성
---

## 컨텍스트 정보

- 현재 Git 상태: !`git status`
- 변경된 내용 (staged + unstaged): !`git diff HEAD`
- 현재 브랜치: !`git branch --show-current`
- 최근 커밋: !`git log --oneline -10`

## 작업 내용

위 변경사항을 바탕으로 의미 있는 Git 커밋을 생성해주세요.
커밋 메시지는 다음 형식을 따릅니다:

```
<type>(<scope>): <subject>

<body>

<footer>
```

- type: feat, fix, docs, style, refactor, test, chore 중 하나
- scope: 변경 범위
- subject: 50자 이내의 간결한 설명
- body: 상세 설명 (필요시)
- footer: Breaking changes, 이슈 번호 등
EOF
~~~

이 명령어는 실행 시 Git 상태를 자동으로 수집하여 적절한 커밋 메시지를 생성합니다.

## 파일 참조

`@` 접두사를 사용하여 파일 내용을 명령어에 포함할 수 있습니다:

```bash
cat > .claude/commands/refactor.md << 'EOF'
---
description: 코드를 현대적인 패턴으로 리팩토링
---

다음 파일들을 검토하여 리팩토링해주세요:

@src/legacy/old-module.js

다음과 같은 현대적 패턴을 적용:
- ES6+ 문법
- 모듈화 개선
- 함수형 프로그래밍 패턴
- 타입 안정성 강화

참고할 좋은 예시:
@src/modern/example-module.js
EOF
```

## Frontmatter 옵션 상세

### allowed-tools

명령어에서 사용할 수 있는 도구를 제한합니다:

```markdown
---
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
description: Git 작업 전용 명령어
---
```

### argument-hint

자동완성 시 표시될 인자 힌트를 제공합니다:

```markdown
---
argument-hint: add [tagId] | remove [tagId] | list
description: 태그 관리
---
```

### context와 agent

Sub-agent 컨텍스트에서 명령어를 실행하려면 `context: fork`를 설정하고, 필요시 특정 에이전트 타입을 지정합니다:

```markdown
---
context: fork
agent: general-purpose
description: 독립된 컨텍스트에서 실행
---
```

### model

특정 모델을 사용하도록 지정합니다:

```markdown
---
model: claude-3-5-haiku-20241022
description: Haiku 모델로 빠르게 처리
---
```

### disable-model-invocation

`Skill` 도구가 이 명령어를 자동으로 호출하지 못하도록 방지합니다:

```markdown
---
disable-model-invocation: true
description: 수동으로만 실행 가능
---
```

## Hooks 정의

명령어 실행 중 특정 시점에 추가 작업을 수행하는 훅을 정의할 수 있습니다:

```bash
cat > .claude/commands/deploy.md << 'EOF'
---
description: 스테이징 환경에 배포 (검증 포함)
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-deploy.sh"
          once: true
---

현재 브랜치를 스테이징 환경에 배포합니다.

배포 전 자동으로 검증 스크립트가 실행됩니다.
EOF
```

`once: true` 옵션은 세션당 한 번만 훅을 실행하며, 이후에는 자동으로 제거됩니다.

## Extended Thinking 활성화

명령어에 확장 사고(Extended Thinking) 키워드를 포함하면 Claude가 더 깊이 있게 분석합니다:

```bash
cat > .claude/commands/architect.md << 'EOF'
---
description: 시스템 아키텍처 설계 (심층 분석)
---

이 요구사항에 대한 시스템 아키텍처를 설계해주세요.

깊이 생각해보고(think carefully), 다음을 고려하세요:

- 확장성과 성능
- 보안과 데이터 보호
- 유지보수성
- 비용 효율성
- 기술 스택 선택 근거

각 설계 결정에 대한 트레이드오프를 분석하고,
대안들과 비교하여 최적의 솔루션을 제시해주세요.
EOF
```

## Skill 도구를 통한 자동 호출

`Skill` 도구는 Claude가 대화 중 자동으로 커스텀 명령어를 호출할 수 있게 합니다. Claude가 특정 명령어를 사용하도록 유도하려면 프롬프트나 CLAUDE.md 파일에서 슬래시를 포함한 명령어 이름을 언급하세요:

```markdown
# CLAUDE.md

유닛 테스트를 작성하기 전에는 항상 /write-unit-test 명령어를 실행하세요.
```

### Skill 도구 비활성화

Claude가 명령어를 자동으로 호출하지 못하도록 하려면:

```bash
/permissions
# deny 규칙에 추가: Skill
```

### 특정 명령어만 비활성화

특정 명령어의 자동 호출만 방지하려면 frontmatter에 추가:

```markdown
---
disable-model-invocation: true
---
```

## 플러그인 명령어

플러그인은 커스텀 명령어를 제공할 수 있으며, 설치 후 자동으로 사용 가능합니다.

### 플러그인 명령어 구조

플러그인의 `commands/` 디렉토리에 마크다운 파일을 배치:

```
my-plugin/
├── commands/
│   ├── format.md
│   └── validate.md
└── plugin.json
```

### 플러그인 명령어 호출

```bash
# 직접 호출 (충돌이 없는 경우)
/format

# 플러그인 접두사 사용 (이름 충돌 시)
/my-plugin:format

# 인자 전달
/format --style=prettier
```

## MCP Slash Commands

MCP 서버가 제공하는 프롬프트는 자동으로 슬래시 명령어로 등록됩니다.

### MCP 명령어 형식

```
/mcp__<서버이름>__<프롬프트이름> [인자]
```

### MCP 명령어 사용 예시

```bash
# GitHub MCP 서버의 PR 목록
/mcp__github__list_prs

# 인자와 함께 사용
/mcp__github__pr_review 456
/mcp__jira__create_issue "버그 제목" high
```

### MCP 서버 관리

```bash
# MCP 서버 상태 확인
/mcp

# OAuth 인증
/mcp  # 메뉴에서 인증 선택

# 사용 가능한 도구 및 프롬프트 조회
/mcp  # 서버 선택 후 상세 정보 확인
```

## 권한 관리

### MCP 도구 전체 승인

서버의 모든 도구를 승인하려면:

```
mcp__github
# 또는
mcp__github__*
```

### 특정 도구만 승인

```
mcp__github__get_issue
mcp__github__list_issues
```

### Skill 도구 권한

```
# 정확히 일치
Skill(commit)

# 접두사 일치 (모든 인자 허용)
Skill(review-pr:*)
```

## 실전 예제

### 1. 코드 리뷰 자동화

```bash
cat > .claude/commands/code-review.md << 'EOF'
---
description: 포괄적인 코드 리뷰 수행
allowed-tools: Bash(git diff:*), Bash(git log:*)
---

## 변경 사항

!`git diff main...HEAD`

## 최근 커밋

!`git log main..HEAD --oneline`

## 리뷰 체크리스트

다음 항목들을 검토해주세요:

1. **기능성**: 요구사항을 정확히 구현했는가?
2. **보안**: 취약점이 없는가?
3. **성능**: 비효율적인 코드가 없는가?
4. **가독성**: 코드가 명확하고 이해하기 쉬운가?
5. **테스트**: 적절한 테스트가 포함되었는가?
6. **문서**: 필요한 문서화가 되어 있는가?
7. **스타일**: 프로젝트 코딩 스타일을 따르는가?

각 항목에 대해 구체적인 피드백을 제공하고,
개선이 필요한 부분은 수정 방안을 제시해주세요.
EOF
```

### 2. API 문서 생성

```bash
cat > .claude/commands/api-doc.md << 'EOF'
---
description: OpenAPI 스펙 기반 API 문서 생성
argument-hint: [endpoint-file]
---

@$ARGUMENTS 파일의 API 엔드포인트를 분석하여
OpenAPI 3.0 스펙 문서를 생성해주세요.

포함할 내용:
- 엔드포인트 경로 및 HTTP 메소드
- 요청/응답 스키마
- 인증 요구사항
- 에러 코드 및 메시지
- 사용 예시

마크다운과 YAML 두 가지 형식으로 작성해주세요.
EOF
```

### 3. 데이터베이스 마이그레이션

```bash
cat > .claude/commands/db-migration.md << 'EOF'
---
description: 데이터베이스 마이그레이션 스크립트 생성
argument-hint: [description]
allowed-tools: Bash(ls:*), Bash(cat:*)
---

## 현재 마이그레이션 파일들

!`ls -la migrations/`

## 최근 마이그레이션

!`cat migrations/$(ls -t migrations/ | head -1)`

## 새 마이그레이션 생성

"$ARGUMENTS"에 대한 마이그레이션 스크립트를 생성해주세요.

다음을 포함:
- up 마이그레이션 (변경 적용)
- down 마이그레이션 (롤백)
- 인덱스 및 제약조건
- 데이터 마이그레이션 (필요시)

파일명은 타임스탬프 기반으로 생성하고,
트랜잭션 안전성을 보장해주세요.
EOF
```

### 4. 테스트 커버리지 개선

```bash
cat > .claude/commands/improve-coverage.md << 'EOF'
---
description: 테스트 커버리지 분석 및 개선
allowed-tools: Bash(npm:*), Bash(jest:*)
---

## 현재 커버리지 리포트

!`npm run test:coverage 2>&1 | tail -20`

## 분석 및 개선

위 커버리지 리포트를 분석하여:

1. 커버되지 않은 주요 영역 식별
2. 각 영역에 대한 테스트 케이스 제안
3. 엣지 케이스 및 에러 시나리오 고려
4. 테스트 코드 작성

목표: 80% 이상의 라인 커버리지 달성
EOF
```

### 5. 성능 프로파일링

```bash
cat > .claude/commands/profile.md << 'EOF'
---
description: 성능 병목 지점 분석 및 최적화
argument-hint: [file-path]
---

@$ARGUMENTS 파일의 성능을 분석해주세요.

## 분석 항목

1. **시간 복잡도**: 알고리즘의 Big-O 분석
2. **공간 복잡도**: 메모리 사용 패턴
3. **병목 지점**: 가장 느린 부분 식별
4. **최적화 기회**:
   - 불필요한 반복 제거
   - 캐싱 가능성
   - 병렬 처리 가능성
   - 데이터 구조 개선

## 최적화 제안

각 최적화에 대해:
- 예상 성능 개선도
- 구현 복잡도
- 트레이드오프
- 개선된 코드 예시

벤치마크 코드도 함께 제공해주세요.
EOF
```

## 명령어 검색 및 관리

### 사용 가능한 명령어 조회

```bash
# 모든 명령어 목록
/help

# 특정 카테고리 필터링
/help | grep project
/help | grep user
```

### 명령어 자동완성

입력 중 어디서든 `/`를 입력하면 사용 가능한 명령어가 자동완성됩니다.

### 컨텍스트 사용량 모니터링

```bash
# 현재 컨텍스트 사용량 확인
/context

# Skill 도구의 문자 예산 확인
# 기본값: 15,000자
# 환경변수로 커스터마이징: SLASH_COMMAND_TOOL_CHAR_BUDGET
```

## 디버깅 및 문제 해결

### 디버그 모드 실행

```bash
claude --debug

# 이후 명령어 실행 시 상세 로그 출력
/your-command
```

### 명령어가 표시되지 않는 경우

1. **파일 위치 확인**:
   - 프로젝트: `.claude/commands/`
   - 개인: `~/.claude/commands/`

2. **파일 확장자 확인**: `.md` 확장자 필수

3. **Frontmatter 검증**:
   ```markdown
   ---
   description: 명령어 설명 (필수)
   ---
   ```

4. **이름 충돌 확인**: 같은 이름의 프로젝트/개인 명령어가 있는지 확인

### Skill 도구 문제

```bash
# Skill 도구가 명령어를 인식하는지 확인
claude --debug
# 그 다음 어떤 쿼리든 입력하여 로그 확인

# 특정 명령어가 자동 호출되지 않는 경우
# frontmatter 확인:
# disable-model-invocation: true 가 설정되어 있지 않은지
```

## 모범 사례

### 1. 명확한 설명 작성

Frontmatter의 `description`은 간결하면서도 명확해야 합니다:

```markdown
---
# 좋은 예
description: PR을 검토하고 보안, 성능, 스타일을 체크

# 나쁜 예
description: 검토
---
```

### 2. 인자 힌트 제공

사용자가 어떤 인자를 전달해야 하는지 명확히 안내:

```markdown
---
argument-hint: [pr-number] [priority: low|medium|high] [assignee]
---
```

### 3. 컨텍스트 정보 수집

Bash 명령을 활용하여 필요한 정보를 자동으로 수집:

```markdown
---
allowed-tools: Bash(git status:*), Bash(ls:*)
---

현재 상태: !`git status`
파일 목록: !`ls -la src/`
```

### 4. 체계적인 디렉토리 구조

관련 명령어를 그룹화:

```
.claude/commands/
├── git/
│   ├── commit.md
│   ├── pr.md
│   └── review.md
├── test/
│   ├── unit.md
│   ├── integration.md
│   └── e2e.md
└── deploy/
    ├── staging.md
    └── production.md
```

### 5. 적절한 도구 권한 설정

필요한 도구만 허용하여 보안 강화:

```markdown
---
# 필요한 Git 명령만 허용
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*)
---
```

### 6. 재사용 가능한 패턴

프로젝트 전반에서 일관된 패턴 유지:

```markdown
---
description: [동사] [대상] [세부사항]
# 예: "분석하여 API 엔드포인트 보안 취약점"
---
```

### 7. 문서화

복잡한 명령어는 주석과 섹션 헤더로 구조화:

```markdown
---
description: 복잡한 배포 프로세스
---

## 1단계: 사전 검증
!`./scripts/pre-deploy-check.sh`

## 2단계: 빌드
[빌드 지시사항]

## 3단계: 배포
[배포 지시사항]

## 4단계: 사후 검증
[검증 지시사항]
```

## 팀 협업 전략

### Git을 통한 공유

프로젝트 명령어는 Git으로 버전 관리하여 팀원들과 공유:

```bash
# .gitignore 예외 설정
!.claude/commands/**/*.md

# 커밋
git add .claude/commands/
git commit -m "Add custom slash commands for code review workflow"
git push
```

### 명명 규칙 표준화

팀 내에서 일관된 명명 규칙을 사용:

```
동사-대상.md
예: review-pr.md, analyze-performance.md, generate-docs.md
```

### 문서화 템플릿

새 명령어를 만들 때 사용할 템플릿:

```markdown
---
description: [이 명령어가 무엇을 하는지]
argument-hint: [예상되는 인자들]
allowed-tools: [필요한 도구들]
---

## 목적

[왜 이 명령어가 필요한지]

## 사용법

[구체적인 사용 예시]

## 주의사항

[알아야 할 제약사항이나 주의점]
```

## 마이그레이션 가이드

### Skills에서 Slash Commands로

단순한 프롬프트는 Slash Commands로 마이그레이션:

**이전 (Skill)**:
```
.claude/skills/code-review/
├── SKILL.md
└── checklist.md
```

**이후 (Slash Command)**:
```bash
cat > .claude/commands/review.md << 'EOF'
---
description: 코드 리뷰 수행
---

코드를 리뷰하고 다음을 확인:
- 보안
- 성능
- 스타일
- 테스트
EOF
```

### SlashCommand 도구에서 Skill 도구로

이전 버전의 `SlashCommand` 도구는 `Skill` 도구로 통합되었습니다. 권한 설정을 업데이트:

**이전**:
```
/permissions
deny: SlashCommand
```

**이후**:
```
/permissions
deny: Skill
```

## 성능 최적화

### 문자 예산 관리

`Skill` 도구는 기본적으로 15,000자의 예산을 사용합니다. 많은 명령어가 있다면 조정 가능:

```bash
export SLASH_COMMAND_TOOL_CHAR_BUDGET=30000
claude
```

### 불필요한 명령어 비활성화

자주 사용하지 않는 명령어는 `disable-model-invocation`으로 컨텍스트에서 제외:

```markdown
---
disable-model-invocation: true
description: 가끔만 사용하는 명령어
---
```

## 고급 활용 패턴

### 조건부 실행

Bash를 활용한 조건부 로직:

```bash
cat > .claude/commands/deploy-if-tests-pass.md << 'EOF'
---
allowed-tools: Bash(npm:*), Bash(./deploy.sh:*)
description: 테스트 통과 시에만 배포
---

## 테스트 실행

!`npm test 2>&1`

## 배포 결정

위 테스트 결과가 모두 통과했다면 배포를 진행하세요.
실패한 테스트가 있다면 배포를 중단하고 문제를 보고하세요.

배포 명령: `./deploy.sh production`
EOF
```

### 다단계 워크플로우

여러 명령어를 조합한 복잡한 워크플로우:

```bash
cat > .claude/commands/release.md << 'EOF'
---
description: 전체 릴리스 프로세스 실행
allowed-tools: Bash(*)
---

다음 단계를 순서대로 실행해주세요:

1. `/review` - 코드 리뷰
2. `/security-review` - 보안 검토
3. 테스트 실행: !`npm run test:all`
4. 버전 업데이트: 현재 버전 확인 후 semantic versioning에 따라 증가
5. 체인지로그 생성
6. `/commit` - 커밋 생성
7. 태그 생성 및 푸시
8. `/deploy` - 프로덕션 배포

각 단계가 성공적으로 완료된 후 다음 단계로 진행하세요.
EOF
```

### 동적 템플릿 생성

인자를 기반으로 다양한 출력 생성:
~~~markdown
```bash
cat > .claude/commands/generate-component.md << 'EOF'
---
description: React 컴포넌트 자동 생성
argument-hint: [ComponentName] [type: functional|class]
---

$1 컴포넌트를 $2 타입으로 생성해주세요.

포함 사항:
- TypeScript 타입 정의
- PropTypes 또는 인터페이스
- 기본 스타일링 (CSS Modules)
- 스토리북 스토리
- 단위 테스트 (Jest + React Testing Library)

파일 구조:
```
src/components/$1/
├── $1.tsx
├── $1.module.css
├── $1.stories.tsx
├── $1.test.tsx
└── index.ts
```
EOF
```
~~~

## 보안 고려사항

### 민감 정보 보호

명령어에 하드코딩된 비밀 정보를 포함하지 마세요:

```markdown
# 나쁜 예
---
description: 데이터베이스 연결
---
psql -h localhost -U admin -p MyPassword123

# 좋은 예
---
description: 데이터베이스 연결
---
환경변수의 데이터베이스 자격증명을 사용하여 연결하세요.
DB_HOST, DB_USER, DB_PASSWORD 환경변수가 설정되어 있어야 합니다.
```

### 도구 권한 최소화

필요한 최소한의 도구만 허용:

```markdown
---
# 모든 Bash 명령 허용 (위험)
allowed-tools: Bash(*)

# 특정 명령만 허용 (안전)
allowed-tools: Bash(git status:*), Bash(git diff:*)
---
```

### 사용자 입력 검증

인자로 전달받은 값을 검증하도록 지시:

```markdown
---
description: 파일 삭제 (검증 포함)
---

사용자가 요청한 파일 $ARGUMENTS를 삭제하기 전에:

1. 파일이 실제로 존재하는지 확인
2. 파일 경로가 허용된 디렉토리 내에 있는지 확인
3. 중요한 시스템 파일이 아닌지 확인
4. 삭제 확인 메시지 표시

위 검증을 통과한 경우에만 삭제를 수행하세요.
```

## 결론

Slash Commands는 Claude Code의 강력한 기능으로, 반복적인 작업을 자동화하고 팀 내 워크플로우를 표준화하는 데 매우 유용합니다. 단순한 프롬프트 스니펫부터 복잡한 다단계 워크플로우까지 다양한 수준의 자동화를 구현할 수 있습니다.

Skills와 적절히 병행하여 사용하면, 단순한 작업은 Slash Commands로 빠르게 실행하고, 복잡한 기능은 Skills로 구조화하여 Claude가 자동으로 발견하고 활용하도록 할 수 있습니다. 프로젝트의 특성과 팀의 워크플로우에 맞춰 두 가지 접근 방식을 조합하면 최상의 개발 경험을 만들어낼 수 있습니다.

명령어를 만들 때는 명확한 설명, 적절한 인자 힌트, 필요한 도구 권한 설정, 그리고 보안 고려사항을 항상 염두에 두세요. 팀원들과 공유할 때는 일관된 명명 규칙과 문서화 템플릿을 사용하여 유지보수성을 높이는 것이 중요합니다.

---

**작성일자: 2026-01-16**

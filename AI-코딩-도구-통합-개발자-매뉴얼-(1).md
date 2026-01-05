<!--
@date: 2026-01-04 08:00:00 +0900
@categories: AI, Vibe Coding
@tags: AI, GitHub, Codex, claude-code, google-antigravity, vibe-coding, coding-agents, Developer, Claude.write
-->

# AI 코딩 도구 통합 개발자 매뉴얼 (1) [#](https://claude.ai/public/artifacts/b1eb8dd3-bd06-4e09-8b00-0abd7aba4d05)

> **Claude Code, Codex, Google Antigravity 완전 정복**  
> Git 워크플로우부터 PR 자동화까지, 실전에서 바로 쓰는 완벽 가이드
## 목차

- [Part 1: 기본 설정과 개념](#part-1-기본-설정과-개념)
- [Part 2: Git 워크플로우 마스터](#part-2-git-워크플로우-마스터)
- [Part 3: 도구별 완전 활용법](#part-3-도구별-완전-활용법)
- [Part 4: 슬래시 커맨드 라이브러리](#part-4-슬래시-커맨드-라이브러리)
- [Part 5: 실전 시나리오](#part-5-실전-시나리오)
- [부록 1: 커맨드 템플릿 모음](#부록-1-커맨드-템플릿-모음)
- [부록 2: 슬래시 커맨드 고급 활용](#부록-2-슬래시-커맨드-고급-활용)

---

## Part 1: 기본 설정과 개념

### 1.1 세 가지 도구의 특성 이해

현대 AI 코딩 도구는 각자 강점이 다릅니다. 마치 요리사가 상황에 따라 다른 칼을 쓰듯, 개발자도 작업에 맞는 도구를 선택해야 합니다.

#### 가. Claude Code - 전략가 (The Strategist)

**핵심 철학**: "계획을 먼저 세우고, 단계적으로 실행한다"

**강점**:
- **Plan Mode**: 복잡한 작업을 단계별로 분해
- **Subagent System**: 여러 AI가 협업 (Explore, Plan, Task, Test)
- **터미널 통합**: Git, 파일 시스템 직접 제어
- **200K 컨텍스트**: 대규모 코드베이스 전체 이해

**약점**:
- GUI가 없음 (터미널만)
- 학습 곡선 있음
- 빠른 실험보다는 체계적 개발에 적합

**언제 사용하나?**
```bash
# 복잡한 기능 설계
claude --mode plan "
사용자 인증 시스템을 만들어줘.
- JWT 토큰
- Redis 세션
- 소셜 로그인 (Google, GitHub)
- 2FA 지원
"

# 결과: 단계별 실행 계획 + 각 단계마다 승인 요청
# Plan → Review → Approve → Execute
```

**디렉토리 구조**:
```
~/.claude/
├── commands/           # 슬래시 커맨드 (.md 파일)
│   ├── commit.md
│   ├── pr.md
│   └── devlog.md
├── config.json        # 전역 설정
└── CLAUDE.md         # 프로젝트별 규칙 (프로젝트 루트에도)
```

#### 나. Codex (GPT-5.2) - 품질 감독관 (The Quality Inspector)

**핵심 철학**: "완벽을 추구한다. 느려도 정확하게"

**강점**:
- **Effort Levels**: medium, high, xhigh (정밀도 조절)
- **버그 탐지**: SWE-Bench Pro 56.4% (업계 최고)
- **코드 리뷰**: Critical/Medium/Low 우선순위 자동 분류
- **보안 감사**: 취약점 스캔 전문

**약점**:
- 느림 (특히 xhigh effort)
- 비용 (effort에 따라 토큰 소비량 차이 큼)
- 개발보다는 검증에 특화

**언제 사용하나?**
```bash
# 코드 리뷰 (배포 전)
codex --effort xhigh "
이 PR을 프로덕션 배포 전 최종 검증해줘.

우선순위:
1. CRITICAL만 찾기 (보안, 데이터 손실)
2. 나머지는 무시

$(git diff main)
"

# 빠른 체크 (개발 중)
codex --effort medium "간단히 체크해줘"
```

**Effort 레벨 가이드**:

| Effort | 속도 | 정확도 | 토큰 | 사용 시기 |
|--------|------|--------|------|----------|
| medium | 빠름 | 80% | 1x | 개발 중 빠른 피드백 |
| high | 보통 | 95% | 3x | PR 생성 전 리뷰 |
| xhigh | 느림 | 99% | 10x | 프로덕션 배포 전 |

#### 다. Google Antigravity - 병렬 처리 마스터 (The Parallel Executor)

**핵심 철학**: "동시에 여러 일을 하고, 브라우저로 검증한다"

**강점**:
- **Manager View**: 여러 에이전트를 동시 실행
- **Browser Subagent**: 실제 브라우저로 UI 테스트
- **Artifacts**: 자동 스크린샷, 비디오 녹화
- **병렬 워크스페이스**: 독립적인 작업 3개 동시 진행

**약점**:
- 실험적 (2025년 11월 출시)
- 안정성 이슈 가능
- 한국어 지원 제한적

**언제 사용하나?**
```text
Manager View에서:
┌─────────────────┬─────────────────┬─────────────────┐
│ Workspace 1     │ Workspace 2     │ Workspace 3     │
│ Dashboard 구현  │ 로그인 페이지   │ 통계 차트       │
│ (Agent A)       │ (Agent B)       │ (Agent C)       │
└─────────────────┴─────────────────┴─────────────────┘

20분 후:
✓ 3개 페이지 완성
✓ 18개 스크린샷 (다양한 해상도)
✓ 3개 비디오 (실제 동작)
✓ 자동 테스트 리포트
```

**도구 선택 플로우차트**:

```
작업 시작
    ↓
복잡한 설계 필요? ───YES→ Claude Code (Plan Mode)
    ↓ NO
    ↓
병렬 작업 가능? ───YES→ Antigravity (Manager View)
    ↓ NO
    ↓
최종 검증 단계? ───YES→ Codex (xhigh)
    ↓ NO
    ↓
빠른 개발 ───→ Claude Code (일반 모드)
```

### 1.2 통합 환경 설정

#### 필수 설치

```bash
# 1. Claude Code
curl -O https://install.claude.ai/cli.sh
sh cli.sh

# 설정 확인
claude --version
# claude version 2.5.0

# 2. OpenAI Codex
npm install -g @openai/codex-cli

# API 키 설정
echo "OPENAI_API_KEY=sk-..." > ~/.openairc

# 3. Google Antigravity
# 웹 기반이므로 별도 설치 불필요
# https://antigravity.google.com 접속
```

#### 통합 디렉토리 구조

```
~/projects/my-app/
├── .claude/
│   ├── CLAUDE.md                 # 프로젝트 규칙
│   ├── commands/                 # 커스텀 슬래시 커맨드
│   │   ├── commit.md
│   │   ├── commit-push.md
│   │   ├── pr.md
│   │   ├── devlog.md
│   │   ├── review.md
│   │   └── deploy.md
│   └── plugins/                  # Claude Code 플러그인
│       └── my-plugin.json
├── .codex/
│   └── config.json              # Codex 설정
├── .antigravity/
│   └── workspaces.json          # Workspace 설정
└── .devlog/                     # 개발 일지 (자동 생성)
    ├── 2026-01-04.md
    └── 2026-01-05.md
```

#### CLAUDE.md 기본 템플릿

```markdown
# 프로젝트: [프로젝트명]

## 기술 스택
- Backend: Spring Boot 3.2, Java 21
- Frontend: React 18, TypeScript
- Database: PostgreSQL 15
- Infra: Docker, AWS

## Git 워크플로우

### 브랜치 전략
- main: 프로덕션
- develop: 개발 통합
- feature/*: 기능 개발
- hotfix/*: 긴급 수정

### 커밋 컨벤션 (Conventional Commits)
- feat: 새 기능
- fix: 버그 수정
- refactor: 리팩토링
- docs: 문서
- test: 테스트
- chore: 기타

예시: `feat(auth): add JWT token refresh`

### PR 규칙
- 제목: 커밋 컨벤션 따름
- 본문: 변경사항, 테스트 방법, 스크린샷 포함
- 리뷰어: 최소 1명 승인 필요

## 코딩 규칙

### CRITICAL (절대 지켜야 함)
- NEVER: SQL 문자열 직접 조합
- ALWAYS: PreparedStatement 또는 JPA
- NEVER: 민감정보 로그 출력
- ALWAYS: 예외는 CustomException으로

### IMPORTANT (매우 중요)
- 모든 API는 @Valid로 입력 검증
- Service 메서드는 @Transactional
- 200줄 넘는 메서드는 분리
- 테스트 커버리지 80% 유지

### RECOMMENDED (권장)
- JavaDoc 주석 작성
- TODO는 Jira 티켓 번호 포함
- Magic Number는 상수로

## AI 도구 사용 가이드

### Claude Code
- 복잡한 기능: Plan Mode 사용
- 커밋 전: /commit 실행
- 하루 마무리: /devlog 실행

### Codex
- PR 생성 전: --effort high
- 배포 전: --effort xhigh
- 개발 중: --effort medium

### Antigravity
- 다중 페이지 개발: Manager View
- UI 검증: Browser Subagent
```

---

## Part 2: Git 워크플로우 마스터

### 2.1 /commit: 지능형 커밋 시스템

**파일 생성**: `~/.claude/commands/commit.md`

````markdown
---
description: "현재까지의 작업을 논리적 단위별로 나눠서 커밋"
---

현재까지 작업한 내용을 작업 단위별로 나눠서 커밋해주세요.

## 수행 단계

### 1. 현재 변경사항 분석
```bash
git status
git diff
git diff --staged
```

다음 정보를 파악:
- 수정된 파일 목록
- 각 파일의 변경 내용
- 변경사항 간의 관계

### 2. 변경사항을 논리적 단위로 그룹화

**좋은 예**:
```
그룹 1 (기능): UserService.java, UserRepository.java
그룹 2 (테스트): UserServiceTest.java
그룹 3 (문서): README.md, API.md
```

**나쁜 예**:
```
그룹 1: UserService.java, README.md, docker-compose.yml
(관련 없는 파일들이 섞임)
```

**그룹화 원칙**:
- 하나의 커밋 = 하나의 완성된 의미
- 관련 있는 파일끼리 묶기
- 다른 타입(기능/테스트/문서)은 분리

### 3. 각 그룹별로 순차 커밋

우선순위:
1. 핵심 기능 (feat)
2. 버그 수정 (fix)
3. 리팩토링 (refactor)
4. 테스트 (test)
5. 문서 (docs)
6. 기타 (chore)

각 커밋마다:
```bash
git add [관련 파일들]
git commit -m "type(scope): 간결한 설명

상세 설명 (선택):
- 변경 이유
- 영향 범위
- 관련 이슈 번호
"
```

**커밋 메시지 템플릿**:
```
feat(auth): JWT 토큰 갱신 기능 추가

- 만료된 토큰 자동 갱신
- Refresh Token 저장 (Redis)
- 보안: HttpOnly 쿠키 사용

Resolves: #123
```

### 4. 커밋 검증

```bash
# 커밋 이력 확인
git log --oneline -10

# 각 커밋이 의미있는지 확인:
# ✓ feat(auth): add JWT refresh
# ✓ test(auth): add JWT refresh tests
# ✓ docs(api): update authentication API docs
# ✗ update files (❌ 불명확)
```

### 5. 최종 상태 확인

```bash
git status
# 출력이 "nothing to commit, working tree clean"이어야 함

# 만약 남은 파일이 있다면:
# 1. 의도적으로 남긴 것인지 확인
# 2. 필요하면 추가 커밋
# 3. 또는 .gitignore 추가
```

## 특수 케이스

### 케이스 1: 파일이 너무 많을 때 (50개 이상)

```bash
# 파일 타입별로 그룹화
git add src/**/*.java  # Java 파일만
git commit -m "refactor: update service layer"

git add src/**/*Test.java  # 테스트만
git commit -m "test: update service tests"

git add *.md  # 문서만
git commit -m "docs: update documentation"
```

### 케이스 2: 실험적 변경사항이 섞여있을 때

```bash
# 안정적인 변경사항만 먼저 커밋
git add -p  # 인터랙티브 모드

# 각 hunk마다 선택:
# y: 이 변경사항 추가
# n: 스킵
# s: 더 작게 나누기
```

### 케이스 3: 민감한 정보가 포함된 경우

```bash
# 체크: 민감 정보 검색
git diff | grep -i "password\|secret\|key"

# 발견 시:
# 1. 해당 파일 수정 (민감정보 제거)
# 2. .gitignore 추가
# 3. 환경 변수로 대체
```

## 주의사항

### 절대 하지 말 것
- ❌ `git add .` (무분별한 전체 추가)
- ❌ 관련 없는 파일 한 커밋에
- ❌ "WIP", "update", "fix" 같은 불명확한 메시지
- ❌ .env, credentials, node_modules 커밋

### 반드시 할 것
- ✅ CLAUDE.md의 커밋 컨벤션 따르기
- ✅ 각 커밋은 독립적으로 의미 있게
- ✅ 커밋 메시지에 이유(why) 포함
- ✅ 큰 변경은 작은 커밋으로 분할

## 출력 형식

커밋 완료 후 다음 정보 출력:
```
✅ 커밋 완료 (총 3개)

1. feat(user): add profile update API
   - 파일: UserController.java, UserService.java
   - 변경: +89 -12

2. test(user): add profile update tests
   - 파일: UserControllerTest.java
   - 변경: +156 -0

3. docs(api): update user API documentation
   - 파일: API.md
   - 변경: +23 -5

📊 전체 변경: +268 -17
🔗 최신 커밋: 7a3b9c2
```
````

**사용 방법**:

```bash
# 작업 완료 후
claude
> /commit

# Claude가 자동으로:
# 1. git status, git diff 분석
# 2. 논리적 단위로 분류
# 3. 우선순위대로 커밋
# 4. 결과 요약 출력
```

**실제 예시**:

```bash
# Before (수동)
$ git status
Modified: UserService.java
Modified: UserController.java
Modified: UserServiceTest.java
Modified: README.md
Modified: docker-compose.yml

$ git add .
$ git commit -m "update user"  # ❌

# After (AI)
$ claude
> /commit

# AI 분석:
"3개의 논리적 그룹 발견:
1. 사용자 프로필 기능 (feat)
2. 테스트 (test)
3. 문서 및 인프라 (docs, chore)

순차 커밋을 시작합니다..."

# 결과:
✅ feat(user): add profile update API
✅ test(user): add profile update tests
✅ docs: update README with new API
✅ chore(docker): add Redis for session
```

### 2.2 /commit-push: 커밋 + 푸시 자동화

**파일 생성**: `~/.claude/commands/commit-push.md`

````markdown
---
description: "논리적 단위별 커밋 후 원격 저장소에 푸시"
---

현재까지 작업한 내용을 커밋하고, 원격 저장소에 푸시해주세요.

### 1. 현재 변경사항 분석
(파일 수정을 위한 `git status`, `git diff` 분석)

### 2. 논리적 단위 그룹화 및 순차 커밋
(작업 단위별로 `git add` 및 Conventional Commits 기반 `git commit` 수행)

### 3. 최종 상태 및 충돌 확인
(로컬 커밋 완료 상태 확인 및 원격 브랜치와 비교)

### 5. 원격 브랜치 상태 확인

```bash
# 원격 브랜치 최신 정보 가져오기
git fetch origin

# 현재 브랜치 확인
CURRENT_BRANCH=$(git branch --show-current)
echo "현재 브랜치: $CURRENT_BRANCH"

# 원격 브랜치 존재 여부
git ls-remote --heads origin $CURRENT_BRANCH
```

### 6. 로컬/원격 비교

```bash
# 로컬이 원격보다 앞서있는지 확인
git rev-list origin/$CURRENT_BRANCH..$CURRENT_BRANCH

# 출력 분석:
# - 결과 있음: 로컬에 새 커밋 존재 (푸시 필요)
# - 결과 없음: 이미 동기화됨 (푸시 불필요)

# 원격이 로컬보다 앞서있는지 확인
git rev-list $CURRENT_BRANCH..origin/$CURRENT_BRANCH

# 출력 분석:
# - 결과 있음: 원격에 새 커밋 존재 (pull 필요)
# - 결과 없음: 로컬이 최신
```

### 7. 충돌 사전 감지

원격이 로컬보다 앞선 경우:

```bash
# 1. 원격 변경사항 확인
git log $CURRENT_BRANCH..origin/$CURRENT_BRANCH --oneline

# 2. 사용자에게 알림
echo "⚠️  원격 브랜치에 새 커밋이 있습니다:"
echo "$(git log $CURRENT_BRANCH..origin/$CURRENT_BRANCH --oneline)"
echo ""
echo "옵션:"
echo "1. pull 후 push (권장)"
echo "2. force push (위험 - 팀 작업 시 절대 금지)"
echo ""
read -p "선택 (1/2): " choice

if [ "$choice" = "1" ]; then
    # Pull (rebase 권장)
    git pull --rebase origin $CURRENT_BRANCH
    
    # 충돌 발생 시
    if [ $? -ne 0 ]; then
        echo "❌ 충돌 발생. 수동 해결 필요."
        echo ""
        echo "충돌 파일:"
        git diff --name-only --diff-filter=U
        echo ""
        echo "해결 후 다음 명령 실행:"
        echo "  git add [해결된 파일]"
        echo "  git rebase --continue"
        exit 1
    fi
fi
```

### 8. 푸시 실행

```bash
# 새 브랜치인 경우
if ! git ls-remote --heads origin $CURRENT_BRANCH | grep -q $CURRENT_BRANCH; then
    echo "📝 새 브랜치 생성 및 푸시"
    git push -u origin $CURRENT_BRANCH
else
    echo "📤 기존 브랜치 푸시"
    git push origin $CURRENT_BRANCH
fi

# 푸시 성공 확인
if [ $? -eq 0 ]; then
    echo "✅ 푸시 성공!"
    echo ""
    echo "원격 URL: $(git remote get-url origin)"
    echo "브랜치: $CURRENT_BRANCH"
    echo "커밋: $(git log -1 --oneline)"
else
    echo "❌ 푸시 실패"
    echo ""
    echo "가능한 원인:"
    echo "1. 권한 없음 (SSH 키 확인)"
    echo "2. 브랜치 보호 규칙"
    echo "3. 네트워크 문제"
    exit 1
fi
```

### 9. CI/CD 트리거 확인 (선택)

푸시 후 CI/CD가 자동 실행되는 경우:

```bash
# GitHub Actions인 경우
echo "🔄 GitHub Actions 확인 중..."
gh run list --branch $CURRENT_BRANCH --limit 1

# 또는 웹 브라우저로 열기
gh run watch
```

## 특수 케이스

### 케이스 1: Protected Branch (main, develop)

```bash
# Protected 브랜치로 직접 푸시 불가
if [ "$CURRENT_BRANCH" = "main" ] || [ "$CURRENT_BRANCH" = "develop" ]; then
    echo "⚠️  Protected 브랜치에는 직접 푸시 불가"
    echo ""
    echo "올바른 절차:"
    echo "1. feature 브랜치 생성"
    echo "2. 해당 브랜치에서 작업"
    echo "3. PR 생성"
    echo ""
    echo "자동으로 feature 브랜치를 만들까요? (y/n)"
    read answer
    
    if [ "$answer" = "y" ]; then
        FEATURE_NAME="feature/$(date +%Y%m%d)-auto"
        git checkout -b $FEATURE_NAME
        git push -u origin $FEATURE_NAME
        echo "✅ $FEATURE_NAME 생성 및 푸시 완료"
    fi
    exit 0
fi
```

### 케이스 2: Large Files (100MB+)

```bash
# Git LFS 필요한지 체크
LARGE_FILES=$(git diff --cached --name-only | xargs ls -lh 2>/dev/null | awk '$5 ~ /M$/ && $5+0 > 50')

if [ ! -z "$LARGE_FILES" ]; then
    echo "⚠️  큰 파일 발견 (50MB+):"
    echo "$LARGE_FILES"
    echo ""
    echo "Git LFS 사용을 권장합니다."
    echo "계속하시겠습니까? (y/n)"
    read answer
    
    if [ "$answer" != "y" ]; then
        echo "푸시 취소됨"
        exit 1
    fi
fi
```

### 케이스 3: Pre-push Hook

```bash
# .git/hooks/pre-push가 있는 경우 실행
if [ -x .git/hooks/pre-push ]; then
    echo "🔍 Pre-push 훅 실행 중..."
    .git/hooks/pre-push
    
    if [ $? -ne 0 ]; then
        echo "❌ Pre-push 훅 실패"
        echo "훅을 무시하고 푸시? (y/n)"
        read answer
        
        if [ "$answer" != "y" ]; then
            exit 1
        fi
    fi
fi
```

## 주의사항

### 푸시 전 반드시 확인
- ✅ 모든 테스트 통과
- ✅ .env, credentials 제외됨
- ✅ CLAUDE.md 규칙 준수
- ✅ 팀원과 충돌 여부

### 절대 하지 말 것
- ❌ `git push -f` (force push)
  - 예외: 자신만 쓰는 feature 브랜치
- ❌ 민감 정보 포함된 커밋 푸시
- ❌ 테스트 실패 상태로 푸시
- ❌ 빌드 깨진 상태로 푸시

## 출력 예시

```text
📋 커밋 요약 (3개)
─────────────────────────────────────
1. feat(auth): add JWT refresh
2. test(auth): add JWT refresh tests  
3. docs(api): update auth endpoints
─────────────────────────────────────

🔍 원격 브랜치 확인...
✓ origin/feature/auth-refresh 존재
✓ 로컬이 3 commits ahead
✓ 충돌 없음

📤 푸시 중...
Enumerating objects: 15, done.
Counting objects: 100% (15/15), done.
Delta compression using up to 8 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (9/9), 2.14 KiB | 2.14 MiB/s, done.
Total 9 (delta 6), reused 0 (delta 0), pack-reused 0

To github.com:user/repo.git
   3a7b9c2..8f4d1e5  feature/auth-refresh -> feature/auth-refresh

✅ 푸시 성공!

📊 최종 상태
─────────────────────────────────────
브랜치: feature/auth-refresh
원격: github.com:user/repo.git
최신: 8f4d1e5 docs(api): update auth endpoints
앞서있음: 0 commits
뒤처짐: 0 commits
─────────────────────────────────────

💡 다음 단계
1. PR 생성: claude > /pr
2. CI 확인: gh run watch
```
````


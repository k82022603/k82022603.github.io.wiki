<!--
@date: 2026-01-04 08:00:00 +0900
@categories: AI, Vibe Coding
@tags: AI, GitHub, Codex, claude-code, google-antigravity, vibe-coding, coding-agents, Developer, Claude.write
-->

# AI 코딩 도구 통합 개발자 매뉴얼 (2) [#](https://claude.ai/public/artifacts/b1eb8dd3-bd06-4e09-8b00-0abd7aba4d05)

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


### 2.3 /pr: Pull Request 자동 생성

**파일 생성**: `~/.claude/commands/pr.md`

````markdown
#!/bin/bash

set -e

#━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 함수 정의
#━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# 환경 확인
check_environment() {
    echo "🔍 환경 확인 중..."
    
    # GitHub CLI 확인
    if ! command -v gh &> /dev/null; then
        echo "❌ GitHub CLI (gh)가 설치되지 않았습니다"
        echo "설치: https://cli.github.com"
        exit 1
    fi
    
    # GitHub 인증 확인
    if ! gh auth status &> /dev/null; then
        echo "❌ GitHub 인증이 필요합니다"
        echo "실행: gh auth login"
        exit 1
    fi
    
    # Git 저장소 확인
    if ! git rev-parse --git-dir > /dev/null 2>&1; then
        echo "❌ Git 저장소가 아닙니다"
        exit 1
    fi
    
    echo "✅ 환경 확인 완료"
}

# 브랜치 설정
setup_branches() {
    echo ""
    echo "📂 브랜치 설정 중..."
    
    # 현재 브랜치
    CURRENT_BRANCH=$(git branch --show-current)
    
    if [ -z "$CURRENT_BRANCH" ]; then
        echo "❌ 현재 브랜치를 확인할 수 없습니다"
        exit 1
    fi
    
    echo "   현재 브랜치: $CURRENT_BRANCH"
    
    # Base 브랜치 결정
    if git show-ref --verify --quiet refs/heads/main; then
        DEFAULT_BASE="main"
    elif git show-ref --verify --quiet refs/heads/master; then
        DEFAULT_BASE="master"
    else
        DEFAULT_BASE="develop"
    fi
    
    echo "   기본 브랜치: $DEFAULT_BASE"
    
    # Base 브랜치 선택
    echo ""
    echo "Base 브랜치를 선택하세요:"
    echo "  1) $DEFAULT_BASE (기본)"
    echo "  2) develop"
    echo "  3) 직접 입력"
    echo ""
    echo -n "선택 [1/2/3, 기본=1]: "
    read -r base_choice
    
    case "$base_choice" in
        2)
            BASE_BRANCH="develop"
            ;;
        3)
            echo -n "Base 브랜치 이름: "
            read -r BASE_BRANCH
            ;;
        *)
            BASE_BRANCH="$DEFAULT_BASE"
            ;;
    esac
    
    echo "   → Base: $BASE_BRANCH"
}

# 커밋 분석
analyze_commits() {
    echo ""
    echo "📊 커밋 분석 중..."
    
    # 커밋 목록
    COMMITS=$(git log "$BASE_BRANCH".."$CURRENT_BRANCH" --oneline)
    COMMIT_COUNT=$(git rev-list --count "$BASE_BRANCH".."$CURRENT_BRANCH")
    
    if [ "$COMMIT_COUNT" -eq 0 ]; then
        echo "❌ 새 커밋이 없습니다"
        exit 1
    fi
    
    echo ""
    echo "포함될 커밋:"
    echo "─────────────────────────────────────"
    echo "$COMMITS"
    echo "─────────────────────────────────────"
    echo "커밋 수: $COMMIT_COUNT"
}

# PR 제목 생성
generate_pr_title() {
    echo ""
    echo "📝 PR 제목 생성 중..."
    
    # PR 제목 자동 생성
    if [ "$COMMIT_COUNT" -eq 1 ]; then
        PR_TITLE=$(git log -1 --pretty=%s)
    else
        # feat 커밋 우선
        FEAT_COMMIT=$(echo "$COMMITS" | grep "^[a-f0-9]* feat" | head -1 | sed 's/^[a-f0-9]* //')
        
        if [ -n "$FEAT_COMMIT" ]; then
            PR_TITLE="$FEAT_COMMIT"
        else
            # 첫 커밋 사용
            PR_TITLE=$(echo "$COMMITS" | head -1 | sed 's/^[a-f0-9]* //')
        fi
    fi
    
    echo ""
    echo "제안된 PR 제목:"
    echo "  $PR_TITLE"
    echo ""
    echo -n "사용하시겠습니까? [y/n/수정]: "
    read -r title_answer
    
    case "$title_answer" in
        n|N|no|No)
            echo -n "새 제목 입력: "
            read -r PR_TITLE
            ;;
        수정|e|edit)
            echo -n "수정할 제목: "
            read -r new_title
            if [ -n "$new_title" ]; then
                PR_TITLE="$new_title"
            fi
            ;;
    esac
    
    echo "   최종 제목: $PR_TITLE"
}

# PR 템플릿 로드
load_pr_template() {
    if [ -f .github/PULL_REQUEST_TEMPLATE.md ]; then
        cat .github/PULL_REQUEST_TEMPLATE.md
    else
        cat <<'TEMPLATE_EOF'
## 변경사항 요약
[변경 내용을 한 줄로]

## 상세 설명

### 추가된 기능
- 

### 수정된 버그
- 

### 변경된 사항
- 

## 테스트 방법

### 로컬 테스트
```bash
# 재현 단계
```

### 예상 결과
- 

## 체크리스트

- [ ] 코드가 프로젝트 스타일 가이드를 따릅니다
- [ ] 자체 코드 리뷰를 수행했습니다
- [ ] 코드에 주석을 추가했습니다
- [ ] 문서를 업데이트했습니다
- [ ] 테스트를 추가/업데이트했습니다
- [ ] 모든 테스트가 통과합니다

## 관련 이슈

Closes #
Related to #

## 추가 컨텍스트

<!-- 필요한 추가 정보 -->
TEMPLATE_EOF
    fi
}

# AI로 PR 본문 생성
generate_pr_body_with_ai() {
    local template="$1"
    
    echo ""
    echo "🤖 AI가 PR 본문을 작성 중..."
    
    # Git 정보 수집
    local changed_files
    changed_files=$(git diff --name-status "$BASE_BRANCH".."$CURRENT_BRANCH" 2>/dev/null || echo "(정보 없음)")
    
    local diff_stat
    diff_stat=$(git diff "$BASE_BRANCH".."$CURRENT_BRANCH" --stat 2>/dev/null || echo "(정보 없음)")
    
    # Claude CLI 확인
    if ! command -v claude &> /dev/null; then
        echo "⚠️  Claude CLI 없음. 템플릿 사용"
        echo "$template"
        return 1
    fi
    
    # Claude 호출
    local pr_body
    pr_body=$(claude 2>/dev/null <<CLAUDE_PROMPT
다음 Git 변경사항으로 PR 본문을 작성해줘.

커밋 이력:
$COMMITS

변경된 파일:
$changed_files

변경 통계:
$diff_stat

템플릿:
$template

요구사항:
1. 템플릿의 모든 섹션 채우기
2. 구체적이고 명확하게
3. 마크다운 형식
4. 한국어 사용

출력은 순수 마크다운만 (프리앰블 없이)
CLAUDE_PROMPT
)
    
    if [ $? -ne 0 ] || [ -z "$pr_body" ]; then
        echo "⚠️  AI 생성 실패. 템플릿 사용"
        echo "$template"
        return 1
    fi
    
    echo "$pr_body"
    return 0
}

# PR 본문 확인 및 수정
confirm_and_edit_pr_body() {
    local pr_body="$1"
    
    echo ""
    echo "─────────────────────────────────────"
    echo "$pr_body"
    echo "─────────────────────────────────────"
    echo ""
    echo "이 본문을 사용하시겠습니까?"
    echo "  y/yes    : 그대로 사용"
    echo "  e/edit   : 에디터로 수정"
    echo "  m/manual : 수동 입력"
    echo "  n/no     : 취소"
    echo ""
    echo -n "선택 [y/e/m/n]: "
    read -r answer
    
    answer=$(echo "$answer" | tr '[:upper:]' '[:lower:]' | tr -d ' ')
    
    case "$answer" in
        y|yes|"")
            echo "$pr_body"
            return 0
            ;;
        e|edit|수정)
            local temp_file
            temp_file=$(mktemp /tmp/pr_body.XXXXXX.md)
            echo "$pr_body" > "$temp_file"
            ${EDITOR:-vim} "$temp_file"
            pr_body=$(cat "$temp_file")
            rm -f "$temp_file"
            echo "$pr_body"
            return 0
            ;;
        m|manual)
            echo ""
            echo "PR 본문 입력 (Ctrl+D로 완료):"
            cat
            return 0
            ;;
        n|no|취소)
            echo "❌ PR 생성 취소"
            return 1
            ;;
        *)
            echo "❌ 잘못된 입력: $answer"
            confirm_and_edit_pr_body "$pr_body"
            return $?
            ;;
    esac
}

# PR 본문 생성
generate_pr_body() {
    echo ""
    echo "📄 PR 본문 생성 중..."
    
    local template
    template=$(load_pr_template)
    
    local pr_body
    pr_body=$(generate_pr_body_with_ai "$template")
    
    local final_pr_body
    final_pr_body=$(confirm_and_edit_pr_body "$pr_body")
    
    if [ $? -ne 0 ] || [ -z "$final_pr_body" ]; then
        echo "❌ PR 본문 생성 실패"
        exit 1
    fi
    
    FINAL_PR_BODY="$final_pr_body"
}

# 리뷰어 지정
assign_reviewers() {
    echo ""
    echo "👥 리뷰어 지정 중..."
    
    REVIEWERS=""
    
    # CODEOWNERS 확인
    if [ -f .github/CODEOWNERS ]; then
        echo "   CODEOWNERS 파일 발견"
        
        local changed_files
        changed_files=$(git diff --name-only "$BASE_BRANCH".."$CURRENT_BRANCH")
        
        local owners=()
        while IFS= read -r file; do
            local owner
            owner=$(grep -E "^${file}" .github/CODEOWNERS | awk '{print $2}' | head -n 1)
            if [ -n "$owner" ]; then
                owner=$(echo "$owner" | sed 's/@//')
                owners+=("$owner")
            fi
        done <<< "$changed_files"
        
        # 중복 제거
        if [ ${#owners[@]} -gt 0 ]; then
            REVIEWERS=$(printf '%s\n' "${owners[@]}" | sort -u | tr '\n' ',' | sed 's/,$//')
        fi
    fi
    
    if [ -n "$REVIEWERS" ]; then
        echo "   추천 리뷰어: $REVIEWERS"
    else
        echo "   CODEOWNERS에서 리뷰어를 찾을 수 없습니다"
    fi
    
    echo ""
    echo -n "리뷰어를 수정하시겠습니까? [y/n]: "
    read -r modify_reviewers
    
    if [ "$modify_reviewers" = "y" ]; then
        echo -n "리뷰어 입력 (쉼표로 구분): "
        read -r manual_reviewers
        
        if [ -n "$manual_reviewers" ]; then
            REVIEWERS="$manual_reviewers"
        fi
    fi
}

# 라벨 추론
infer_labels() {
    echo ""
    echo "🏷️  라벨 추론 중..."
    
    LABELS=""
    
    # feature → enhancement
    if [[ $CURRENT_BRANCH == feature/* ]] || echo "$COMMITS" | grep -qi "feat"; then
        LABELS="${LABELS},enhancement"
    fi
    
    # hotfix/fix → bug
    if [[ $CURRENT_BRANCH == hotfix/* ]] || echo "$COMMITS" | grep -qi "fix"; then
        LABELS="${LABELS},bug"
    fi
    
    # docs → documentation
    if echo "$COMMITS" | grep -qi "docs"; then
        LABELS="${LABELS},documentation"
    fi
    
    # test → testing
    if echo "$COMMITS" | grep -qi "test"; then
        LABELS="${LABELS},testing"
    fi
    
    # refactor → refactoring
    if echo "$COMMITS" | grep -qi "refactor"; then
        LABELS="${LABELS},refactoring"
    fi
    
    # 앞의 쉼표 제거
    LABELS=$(echo "$LABELS" | sed 's/^,//')
    
    if [ -n "$LABELS" ]; then
        echo "   추론된 라벨: $LABELS"
    fi
}

# PR 생성 옵션 선택
select_pr_options() {
    echo ""
    echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    echo "PR 생성 옵션"
    echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    echo ""
    echo "1) Draft PR로 생성 (기본)"
    echo "2) 즉시 리뷰 요청"
    echo "3) Auto-merge 활성화"
    echo ""
    echo -n "선택 [1/2/3, 기본=1]: "
    read -r pr_option
    
    PR_FLAGS=""
    AUTO_MERGE=false
    
    case "$pr_option" in
        2)
            PR_FLAGS="--web"
            ;;
        3)
            PR_FLAGS="--web"
            AUTO_MERGE=true
            ;;
        *)
            PR_FLAGS="--draft"
            ;;
    esac
}

# PR 생성 실행
create_pull_request() {
    echo ""
    echo "🚀 PR 생성 중..."
    
    # PR 생성 명령어 구성
    local create_cmd="gh pr create --title \"$PR_TITLE\" --body \"$FINAL_PR_BODY\" --base \"$BASE_BRANCH\" --head \"$CURRENT_BRANCH\" $PR_FLAGS"
    
    if [ -n "$REVIEWERS" ]; then
        create_cmd="$create_cmd --reviewer \"$REVIEWERS\""
    fi
    
    if [ -n "$LABELS" ]; then
        create_cmd="$create_cmd --label \"$LABELS\""
    fi
    
    # PR 생성 실행
    if eval "$create_cmd"; then
        echo ""
        echo "✅ PR 생성 완료!"
        
        # PR URL 가져오기
        PR_URL=$(gh pr view --json url -q .url)
        echo "   URL: $PR_URL"
        
        # Auto-merge 설정
        if [ "$AUTO_MERGE" = true ]; then
            echo ""
            echo "🔄 Auto-merge 활성화 중..."
            
            echo "머지 방법 선택:"
            echo "  1) merge (머지 커밋)"
            echo "  2) squash (스쿼시 머지, 기본)"
            echo "  3) rebase (리베이스)"
            echo -n "선택 [1/2/3]: "
            read -r merge_method
            
            case "$merge_method" in
                1) METHOD="merge" ;;
                3) METHOD="rebase" ;;
                *) METHOD="squash" ;;
            esac
            
            gh pr merge --auto --$METHOD
            echo "   ✅ Auto-merge 활성화 ($METHOD)"
        fi
        
        # Codex 셀프 리뷰
        if command -v codex &> /dev/null; then
            echo ""
            echo -n "Codex 셀프 리뷰를 실행하시겠습니까? [y/n]: "
            read -r run_codex
            
            if [ "$run_codex" = "y" ]; then
                echo ""
                echo "🤖 Codex 리뷰 시작..."
                
                if codex review --pr "$PR_URL" --effort high; then
                    echo "   ✅ Codex 리뷰 완료"
                else
                    echo "   ⚠️  Codex 리뷰 실패"
                fi
            fi
        fi
        
        # 완료 메시지
        echo ""
        echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
        echo "✅ PR 워크플로우 완료!"
        echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
        echo ""
        echo "다음 단계:"
        echo "  1) PR 확인: $PR_URL"
        echo "  2) CI 상태: gh pr checks"
        echo "  3) 리뷰 대기 또는 추가 커밋"
        echo ""
    else
        echo ""
        echo "❌ PR 생성 실패"
        echo ""
        echo "가능한 원인:"
        echo "  1. 원격 브랜치 없음 (먼저 push 필요)"
        echo "  2. 이미 PR 존재"
        echo "  3. 권한 부족"
        echo "  4. Base 브랜치 잘못 지정"
        exit 1
    fi
}

#━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 메인 실행
#━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

main() {
    echo ""
    echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    echo "🚀 Pull Request 자동 생성"
    echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    
    check_environment
    setup_branches
    analyze_commits
    generate_pr_title
    generate_pr_body
    assign_reviewers
    infer_labels
    select_pr_options
    create_pull_request
}

# 스크립트 실행
main
````

**설치**: 
````bash
# 명령어 디렉토리 생성
mkdir -p ~/.claude/commands

# 스크립트 파일 생성
cat > ~/.claude/commands/pr.md << 'EOF'
[스크립트 내용...]
EOF

# 실행 권한 부여
chmod +x ~/.claude/commands/pr.md
````

**사용법**: 
````bash
# Claude CLI에서 실행
claude
> /pr

# 또는 직접 실행
bash ~/.claude/commands/pr.md
````

**사용 예시 1: 기본 워크플로우**: 
````bash
$ claude
> /pr

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚀 Pull Request 자동 생성
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 환경 확인 중...
✅ 환경 확인 완료

📂 브랜치 설정 중...
   현재 브랜치: feature/user-profile
   기본 브랜치: main

Base 브랜치를 선택하세요:
  1) main (기본)
  2) develop
  3) 직접 입력

선택 [1/2/3, 기본=1]: 1
   → Base: main

📊 커밋 분석 중...

포함될 커밋:
─────────────────────────────────────
8f4d1e5 docs(api): update auth endpoints
7a3b9c2 test(auth): add JWT refresh tests
6c2a8f1 feat(auth): add JWT refresh token
─────────────────────────────────────
커밋 수: 3

📝 PR 제목 생성 중...

제안된 PR 제목:
  feat(auth): add JWT refresh token

사용하시겠습니까? [y/n/수정]: y
   최종 제목: feat(auth): add JWT refresh token

📄 PR 본문 생성 중...

🤖 AI가 PR 본문을 작성 중...

─────────────────────────────────────
## 변경사항 요약
JWT 토큰 갱신 기능을 추가하여 사용자 세션 관리를 개선했습니다.

## 상세 설명

### 추가된 기능
- JWT refresh token 발급 및 검증 로직
- `/api/auth/refresh` 엔드포인트 추가
- 만료된 토큰 자동 갱신 미들웨어

### 수정된 버그
- 토큰 만료 시 401 에러 대신 자동 갱신 시도

### 변경된 사항
- 인증 관련 API 문서 업데이트
- JWT 토큰 검증 테스트 추가

## 테스트 방법

### 로컬 테스트
```bash
# 서버 시작
npm run dev

# 로그인 후 토큰 확인
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "test123"}'

# 토큰 갱신
curl -X POST http://localhost:3000/api/auth/refresh \
  -H "Authorization: Bearer {refresh_token}"
```

### 예상 결과
- 로그인 시 access_token과 refresh_token 발급
- refresh_token으로 새로운 access_token 발급
- 만료된 토큰 자동 갱신

## 체크리스트

- [x] 코드가 프로젝트 스타일 가이드를 따릅니다
- [x] 자체 코드 리뷰를 수행했습니다
- [x] 코드에 주석을 추가했습니다
- [x] 문서를 업데이트했습니다
- [x] 테스트를 추가/업데이트했습니다
- [x] 모든 테스트가 통과합니다

## 관련 이슈

Closes #123
Related to #98

## 추가 컨텍스트

보안을 위해 refresh token은 httpOnly 쿠키로 저장되며, 
7일의 유효기간을 가집니다.
─────────────────────────────────────

이 본문을 사용하시겠습니까?
  y/yes    : 그대로 사용
  e/edit   : 에디터로 수정
  m/manual : 수동 입력
  n/no     : 취소

선택 [y/e/m/n]: y

👥 리뷰어 지정 중...
   CODEOWNERS 파일 발견
   추천 리뷰어: john-doe,jane-smith

리뷰어를 수정하시겠습니까? [y/n]: n

🏷️  라벨 추론 중...
   추론된 라벨: enhancement,documentation,testing

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PR 생성 옵션
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1) Draft PR로 생성 (기본)
2) 즉시 리뷰 요청
3) Auto-merge 활성화

선택 [1/2/3, 기본=1]: 2

🚀 PR 생성 중...

✅ PR 생성 완료!
   URL: https://github.com/user/repo/pull/456

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ PR 워크플로우 완료!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

다음 단계:
  1) PR 확인: https://github.com/user/repo/pull/456
  2) CI 상태: gh pr checks
  3) 리뷰 대기 또는 추가 커밋
````

**사용 예시 2: Draft PR 생성 후 Auto-merge**: 
````bash
$ bash ~/.claude/commands/pr.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚀 Pull Request 자동 생성
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 환경 확인 중...
✅ 환경 확인 완료

📂 브랜치 설정 중...
   현재 브랜치: hotfix/fix-login-bug
   기본 브랜치: main

Base 브랜치를 선택하세요:
  1) main (기본)
  2) develop
  3) 직접 입력

선택 [1/2/3, 기본=1]: 

   → Base: main

📊 커밋 분석 중...

포함될 커밋:
─────────────────────────────────────
a1b2c3d fix(auth): resolve login redirect issue
─────────────────────────────────────
커밋 수: 1

📝 PR 제목 생성 중...

제안된 PR 제목:
  fix(auth): resolve login redirect issue

사용하시겠습니까? [y/n/수정]: y
   최종 제목: fix(auth): resolve login redirect issue

📄 PR 본문 생성 중...
🤖 AI가 PR 본문을 작성 중...

[...]

선택 [y/e/m/n]: y

👥 리뷰어 지정 중...
   CODEOWNERS에서 리뷰어를 찾을 수 없습니다

리뷰어를 수정하시겠습니까? [y/n]: y
리뷰어 입력 (쉼표로 구분): alice,bob

🏷️  라벨 추론 중...
   추론된 라벨: bug

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PR 생성 옵션
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1) Draft PR로 생성 (기본)
2) 즉시 리뷰 요청
3) Auto-merge 활성화

선택 [1/2/3, 기본=1]: 3

🚀 PR 생성 중...

✅ PR 생성 완료!
   URL: https://github.com/user/repo/pull/457

🔄 Auto-merge 활성화 중...
머지 방법 선택:
  1) merge (머지 커밋)
  2) squash (스쿼시 머지, 기본)
  3) rebase (리베이스)
선택 [1/2/3]: 2
   ✅ Auto-merge 활성화 (squash)

Codex 셀프 리뷰를 실행하시겠습니까? [y/n]: y

🤖 Codex 리뷰 시작...
   ✅ Codex 리뷰 완료

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ PR 워크플로우 완료!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

다음 단계:
  1) PR 확인: https://github.com/user/repo/pull/457
  2) CI 상태: gh pr checks
  3) 리뷰 대기 또는 추가 커밋
````

**사용 예시 3: PR 제목 수정 & 본문 에디터로 편집**:
````bash
$ claude
> /pr

[...]

제안된 PR 제목:
  feat: add new feature

사용하시겠습니까? [y/n/수정]: 수정
수정할 제목: feat(ui): add responsive navigation menu
   최종 제목: feat(ui): add responsive navigation menu

[...]

이 본문을 사용하시겠습니까?
  y/yes    : 그대로 사용
  e/edit   : 에디터로 수정
  m/manual : 수동 입력
  n/no     : 취소

선택 [y/e/m/n]: e

# vim 에디터가 열립니다
# 수정 후 :wq로 저장

[...]

✅ PR 생성 완료!
   URL: https://github.com/user/repo/pull/458
````

**사용 예시 4: 커밋이 없는 경우**:

````bash
$ bash ~/.claude/commands/pr.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚀 Pull Request 자동 생성
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 환경 확인 중...
✅ 환경 확인 완료

📂 브랜치 설정 중...
   현재 브랜치: feature/empty-branch
   기본 브랜치: main

Base 브랜치를 선택하세요:
  1) main (기본)
  2) develop
  3) 직접 입력

선택 [1/2/3, 기본=1]: 

   → Base: main

📊 커밋 분석 중...
❌ 새 커밋이 없습니다
````

**사용 예시 5: 에러 - GitHub 인증 없음**:
````bash
$ bash ~/.claude/commands/pr.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚀 Pull Request 자동 생성
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 환경 확인 중...
❌ GitHub 인증이 필요합니다
실행: gh auth login
````

**팁**:
1. **PR 템플릿 사용**: `.github/PULL_REQUEST_TEMPLATE.md` 파일을 만들어 기본 템플릿 제공
2. **CODEOWNERS 설정**: `.github/CODEOWNERS` 파일로 자동 리뷰어 지정
3. **커밋 컨벤션**: `feat:`, `fix:`, `docs:` 등의 접두사로 자동 라벨링
4. **빠른 실행**: `alias pr='bash ~/.claude/commands/pr.md'`를 `.bashrc`에 추가

**"원격 브랜치 없음" 에러**
````bash
# 먼저 브랜치를 push 하세요
git push -u origin <브랜치명>
````

**"이미 PR 존재" 에러**
````bash
# 기존 PR 확인
gh pr list

# 기존 PR 닫기 (필요시)
gh pr close <PR번호>
````

**Claude CLI 없음 경고**
- AI 본문 생성이 스킵되고 템플릿이 사용됩니다
- Claude CLI를 설치하면 AI 생성 기능을 사용할 수 있습니다

---

## Part 3: 도구별 완전 활용법

### 3.1 Claude Code 심화

#### Plan Mode 완전 정복

Plan Mode는 Claude Code의 핵심 기능입니다. 복잡한 작업을 단계별로 분해하고, 각 단계마다 승인을 받아 진행합니다.

**활성화 방법**:

```bash
# 방법 1: 플래그 사용
claude --mode plan "복잡한 작업"

# 방법 2: 환경 변수
export CLAUDE_MODE=plan
claude "작업"

# 방법 3: 대화 중 전환
claude
> /plan
> 이제 계획 모드입니다. 작업을 설명해주세요.
```

**Plan Mode 워크플로우**:

```
사용자 요청
    ↓
┌─────────────────────────────┐
│ Phase 1: Exploration        │
│ - 코드베이스 분석           │
│ - 의존성 파악               │
│ - 제약사항 확인             │
└─────────────────────────────┘
    ↓
┌─────────────────────────────┐
│ Phase 2: Planning           │
│ - 단계 분해                 │
│ - 우선순위 결정             │
│ - 리스크 식별               │
└─────────────────────────────┘
    ↓
사용자 승인 (y/n/수정)
    ↓
┌─────────────────────────────┐
│ Phase 3: Execution          │
│ Step 1 실행 → 승인 대기     │
│ Step 2 실행 → 승인 대기     │
│ Step 3 실행 → 승인 대기     │
└─────────────────────────────┘
    ↓
┌─────────────────────────────┐
│ Phase 4: Validation         │
│ - 테스트 실행               │
│ - 결과 검증                 │
│ - 문서화                    │
└─────────────────────────────┘
```

**실전 예시**:

````text
$ claude --mode plan

User: 우리 서비스에 결제 기능을 추가해줘.
- PG사: 토스페이먼츠
- 지원 방식: 카드, 계좌이체
- 정기결제 포함

Claude (Exploration):
📊 코드베이스 분석 중...

발견 사항:
- Spring Boot 3.2 사용
- 기존 주문(Order) 엔티티 존재
- DB: PostgreSQL
- 결제 관련 코드 없음

외부 의존성:
- Toss Payments SDK 추가 필요
- Webhook 엔드포인트 필요

제약사항:
- PCI DSS 규정 준수 필요
- 카드번호 저장 금지
- 트랜잭션 관리 중요

계속 진행할까요?

User: y

Claude (Planning):
📋 실행 계획

Phase 1: 환경 설정 (15분)
  1.1. Toss Payments SDK 의존성 추가
  1.2. application.yml에 API 키 설정
  1.3. TossPaymentsConfig 클래스 생성

Phase 2: 도메인 모델 (30분)
  2.1. Payment 엔티티 생성
  2.2. PaymentMethod enum 정의
  2.3. PaymentStatus enum 정의
  2.4. Order-Payment 연관관계 설정

Phase 3: 결제 프로세스 (1시간)
  3.1. PaymentService 구현
      - requestPayment() - 결제 요청
      - approvePayment() - 결제 승인
      - cancelPayment() - 결제 취소
  3.2. PaymentController 구현
  3.3. Webhook 핸들러 구현

Phase 4: 정기결제 (45분)
  4.1. Subscription 엔티티
  4.2. 스케줄러 설정
  4.3. 자동 결제 로직

Phase 5: 테스트 (1시간)
  5.1. 단위 테스트
  5.2. 통합 테스트
  5.3. Webhook 테스트

Phase 6: 문서화 (20분)
  6.1. API 문서 업데이트
  6.2. README에 설정 가이드
  6.3. 결제 플로우 다이어그램

총 예상 시간: 3시간 50분

리스크:
⚠️  High: Webhook 누락 시 결제 상태 불일치
⚠️  Medium: API 키 노출 위험
⚠️  Low: 네트워크 타임아웃

이 계획으로 진행할까요? (y/n/수정)

User: y

Claude (Execution - Phase 1):
🔧 Phase 1.1: Toss Payments SDK 추가

pom.xml 수정:
```xml
<dependency>
    <groupId>com.tosspayments</groupId>
    <artifactId>toss-payments-java</artifactId>
    <version>1.0.0</version>
</dependency>
```

완료. 다음 단계로? (y/n/롤백)

User: y

Claude (Execution - Phase 1.2):
🔧 Phase 1.2: API 키 설정

application.yml 수정:
```yaml
toss:
  payments:
    secret-key: ${TOSS_SECRET_KEY}
    client-key: ${TOSS_CLIENT_KEY}
```

.env.example 추가:
```
TOSS_SECRET_KEY=test_sk_...
TOSS_CLIENT_KEY=test_ck_...
```

⚠️  주의: 실제 키는 .env에만 저장하고 절대 커밋하지 마세요!

완료. 다음 단계로? (y/n/롤백)

... (모든 Phase 순차 실행)
````

#### Subagent 시스템 활용

Claude Code는 내부적으로 여러 Subagent를 동시에 실행할 수 있습니다.

**Subagent 종류**:

| Subagent | 역할 | 사용 시점 |
|----------|------|----------|
| Explore | 코드베이스 탐색, 파일 구조 파악 | 프로젝트 초기 분석 |
| Plan | 실행 계획 수립 | 복잡한 작업 전 |
| Task | 실제 코드 작성 | 개발 단계 |
| Test | 테스트 코드 생성 및 실행 | 검증 단계 |
| Review | 코드 리뷰, 개선 제안 | PR 전 |

**수동 Subagent 실행**:

**파일 생성**: `~/.claude/commands/parallel-dev.md`

````markdown
---
description: "여러 Subagent로 병렬 개발"
---

다음 작업을 병렬로 실행해주세요:

Subagent 1 (Explore):
- src/ 디렉토리 구조 분석
- 주요 클래스와 의존성 파악
- 결과를 explore_result.md에 저장

Subagent 2 (Plan):
- explore_result.md 읽기
- 새 기능 추가 계획 수립
- 결과를 plan.md에 저장

Subagent 3 (Task):
- plan.md 읽기
- 1단계 구현 (서비스 레이어)
- 결과를 Git에 커밋

모든 Subagent가 완료되면 요약 리포트 생성.
```

**사용**:

```bash
claude
> /parallel-dev

# Claude가 3개 Subagent 동시 실행
# 각자 독립적으로 작업 후 결과 통합
```
````

#### 슬래시 커맨드 고급 활용

**개발 일지 자동화**:

**파일**: `~/.claude/commands/devlog.md`

````markdown
---
description: "오늘 작업 내용을 정리해서 개발 일지 작성"
---

오늘({{ 현재 날짜 }}) 작업한 내용으로 개발 일지를 작성해주세요.

## 수집 정보

### 1. Git 커밋 이력
```bash
git log --since="today" --author="$(git config user.name)" --oneline
```

### 2. 변경된 파일
```bash
git diff --name-status HEAD@{yesterday}..HEAD
```

### 3. 세션 기록
- .devlog/ 디렉토리의 오늘 날짜 md 파일들 읽기
- 각 커밋 시 저장된 요약 통합

## 출력 형식

파일명: `.devlog/YYYY-MM-DD.md`

내용:
```markdown
# 개발 일지 - YYYY-MM-DD

## 📊 요약
- 커밋 수: X개
- 변경 파일: Y개
- 주요 작업: [간단 요약]

## ✅ 완료한 작업

### [기능/버그/개선]
- 작업 내용 1
  - 상세 설명
  - 커밋: abc1234
- 작업 내용 2

## 🔧 진행 중인 작업
- 작업 A (70% 완료)
- 작업 B (시작 단계)

## 🐛 발견한 이슈
- 이슈 1: 설명
  - 해결 방법: ...
  - 또는 TODO로 남김

## 💡 배운 점
- 기술적 인사이트
- 개선 아이디어

## 📝 내일 할 일
- [ ] 작업 1
- [ ] 작업 2

## 📈 통계
- 추가된 코드: +XXX줄
- 삭제된 코드: -YYY줄
- 테스트 커버리지: ZZ%
```

## 추가 작업

1. Slack에 요약 전송 (선택)
```bash
if [ -f .slack-webhook ]; then
    curl -X POST $(cat .slack-webhook) \
      -H 'Content-Type: application/json' \
      -d '{"text": "오늘의 개발 일지 작성 완료: [링크]"}'
fi
```

```bash
git add .devlog/$(date +%Y-%m-%d).md
git commit -m "docs: add devlog for $(date +%Y-%m-%d)"
```
````

**사용 시나리오**:

```text
# 하루 일과 종료 전
claude
> /devlog

# Claude가 자동으로:
# 1. 오늘 커밋 분석
# 2. 세션 기록 통합
# 3. 개발 일지 생성
# 4. Git 커밋
# 5. Slack 알림 (설정된 경우)

✅ 개발 일지 생성 완료!
파일: .devlog/2026-01-04.md

📊 오늘의 통계
─────────────────────────────────
커밋: 8개
파일 변경: 23개
추가: +487줄
삭제: -123줄
주요 작업: JWT 토큰 갱신 기능 완성
─────────────────────────────────

💬 Slack 알림 전송 완료
🔗 Git 커밋 완료 (a7b3c9d)
```

### 3.2 Codex 전문가 활용법

#### Effort 레벨별 전략

**Medium Effort - 개발 중 빠른 피드백**:

````markdown
---
description: "Codex로 빠른 코드 체크 (medium effort)"
---

현재 작업 중인 코드를 빠르게 체크해주세요.

실행:
```bash
codex --effort medium "
최근 변경사항을 간단히 체크해줘.

변경 파일:
$(git diff --name-only)

Diff:
$(git diff)

체크 항목:
- 명백한 버그
- 기본 코드 품질
- 간단한 개선 제안

결과는 3가지로 분류:
OK: 문제 없음
MINOR: 사소한 개선 가능
ISSUE: 즉시 수정 필요

각 파일별로 간단히 요약.
시간 제한: 30초
"
```

결과:
```text
✅ UserService.java - OK
⚠️  UserController.java - MINOR
   - Line 45: 매직 넘버 사용 (상수로 대체 권장)
❌ PaymentService.java - ISSUE
   - Line 78: NullPointerException 가능성
```

시간: 빠름 (10-30초)
용도: 개발 중 수시로 체크
````

**High Effort - PR 전 꼼꼼한 리뷰**:

````markdown
---
description: "Codex로 PR 전 전문 리뷰 (high effort)"
---

PR 생성 전 전문적인 코드 리뷰를 수행해주세요.

실행:
```bash
BASE_BRANCH=${1:-develop}

codex --effort high "
이 PR을 리뷰해줘.

Base: $BASE_BRANCH
Head: $(git branch --show-current)

커밋:
$(git log $BASE_BRANCH..HEAD --oneline)

전체 변경사항:
$(git diff $BASE_BRANCH..HEAD)

리뷰 기준:
1. 보안 (XSS, SQL Injection, 권한)
2. 성능 (N+1, 메모리 누수, 알고리즘)
3. 테스트 (커버리지, 엣지 케이스)
4. 설계 (SOLID, DRY, 응집도)
5. 가독성 (네이밍, 주석, 구조)

우선순위별 분류:
- CRITICAL: 반드시 수정 (보안, 데이터 손실)
- HIGH: 강력 권장 (버그, 성능 저하)
- MEDIUM: 권장 (코드 품질)
- LOW: 선택 (스타일, 일관성)

각 이슈마다:
- 파일명과 라인
- 문제 설명
- 해결 방법
- 예시 코드

GitHub PR Comment 형식으로 출력.
"
```

결과 (GitHub Markdown):
```markdown
## 🔍 Codex Code Review

### ⚠️ CRITICAL (1)

**PaymentService.java:78**
```java
// ❌ 현재 코드
payment.setAmount(request.getAmount());
orderRepository.save(order);

// 문제: 트랜잭션 없음. 결제 실패 시 주문은 저장됨
```

**해결책:**
```java
@Transactional
public Payment processPayment(PaymentRequest request) {
    Payment payment = paymentRepository.save(...);
    Order order = orderRepository.save(...);
    return payment;
}
```

### 🔴 HIGH (3)

**UserController.java:45**
```java
// ❌ N+1 쿼리 발생
users.forEach(user -> {
    user.getOrders().size();  // 각 user마다 쿼리 실행
});
```

**해결책:**
```java
// ✅ Fetch Join
@Query("SELECT u FROM User u LEFT JOIN FETCH u.orders")
List<User> findAllWithOrders();
```

... (계속)
```

시간: 보통 (1-3분)
용도: PR 생성 전 필수
````

**XHigh Effort - 프로덕션 배포 전 최종 검증**:

````markdown
---
description: "Codex로 프로덕션 배포 전 최종 감사 (xhigh effort)"
---

프로덕션 배포 전 최종 보안 감사를 수행해주세요.

실행:
```bash
RELEASE_BRANCH=${1:-release/v1.0}

codex --effort xhigh "
프로덕션 배포 전 최종 감사.

릴리스 브랜치: $RELEASE_BRANCH
포함 커밋: $(git rev-list --count main..$RELEASE_BRANCH)개

전체 코드베이스:
$(find src -name '*.java' | xargs cat)

환경 설정:
$(cat application*.yml)

의존성:
$(cat pom.xml)

집중 검사 항목:
1. 보안 취약점
   - OWASP Top 10
   - 민감정보 노출
   - 권한 우회
   - API 키 하드코딩

2. 데이터 무결성
   - 트랜잭션 경계
   - 동시성 제어
   - 데이터 검증

3. 가용성
   - 에러 핸들링
   - Circuit Breaker
   - Retry 로직
   - Timeout 설정

4. 성능
   - 쿼리 최적화
   - 캐싱 전략
   - 리소스 관리

5. 모니터링
   - 로깅
   - 메트릭
   - 알람

CRITICAL 이슈만 보고.
각 이슈는 CVE 참조 포함.
배포 GO/NO-GO 판단 포함.

상세 보고서 형식.
"
```

결과:
```markdown
# 프로덕션 배포 전 보안 감사 리포트

## Executive Summary

- 검사 파일: 147개
- 발견 이슈: CRITICAL 2개, HIGH 0개
- **배포 권장: NO-GO**
- 예상 수정 시간: 2시간

## 🚨 CRITICAL Issues

### 1. SQL Injection 취약점
**파일:** UserRepository.java:67
**CVE:** CWE-89

**현재 코드:**
```java
String sql = "SELECT * FROM users WHERE name = '" + name + "'";
jdbcTemplate.query(sql, ...);
```

**위험도:** CRITICAL
- 공격자가 임의 SQL 실행 가능
- 전체 DB 노출 위험

**해결책:**
```java
String sql = "SELECT * FROM users WHERE name = ?";
jdbcTemplate.query(sql, new Object[]{name}, ...);
```

**검증 방법:**
```bash
# 테스트
curl "/users?name=' OR '1'='1"
# 예상: 400 Bad Request
# 현재: 전체 사용자 목록 노출 ❌
```

**우선순위:** P0 - 즉시 수정 필요

### 2. API 키 하드코딩
**파일:** PaymentConfig.java:23
**CVE:** CWE-798

**현재 코드:**
```java
private static final String API_KEY = "sk_live_abc123...";
```

**위험도:** CRITICAL
- API 키 Git 히스토리에 노출
- 무단 결제 가능

**해결책:**
```java
@Value("${payment.api.key}")
private String apiKey;
```

**추가 조치:**
1. Git 히스토리에서 제거
   ```bash
   git filter-branch --force --index-filter \
     "git rm --cached --ignore-unmatch PaymentConfig.java" \
     --prune-empty --tag-name-filter cat -- --all
   ```
2. API 키 즉시 교체
3. .env에만 저장
4. AWS Secrets Manager 사용 권장

**우선순위:** P0 - 즉시 수정 필요

## ✅ Passed Checks

- ✓ CSRF 보호 활성화
- ✓ HTTPS 강제
- ✓ 입력 검증 (대부분)
- ✓ 에러 핸들링
- ✓ 로깅 적절

## 📋 Recommendations

1. **즉시 수정 (배포 전 필수)**
   - SQL Injection 수정
   - API 키 제거 및 재발급

2. **단기 (1주 내)**
   - 전체 코드 정적 분석 (SonarQube)
   - 침투 테스트
   - 보안 교육

3. **중기 (1개월 내)**
   - WAF 도입
   - Secrets Manager 전환
   - 보안 CI/CD 파이프라인

## 배포 결정

**GO / NO-GO: NO-GO**

이유:
- CRITICAL 이슈 2건
- SQL Injection은 즉각적 위험
- 수정 후 재검증 필요

예상 타임라인:
- 수정: 2시간
- 테스트: 1시간
- 재검증: 30분
- 재배포 준비: 내일 오전 가능
```

시간: 느림 (5-10분)
비용: 높음 (토큰 10배)
용도: 프로덕션 배포 전 필수
````

#### Codex + Claude 협업 패턴

**파일 생성**: `~/.claude/commands/ai-pair.md`

````markdown
---
description: "Claude 개발 + Codex 리뷰 자동 루프"
---

Claude와 Codex가 협업하여 개발-리뷰 루프를 돌립니다.

## 워크플로우

1. **Claude**: 기능 개발
2. **Codex**: 코드 리뷰 (high effort)
3. **판단**:
   - CRITICAL 있음 → Claude가 수정 → 2번으로
   - CRITICAL 없음 → 커밋 + 종료

최대 3회 반복.

## 실행

```bash
TASK="$1"
MAX_ITERATIONS=3

for i in $(seq 1 $MAX_ITERATIONS); do
    echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    echo "  Iteration $i / $MAX_ITERATIONS"
    echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    
    if [ $i -eq 1 ]; then
        # 첫 iteration: 개발
        echo "🤖 Claude: 개발 중..."
        claude "$TASK"
    else
        # 이후: 수정
        echo "🔧 Claude: 이슈 수정 중..."
        claude "
        Codex 리뷰 결과:
        $(cat /tmp/codex_review.txt)
        
        CRITICAL 이슈만 수정해줘.
        "
    fi
    
    # Codex 리뷰
    echo "👁️  Codex: 리뷰 중..."
    codex --effort high "
    코드 리뷰:
    
    변경사항:
    $(git diff)
    
    CRITICAL 이슈만 찾아줘.
    없으면: LGTM
    " > /tmp/codex_review.txt
    
    REVIEW=$(cat /tmp/codex_review.txt)
    
    if echo "$REVIEW" | grep -qi "LGTM"; then
        echo "✅ 리뷰 통과!"
        echo "커밋할까요? (y/n)"
        read answer
        
        if [ "$answer" = "y" ]; then
            claude "/commit"
        fi
        break
    else
        echo "⚠️  CRITICAL 이슈 발견 (Iteration $i)"
        echo "$REVIEW"
        
        if [ $i -eq $MAX_ITERATIONS ]; then
            echo "❌ 최대 반복 횟수 도달"
            echo "수동 개입 필요"
            exit 1
        fi
        
        echo "계속? (y/n)"
        read answer
        if [ "$answer" != "y" ]; then
            exit 0
        fi
    fi
done
```

## 사용

```text
claude
> /ai-pair "사용자 로그인 API 구현"

# 자동으로:
# 1. Claude 개발
# 2. Codex 리뷰
# 3. 이슈 있으면 Claude 수정
# 4. 통과할 때까지 반복
```
````

### 3.3 Google Antigravity 병렬 처리

Antigravity는 웹 기반이라 CLI 스크립트로 직접 제어할 수 없지만, 효과적인 사용 패턴이 있습니다.

#### Manager View 활용법

**시나리오**: 관리자 대시보드 3페이지 동시 개발

```
Manager View 설정:
┌─────────────────────────────────────────────────────┐
│ Workspace 1: 대시보드 메인                          │
│ ├─ Agent: React 컴포넌트 생성                       │
│ ├─ Task: 통계 카드 (매출, 사용자, 주문)            │
│ └─ Browser: 반응형 테스트 (Desktop, Mobile)        │
├─────────────────────────────────────────────────────┤
│ Workspace 2: 사용자 관리 페이지                     │
│ ├─ Agent: 테이블 + 필터링 구현                     │
│ ├─ Task: CRUD 기능                                  │
│ └─ Browser: 페이지네이션 동작 확인                 │
├─────────────────────────────────────────────────────┤
│ Workspace 3: 통계 차트 페이지                       │
│ ├─ Agent: Recharts 통합                            │
│ ├─ Task: 일/주/월별 차트                           │
│ └─ Browser: 데이터 로딩 시나리오                   │
└─────────────────────────────────────────────────────┘
```

**각 Workspace에 동일한 컨텍스트 제공**:

```markdown
# 공통 컨텍스트 (모든 Workspace에 붙여넣기)

## 프로젝트 정보
- Framework: React 18 + TypeScript
- Styling: Tailwind CSS
- Icons: Lucide React
- Charts: Recharts

## 디자인 시스템
색상:
- Primary: #3B82F6 (blue-500)
- Success: #10B981 (green-500)
- Warning: #F59E0B (amber-500)
- Error: #EF4444 (red-500)

컴포넌트:
- Card: rounded-lg shadow-md p-6
- Button: px-4 py-2 rounded-md
- Input: border rounded-md px-3 py-2

## API 엔드포인트
Base URL: http://localhost:8080/api

GET /stats/dashboard - 대시보드 통계
GET /users?page=1&size=20 - 사용자 목록
GET /stats/charts?period=week - 차트 데이터

## 요구사항
- 반응형 (Desktop: 1920px, Mobile: 375px)
- 로딩 상태 표시
- 에러 처리
- Skeleton loader 사용
```

**Workspace별 세부 지시**:

```markdown
# Workspace 1: 대시보드 메인
컴포넌트명: Dashboard.tsx

기능:
1. 통계 카드 3개 (매출, 사용자, 주문)
   - 전일 대비 증감률 표시 (%, 화살표)
   - 로딩 시 Skeleton
2. 레이아웃: Grid (Desktop 3칼럼, Mobile 1칼럼)

테스트:
- Desktop에서 카드 3개 한 줄 배치 확인
- Mobile에서 세로 스택 확인
- API 로딩 동작 확인
```

```markdown
# Workspace 2: 사용자 관리
컴포넌트명: UserManagement.tsx

기능:
1. 테이블 (이름, 이메일, 가입일, 상태)
2. 검색 (이름/이메일)
3. 필터 (상태: 전체/활성/비활성)
4. 페이지네이션 (20개씩)
5. 액션: 수정, 삭제

테스트:
- 검색어 입력 시 필터링 동작
- 페이지 전환 동작
- 모바일에서 가로 스크롤
```

```markdown
# Workspace 3: 통계 차트
컴포넌트명: StatsCharts.tsx

기능:
1. 기간 선택 (일/주/월)
2. 꺾은선 그래프 (매출)
3. 막대 그래프 (사용자)
4. 도넛 차트 (주문 상태)

테스트:
- 기간 변경 시 데이터 업데이트
- 툴팁 표시
- 범례 클릭 시 토글
```

**20분 후 결과**:

```
✅ Workspace 1 완료
   - Dashboard.tsx (생성됨)
   - 스크린샷: 6개 (Desktop/Tablet/Mobile × 로딩/완료)
   - 비디오: dashboard.mp4 (30초, 전체 플로우)

✅ Workspace 2 완료
   - UserManagement.tsx (생성됨)
   - 스크린샷: 8개 (다양한 필터 조합)
   - 비디오: users.mp4 (45초, 검색/필터/페이지)

✅ Workspace 3 완료
   - StatsCharts.tsx (생성됨)
   - 스크린샷: 4개 (각 차트 타입별)
   - 비디오: charts.mp4 (35초, 기간 전환)
```

**통합 (Claude Code로)**:

```bash
# Antigravity에서 다운로드한 파일들
# → Claude Code로 통합

claude "
Antigravity에서 생성한 3개 컴포넌트를 통합해줘.

파일들:
- Dashboard.tsx
- UserManagement.tsx
- StatsCharts.tsx

작업:
1. App.tsx에 라우팅 추가 (React Router)
2. 공통 레이아웃 (헤더, 사이드바)
3. 네비게이션 메뉴
4. 404 페이지

CLAUDE.md 규칙 따르기.
"
```

#### Browser Subagent E2E 테스트

Antigravity의 Browser Subagent는 실제 브라우저로 테스트를 수행합니다.

**E2E 시나리오 작성**:

```markdown
# Antigravity에 붙여넣기

Browser Subagent로 E2E 테스트를 수행해줘.

## 시나리오: 사용자 가입 → 로그인 → 프로필 수정

### Step 1: 회원가입
1. http://localhost:3000/signup 열기
2. 폼 입력:
   - 이메일: test@example.com
   - 비밀번호: Test1234!
   - 비밀번호 확인: Test1234!
3. "가입하기" 버튼 클릭
4. 검증:
   - URL이 /login으로 변경
   - 성공 메시지 표시

### Step 2: 로그인
1. 이메일/비밀번호 입력
2. "로그인" 클릭
3. 검증:
   - URL이 /dashboard로 변경
   - 사용자 이름 표시

### Step 3: 프로필 수정
1. 사이드바 "프로필" 클릭
2. 이름 변경: "홍길동"
3. "저장" 클릭
4. 검증:
   - 성공 메시지
   - 헤더에 "홍길동" 표시

## 캡처 요청
- 각 Step마다 Before/After 스크린샷
- 전체 플로우 비디오 (1분)
- 네트워크 탭 (API 호출 확인)
- 콘솔 (에러 없는지 확인)
```

**Antigravity 실행 결과**:

```
✅ E2E 테스트 완료 (실행 시간: 45초)

Step 1: 회원가입 ✓
  - 스크린샷: signup-before.png, signup-after.png
  - API: POST /auth/signup (200 OK)
  - 리다이렉트: /login ✓

Step 2: 로그인 ✓
  - 스크린샷: login-before.png, login-after.png
  - API: POST /auth/login (200 OK)
  - 쿠키: session=xxx ✓
  - 리다이렉트: /dashboard ✓

Step 3: 프로필 ✓
  - 스크린샷: profile-before.png, profile-after.png
  - API: PUT /users/profile (200 OK)
  - UI 업데이트: "홍길동" 표시 ✓

🎥 비디오: e2e-test.mp4 (50초)
📊 네트워크: 3 requests, all 200 OK
⚠️  콘솔: 1 warning (React DevTools extension)

Overall: PASS ✅
```
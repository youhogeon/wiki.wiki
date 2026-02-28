`.git/hooks/post-commit`에 아래 내용 입력

(실행 권한(`chmod +x .git/hooks/post-commit`) 필요)

```bash
#!/bin/bash

# 리뷰 프롬프트
REVIEW_PROMPT="내 마지막 커밋 변경사항에 대한 리뷰를 해줘. 커밋에 포함된 내용 위주로 리뷰해주고, 버그를 중점적으로 찾아줘. 응답은 markdown으로."

# 저장할 파일 경로 결정
REPO_ROOT=$(git rev-parse --show-toplevel 2>/dev/null || pwd)
COMMIT_ID=$(git rev-parse --short HEAD 2>/dev/null || echo "unknown")
TS=$(date +"%y%m%d-%H%M")

REVIEW_DIR="$REPO_ROOT/.review"
mkdir -p "$REVIEW_DIR"

REVIEW_FILE_PATH="$REVIEW_DIR/REVIEW-$TS-$COMMIT_ID.md"

# 유지할 최근 리뷰 개수
KEEP_COUNT=10

# 마지막 커밋의 추가+삭제된 라인 수 합산
CHANGED_LINES=$(git show --numstat --pretty="" HEAD 2>/dev/null | awk '{a+=$1; d+=$2} END {print a+d+0}')
CHANGED_LINES=${CHANGED_LINES:-0}

# 모델 설정
# LARGE_MODEL_LINE_THRESHOLD 이상의 변경이 있으면 대형 모델 사용, 그렇지 않으면 기본 모델 사용
AGENT="codex"
# DEFAULT_MODEL="gpt-5-mini"
# LARGE_CHANGE_MODEL="gpt-5.1-codex-mini"
DEFAULT_MODEL="gpt-5.3-codex"
LARGE_CHANGE_MODEL="gpt-5.3-codex"
LARGE_MODEL_LINE_THRESHOLD=50

case "${AGENT,,}" in
    copilot|codex) ;; 
    *)
        echo "Invalid AGENT value: '$AGENT'. Must be 'copilot' or 'codex'." >&2
        exit 1
        ;;
esac

# N줄 이상 변경이면 대형 모델 사용
if [ "$CHANGED_LINES" -ge "$LARGE_MODEL_LINE_THRESHOLD" ]; then
    MODEL="$LARGE_CHANGE_MODEL"
else
	MODEL="$DEFAULT_MODEL"
fi

# WIP 커밋이면 리뷰 생략
COMMIT_MSG=$(git log -1 --pretty=%B 2>/dev/null || true)
if echo "$COMMIT_MSG" | grep -qi -- '--wip--'; then
    echo 'WIP commit detected; skipping Copilot review.'
    exit 0
fi

# 파일 경로를 stdout에 출력
echo '----------------- CODE REVIEW ------------------'
echo "$REVIEW_FILE_PATH"
echo '------------------------------------------------'

# 헤더를 파일에 작성 (모델, 커밋 정보 등)
{
    echo "<!-- Copilot review started -->"
    echo "<!-- Date: $(date +"%Y-%m-%d %H:%M:%S") -->"
    echo "<!-- Model: $MODEL -->"
    echo "<!-- Commit: $COMMIT_ID -->"
    echo "<!-- Commit message: $(git log -1 --pretty=%B 2>/dev/null || true) -->"
} > "$REVIEW_FILE_PATH"

# 에디터로 최종 파일 열기
code "$REVIEW_FILE_PATH"


# 에이전트에 따라 분기해서 비동기(detached)로 실행
# 리뷰 종료 후에도 에디터로 열기
if [ "${AGENT,,}" = "copilot" ]; then
    setsid nohup bash -c "copilot --model \"$MODEL\" -p '$REVIEW_PROMPT' >> \"$REVIEW_FILE_PATH\" 2>&1; code --goto \"${REVIEW_FILE_PATH}:999999\"" >/dev/null 2>&1 &
elif [ "${AGENT,,}" = "codex" ]; then
    setsid nohup bash -c "codex exec --model \"$MODEL\" '$REVIEW_PROMPT' >> \"$REVIEW_FILE_PATH\" 2>&1; code --goto \"${REVIEW_FILE_PATH}:999999\"" >/dev/null 2>&1 &
fi

AGENT_PID=$!
echo "<!-- Agent PID: $AGENT_PID (강제 종료: kill -9 -- -$AGENT_PID) -->" >> "$REVIEW_FILE_PATH"
echo "" >> "$REVIEW_FILE_PATH"

# 최신 KEEP_COUNT개의 리뷰만 보관
{
	# count 확인 및 삭제
	total=$(find "$REVIEW_DIR" -maxdepth 1 -type f -name 'REVIEW-*.md' | wc -l)
	if [ "$total" -gt "$KEEP_COUNT" ]; then
		find "$REVIEW_DIR" -maxdepth 1 -type f -name 'REVIEW-*.md' -printf '%T@ %p\n' | sort -rn | awk -v keep="$KEEP_COUNT" 'NR>keep{print $2}' | xargs -r rm -f
	fi
} &

exit 0
```
```
#!/bin/bash

# 저장할 파일 경로 결정
REPO_ROOT=$(git rev-parse --show-toplevel 2>/dev/null || pwd)
OUTFILE="$REPO_ROOT/REVIEW.md"
PIDFILE="$REPO_ROOT/.git/copilot_review.pid"
TMPFILE="$OUTFILE.tmp.$$.md"

# 마지막 커밋의 추가+삭제된 라인 수 합산
CHANGED_LINES=$(git show --numstat --pretty="" HEAD 2>/dev/null | awk '{a+=$1; d+=$2} END {print a+d+0}')
CHANGED_LINES=${CHANGED_LINES:-0}

# 기본 모델과 대형 변경 시 사용할 모델
DEFAULT_MODEL="gpt-5-mini"
LARGE_CHANGE_MODEL="gpt-5.1-codex-mini"

# N줄 이상 변경이면 gpt-5.1-codex-mini 사용
if [ "$CHANGED_LINES" -ge 30 ]; then
    MODEL="$LARGE_CHANGE_MODEL"
else
    MODEL="$DEFAULT_MODEL"
fi

# 파일 경로를 stdout에 출력
echo '----------------- CODE REVIEW ------------------'
echo "$OUTFILE"
echo "$TMPFILE"
echo '------------------------------------------------'

# 이전에 실행 중이던 프로세스가 있으면 종료 시도
if [ -f "$PIDFILE" ]; then
    OLDPID=$(cat "$PIDFILE" 2>/dev/null || true)
    if [ -n "$OLDPID" ] && kill -0 "$OLDPID" 2>/dev/null; then
        CMD=$(ps -p "$OLDPID" -o args= 2>/dev/null || true)
        if echo "$CMD" | grep -q 'copilot'; then
            kill "$OLDPID" 2>/dev/null || true
            sleep 1
            if kill -0 "$OLDPID" 2>/dev/null; then
                kill -9 "$OLDPID" 2>/dev/null || true
            fi
        fi
    fi
fi

# 10분 이상 지난 임시 REVIEW 파일 삭제
find "$REPO_ROOT" -maxdepth 1 -type f -name 'REVIEW.md.tmp.*' -mmin +10 -print -exec rm -f {} \;

# tmp 파일에 헤더 작성
{
    echo "<!-- Copilot review started: $(date +"%Y-%m-%d %H:%M:%S") -->"
    echo
} > "$TMPFILE"

# copilot을 완전히 분리(detach)해서 GUI 환경에서 블로킹되지 않도록 실행
# 작업 후 tmp->OUTFILE 교체
setsid nohup bash -c "copilot --model \"$MODEL\" -p '내 마지막 커밋 변경사항에 대한 리뷰를 해줘. 커밋에 포함된 내용 위주로 리뷰해주고, 버그를 중점적으로 찾아줘. 응답은 markdown으로.' >> \"$TMPFILE\" 2>&1; mv -f \"$TMPFILE\" \"$OUTFILE\"; rm -f \"$PIDFILE\"; code \"$OUTFILE\"" >/dev/null 2>&1 &

COP_PID=$!
echo "$COP_PID" > "$PIDFILE"

code "$TMPFILE"

exit 0
```
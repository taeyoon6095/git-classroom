# 06. 훅으로 실수 막기

## 이번 단계에서 만들 결과

```text
디버그 코드가 있으면 커밋을 거부하는 pre-commit 훅
커밋 메시지 형식을 강제하는 commit-msg 훅
실제로 거부되는 것을 확인하고, 고쳐서 통과시킨다
팀과 공유할 수 있도록 .githooks 로 옮긴다
```

## 왜 필요한가

사람은 반드시 잊습니다.

```text
console.log 를 지우지 않고 커밋한다
커밋 메시지를 "수정" 이라고만 쓴다
비밀키가 들어간 파일을 add 한다
```

훅은 특정 시점에 자동 실행되는 스크립트입니다.

```text
.git/hooks/ 에 실행 권한이 있는 파일로 두면 동작한다.
종료코드가 0이 아니면 그 동작(커밋 등)이 취소된다.
```

주요 훅:

```text
pre-commit   커밋 직전.   린트, 디버그 코드·비밀키 검사
commit-msg   메시지 확정. 메시지 규칙 검사. 인자 $1 = 메시지가 담긴 임시 파일 경로
pre-push     push 직전.  테스트 실행
post-merge   병합 후.     의존성 재설치 알림 등
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/hard/06 && cd /home/git/lab/hard/06
git init -q -b main
printf '<div id="app"></div>\n' > index.html
git add -A && git commit -q -m "chore: 초기 커밋"

cat > app.js <<'EOF'
function renderUsers(users) {
  console.log("DEBUG users", users);
  return users.map(u => u.name).join(", ");
}
EOF
git status -s
```

```text
?? app.js        <- console.log 가 들어있는 새 파일
```

기본 예시 파일들을 한 번 보세요. 좋은 참고 자료입니다.

```bash
ls .git/hooks/
```

```text
applypatch-msg.sample  commit-msg.sample  pre-commit.sample  pre-push.sample  ...
```

`.sample` 확장자가 붙어 있으면 실행되지 않습니다.

## 1. pre-commit 훅 만들기

```bash
cat > .git/hooks/pre-commit <<'EOF'
#!/usr/bin/env bash
# 스테이징된 변경에 디버그 코드가 있으면 커밋을 거부한다
if git diff --cached | grep -nE 'console\.log\(|print\("DEBUG'; then
  echo "❌ 디버그 코드가 포함되어 있습니다. 제거 후 커밋하세요." >&2
  exit 1
fi
EOF
chmod +x .git/hooks/pre-commit
```

핵심은 `git diff --cached` 입니다.

```text
git diff          작업 폴더의 변경까지 본다 -> 커밋과 무관한 것까지 걸린다
git diff --cached 스테이징된 변경만 본다   -> 이것이 맞다
```

`>&2` 는 오류 출력으로 보내는 것입니다(도구가 정상 출력과 구분할 수 있게).

## 2. commit-msg 훅 만들기

```bash
cat > .git/hooks/commit-msg <<'EOF'
#!/usr/bin/env bash
# 커밋 메시지 첫 줄이 <type>: <설명> 형식인지 검사한다
msg=$(head -1 "$1")
if ! printf '%s' "$msg" | grep -qE '^(feat|fix|docs|chore|refactor|test|style)(\([^)]+\))?: [^ ]'; then
  echo "❌ 커밋 메시지 형식: <type>: <설명>" >&2
  echo "   허용 type: feat fix docs chore refactor test style" >&2
  echo "   예) feat: 사용자 목록 렌더링   /   feat(payment): 쿠폰 적용" >&2
  echo "   입력값: $msg" >&2
  exit 1
fi
EOF
chmod +x .git/hooks/commit-msg
```

정규식 읽는 법:

```text
^(feat|fix|...)      허용된 type 으로 시작
(\([^)]+\))?         괄호 범위 표기는 선택 (feat(payment) 형태 허용)
: [^ ]               콜론, 공백, 그리고 공백이 아닌 문자 하나 이상
```

> **왜 `.` 대신 `[^ ]` 를 쓰나요?** 로케일이 어긋난 환경에서는 `grep` 의 `.` 이 한글 같은 멀티바이트
> 문자를 못 맞추는 일이 있습니다. 직접 확인해 보세요.
>
> ```bash
> printf 'chore: 수정' | grep -E ': .+' || echo "매칭 실패"
> printf 'chore: 수정' | grep -E ': [^ ]' && echo "문자 클래스는 안전"
> ```
>
> 훅은 어느 환경에서 돌아갈지 모릅니다. 이런 방어가 필요합니다.

## 3. 실행 권한 확인

```bash
ls -l .git/hooks/pre-commit .git/hooks/commit-msg
```

```text
-rwxr-xr-x ... pre-commit      <- x 가 있어야 한다
-rwxr-xr-x ... commit-msg
```

```text
chmod +x 를 잊으면 훅이 조용히 무시된다. 오류도 나지 않는다.
훅이 안 먹을 때 가장 먼저 확인할 것이 이것이다.
```

## 4. 실제로 막히는지 확인

디버그 코드가 있는 상태로 커밋을 시도합니다.

```bash
git add app.js
git commit -m "feat: 사용자 목록 렌더링"
```

```text
2:+  console.log("DEBUG users", users);
❌ 디버그 코드가 포함되어 있습니다. 제거 후 커밋하세요.
```

커밋되지 않았습니다.

```bash
git log --oneline
```

메시지 형식도 시험합니다. 먼저 디버그 코드를 지우고,

```bash
sed -i '/console.log/d' app.js
git add app.js
git commit -m "업데이트"
```

```text
❌ 커밋 메시지 형식: <type>: <설명>
   허용 type: feat fix docs chore refactor test style
   예) feat: 사용자 목록 렌더링   /   feat(payment): 쿠폰 적용
   입력값: 업데이트
```

두 훅이 각각 다른 이유로 막았습니다.

## 5. 통과시키기

```bash
git commit -m "feat: 사용자 목록 렌더링"
```

```text
[main 2b3c4d5] feat: 사용자 목록 렌더링
 1 file changed, 3 insertions(+)
```

```bash
git log --oneline
cat app.js
```

```text
console.log 가 없고, 메시지 형식이 맞다.
```

범위 표기도 시험해 보세요.

```bash
printf 'function pay(){}\n' > payment.js
git add payment.js
git commit -m "feat(payment): 결제 함수 추가"      # 통과해야 한다
```

## 6. 훅은 커밋되지 않는다

```bash
git status
```

```text
nothing to commit, working tree clean      <- .git/hooks 는 목록에 없다
```

```text
.git 폴더는 히스토리에 포함되지 않는다. 즉 훅은 push 되지 않는다.
내가 만든 안전장치가 동료에게는 없다.
```

## 7. 팀과 공유하기

훅을 저장소 안에 두고 `core.hooksPath` 로 가리킵니다.

```bash
mkdir -p .githooks
cp .git/hooks/pre-commit .git/hooks/commit-msg .githooks/
chmod +x .githooks/*
git add .githooks
git commit -m "chore: 훅 공유 설정 추가"

git config core.hooksPath .githooks
git config --get core.hooksPath
```

```text
.githooks
```

이제 훅이 저장소에 들어있으므로 clone하면 파일이 함께 옵니다.

```text
단, core.hooksPath 설정은 각자 한 번 실행해야 한다. (설정은 커밋되지 않는다)
그래서 README 나 설치 스크립트에 아래를 적어둔다:
  git config core.hooksPath .githooks
```

동작 확인:

```bash
printf 'console.log("x")\n' >> app.js
git commit -am "feat: 테스트"
```

```text
❌ 디버그 코드가 포함되어 있습니다.      <- .githooks 의 훅이 동작한다
```

```bash
git restore app.js
```

```text
core.hooksPath 를 설정하면 .git/hooks 는 완전히 무시된다.
```

## 스스로 확인

```bash
ls -l .githooks/                       # 두 파일, 실행 권한 있음
git config --get core.hooksPath        # .githooks
git ls-files .githooks                 # 커밋되어 있다
git log --oneline                      # 훅 공유 커밋이 있다

# 거부 동작 재확인
printf 'print("DEBUG test")\n' > t.py && git add t.py && git commit -m "feat: x"
# -> 거부되어야 한다
git restore --staged t.py && rm t.py
```

## 훅은 강제 수단이 아니다

```bash
printf 'console.log("우회")\n' >> app.js
git commit -am "아무 메시지" --no-verify
git log --oneline -1
git reset --hard HEAD~1     # 실습 정리
```

```text
--no-verify 로 pre-commit, commit-msg 를 건너뛸 수 있다.
그래서 훅은 강제가 아니라 안전망이다. 실수를 막아주지만, 의지로 우회할 수 있다.

진짜 강제는 서버에서 한다 -> CI + 브랜치 보호 (hard/08)
로컬 훅 = 빠른 1차 방어, CI = 최종 방어. 둘 다 두는 것이 표준이다.
```

## 실무에서 쓰는 도구

직접 스크립트를 관리하는 대신 도구를 쓰는 경우가 많습니다.

```text
pre-commit (python)   .pre-commit-config.yaml 로 훅을 선언적으로 관리. 언어 무관.
husky + lint-staged   JS/TS 생태계 표준.
lefthook              빠르고 언어 무관.
gitleaks              비밀키 탐지 (pre-commit 과 CI 양쪽에 붙인다)
```

원리는 같습니다. 이 문서에서 만든 것이 그 도구들이 자동으로 해주는 일입니다.

## 자주 하는 실수

```text
chmod +x 를 잊는다 -> 조용히 무시된다. 가장 흔한 문제.
git diff 로 검사한다 -> 스테이징 안 된 변경까지 걸린다. --cached 를 쓴다.
셔뱅(#!/usr/bin/env bash)을 빼먹는다 -> 실행되지 않는다.
훅에서 오래 걸리는 작업(전체 테스트)을 돌린다 -> 커밋마다 수십 초. 변경 파일만 검사하게 만든다.
core.hooksPath 설정 후 .git/hooks 를 고치고 왜 안 되는지 찾는다 -> 무시된다.
훅으로 팀 규칙을 강제하려 한다 -> --no-verify 로 우회된다. CI 를 함께 쓴다.
```

## 방금 배운 개념

```text
.git/hooks/<이름> 에 실행 권한 있는 스크립트를 두면 자동 실행된다.
종료코드가 0이 아니면 그 동작이 취소된다.
pre-commit 은 git diff --cached 로 스테이징된 내용만 검사한다.
commit-msg 의 $1 은 메시지가 담긴 임시 파일 경로다.
훅은 커밋·push 되지 않는다. 공유는 .githooks + core.hooksPath.
--no-verify 로 우회 가능하므로 훅은 안전망이지 강제 수단이 아니다.
```

## 다음 단계와 연결

로컬에서 실수를 줄였습니다.
다음은 원격 브랜치를 다루는 가장 위험한 작업, 강제 push를 안전하게 하는 방법입니다.

→ [07. rebase --onto와 안전한 강제 push](07-force-push-safely.md)

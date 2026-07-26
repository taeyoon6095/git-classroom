# 03. 히스토리에서 비밀키 완전 제거

## 이번 단계에서 만들 결과

```text
과거 커밋에 남아있는 secrets.env 를 모든 히스토리에서 제거한다
검증 명령 세 개가 모두 "결과 없음" 이 되게 만든다
다른 파일의 히스토리와 최신 내용은 그대로 유지한다
```

## 먼저: 현실에서의 순서

```text
1. 키를 즉시 폐기·재발급한다        <- 1순위. 나머지는 그 다음이다
2. 히스토리를 정리한다
3. 강제 push + 팀 전원 재clone 안내
```

히스토리 정리는 1번을 대체하지 못합니다.
이미 노출된 키는 누군가 이미 복사했을 수 있으므로 **무효화가 최우선**입니다.
이 문서는 2번을 다룹니다.

## 왜 필요한가

easy/03에서 배운 것을 떠올려 보세요.

```text
git rm 은 "지금부터" 만 지운다. 과거 커밋의 파일은 그대로 남는다.
.gitignore 는 예방책일 뿐, 이미 커밋된 것에는 무력하다.
```

즉 clone한 사람 누구나 과거 커밋에서 키를 꺼내 볼 수 있습니다.
정말 지우려면 **모든 커밋을 다시 쓰고**, 원본 참조와 도달 불가 객체까지 정리해야 합니다.

## 상황 만들기

```bash
mkdir -p /home/git/lab/hard/03 && cd /home/git/lab/hard/03
git init -q -b main
printf '# 결제 게이트웨이\n\n내부 서비스입니다.\n' > README.md
git add -A && git commit -q -m "docs: README 추가"
printf 'def main(): print("start")\n' > app.py
git add -A && git commit -q -m "feat: 앱 진입점"
printf 'AWS_SECRET_KEY=AKIAPRACTICE0000EXAMPLE\nDB_PASSWORD=hunter2\n' > secrets.env
git add -A && git commit -q -m "chore: 환경설정 추가"
mkdir -p src
printf 'def pay(x): return x\n' > src/pay.py
git add -A && git commit -q -m "feat: 결제 모듈"
printf 'AWS_SECRET_KEY=AKIAPRACTICE1111EXAMPLE\nDB_PASSWORD=hunter2\nSLACK_TOKEN=xoxb-practice\n' > secrets.env
git add -A && git commit -q -m "chore: 키 교체"
printf 'def refund(x): return x\n' > src/refund.py
git add -A && git commit -q -m "feat: 환불 모듈"
git rm -q secrets.env
printf 'secrets.env\n*.env\n' > .gitignore
git add -A && git commit -q -m "chore: 비밀파일 추적 중단"
mkdir -p docs
printf '# 운영 문서\n' > docs/ops.md
git add -A && git commit -q -m "docs: 운영 문서 추가"
git log --oneline
```

```text
secrets.env 는 3번째 커밋에서 추가되고, 5번째에서 수정되고, 7번째에서 삭제되었다.
현재 폴더에는 없다. 그래서 "정리됐다" 고 착각하기 쉽다.
```

## 1. 남아있음을 증명하기

```bash
ls
```

```text
README.md  app.py  docs  src        <- 지금은 없다
```

그런데:

```bash
git log --all --oneline -- secrets.env
```

```text
5d6e7f8 chore: 비밀파일 추적 중단
3c4d5e6 chore: 키 교체
1a2b3c4 chore: 환경설정 추가
```

```bash
git log -p --all -- secrets.env | grep AKIA
```

```text
+AWS_SECRET_KEY=AKIAPRACTICE0000EXAMPLE
-AWS_SECRET_KEY=AKIAPRACTICE0000EXAMPLE
+AWS_SECRET_KEY=AKIAPRACTICE1111EXAMPLE
-AWS_SECRET_KEY=AKIAPRACTICE1111EXAMPLE
```

객체로도 존재합니다.

```bash
git rev-list --objects --all | grep secrets.env
```

```text
7a8b9c0d... secrets.env
1b2c3d4e... secrets.env
```

```bash
git cat-file -p $(git rev-list --objects --all | grep secrets.env | head -1 | cut -d' ' -f1)
```

```text
AWS_SECRET_KEY=AKIAPRACTICE0000EXAMPLE
DB_PASSWORD=hunter2
```

**누구나 꺼내 볼 수 있습니다.** 이것이 문제의 실체입니다.

## 2. 백업 (실습에서도 습관을 들이자)

```bash
cd /home/git/lab/hard
cp -r 03 03-backup
cd 03
```

실무에서 히스토리 rewrite 전에는 반드시 백업하거나, 최소한 원본 브랜치를 보존하세요.

## 3-A. 권장 방법: git filter-repo

설치되어 있는지 확인합니다.

```bash
command -v git-filter-repo || echo "미설치"
```

설치되어 있다면:

```bash
git filter-repo --path secrets.env --invert-paths --force
```

```text
--path       대상 경로
--invert-paths  "그것만 빼고 남긴다" (없으면 그것만 남긴다)
```

filter-repo는 원본 참조 정리와 gc까지 알아서 해줍니다. 3-B와 4는 건너뛰고 5로 갑니다.

설치는 이렇게 합니다(선택).

```bash
pip install git-filter-repo
# 또는 apt/dnf/brew 의 git-filter-repo 패키지
```

## 3-B. 내장 방법: git filter-branch

filter-repo가 없으면 내장 도구를 씁니다.

```bash
FILTER_BRANCH_SQUELCH_WARNING=1 git filter-branch --index-filter \
  'git rm --cached --ignore-unmatch secrets.env' --prune-empty -- --all
```

```text
Rewrite 1a2b3c4... (1/8) (0 seconds passed, remaining 0 predicted)
...
Ref 'refs/heads/main' was rewritten
```

옵션 뜻:

```text
--index-filter    각 커밋의 인덱스에서 명령을 실행한다 (체크아웃 없이 빠르다)
--ignore-unmatch  그 파일이 없는 커밋에서도 오류 없이 넘어간다
--prune-empty     내용이 비게 된 커밋은 버린다
-- --all          모든 브랜치와 태그를 대상으로
```

> `filter-branch` 는 느리고 함정이 많아 공식적으로 비권장입니다.
> 실무에서는 `git-filter-repo` 또는 BFG Repo-Cleaner를 쓰세요. 여기서는 "도구가 없어도 할 수 있다"를 익히는 것입니다.

## 4. 원본 참조와 잔여 객체 정리 (filter-branch 를 썼다면)

filter-branch는 안전을 위해 원본을 `refs/original/` 에 남겨둡니다. 그것도 지워야 객체가 정리됩니다.

```bash
ls .git/refs/original 2>/dev/null && echo "원본 참조가 남아있다"
git rev-list --objects --all | grep secrets.env    # 아직 나온다
```

```bash
rm -rf .git/refs/original
git reflog expire --expire=now --expire-unreachable=now --all
git gc --prune=now --aggressive
```

```text
refs/original 삭제   원본 참조를 끊는다
reflog expire        reflog 를 통한 도달 경로를 끊는다
gc --prune=now       도달 불가 객체를 즉시 삭제한다
```

**세 단계 중 하나라도 빠지면 객체가 남습니다.** 이것이 이 문서의 핵심입니다.

## 5. 스스로 확인 — 최종 검증

세 명령 모두 결과가 없어야 합니다.

```bash
git log --all --oneline -- secrets.env
```

```text
(출력 없음)
```

```bash
git rev-list --objects --all | grep secrets.env
```

```text
(출력 없음)
```

```bash
git grep AKIAPRACTICE $(git rev-list --all)
```

```text
(출력 없음)
```

한 줄로 확인:

```bash
{ git log --all --oneline -- secrets.env; git rev-list --objects --all | grep secrets.env; git grep AKIAPRACTICE $(git rev-list --all) 2>/dev/null; } | wc -l
```

```text
0        <- 완전히 제거됨
```

## 6. 다른 것은 그대로인지 확인

```bash
git log --oneline
ls src docs
cat app.py
```

```text
커밋 개수와 메시지는 유지된다 (secrets.env 만 담은 커밋이 있었다면 --prune-empty 로 사라질 수 있다).
다른 파일의 내용과 이력은 그대로다.
단, 모든 커밋의 해시가 바뀌었다.
```

백업과 비교해 보세요.

```bash
git log --format='%h %s' | head -3
git -C ../03-backup log --format='%h %s' | head -3
```

```text
메시지는 같고 해시는 다르다.
```

## 공유 저장소였다면

```bash
# 1. 팀에 먼저 공지한다 (이 단계가 가장 중요하다)
# 2. 강제 push
git push --force --all
git push --force --tags

# 3. 팀원은 재clone 하거나
git fetch --all && git reset --hard origin/main
```

```text
주의할 점
- 히스토리 rewrite 는 모든 커밋 해시를 바꾼다. 진행 중인 PR/브랜치가 전부 어긋난다.
- GitHub 의 PR/이슈 화면에 남은 diff, fork, 캐시에는 여전히 남을 수 있다.
  완전 제거가 필요하면 GitHub 지원팀에 문의해야 한다.
- 그래서 다시 강조: 노출된 키는 무효화가 1순위다.
```

## 재발 방지

```text
gitleaks / git-secrets            커밋·CI 단계에서 비밀 문자열을 탐지
GitHub Push Protection            push 시점에 토큰 패턴을 차단
pre-commit 훅 (hard/06)           로컬에서 1차 차단
.gitignore + .env.example         설정 파일은 예시만 커밋
비밀 관리 도구                     Vault, AWS Secrets Manager, GitHub Actions Secrets
```

## 자주 하는 실수

```text
gc 를 생략한다 -> 객체가 남아 git cat-file 로 여전히 읽힌다. 검증 명령으로 반드시 확인.
refs/original 을 지우지 않는다 -> 위와 같다.
백업 없이 실행한다 -> 잘못 지우면 되돌릴 수 없다.
.gitignore 만 추가하고 해결했다고 생각한다 -> 과거 커밋은 그대로다.
히스토리만 정리하고 키를 재발급하지 않는다 -> 가장 위험한 실수다.
```

## 방금 배운 개념

```text
git rm 은 과거를 지우지 않는다. 히스토리를 다시 써야 한다.
git filter-repo --path <파일> --invert-paths   권장 도구.
git filter-branch --index-filter ...           내장 도구 (비권장이지만 알아둘 것).
제거는 세 단계다: rewrite -> 원본 참조·reflog 만료 -> gc --prune=now.
검증은 log / rev-list --objects / git grep 세 가지로 한다.
rewrite 는 모든 해시를 바꾼다. 공유 저장소에서는 사람 문제가 먼저다.
```

## 다음 단계와 연결

여기까지는 히스토리를 다루는 기술이었습니다.
다음 두 문서는 **작업 환경**을 다루는 기술입니다. 먼저 브랜치 두 개를 동시에 여는 방법입니다.

→ [04. worktree로 브랜치 두 개 동시에 열기](04-worktree-parallel.md)

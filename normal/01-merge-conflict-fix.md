# 01. 병합 충돌 해결

## 이번 단계에서 만들 결과

```text
일부러 충돌을 만들고, 충돌 상태를 구조적으로 관찰한다
파일 두 개를 규칙대로 해결한다 (한쪽 채택 / 양쪽 폐기 / 양쪽 살리기)
병합 커밋을 완성한다 (부모가 2개인 커밋)
```

## 왜 필요한가

충돌은 실력 부족 때문에 나는 것이 아닙니다. 두 사람이 같은 곳을 고치면 **반드시** 납니다.
문제는 대부분의 사람이 충돌 화면에서 당황해서 다음 중 하나를 한다는 것입니다.

```text
아무 쪽이나 골라서 지운다 -> 동료의 작업이 조용히 사라진다
폴더를 지우고 다시 clone 한다 -> 내 작업이 사라진다
```

정확히 이해하면 간단합니다.

```text
충돌은 "같은 파일의 같은 부분" 을 서로 다르게 고쳤을 때만 난다.
다른 부분이면 Git이 알아서 합친다.
해결이란 둘 중 고르기가 아니라, 최종적으로 옳은 코드를 직접 쓰는 것이다.
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/normal/01 && cd /home/git/lab/normal/01
git init -q -b main
printf 'def greet(name):\n    return "Hello, " + name\n\nVERSION = "1.0.0"\n' > app.py
printf 'timeout: 10\nhost: localhost\n' > config.yml
git add -A && git commit -q -m "chore: 초기 버전"

git switch -qc feature/i18n
printf 'def greet(name):\n    return f"안녕하세요, {name}님"\n\nVERSION = "1.0.1"\n' > app.py
printf 'timeout: 20\nretry: 3\nhost: localhost\n' > config.yml
git add -A && git commit -q -m "feat: 한국어 인사말과 재시도 옵션"

git switch -q main
printf 'def greet(name):\n    return "Hi, " + name + "!"\n\nVERSION = "1.1.0"\n' > app.py
printf 'timeout: 30\nhost: localhost\n' > config.yml
git add -A && git commit -q -m "feat: 인사말 손질과 타임아웃 상향"

git log --oneline --graph --all --decorate
```

```text
* 3c4d5e6 (HEAD -> main) feat: 인사말 손질과 타임아웃 상향
| * 2b3c4d5 (feature/i18n) feat: 한국어 인사말과 재시도 옵션
|/
* 1a2b3c4 chore: 초기 버전
```

양쪽이 같은 파일의 같은 줄을 고쳤습니다. 병합하면 반드시 충돌합니다.

## 1. 병합해서 충돌 만들기

```bash
git merge feature/i18n
```

```text
Auto-merging app.py
CONFLICT (content): Merge conflict in app.py
Auto-merging config.yml
CONFLICT (content): Merge conflict in config.yml
Automatic merge failed; fix conflicts and then commit the result.
```

당황하지 말고 상태를 먼저 봅니다.

```bash
git status
```

```text
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
        both modified:   app.py
        both modified:   config.yml
```

Git이 다음에 할 일을 그대로 알려줍니다. `git status` 를 읽는 습관이 여기서 값을 합니다.

## 2. 충돌의 구조 보기

파일을 엽니다.

```bash
cat app.py
```

```text
def greet(name):
<<<<<<< HEAD
    return "Hi, " + name + "!"
=======
    return f"안녕하세요, {name}님"
>>>>>>> feature/i18n

<<<<<<< HEAD
VERSION = "1.1.0"
=======
VERSION = "1.0.1"
>>>>>>> feature/i18n
```

마커 읽는 법:

```text
<<<<<<< HEAD          여기부터 현재 브랜치(main)의 내용
=======               구분선
>>>>>>> feature/i18n  여기까지 병합 대상의 내용
```

더 정확한 구조는 이렇게 볼 수 있습니다.

```bash
git ls-files -u
```

```text
100644 <해시> 1  app.py     <- stage 1 = 공통 조상 (원래 모습)
100644 <해시> 2  app.py     <- stage 2 = HEAD (내 쪽)
100644 <해시> 3  app.py     <- stage 3 = 병합 대상 (상대 쪽)
```

세 버전이 다 남아 있습니다. 원래 모습을 보고 싶으면 꺼내 볼 수 있습니다.

```bash
git show :1:app.py     # 공통 조상
git show :2:app.py     # 내 쪽
git show :3:app.py     # 상대 쪽
```

## 3. 겁내지 말고 한 번 취소해 보기

```bash
git merge --abort
git status
git log --oneline --graph --all
```

```text
충돌 전 상태로 완전히 돌아왔다. 아무것도 잃지 않았다.
```

이걸 알고 나면 충돌이 무섭지 않습니다. 다시 병합합니다.

```bash
git merge feature/i18n
```

## 4. 규칙대로 해결하기

이번 해결 규칙:

```text
app.py 인사말   -> feature 쪽(한국어) 채택
app.py VERSION -> 양쪽 다 버리고 "2.0.0"
config.yml     -> timeout: 30 (main) 과 retry: 3 (feature) 둘 다 살리기
```

`app.py` 를 편집기로 열어 최종 형태로 만듭니다. **마커 세 줄은 반드시 지웁니다.**

```bash
cat > app.py <<'EOF'
def greet(name):
    return f"안녕하세요, {name}님"

VERSION = "2.0.0"
EOF
```

`config.yml` 도 최종 형태로:

```bash
cat > config.yml <<'EOF'
timeout: 30
retry: 3
host: localhost
EOF
```

> 실무에서는 편집기(VS Code 등)의 충돌 해결 UI를 씁니다.
> `Accept Current / Accept Incoming / Accept Both` 버튼이 각각 HEAD 쪽 / 상대 쪽 / 양쪽입니다.
> 다만 **세 번째 선택지(직접 쓰기)** 가 정답인 경우가 이 예처럼 흔합니다.

## 5. 해결했다고 알리고 커밋

```bash
git add app.py config.yml
git status
```

```text
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)
```

`git add` 가 곧 **"이 충돌 해결했음"** 이라는 표시입니다.

```bash
git commit --no-edit
```

```text
[main 4d5e6f7] Merge branch 'feature/i18n'
```

(`--no-edit` 없이 실행하면 기본 메시지가 담긴 편집기가 열립니다. 그대로 저장하면 됩니다)

## 스스로 확인

마커가 남아있지 않은지 (가장 중요):

```bash
git grep -nE '^(<<<<<<<|=======|>>>>>>>)' || echo "마커 없음 OK"
```

병합 커밋인지 (부모가 2개):

```bash
git log -1 --format=%P
```

```text
3c4d5e6 2b3c4d5     <- 해시 두 개 = 부모 2개
```

히스토리 모양:

```bash
git log --oneline --graph --all --decorate
```

```text
*   4d5e6f7 (HEAD -> main) Merge branch 'feature/i18n'
|\
| * 2b3c4d5 (feature/i18n) feat: 한국어 인사말과 재시도 옵션
* | 3c4d5e6 feat: 인사말 손질과 타임아웃 상향
|/
* 1a2b3c4 chore: 초기 버전
```

내용:

```bash
cat app.py config.yml
```

## 알아두면 편한 것

한쪽을 통째로 택하기:

```bash
git checkout --ours <파일>      # 현재 브랜치(HEAD) 쪽
git checkout --theirs <파일>    # 병합 대상 쪽
git add <파일>
```

같은 충돌을 반복해서 해결하고 있다면:

```bash
git config --global rerere.enabled true
```

```text
rerere = reuse recorded resolution.
같은 충돌이 다시 나면 이전 해결을 자동 적용해 준다. 긴 브랜치를 여러 번 rebase할 때 유용하다.
```

## 자주 하는 실수

```text
마커를 지우지 않고 커밋한다 -> 코드에 <<<<<<< 가 들어간다. 커밋 전 git diff --staged 로 확인.
충돌 파일을 add 하지 않고 commit 한다 -> "unmerged files" 로 거부된다.
한쪽을 통째로 지워 동료 변경을 잃는다 -> 양쪽 의도를 다 살려야 하는 경우가 많다.
충돌이 무서워 폴더를 지우고 다시 clone 한다 -> git merge --abort 로 충분하다.
```

## 방금 배운 개념

```text
충돌은 같은 파일의 같은 부분을 다르게 고쳤을 때만 난다.
<<<<<<< HEAD / ======= / >>>>>>> 는 각각 내 쪽 / 구분선 / 상대 쪽.
git ls-files -u   stage 1(공통조상) 2(HEAD) 3(상대) 세 버전을 보여준다.
git add <파일>    = 이 충돌 해결했음 표시.
git merge --abort 병합 전으로 완전히 되돌린다.
병합 커밋은 부모가 2개다 (git log -1 --format=%P).
```

## 다음 단계와 연결

병합은 "합친 흔적"을 남깁니다.
다음은 흔적을 남기지 않고 일직선으로 정리하는 방법, rebase입니다. 대신 대가가 있습니다.

→ [02. rebase로 히스토리 정리](02-rebase-linear.md)

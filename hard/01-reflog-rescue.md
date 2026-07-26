# 01. reflog로 잃어버린 작업 복구

## 이번 단계에서 만들 결과

```text
reset --hard 로 날린 커밋 2개를 main 에 되살린다
branch -D 로 지운 experiment 브랜치를 같은 이름으로 되살린다
"Git에서 커밋은 잘 지워지지 않는다" 를 직접 확인한다
```

## 왜 필요한가

이 문서를 hard의 첫 번째로 둔 이유가 있습니다.
복구할 수 있다는 것을 알면, 나머지 위험한 명령들을 연습할 용기가 생기기 때문입니다.

```text
git reset --hard, git branch -D, 잘못된 rebase로 커밋이 사라진 것처럼 보여도
사라진 것은 이름표이고, 커밋 객체는 .git/objects 에 그대로 남아 있다.
```

`git reflog` 는 **HEAD와 브랜치가 언제 어디를 가리켰는지의 이동 기록**입니다.
이름을 잃은 커밋으로 가는 지도 역할을 합니다.

```bash
cat .git/logs/HEAD      # reflog 는 그냥 이 파일이다
```

## 상황 만들기

사고가 난 직후 상태를 만듭니다. 무엇을 했는지는 아래 주석을 읽어 두세요.

```bash
mkdir -p /home/git/lab/hard/01 && cd /home/git/lab/hard/01
git init -q -b main
printf 'print("service")\n' > app.py
git add -A && git commit -q -m "chore: 초기 커밋"
printf 'def core(): return 1\n' > core.py
git add -A && git commit -q -m "feat: 코어 로직"

# 실험 브랜치에서 커밋 2개
git switch -qc experiment
printf 'def try_new_algo(): return "v1"\n' > exp1.py
git add -A && git commit -q -m "exp: 새 알고리즘 시도 1"
printf 'def try_new_algo2(): return "v2"\n' > exp2.py
git add -A && git commit -q -m "exp: 새 알고리즘 시도 2"

# main 에서 커밋 2개
git switch -q main
printf 'def feature_a(): return "a"\n' > feature_a.py
git add -A && git commit -q -m "feat: 기능 A"
printf 'def feature_b(): return "b"\n' > feature_b.py
git add -A && git commit -q -m "feat: 기능 B"

# 사고 1: 실험 브랜치를 강제 삭제
git branch -qD experiment
# 사고 2: main 을 2커밋 되감기
git reset -q --hard HEAD~2

git log --oneline --all
ls
```

```text
2b3c4d5 feat: 코어 로직
1a2b3c4 chore: 초기 커밋

app.py  core.py          <- feature_a.py, feature_b.py, exp1.py, exp2.py 가 모두 사라졌다
```

커밋 4개와 브랜치 하나가 없어졌습니다. **여기서 당황하지 않는 것이 첫 번째 기술입니다.**

## 1. 아무것도 하지 말고 먼저 읽기

```bash
git reflog
```

```text
2b3c4d5 HEAD@{0}: reset: moving to HEAD~2
9a8b7c6 HEAD@{1}: commit: feat: 기능 B            <- main 복구 지점
8f7e6d5 HEAD@{2}: commit: feat: 기능 A
2b3c4d5 HEAD@{3}: checkout: moving from experiment to main
7e6d5c4 HEAD@{4}: commit: exp: 새 알고리즘 시도 2   <- experiment 복구 지점
6d5c4b3 HEAD@{5}: commit: exp: 새 알고리즘 시도 1
2b3c4d5 HEAD@{6}: checkout: moving from main to experiment
2b3c4d5 HEAD@{7}: commit: feat: 코어 로직
1a2b3c4 HEAD@{8}: commit (initial): chore: 초기 커밋
```

**사고 이전의 모든 것이 기록에 남아 있습니다.**

읽는 법:

```text
HEAD@{0}   가장 최근 상태
reset:     reset 명령으로 이동했다
commit:    커밋을 만들었다
checkout:  브랜치를 이동했다
```

내용을 확인해 봅니다.

```bash
git show 9a8b7c6 --stat
git show 7e6d5c4 --stat
```

```text
해시는 각자 다르니 자기 화면의 값을 쓰세요.
```

## 2. main 복구

```bash
git reset --hard 9a8b7c6
```

또는 reflog 위치 표기를 쓸 수 있습니다.

```bash
git reset --hard HEAD@{1}
```

```bash
git log --oneline
ls
```

```text
9a8b7c6 feat: 기능 B
8f7e6d5 feat: 기능 A
2b3c4d5 feat: 코어 로직
1a2b3c4 chore: 초기 커밋

app.py  core.py  feature_a.py  feature_b.py      <- 되살아났다
```

## 3. 브랜치 복구

브랜치는 이름표일 뿐이므로, **이름만 다시 붙이면** 됩니다.

```bash
git branch experiment 7e6d5c4
git log --oneline --graph --all --decorate
```

```text
* 9a8b7c6 (HEAD -> main) feat: 기능 B
* 8f7e6d5 feat: 기능 A
| * 7e6d5c4 (experiment) exp: 새 알고리즘 시도 2
| * 6d5c4b3 exp: 새 알고리즘 시도 1
|/
* 2b3c4d5 feat: 코어 로직
* 1a2b3c4 chore: 초기 커밋
```

브랜치가 원래 모양으로 돌아왔습니다.

```bash
git switch experiment
ls
git switch main
```

```text
exp1.py, exp2.py 가 그 브랜치에 있다.
```

## 두 가지 복구 방법의 차이

```text
git reset --hard <해시>    현재 브랜치를 그 지점으로 되감는다. 작업 폴더도 바뀐다.
git branch <이름> <해시>   현재 작업을 건드리지 않고 이름만 붙인다. 더 안전하다.
```

확신이 없을 때는 **먼저 `git branch` 로 이름을 붙여 두고** 내용을 확인한 뒤 옮기세요.

```bash
git branch rescue/확인용 <의심스러운해시>
git log rescue/확인용 --oneline
```

## 스스로 확인

```bash
git rev-list --count main            # 4
git rev-list --count experiment      # 4
git merge-base main experiment       # 공통 조상 = "feat: 코어 로직" 해시
git log --oneline main | head -2     # 기능 B, 기능 A
git show experiment:exp2.py          # 파일 내용이 살아있다
ls                                   # feature_a.py, feature_b.py
```

## reflog 위치 표기법

```bash
git show HEAD@{2}                # HEAD 기준 2단계 전
git reflog show main             # main 브랜치의 이동 기록만
git reset --hard main@{1}        # main 이 한 단계 전에 가리켰던 곳
git show 'main@{yesterday}'      # 어제의 main (기록이 남아있는 경우)
git diff HEAD@{5} HEAD           # 5단계 전과 지금의 차이
```

## reflog 에도 없다면

reflog는 로컬 기록입니다. clone 직후거나 다른 사람이 만든 커밋이면 없을 수 있습니다.

```bash
git fsck --lost-found
```

```text
dangling commit 4a5b6c7...        <- 이름표가 없는 커밋들
```

```bash
git show 4a5b6c7                  # 내용 확인
git branch 되살린것 4a5b6c7         # 이름 붙이기
ls .git/lost-found/commit/        # fsck 가 모아둔 위치
```

## 언제 진짜로 사라지는가

```text
reflog 보존 기간 (기본값)
  도달 가능한 항목   90일   (gc.reflogExpire)
  도달 불가 항목     30일   (gc.reflogExpireUnreachable)

진짜 삭제 시점: git gc 가 만료된 도달 불가 객체를 정리할 때
```

```bash
git count-objects -v      # 저장소가 들고 있는 객체 수
```

> **복구하기 전에 `git gc --prune=now` 를 절대 실행하지 마세요.** 정말 사라집니다.

## 자주 하는 실수

```text
당황해서 여러 명령을 마구 실행한다 -> reflog 가 길어져 찾기 어려워진다. 먼저 읽어라.
복구 전에 gc 를 돌린다 -> 진짜로 사라진다.
reset --hard 로 복구하다가 커밋 안 한 작업을 또 날린다 -> git stash 로 먼저 치워둔다.
reflog 를 원격에서도 볼 수 있다고 생각한다 -> reflog 는 로컬 기록이다. push 되지 않는다.
```

## 방금 배운 개념

```text
git reflog              HEAD 이동 기록. 사고 복구의 출발점. (.git/logs/HEAD)
git reflog show <브랜치> 브랜치별 이동 기록.
git reset --hard <해시>  브랜치를 그 지점으로 되감는다.
git branch <이름> <해시>  이름만 붙인다. 더 안전한 복구 방법.
git fsck --lost-found   reflog 에도 없는 고아 커밋을 찾는다.
HEAD@{n}, main@{1} 같은 위치 표기를 쓸 수 있다.
```

## 다음 단계와 연결

이제 잃어버린 것을 되찾을 수 있습니다.
다음은 "언제 깨졌는지 모르는 버그"의 원인 커밋을 기계적으로 찾아내는 방법입니다.

→ [02. bisect로 버그 커밋 찾기](02-bisect-hunt.md)

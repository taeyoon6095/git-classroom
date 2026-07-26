# 04. 커밋 되돌리기 3종

## 이번 단계에서 만들 결과

```text
필요 없는 커밋을 히스토리에서 완전히 없앤다        (reset --hard)
방금 커밋의 메시지와 내용을 고친다                 (commit --amend)
이미 공유된 커밋을 취소하는 새 커밋을 만든다        (revert)
```

## 왜 필요한가

"되돌리기"에는 성격이 다른 세 가지가 있고, **상황에 따라 답이 정해져 있습니다.**

```text
git reset --hard <커밋>   브랜치를 그 커밋으로 되감고 이후 작업을 버린다
                          -> 아직 push 안 한 로컬 커밋을 없앨 때

git commit --amend        마지막 커밋을 새 커밋으로 교체한다
                          -> 방금 커밋의 메시지/내용 실수

git revert <커밋>         그 커밋을 취소하는 새 커밋을 추가한다
                          -> 이미 공유(push)된 커밋을 되돌릴 때
```

앞의 둘은 **히스토리를 바꿉니다**(해시가 바뀜). 이미 push한 커밋에 쓰면 동료의 히스토리와 어긋납니다.
`revert` 는 기록을 남기므로 언제나 안전합니다.

## 상황 만들기

```bash
mkdir -p /home/git/lab/easy/04 && cd /home/git/lab/easy/04
git init -q -b main
printf '# 알림 서비스\n\n사용법은 추후 작성.\n' > README.md
printf 'print("start")\n' > app.py
git add -A && git commit -q -m "chore: 초기 커밋"

printf 'def login(user): return True\n' > login.py
git add -A && git commit -q -m "feat: 로그인 기능 추가"

printf 'def report(): return {"users": 0}\n' > stats.py
git add -A && git commit -q -m "feat: 통계 기능 추가"

printf '# 알림 서비스\n\n## 사용법\n1. python app.py 실행\n2. 브라우저에서 localhost:8080 접속\n' > README.md
printf 'temp dump 0x1f2e\n' > debug.tmp
git add -A && git commit -q -m "docs: readme 갱시"

printf '나중에 이어서 하기\n' > wip.txt
git add -A && git commit -q -m "임시 저장"
git log --oneline
```

```text
e5f6a7b 임시 저장            <- 필요 없는 커밋
c3d4e5f docs: readme 갱시    <- 메시지 오타 + debug.tmp 가 실수로 포함됨
a1b2c3d feat: 통계 기능 추가  <- 장애를 일으켜서 되돌려야 함 (이미 공유된 커밋이라고 가정)
9f8e7d6 feat: 로그인 기능 추가
7a6b5c4 chore: 초기 커밋
```

## 1. 필요 없는 커밋 없애기 (reset --hard)

```bash
git reset --hard HEAD~1
git log --oneline
ls
```

```text
c3d4e5f docs: readme 갱시     <- 맨 위 커밋이 사라졌다
...
wip.txt 도 사라졌다
```

`HEAD~1` = 현재 커밋의 한 세대 위(부모).

> **사라진 것처럼 보이지만 아닙니다.** 사라진 것은 이름표이고 커밋은 아직 남아 있습니다.

```bash
git reflog
```

```text
c3d4e5f HEAD@{0}: reset: moving to HEAD~1
e5f6a7b HEAD@{1}: commit: 임시 저장       <- 여기 그대로 있다
```

이 기록으로 복구하는 것이 hard/01의 내용입니다. 지금은 "남아있다"는 사실만 확인하고 넘어갑니다.

### reset 세 가지 형태

```text
git reset --soft  HEAD~1   커밋만 취소. 변경은 스테이지에 남는다.
git reset         HEAD~1   커밋만 취소. 변경은 작업 폴더에 남는다. (= --mixed, 기본값)
git reset --hard  HEAD~1   커밋과 변경 전부 폐기. 커밋 안 한 작업도 날아간다.
```

커밋만 잘못 나눴다면 `--soft` 가 정답입니다. `--hard` 는 마지막 수단으로 쓰세요.

## 2. 마지막 커밋 교체하기 (commit --amend)

지금 맨 위 커밋에 문제가 두 개 있습니다. 메시지 오타(`갱시`)와 실수로 들어간 `debug.tmp`.

```bash
git show --stat HEAD
```

```text
docs: readme 갱시
 README.md  | 4 +++-
 debug.tmp  | 1 +      <- 들어가면 안 되는 파일
```

교체합니다.

```bash
git rm debug.tmp
git commit --amend -m "docs: readme 갱신"
git show --stat HEAD
```

```text
docs: readme 갱신
 README.md | 4 +++-      <- debug.tmp 가 빠졌다
```

커밋 개수는 늘어나지 않았습니다.

```bash
git log --oneline
```

`--amend` 는 수정이 아니라 **교체**입니다. 해시를 비교해 보세요.

```bash
git log -1 --format=%H
```

```text
amend 전과 다른 해시가 나온다. 새 커밋으로 갈아치운 것이다.
그래서 이미 push한 커밋에 amend 하면 push가 거부된다.
```

메시지만 그대로 두고 내용만 추가하려면:

```text
git commit --amend --no-edit
```

## 3. 공유된 커밋 취소하기 (revert)

`feat: 통계 기능 추가` 는 이미 팀에 공유된 커밋이라고 가정합니다. 해시를 바꿀 수 없습니다.

```bash
git log --oneline
git revert --no-edit <통계기능커밋해시>
```

```text
[main 1a2b3c4] Revert "feat: 통계 기능 추가"
 1 file changed, 1 deletion(-)
```

`--no-edit` 는 기본 메시지를 그대로 쓰는 옵션입니다(빼면 편집기가 열립니다).

```bash
git log --oneline
ls
```

```text
1a2b3c4 Revert "feat: 통계 기능 추가"   <- 취소 커밋이 추가됨
c3d4e5f docs: readme 갱신
a1b2c3d feat: 통계 기능 추가            <- 원본도 그대로 남아있다
9f8e7d6 feat: 로그인 기능 추가
7a6b5c4 chore: 초기 커밋

stats.py 는 현재 폴더에 없다
```

**원본과 취소 커밋이 둘 다 보이는 것**이 revert의 특징입니다. "무엇을 왜 되돌렸는지"가 기록에 남습니다.

## 스스로 확인

```bash
git log --oneline | wc -l      # 5
git status                     # clean
ls                             # login.py, app.py, README.md (stats.py, wip.txt, debug.tmp 없음)
git log --oneline -1           # Revert "feat: 통계 기능 추가"
```

## 자주 하는 실수

```text
reset --hard 로 커밋 안 한 작업까지 날린다 -> 커밋만 취소하려면 --soft 를 쓴다.
이미 push한 커밋을 amend 하고 --force 로 밀어버린다 -> 동료 히스토리가 깨진다.
revert 로 편집기가 열려 멈춘다 -> git revert --no-edit 를 쓴다.
병합 커밋을 revert 할 때 -m 옵션이 필요하다 -> git revert -m 1 <머지커밋>
```

## 방금 배운 개념

```text
git reset --soft/--mixed/--hard   되감는 범위가 다르다.
git commit --amend                마지막 커밋을 새 커밋으로 교체한다 (해시가 바뀐다).
git revert                        취소하는 새 커밋을 추가한다 (히스토리가 남는다).
공유 전에는 reset/amend, 공유 후에는 revert.
reset --hard 로 날린 커밋도 reflog 에 남아있다.
```

## 다음 단계와 연결

지금까지는 커밋 한 줄기만 다뤘습니다.
다음은 여러 작업을 나란히 진행하는 방법, 즉 브랜치입니다.

→ [05. 브랜치와 빨리감기 병합](05-branch-and-merge.md)

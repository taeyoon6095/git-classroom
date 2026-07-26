# 01. 첫 저장소와 첫 커밋

## 이번 단계에서 만들 결과

```text
커밋 2개가 쌓인 저장소
1번째 커밋: hello.txt 만 들어있다
2번째 커밋: notes.md 가 들어있다
```

## 왜 필요한가

Git은 파일을 저장할 때 두 단계를 거칩니다.

```text
작업 폴더 --- git add ---> 스테이지 --- git commit ---> 저장소
```

`git add` 는 저장이 아니라 **"이 변경을 다음 커밋에 넣겠다"는 예약**입니다.
`git commit` 은 예약된 것만 도장을 찍습니다.

왜 이렇게 번거롭게 나눠져 있는지가 이 단계의 핵심입니다.
파일 5개를 고쳤어도 **관련된 2개만 골라** 하나의 의미 있는 커밋으로 만들 수 있기 때문입니다.

## 상황 만들기

```bash
mkdir -p /home/git/lab/easy/01 && cd /home/git/lab/easy/01
printf '안녕하세요, Git!\n이 파일이 첫 커밋의 주인공입니다.\n' > hello.txt
printf '# 학습 메모\n\n- Git은 스냅샷 기반 버전관리 도구다.\n' > notes.md
ls
```

파일 두 개가 있지만 아직 Git 저장소가 아닙니다. 확인해 보세요.

```bash
git status
```

```text
fatal: not a git repository (or any of the parent directories): .git
```

## 1. 저장소로 만들기

```bash
git init -b main
```

```text
Initialized empty Git repository in /home/git/lab/easy/01/.git/
```

`-b main` 은 기본 브랜치 이름을 `main` 으로 정하는 옵션입니다.
숨은 폴더 하나가 생긴 것이 전부입니다. 이 안에 모든 히스토리가 들어갑니다.

```bash
ls -a
ls .git
```

## 2. 상태 확인하기

```bash
git status
```

```text
On branch main
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        hello.txt
        notes.md
```

`Untracked` = Git이 아직 관심을 두지 않는 파일입니다.

## 3. 파일 하나만 예약하기

```bash
git add hello.txt
git status
```

```text
Changes to be committed:
        new file:   hello.txt

Untracked files:
        notes.md
```

`hello.txt` 만 `Changes to be committed`(= 스테이지) 로 올라갔습니다.
`notes.md` 는 그대로 남아 있습니다. **파일 단위로 고를 수 있다**는 것이 여기서 보입니다.

## 4. 첫 커밋

```bash
git commit -m "feat: 첫 인사 추가"
```

```text
[main (root-commit) a1b2c3d] feat: 첫 인사 추가
 1 file changed, 2 insertions(+)
```

`1 file changed` 를 확인하세요. 예약된 것만 들어갔습니다.

## 5. 두 번째 커밋

```bash
git add notes.md
git commit -m "docs: 학습 메모 추가"
```

## 스스로 확인

```bash
git log --oneline
```

```text
7f8e9d0 docs: 학습 메모 추가
a1b2c3d feat: 첫 인사 추가
```

위가 최신입니다. 커밋이 2개인지 확인하세요.

```bash
git status
```

```text
nothing to commit, working tree clean
```

첫 커밋에 `hello.txt` 만 들어갔는지 확인:

```bash
git show --name-only --format= $(git rev-list --max-parents=0 HEAD)
```

```text
hello.txt
```

## 커밋 안을 열어보기

커밋이 실제로 무엇을 담고 있는지 한 번 보세요. 나중에 이해가 빨라집니다.

```bash
git cat-file -p HEAD
```

```text
tree 9a3b...          <- 이 커밋 시점의 폴더 구조
parent a1b2c3d...     <- 이전 커밋 (첫 커밋에는 없다)
author 이름 <mail> ...
committer 이름 <mail> ...

docs: 학습 메모 추가
```

커밋은 **부모 커밋의 해시를 품고** 있습니다.
그래서 과거 커밋을 하나 고치면 그 뒤 모든 커밋의 해시가 바뀝니다. 뒤에서 배울 rebase가 위험한 이유가 여기서 나옵니다.

## 자주 하는 실수

```text
git commit 만 실행 -> "nothing added to commit". add 를 먼저 해야 한다.
브랜치가 master 로 만들어짐 -> git init -b main 을 쓰거나 init.defaultBranch 설정.
Please tell me who you are 오류 -> git config --global user.email 설정이 없다.
git add . 을 습관적으로 씀 -> 관계없는 파일까지 섞인다. 파일을 지정하는 습관을 들이자.
```

## 방금 배운 개념

```text
git init      폴더를 저장소로 만든다. .git 폴더 하나가 생긴다.
git status    지금 무엇이 어느 단계에 있는지 알려준다. 막히면 항상 이것부터.
git add       다음 커밋에 넣을 것을 예약한다 (파일 단위로 고를 수 있다).
git commit    예약된 것만 하나의 기록으로 남긴다.
git log       쌓인 커밋을 본다. 위가 최신.
커밋은 부모 해시를 품는다. 그래서 과거를 바꾸면 이후 해시가 전부 바뀐다.
```

## 다음 단계와 연결

지금은 새 파일만 다뤘습니다. 실제로는 **이미 커밋된 파일을 고치는** 일이 훨씬 많습니다.
그때 "고친 것을 되돌리기"와 "예약을 취소하기"가 서로 다른 명령이라는 것을 배웁니다.

→ [02. 스테이지 다루기와 되돌리기](02-stage-and-restore.md)

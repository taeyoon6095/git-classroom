# 04. worktree로 브랜치 두 개 동시에 열기

## 이번 단계에서 만들 결과

```text
커밋하지 않은 작업을 그대로 둔 채, 두 번째 작업 폴더에서 hotfix 브랜치를 처리한다
두 폴더가 같은 저장소(.git)를 공유하는 것을 확인한다
같은 브랜치를 두 곳에서 체크아웃할 수 없는 이유를 에러 메시지로 확인한다
```

## 왜 필요한가

normal/04에서는 stash로 해결했습니다. 하지만 이런 상황에서는 stash가 번거롭습니다.

```text
빌드/테스트를 10분간 돌리는 중인데, 그 사이 급한 리뷰 요청이 왔다
운영 버전과 개발 버전 코드를 나란히 놓고 비교해야 한다
브랜치를 하루에 열 번 왕복해야 한다
```

```text
git worktree = 같은 저장소(.git)를 공유하는 두 번째 작업 폴더
```

clone과 비교하면 장점이 명확합니다.

```text
clone     객체를 전부 복사한다. 느리고 디스크를 두 배 쓴다. 커밋을 주고받으려면 push/fetch 가 필요하다.
worktree  객체를 공유한다. 즉시 만들어지고 디스크도 적게 쓴다. 커밋·브랜치가 즉시 서로 보인다.
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/hard/04 && cd /home/git/lab/hard/04
mkdir -p app && cd app
git init -q -b main
printf '# 사내 포털\n\n공지사항을 제공합니다.\n' > README.md
printf 'def main(): print("portal")\n' > app.py
git add -A && git commit -q -m "chore: 초기 커밋"
printf 'def notices(): return []\n' > notice.py
git add -A && git commit -q -m "feat: 공지 목록"

# 커밋하지 않은 작업 중 변경
printf 'def main():\n    # TODO: 검색 기능 작업 중\n    print("portal")\n' > app.py
git status -s
```

```text
 M app.py        <- 진행 중인 작업. 커밋도 stash도 하지 않고 유지해야 한다
```

이 상태에서 `hotfix/urgent` 를 처리해야 합니다.

## 1. 두 번째 작업 폴더 만들기

```bash
git worktree add -b hotfix/urgent ../wt-hotfix
```

```text
Preparing worktree (new branch 'hotfix/urgent')
HEAD is now at 2b3c4d5 feat: 공지 목록
```

```bash
git worktree list
```

```text
/home/git/lab/hard/04/app         2b3c4d5 [main]
/home/git/lab/hard/04/wt-hotfix   2b3c4d5 [hotfix/urgent]
```

내 작업은 그대로 있는지 확인합니다.

```bash
git status -s
```

```text
 M app.py        <- 건드려지지 않았다
```

```text
git worktree add <경로>              기존 브랜치를 그 폴더에 체크아웃
git worktree add -b <브랜치> <경로>   새 브랜치를 만들면서 체크아웃
git worktree add --detach <경로> <커밋>   특정 커밋만 보기
```

## 2. .git 의 정체 확인 (중요한 관찰)

```bash
cd ../wt-hotfix
ls -a
file .git
cat .git
```

```text
gitdir: /home/git/lab/hard/04/app/.git/worktrees/wt-hotfix
```

**두 번째 폴더에는 `.git` 폴더가 아니라 `.git` 파일이 있습니다.**
그 안에는 실제 저장소 위치를 가리키는 한 줄이 있을 뿐입니다. 객체는 원본 `.git` 을 그대로 씁니다.

```bash
ls /home/git/lab/hard/04/app/.git/worktrees/
```

## 3. hotfix 작업

```bash
git status
printf '\n긴급 공지: 오늘 23시 점검\n' >> README.md
git commit -am "fix: 긴급 공지 추가"
git log --oneline
```

```text
[hotfix/urgent 3c4d5e6] fix: 긴급 공지 추가
```

## 4. 실험: 같은 브랜치를 두 곳에서 열어보기

```bash
git switch main
```

```text
fatal: 'main' is already used by worktree at '/home/git/lab/hard/04/app'
```

**거부됩니다.** 이유를 이해하는 것이 이 문서의 핵심입니다.

```text
브랜치 하나에는 인덱스(스테이지)와 작업 트리 상태가 하나씩 있어야 한다.
두 폴더가 같은 브랜치를 체크아웃하면 서로의 스테이지를 덮어써 상태가 깨진다.
그래서 Git이 막는다. 안전장치다.
```

정말 같은 커밋을 봐야 한다면 detach로 엽니다.

```bash
git switch --detach main
git switch hotfix/urgent      # 원래대로 복귀
```

## 5. 원본 폴더에서 즉시 보인다

```bash
cd ../app
git log hotfix/urgent --oneline
```

```text
3c4d5e6 fix: 긴급 공지 추가       <- push/fetch 없이 바로 보인다
2b3c4d5 feat: 공지 목록
1a2b3c4 chore: 초기 커밋
```

```bash
git branch -a
git worktree list
```

같은 저장소이므로 커밋과 브랜치가 공유됩니다. clone과의 결정적 차이입니다.

## 6. 병합하고 정리

```bash
git merge hotfix/urgent
```

```text
Updating 2b3c4d5..3c4d5e6
Fast-forward
```

작업 중 변경은 그대로인지 확인:

```bash
git status -s
cat app.py
```

```text
 M app.py        <- 처음부터 끝까지 건드려지지 않았다
```

정리합니다.

```bash
git worktree remove ../wt-hotfix
git worktree list
git branch -d hotfix/urgent
git branch
```

```text
/home/git/lab/hard/04/app  3c4d5e6 [main]
```

## 스스로 확인

```bash
git worktree list                 # app 하나만
git log --oneline -1              # 긴급 공지 커밋이 main 에 있다
git status -s                     # M app.py (작업 중 변경 유지)
git branch                        # main 만
ls ..                             # wt-hotfix 폴더가 사라졌다
```

## 폴더를 그냥 지웠다면

```bash
git worktree add -b temp/x ../wt-temp
rm -rf ../wt-temp                 # 잘못된 방법
git worktree list
```

```text
/home/git/lab/hard/04/wt-temp   ... prunable      <- 등록 정보가 남아있다
```

```bash
git worktree prune
git worktree list
git branch -D temp/x
```

```text
git worktree remove <경로>   올바른 제거
git worktree prune           남은 등록 정보 정리
```

## 실무 활용

```text
긴 테스트를 한 폴더에서 돌리면서 다른 폴더에서 리뷰·핫픽스
운영(v1)과 개발(v2) 코드를 나란히 열고 diff 비교
큰 프로젝트에서 브랜치 전환마다 재빌드가 걸릴 때, 폴더별로 빌드 캐시를 유지
문서 브랜치(gh-pages)를 별도 폴더로 상시 열어두기
```

IDE에서도 폴더 두 개를 각각 열면 되므로 실무에서 매우 편합니다.

## 자주 하는 실수

```text
폴더를 rm -rf 로 지운다 -> 등록 정보가 남는다. worktree remove 를 쓰거나 prune 으로 정리.
저장소 안에 worktree 를 만든다 -> 추적 대상에 섞인다. 형제 경로(../)에 만든다.
worktree 를 지웠는데 브랜치가 남은 것을 모른다 -> 브랜치 삭제는 별도다.
같은 브랜치를 두 곳에서 열려다 실패하고 버그라고 생각한다 -> 안전장치다.
```

## 방금 배운 개념

```text
git worktree add [-b <브랜치>] <경로>   같은 .git 을 공유하는 두 번째 작업 폴더를 만든다.
git worktree list / remove / prune     목록 / 제거 / 잔여 정보 정리.
두 번째 폴더의 .git 은 파일이며 gitdir: 한 줄이 들어있다.
같은 브랜치를 두 곳에서 체크아웃할 수 없다 (인덱스 충돌 방지).
커밋과 브랜치는 즉시 공유된다. clone 과 달리 push/fetch 가 필요 없다.
```

## 다음 단계와 연결

worktree는 하나의 저장소를 여러 폴더에서 보는 기능이었습니다.
다음은 반대로, **여러 저장소를 하나의 폴더 구조에 묶는** 기능입니다.

→ [05. submodule로 외부 저장소 물리기](05-submodule-link.md)

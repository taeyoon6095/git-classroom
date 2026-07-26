# 02. rebase로 히스토리 정리

## 이번 단계에서 만들 결과

```text
갈라진 브랜치를 main 위로 옮겨 붙인다
커밋 해시가 전부 바뀌는 것을 눈으로 확인한다
그 결과 병합이 fast-forward 로 끝나 히스토리가 일직선이 된다
```

## 왜 필요한가

merge와 rebase는 결과가 같아 보이지만 히스토리가 다릅니다.

```text
       merge (기록을 남긴다)              rebase (기록을 다시 쓴다)

A---B-------M  <- main               A---B---D'--E'  <- feature
     \     /                                  ↑
      D---E  <- feature                      main
                                     D, E 는 버려지고 새 해시로 복제된다
```

브랜치 10개가 각각 merge되면 히스토리가 그물처럼 되어 "언제 무엇이 들어왔는지" 읽기 어려워집니다.
그래서 많은 팀이 **"내 작업 브랜치는 rebase로 최신 main을 따라간다"** 를 규칙으로 씁니다.

대가는 하나입니다.

```text
rebase 는 커밋 해시를 바꾼다.
그래서 이미 공유(push)한 브랜치를 rebase하면 동료의 히스토리와 어긋난다.
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/normal/02 && cd /home/git/lab/normal/02
git init -q -b main
printf 'items = []\n' > shop.py
git add -A && git commit -q -m "chore: 프로젝트 시작"
printf 'def list_products(): return ["연필", "지우개"]\n' > product.py
git add -A && git commit -q -m "feat: 상품 목록"

git switch -qc feature/cart
printf 'def add_to_cart(item): return True\n' > cart.py
git add -A && git commit -q -m "feat: 장바구니 담기"
printf 'def render_cart(): return "<div>cart</div>"\n' > cart_view.py
git add -A && git commit -q -m "feat: 장바구니 화면"

git switch -q main
printf 'def login(u): return True\n' > login.py
git add -A && git commit -q -m "feat: 로그인"

git log --oneline --graph --all --decorate
```

```text
* 5e6f7a8 (HEAD -> main) feat: 로그인
| * 4d5e6f7 (feature/cart) feat: 장바구니 화면
| * 3c4d5e6 feat: 장바구니 담기
|/
* 2b3c4d5 feat: 상품 목록
* 1a2b3c4 chore: 프로젝트 시작
```

내가 장바구니를 만드는 동안 `main` 에 로그인 기능이 들어왔습니다. 흔한 상황입니다.

## 1. rebase 전 해시 기록하기

나중에 비교할 수 있게 적어둡니다.

```bash
git log --oneline feature/cart -2
```

```text
4d5e6f7 feat: 장바구니 화면
3c4d5e6 feat: 장바구니 담기
```

## 2. rebase 실행

```bash
git switch feature/cart
git rebase main
```

```text
Successfully rebased and updated refs/heads/feature/cart.
```

`git rebase main` 은 **"현재 브랜치를 main 위에 다시 얹어라"** 라는 뜻입니다.

한 줄로도 할 수 있습니다.

```text
git rebase main feature/cart      (= feature/cart 를 main 위로. switch 없이)
```

## 3. 해시가 바뀐 것 확인 (핵심)

```bash
git log --oneline -2
```

```text
9a8b7c6 feat: 장바구니 화면      <- 4d5e6f7 이 아니다
8f7e6d5 feat: 장바구니 담기      <- 3c4d5e6 이 아니다
```

메시지와 내용은 같지만 **다른 커밋**입니다. Git은 변경분을 새 위치에 다시 적용해 새 커밋을 만듭니다.

```bash
git log --oneline --graph --all --decorate
```

```text
* 9a8b7c6 (HEAD -> feature/cart) feat: 장바구니 화면
* 8f7e6d5 feat: 장바구니 담기
* 5e6f7a8 (main) feat: 로그인          <- 이제 main 뒤에 일직선으로 붙었다
* 2b3c4d5 feat: 상품 목록
* 1a2b3c4 chore: 프로젝트 시작
```

갈라짐이 사라졌습니다.

원래 커밋이 어디 있는지도 볼 수 있습니다.

```bash
git reflog
```

```text
9a8b7c6 HEAD@{0}: rebase (finish): returning to refs/heads/feature/cart
...
4d5e6f7 HEAD@{4}: commit: feat: 장바구니 화면     <- 옛 커밋은 여기 남아있다
```

rebase가 꼬였을 때 이 기록으로 복구합니다(hard/01).

## 4. 병합 (이제 fast-forward)

```bash
git switch main
git merge feature/cart
```

```text
Updating 5e6f7a8..9a8b7c6
Fast-forward
 cart.py      | 1 +
 cart_view.py | 1 +
```

`main` 이 제자리인 동안 `feature/cart` 만 앞서 있으므로 이름표만 옮기면 끝입니다.
**rebase의 목적이 바로 이 상태를 만드는 것입니다.**

## 5. 정리

```bash
git branch -d feature/cart
git log --oneline --graph --all --decorate
```

```text
* 9a8b7c6 (HEAD -> main) feat: 장바구니 화면
* 8f7e6d5 feat: 장바구니 담기
* 5e6f7a8 feat: 로그인
* 2b3c4d5 feat: 상품 목록
* 1a2b3c4 chore: 프로젝트 시작
```

## 스스로 확인

```bash
git branch                        # main 만 남았다
git rev-list --count HEAD         # 5
git log --merges --oneline        # 비어있다 (= 병합 커밋 없음)
git status                        # clean
ls                                # shop.py product.py login.py cart.py cart_view.py
```

## 충돌이 나면?

이 실습은 충돌이 없게 만들었지만, 실제로는 rebase 중 충돌이 자주 납니다. 순서는 merge와 비슷합니다.

```bash
# 충돌 발생 시
git status                  # 어떤 파일인지 확인
# 파일을 최종 형태로 편집하고 마커 제거
git add <파일>
git rebase --continue       # 다음 커밋으로 진행 (커밋마다 반복될 수 있다)

# 포기하려면
git rebase --abort          # 시작 전으로 완전히 복귀
```

```text
merge 는 충돌을 한 번 해결하면 끝나고,
rebase 는 옮기는 커밋마다 충돌이 날 수 있다.
그래서 커밋 수가 많고 오래된 브랜치의 rebase 는 고통스럽다. 자주 rebase 하는 편이 낫다.
```

## merge 와 rebase 중 무엇을 쓸까

```text
내가 혼자 쓰는 작업 브랜치를 최신 main 에 맞춘다   -> rebase
PR 을 올리기 전에 커밋을 정리한다                 -> rebase -i (다음 문서)
공유 브랜치(main, develop)를 합친다               -> merge
이미 push 한 브랜치를 정리해야 한다                -> 팀에 알린 뒤 rebase + force-with-lease (hard/07)
릴리스 시점을 기록으로 남겨야 한다                 -> merge (병합 커밋이 그 기록이 된다)
```

## 자주 하는 실수

```text
rebase 방향을 착각한다
  git rebase A       = 나를 A 위로
  git rebase A B     = B 를 A 위로

이미 push 한 브랜치를 rebase 후 그냥 push 한다 -> 거부된다. 정상이다 (hard/07 에서 처리법을 배운다).
충돌이 나자 rebase 중인 것을 잊고 다른 작업을 한다 -> git status 가 "rebase in progress" 를 알려준다.
꼬였을 때 억지로 진행한다 -> 무조건 git rebase --abort. 원위치된다.
```

## 방금 배운 개념

```text
git rebase <기준>   내 커밋을 기준 위에 다시 붙인다. 해시가 바뀐다.
rebase 후 병합은 fast-forward 가 되어 히스토리가 일직선이 된다.
rebase --continue / --abort  충돌 시 진행 또는 완전 취소.
merge 는 흔적을 남기고, rebase 는 흔적을 지운다. 대상이 공유 브랜치인지가 판단 기준이다.
```

## 다음 단계와 연결

rebase는 커밋을 옮기기만 했습니다.
같은 도구로 커밋을 **합치고, 지우고, 메시지를 고칠** 수도 있습니다. PR 올리기 전 필수 작업입니다.

→ [03. 대화형 rebase로 커밋 다듬기](03-rebase-interactive.md)

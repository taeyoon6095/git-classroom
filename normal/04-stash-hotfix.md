# 04. stash로 급한 일 먼저 처리

## 이번 단계에서 만들 결과

```text
진행 중인 작업(수정 + 새 파일)을 선반에 올려 작업 폴더를 깨끗하게 만든다
hotfix 브랜치에서 급한 수정을 하고 main 에 병합한다
선반에서 작업을 되돌려 원래 하던 일을 이어간다
```

## 왜 필요한가

작업 도중 급한 수정 요청이 오는 일은 흔합니다. 그런데 어중간한 코드를 커밋하고 싶지는 않습니다.

```text
git stash = 진행 중인 변경을 잠시 선반에 올려두고, 작업 폴더를 마지막 커밋 상태로 되돌린다
```

주의할 점이 하나 있고, 이걸 모르면 사고가 납니다.

```text
기본 git stash 는 "추적되지 않는 새 파일" 을 저장하지 않는다.
-u (--include-untracked) 가 필요하다.
```

`-u` 없이 stash하면 새로 만든 파일이 작업 폴더에 남아, hotfix 브랜치의 커밋에 섞여 들어갑니다.

## 상황 만들기

```bash
mkdir -p /home/git/lab/normal/04 && cd /home/git/lab/normal/04
git init -q -b main
printf '# 쇼핑 서비스\n\n결재 기능을 제공합니다.\n' > README.md
printf 'def pay(amount):\n    return {"ok": True}\n' > payment.py
git add -A && git commit -q -m "chore: 초기 커밋"

# 진행 중인 작업: 수정 1개 + 아직 add 하지 않은 새 파일 1개
printf 'def pay(amount):\n    # TODO: 카드사 연동 진행 중\n    return {"ok": True, "amount": amount}\n' > payment.py
printf '# 결제 설계 초안\n\n- 카드사 A 우선 연동\n' > feature_draft.md
git status -s
```

```text
 M payment.py           <- 수정 중 (커밋하기엔 미완성)
?? feature_draft.md      <- 추적되지 않는 새 파일
```

그런데 README의 오타(`결재` → `결제`)를 지금 당장 고쳐 배포해야 합니다.

## 1. 선반에 올리기

```bash
git stash push -u -m "결제 작업중"
```

```text
Saved working directory and index state On main: 결제 작업중
```

```bash
git status
```

```text
nothing to commit, working tree clean
```

```bash
ls
```

```text
README.md  payment.py       <- feature_draft.md 도 치워졌다 (-u 효과)
```

```text
git stash push -u -m "메시지"   가 요즘 권장 형태다.
git stash save "메시지" 는 옛 방식이다.
```

## 2. 저장된 내용 확인

```bash
git stash list
```

```text
stash@{0}: On main: 결제 작업중
```

`stash@{0}` 이 가장 최근입니다. 여러 개 쌓이면 `{1}`, `{2}` 로 늘어납니다.

```bash
git stash show -p stash@{0}
```

```text
diff --git a/payment.py b/payment.py
...
+    # TODO: 카드사 연동 진행 중
...
diff --git a/feature_draft.md b/feature_draft.md
new file mode 100644
```

두 변경 모두 저장된 것이 보입니다.

## 3. hotfix 처리

```bash
git switch -c hotfix/typo
sed -i 's/결재/결제/' README.md
git diff
git commit -am "fix: README 오타 수정(결재 -> 결제)"
```

```text
[hotfix/typo 2b3c4d5] fix: README 오타 수정(결재 -> 결제)
 1 file changed, 1 insertion(+), 1 deletion(-)
```

`git commit -am` 은 추적 중인 파일의 수정만 담습니다. 새 파일은 포함되지 않습니다.

```bash
git switch main
git merge hotfix/typo
git branch -d hotfix/typo
git log --oneline
```

```text
Updating 1a2b3c4..2b3c4d5
Fast-forward
```

hotfix 커밋에 내 진행 중 작업이 **전혀 섞이지 않은** 것이 중요합니다.

```bash
git show --stat HEAD
```

```text
 README.md | 2 +-       <- README 만 들어갔다
```

## 4. 작업 재개

```bash
git stash pop
```

```text
On branch main
Changes not staged for commit:
        modified:   payment.py
Untracked files:
        feature_draft.md

Dropped refs/stash@{0} (...)
```

```bash
git status -s
ls
cat payment.py
```

```text
 M payment.py
?? feature_draft.md      <- 둘 다 돌아왔다
```

```bash
git stash list
```

```text
(비어있다)
```

`pop` 은 꺼내면서 목록에서 지웁니다.

## 스스로 확인

```bash
git log --oneline                       # 오타 수정 커밋이 main 에 있다
grep 결제 README.md                      # 오타가 고쳐졌다
git stash list                          # 비어있다
git status -s                           # payment.py 수정 + feature_draft.md 미추적
git show --stat HEAD                    # README.md 만 커밋되었다
```

## pop 과 apply

```text
git stash pop      꺼내고 목록에서 삭제한다 (보통 이것)
git stash apply    꺼내고 목록에 남긴다     (여러 브랜치에 같은 변경을 적용할 때)
git stash drop     목록에서만 지운다
git stash clear    전부 지운다 (되돌리기 어렵다)
```

여러 브랜치에 같은 변경을 시험해 보고 싶을 때:

```bash
git stash apply stash@{0}     # 브랜치 A 에서
# ... 확인 ...
git restore .
git switch 다른브랜치
git stash apply stash@{0}     # 목록에 남아있으므로 또 쓸 수 있다
```

## 알아두면 좋은 것

```bash
git stash push -m "메시지" <파일>      # 특정 파일만 stash
git stash push -k                     # 스테이지에 올린 것은 남겨두고 stash
git stash branch <새브랜치>            # stash 를 새 브랜치로 꺼내기 (충돌이 심할 때 유용)
```

실수로 drop 했을 때:

```bash
git fsck --unreachable | grep commit    # 후보 해시들
git show <해시>                          # 내용 확인
git stash apply <해시>
```

## stash 를 쓰지 않는 편이 나은 경우

```text
반나절 이상 걸릴 작업 -> 임시 커밋으로 남기고 나중에 rebase -i 로 정리하는 편이 안전하다.
                        stash 는 브랜치도 메시지도 흐릿해서 며칠 지나면 정체를 알 수 없다.
두 브랜치를 계속 왕복해야 한다 -> git worktree 로 폴더를 두 개 여는 편이 낫다 (hard/04).
```

## 자주 하는 실수

```text
-u 를 빼서 새 파일이 남는다 -> hotfix 커밋에 섞여 들어간다. 이번 실습의 핵심.
-m 없이 stash 를 쌓아둔다 -> stash@{0} On main: WIP... 만 남아 무엇인지 알 수 없다.
pop 시 충돌이 나서 당황한다 -> 그 사이 같은 부분이 바뀐 것이다. 충돌 해결 후 git stash drop.
stash 를 백업이라고 생각한다 -> 로컬에만 있고 push 되지 않는다. 폴더를 지우면 함께 사라진다.
```

## 방금 배운 개념

```text
git stash push -u -m "메시지"   진행 중 변경(새 파일 포함)을 선반에 올린다.
git stash list / show -p        무엇이 저장되었는지 확인한다.
git stash pop / apply           꺼낸다. pop 은 목록에서 삭제, apply 는 유지.
-u 가 없으면 추적되지 않는 파일은 저장되지 않는다.
급한 수정은 브랜치를 따서 처리하고 fast-forward 로 병합한다.
```

## 다음 단계와 연결

hotfix를 브랜치로 처리했습니다.
그런데 "다음 버전 브랜치에 이미 들어간 버그 수정 커밋 하나만" 운영에 가져와야 할 때가 있습니다.

→ [05. cherry-pick으로 급한 수정만 이식](05-cherry-pick-one.md)

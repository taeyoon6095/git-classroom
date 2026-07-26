# 03. 대화형 rebase로 커밋 다듬기

## 이번 단계에서 만들 결과

```text
어지러운 커밋 5개를 의미 단위 2개로 정리한다
  feat: 결제 모듈 구현        (초안 + wip + 오타 수정을 하나로)
  test: 결제 모듈 테스트 추가  (메시지를 고쳐서)
디버그 출력 커밋은 히스토리에서 삭제한다
코드 내용은 그대로 유지된다
```

## 왜 필요한가

개발 중에는 이런 커밋이 쌓입니다.

```text
wip
오타 수정
디버그
다시 수정
아 진짜
```

이대로 PR을 올리면 리뷰어는 최종 결과가 아니라 내 시행착오를 읽어야 합니다.
그래서 **PR 올리기 전에 커밋을 의미 단위로 묶는 것**이 표준 예의입니다.

```text
좋은 커밋 = 하나의 의미 있는 변경 + 그것을 설명하는 메시지
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/normal/03 && cd /home/git/lab/normal/03
git init -q -b main
printf '# 결제 서비스\n' > README.md
git add -A && git commit -q -m "chore: 프로젝트 시작"

git switch -qc feature/payment
printf 'def pay(amount):\n    # 결제 처리\n    return {"ok": True, "amount": amount}\n' > payment.py
git add -A && git commit -q -m "feat: 결제 모듈 초안"

printf 'def pay(amount):\n    # 결제 처리\n    return {"ok": True, "amount": amount}\n\ndef refund(amount):\n    return {"ok": True, "refund": amount}\n' > payment.py
git add -A && git commit -q -m "wip"

printf 'def pay(amount):\n    # 결제 처리\n    return {"ok": True, "amount": amount}\n\ndef refund(amount):\n    return {"ok": True, "refund": amount}\n\nprint("DEBUG: payment module loaded")\n' > payment.py
git add -A && git commit -q -m "디버그 출력 추가"

printf 'def pay(amount):\n    # 결제 처리(승인 요청)\n    return {"ok": True, "amount": amount}\n\ndef refund(amount):\n    return {"ok": True, "refund": amount}\n\nprint("DEBUG: payment module loaded")\n' > payment.py
git add -A && git commit -q -m "오타 수정"

printf 'from payment import pay\n\ndef test_pay():\n    assert pay(100)["ok"]\n' > test_payment.py
git add -A && git commit -q -m "테스트 추가"

git log --oneline main..HEAD
```

```text
5e6f7a8 테스트 추가
4d5e6f7 오타 수정
3c4d5e6 디버그 출력 추가
2b3c4d5 wip
1a2b3c4 feat: 결제 모듈 초안
```

`main..HEAD` 는 "내 브랜치에만 있는 커밋"입니다. PR에 올라갈 목록과 같습니다.

## 편집기 준비

이 문서는 편집기를 씁니다. vim이 익숙하지 않으면 미리 바꿔 두세요.

```bash
git config --global core.editor "nano"
```

```text
nano  저장·종료 = Ctrl+O -> Enter -> Ctrl+X
vim   저장·종료 = Esc -> :wq        취소 = Esc -> :q!
```

## 1. 대화형 rebase 열기

```bash
git rebase -i main
```

편집기에 이런 목록이 뜹니다. **위가 오래된 커밋**입니다(log와 순서가 반대).

```text
pick 1a2b3c4 feat: 결제 모듈 초안
pick 2b3c4d5 wip
pick 3c4d5e6 디버그 출력 추가
pick 4d5e6f7 오타 수정
pick 5e6f7a8 테스트 추가

# Commands:
# p, pick   = use commit
# r, reword = use commit, but edit the commit message
# s, squash = use commit, but meld into previous commit
# f, fixup  = like squash, but discard this commit's log message
# d, drop   = remove commit
```

지시어:

```text
pick    그대로 사용
reword  내용은 그대로, 메시지만 수정
squash  위 커밋에 합친다 (메시지 편집 기회 있음)
fixup   squash 와 같지만 메시지를 버린다
drop    커밋 삭제 (줄을 지워도 같다)
줄 순서를 바꾸면 커밋 순서가 바뀐다
```

## 2. 목록을 이렇게 고치기

```text
pick   1a2b3c4 feat: 결제 모듈 초안
squash 2b3c4d5 wip
drop   3c4d5e6 디버그 출력 추가
squash 4d5e6f7 오타 수정
reword 5e6f7a8 테스트 추가
```

앞 단어만 바꿉니다. 해시나 메시지는 건드리지 않습니다. 저장하고 종료합니다.

> **squash 의 방향**: 위 줄 커밋에 합쳐집니다. 그래서 첫 줄은 squash가 될 수 없습니다.
> 여기서는 `wip` 와 `오타 수정` 이 모두 `feat: 결제 모듈 초안` 으로 흡수됩니다.

## 3. squash 메시지 정하기

저장하면 합쳐진 커밋의 메시지 편집 화면이 열립니다.

```text
# This is a combination of 3 commits.
# This is the 1st commit message:

feat: 결제 모듈 초안

# This is the commit message #2:

wip

# This is the commit message #3:

오타 수정
```

`#` 으로 시작하지 않는 줄을 모두 지우고 최종 메시지만 남깁니다.

```text
feat: 결제 모듈 구현
```

저장·종료합니다.

## 4. reword 메시지 고치기

다음으로 `테스트 추가` 의 메시지 편집 화면이 열립니다.

```text
test: 결제 모듈 테스트 추가
```

로 고치고 저장·종료합니다.

```text
Successfully rebased and updated refs/heads/feature/payment.
```

## 스스로 확인

커밋이 2개인지, 순서가 맞는지:

```bash
git log --oneline main..HEAD
```

```text
7a8b9c0 test: 결제 모듈 테스트 추가
6f7a8b9 feat: 결제 모듈 구현
```

```bash
git rev-list --count main..HEAD    # 2
```

디버그 코드가 사라졌는지:

```bash
grep DEBUG payment.py || echo "DEBUG 없음 OK"
```

코드 내용은 살아있는지:

```bash
cat payment.py
```

```text
def pay(amount):
    # 결제 처리(승인 요청)      <- 오타 수정 커밋의 내용이 반영되어 있다
    return {"ok": True, "amount": amount}

def refund(amount):            <- wip 커밋의 내용이 반영되어 있다
    return {"ok": True, "refund": amount}
```

**커밋은 합쳐졌지만 코드 변경은 모두 살아있습니다.** 이것이 squash의 의미입니다.

```bash
git show HEAD~1 --stat
```

## 5. main 에 반영

```bash
git switch main
git merge feature/payment      # Fast-forward
git branch -d feature/payment
git log --oneline
```

```text
7a8b9c0 test: 결제 모듈 테스트 추가
6f7a8b9 feat: 결제 모듈 구현
0a1b2c3 chore: 프로젝트 시작
```

깔끔한 히스토리 3개가 남았습니다.

## 실무에서 더 자주 쓰는 형태

특정 커밋에 나중 수정을 자동으로 흡수시키는 방법입니다. 리뷰 코멘트 반영에 좋습니다.

```bash
# 예: HEAD~1 커밋에 붙일 수정
printf '# 리뷰 반영\n' >> payment.py
git add payment.py
git commit --fixup HEAD~1          # "fixup! <원본 메시지>" 커밋이 만들어진다
git log --oneline

git rebase -i --autosquash HEAD~3  # fixup 커밋이 자동으로 제 위치에 배치된다
```

```text
--autosquash 를 항상 켜두려면:
git config --global rebase.autosquash true
```

## 자주 하는 실수

```text
편집기가 열린 걸 모르고 멈춘다 -> 저장·종료해야 진행된다. core.editor 를 nano 로.
squash 방향을 착각한다 -> 위 줄에 합쳐진다.
첫 줄을 squash 로 바꾼다 -> 오류가 난다. 첫 줄은 pick 또는 reword 여야 한다.
squash 메시지 화면에서 모든 메시지를 그대로 저장한다 -> 커밋 메시지가 세 줄짜리가 된다.
이미 push한 브랜치를 정리한 뒤 그냥 push 한다 -> 거부된다. hard/07 참고.
중간에 꼬인다 -> git rebase --abort. 원위치된다.
```

## 방금 배운 개념

```text
git rebase -i <기준>   커밋 목록을 편집해 히스토리를 다시 만든다.
pick / reword / squash / fixup / drop 그리고 줄 순서 = 순서 변경.
squash 는 위 커밋에 합쳐지고, 코드 변경은 유지된다.
git log --oneline main..HEAD 로 내 브랜치의 커밋만 본다 (= PR 에 올라갈 목록).
git commit --fixup + rebase -i --autosquash 가 실무에서 가장 편한 조합이다.
```

## 다음 단계와 연결

지금까지는 커밋된 것을 다뤘습니다.
다음은 **커밋하기 애매한 진행 중 작업**을 잠시 치워두고 급한 일을 처리하는 방법입니다.

→ [04. stash로 급한 일 먼저 처리](04-stash-hotfix.md)

# 05. cherry-pick으로 급한 수정만 이식

## 이번 단계에서 만들 결과

```text
dev 에 있는 커밋 3개 중 버그 수정 커밋 하나만 release 에 가져온다
가져오는 도중 발생한 충돌을 해결하고 cherry-pick 을 완료한다
release 에는 미검증 기능(search.py, recommend.py)이 들어오지 않는다
```

## 왜 필요한가

상황을 그림으로 보면 명확합니다.

```text
dev      상품 검색 -> 결제 반올림 수정 -> 추천 알고리즘
                          ↑
                     운영에 지금 필요한 건 이것 하나뿐
release  결제 로그 추가
```

`dev` 를 통째로 병합하면 아직 검증되지 않은 검색·추천 기능까지 운영에 나갑니다.
그래서 커밋 하나만 골라 복사합니다.

```text
cherry-pick 은 그 커밋의 변경분(diff)을 현재 브랜치에 다시 적용해 새 커밋을 만든다.
원본과 내용은 같지만 해시는 다르다.
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/normal/05 && cd /home/git/lab/normal/05
git init -q -b main
printf 'def total(amount):\n    tax = amount * 0.1\n    return amount + tax\n' > payment.py
printf '# 커머스\n' > README.md
git add -A && git commit -q -m "chore: 초기 커밋"

git switch -qc dev
printf 'def search(q): return []\n' > search.py
git add -A && git commit -q -m "feat: 상품 검색"
printf 'def total(amount):\n    tax = amount * 0.1\n    return round(amount + tax)\n' > payment.py
git add -A && git commit -q -m "fix: 결제 금액 반올림 오류"
printf 'def recommend(user): return ["연필"]\n' > recommend.py
git add -A && git commit -q -m "feat: 추천 알고리즘"

git switch -q main
git switch -qc release
printf 'def total(amount):\n    tax = amount * 0.1\n    print("[LOG] 결제 계산")\n    return amount + tax  # TODO: 반올림 필요\n' > payment.py
git add -A && git commit -q -m "chore: 결제 로그 추가"

git log --oneline --graph --all --decorate
```

```text
* 4d5e6f7 (HEAD -> release) chore: 결제 로그 추가
| * 3c4d5e6 (dev) feat: 추천 알고리즘
| * 2b3c4d5 fix: 결제 금액 반올림 오류
| * 1a2b3c4 feat: 상품 검색
|/
* 0a1b2c3 (main) chore: 초기 커밋
```

양쪽이 `payment.py` 의 같은 줄을 건드렸으므로 충돌이 납니다.

## 1. 가져올 커밋 찾기

```bash
git log --oneline dev
```

```text
3c4d5e6 feat: 추천 알고리즘
2b3c4d5 fix: 결제 금액 반올림 오류      <- 이 해시를 쓴다
1a2b3c4 feat: 상품 검색
0a1b2c3 chore: 초기 커밋
```

내용을 미리 확인합니다.

```bash
git show 2b3c4d5
```

```text
-    return amount + tax
+    return round(amount + tax)
```

메시지로 찾는 방법도 있습니다.

```bash
git log --oneline --grep '반올림' dev
```

## 2. cherry-pick 실행

```bash
git branch          # 현재 release 인지 확인 (중요)
git cherry-pick 2b3c4d5
```

```text
Auto-merging payment.py
CONFLICT (content): Merge conflict in payment.py
error: could not apply 2b3c4d5... fix: 결제 금액 반올림 오류
hint: After resolving the conflicts, mark them with
hint: "git add", then run "git cherry-pick --continue".
```

```bash
git status
```

```text
You are currently cherry-picking commit 2b3c4d5.
  (fix conflicts and run "git cherry-pick --continue")
  (use "git cherry-pick --abort" to cancel the cherry-pick operation)
```

## 3. 충돌 해결

```bash
cat payment.py
```

```text
def total(amount):
    tax = amount * 0.1
<<<<<<< HEAD
    print("[LOG] 결제 계산")
    return amount + tax  # TODO: 반올림 필요
=======
    return round(amount + tax)
>>>>>>> 2b3c4d5 (fix: 결제 금액 반올림 오류)
```

해결 규칙:

```text
반올림 적용        -> return round(amount + tax)
release 쪽 로그 줄  -> 유지
TODO 주석          -> 삭제 (이제 반올림이 되었으니)
```

양쪽 의도를 모두 살려야 하는 전형적인 경우입니다.

```bash
cat > payment.py <<'EOF'
def total(amount):
    tax = amount * 0.1
    print("[LOG] 결제 계산")
    return round(amount + tax)
EOF
```

## 4. 완료

```bash
git add payment.py
git cherry-pick --continue
```

```text
[release 5e6f7a8] fix: 결제 금액 반올림 오류
```

편집기가 열리면 원본 메시지가 들어있습니다. 그대로 저장하면 됩니다.

```text
git commit 으로 마무리해도 동작하지만, --continue 를 쓰는 것이 정석이다.
원본 커밋 메시지가 자동으로 유지되기 때문이다.
```

## 스스로 확인

미검증 기능이 안 들어왔는지:

```bash
ls
```

```text
README.md  payment.py      <- search.py, recommend.py 가 없다
```

수정이 반영되었는지:

```bash
cat payment.py
python3 -c "exec(open('payment.py').read()); print(total(100))"
```

```text
[LOG] 결제 계산
110                        <- round 적용
```

히스토리:

```bash
git log --oneline
```

```text
5e6f7a8 fix: 결제 금액 반올림 오류      <- 새 해시 (원본 2b3c4d5 와 다르다)
4d5e6f7 chore: 결제 로그 추가
0a1b2c3 chore: 초기 커밋
```

양쪽에만 있는 커밋 비교:

```bash
git log --oneline --left-right dev...release
```

```text
< 3c4d5e6 feat: 추천 알고리즘          <  = dev 에만 있다
< 2b3c4d5 fix: 결제 금액 반올림 오류
< 1a2b3c4 feat: 상품 검색
> 5e6f7a8 fix: 결제 금액 반올림 오류    >  = release 에만 있다 (복사본)
> 4d5e6f7 chore: 결제 로그 추가
```

같은 내용의 커밋이 양쪽에 각각 존재합니다. 이것이 cherry-pick의 결과입니다.

## 알아두면 좋은 것

```bash
git cherry-pick <A> <B>        # 여러 개
git cherry-pick <A>..<B>       # 범위 (A 제외, B 포함)
git cherry-pick <A>^..<B>      # 범위 (A 포함)
git cherry-pick -n <해시>       # 커밋하지 않고 변경만 가져온다
git cherry-pick -x <해시>       # 메시지에 "(cherry picked from ...)" 를 남긴다
git cherry-pick --abort        # 포기하고 원위치
```

`-x` 는 운영 브랜치에 반영할 때 특히 유용합니다. 나중에 "이게 어디서 온 커밋인지" 추적할 수 있습니다.

## 나중에 dev 를 병합하면?

같은 변경이 양쪽에 있으므로 궁금해집니다. 직접 확인해 보세요.

```bash
git switch dev
git merge release
```

```text
대개 Git이 알아서 처리한다(같은 내용이므로 중복 적용되지 않는다).
다만 양쪽에서 그 코드가 또 수정되었다면 충돌이 날 수 있다.
그래서 cherry-pick 은 "임시 이식" 으로 쓰고, 근본 흐름(dev -> release 병합)은 따로 유지하는 것이 좋다.
```

## 자주 하는 실수

```text
브랜치를 확인하지 않고 실행한다 -> dev 에서 cherry-pick 하면 의미가 없다. git branch 를 먼저.
충돌 해결 후 --continue 를 잊고 다른 작업을 한다 -> git status 가 cherry-picking 중임을 알려준다.
cherry-pick 을 남용해 같은 변경이 여러 브랜치에 흩어진다 -> 어느 버전에 무엇이 들어갔는지 추적이 어려워진다.
merge 로 해결할 수 있는 상황에 cherry-pick 을 쓴다 -> 브랜치 전체가 필요하면 merge 가 맞다.
```

## 방금 배운 개념

```text
git cherry-pick <해시>   그 커밋의 변경분을 현재 브랜치에 새 커밋으로 적용한다.
원본과 해시가 다르다. 같은 변경이 두 곳에 존재하게 된다.
--continue / --abort 로 충돌 후 진행 또는 취소.
-x 로 출처를 메시지에 남길 수 있다.
git log --left-right A...B 로 양쪽에만 있는 커밋을 비교한다.
```

## 다음 단계와 연결

이제 운영에 나갈 코드가 준비되었습니다.
릴리스에는 "이 시점이 v1.0.0" 이라는 표시가 필요합니다.

→ [06. 태그와 릴리스 표시](06-tag-and-release.md)

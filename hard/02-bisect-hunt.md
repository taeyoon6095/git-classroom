# 02. bisect로 버그 커밋 찾기

## 이번 단계에서 만들 결과

```text
커밋 25개 중 버그를 만든 커밋 하나를 찾아낸다
먼저 수동으로 몇 단계 해보고, 그다음 bisect run 으로 자동화한다
찾은 커밋을 revert 해서 테스트를 통과시킨다
```

## 왜 필요한가

```text
"2주 전에는 잘 됐는데 지금은 안 된다. 그 사이 커밋이 200개다."
```

커밋을 하나씩 되돌려 확인하면 200번을 봐야 합니다.
`git bisect` 는 절반씩 잘라 확인하므로 **8번**이면 끝납니다(2^8 = 256).

```text
커밋 25개  -> 최대 5번
커밋 1000개 -> 최대 10번
```

그리고 `bisect run` 을 쓰면 판정까지 자동입니다. 커피 한 잔 마시는 동안 범인이 나옵니다.

## 상황 만들기

커밋 25개 중 하나에서 계산 로직이 깨진 저장소를 만듭니다.

```bash
mkdir -p /home/git/lab/hard/02 && cd /home/git/lab/hard/02
git init -q -b main
mkdir -p src
printf '#!/usr/bin/env bash\n# 두 수를 더한다\na=$1; b=$2\necho $(( a + b ))\n' > src/calc.sh
printf '# 변경 이력\n' > CHANGELOG.md
git add -A && git commit -q -m "chore: 계산기 초기 버전"

for i in $(seq 1 24); do
  if [ "$i" -eq 13 ]; then
    printf '#!/usr/bin/env bash\n# 두 수를 더한다\na=$1; b=$2\necho $(( a * b ))\n' > src/calc.sh
    git add -A && git commit -q -m "refactor: 계산 로직 정리"
  else
    printf -- "- 변경 %02d\n" "$i" >> CHANGELOG.md
    printf "module %s\n" "$i" > "src/mod_${i}.txt"
    git add -A && git commit -q -m "feat: 작업 ${i}"
  fi
done

# 확인용 테스트 스크립트 (저장소에 커밋하지 않는다)
cat > test.sh <<'EOF'
#!/usr/bin/env bash
# 2 + 3 = 5 여야 통과. 종료코드 0=good, 1=bad
out="$(bash src/calc.sh 2 3)"
[ "$out" = "5" ]
EOF
chmod +x test.sh
printf 'test.sh\nANSWER.txt\n' >> .git/info/exclude

git log --oneline | head -5
git rev-list --count HEAD
```

```text
25
```

> **왜 test.sh 를 커밋하지 않나요?** bisect는 과거 커밋으로 이동합니다.
> 테스트 스크립트가 추적 대상이면 그 커밋 시점에는 파일이 없어서 사라집니다.
> 그래서 실무에서도 검증 스크립트는 저장소 밖이나 추적 제외로 둡니다.
> (`.git/info/exclude` 는 커밋되지 않는 개인용 .gitignore입니다)

## 1. 현재와 과거를 확인 (bisect 전제)

bisect는 "확실히 나쁜 지점"과 "확실히 좋은 지점"이 있어야 시작할 수 있습니다.

```bash
./test.sh; echo $?
```

```text
1        <- 실패 (bad)
```

```bash
bash src/calc.sh 2 3
```

```text
6        <- 곱해지고 있다
```

첫 커밋으로 가서 확인합니다.

```bash
FIRST=$(git rev-list --max-parents=0 HEAD)
echo $FIRST
git switch --detach $FIRST
./test.sh; echo $?
```

```text
0        <- 통과 (good)
```

```bash
git switch -
```

```text
git rev-list --max-parents=0 HEAD = 부모가 없는 커밋 = 첫 커밋
git switch -                      = 직전 위치로 복귀
```

## 2. 수동 bisect (원리 이해)

```bash
git bisect start
git bisect bad                 # 현재(HEAD)가 나쁘다
git bisect good $FIRST         # 첫 커밋은 좋다
```

```text
Bisecting: 11 revisions left to test after this (roughly 4 steps)
[8f7e6d5...] feat: 작업 12
```

Git이 중간 커밋으로 이동시켜 줍니다. 여기서 테스트합니다.

```bash
./test.sh; echo $?
```

결과에 따라 답합니다.

```bash
git bisect good     # 종료코드가 0이었다면
# 또는
git bisect bad      # 종료코드가 1이었다면
```

두세 번 반복해 보세요. 매번 범위가 절반으로 줄어드는 것이 보입니다.

```bash
git bisect log        # 지금까지의 판정 내역
git bisect visualize  # 남은 범위 (q 로 종료)
```

진행 상황을 확인했으면 초기화합니다.

```bash
git bisect reset
git status
```

```text
bisect 중에는 detached HEAD 상태다. reset 으로 원래 브랜치로 돌아온다.
```

## 3. 자동 bisect (실무에서 쓰는 방식)

```bash
git bisect start HEAD $FIRST     # bad good 순서
git bisect run ./test.sh
```

```text
running  './test.sh'
Bisecting: 5 revisions left to test after this (roughly 3 steps)
...
9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b is the first bad commit
commit 9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b
Author: ...
    refactor: 계산 로직 정리

 src/calc.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
bisect found first bad commit
```

**`is the first bad commit`** 줄이 답입니다. 커밋 25개를 5번 만에 찾았습니다.

메시지가 `refactor: 계산 로직 정리` 인 것이 현실적입니다. 사고는 대개 무해해 보이는 커밋에서 납니다.

## 4. 답 기록하고 종료

```bash
BAD=$(git rev-parse HEAD)      # bisect 종료 전에는 HEAD 가 범인 커밋을 가리킨다
echo $BAD > ANSWER.txt
git bisect reset
cat ANSWER.txt
```

```text
반드시 git bisect reset 으로 끝내야 한다.
안 하면 detached HEAD 상태에 남아 다음 작업이 꼬인다.
```

## 5. 범인 커밋 되돌리기

```bash
git show $(cat ANSWER.txt) --stat
git revert --no-edit $(cat ANSWER.txt)
./test.sh; echo $?
```

```text
0        <- 통과
```

```bash
bash src/calc.sh 2 3
git log --oneline -3
```

```text
5

1a2b3c4 Revert "refactor: 계산 로직 정리"
9a8b7c6 feat: 작업 24
...
```

원본 커밋은 히스토리에 남아 있습니다.

## 스스로 확인

```bash
./test.sh && echo "테스트 통과"
git status                          # detached HEAD 가 아니다. clean
git bisect log                      # "not bisecting" 또는 오류 = 정상 종료됨
git log --oneline -1                # Revert 커밋이 HEAD
git log --oneline --all | grep '계산 로직 정리'   # 원본도 남아있다
```

## 종료코드 규칙 (bisect run 의 핵심)

```text
0                 good
1~124, 126, 127   bad
125               판정 불가 -> 자동 skip (빌드가 안 되는 커밋 등)
128 이상 또는 음수  bisect 중단 (error: ... is < 0 or >= 128)
```

125가 skip인 이유: 126과 127은 셸이 "실행 불가"·"명령을 찾을 수 없음"에 쓰는 값이라 비워 둔 것입니다.
그래서 판정 불가를 나타낼 수 있는 가장 큰 값이 125입니다.

빌드가 필요한 프로젝트에서는 이렇게 씁니다.

```bash
cat > /tmp/bisect-test.sh <<'EOF'
#!/usr/bin/env bash
mvn -q compile || exit 125      # 빌드 실패 = 판정 불가
mvn -q test -Dtest=BugTest      # 테스트 결과가 판정
EOF
chmod +x /tmp/bisect-test.sh
git bisect run /tmp/bisect-test.sh
```

```text
스크립트는 저장소 밖(절대 경로)에 두는 것이 안전하다.
```

## 알아두면 좋은 것

```bash
git bisect start <bad> <good>     # 한 줄로 시작
git bisect skip                   # 이 커밋은 판정할 수 없다
git bisect log > bisect.log       # 판정 내역 저장
git bisect replay bisect.log      # 저장한 내역으로 재현 (동료에게 공유 가능)

# good/bad 라는 말이 어색할 때 용어를 바꿀 수 있다 (start 에서 지정한다)
git bisect start --term-old=works --term-new=broken
git bisect terms                  # 현재 쓰는 용어 확인 (설정이 아니라 조회 명령이다)
```

성능 회귀 추적에도 씁니다.

```text
"3초 넘으면 bad" 같은 기준을 스크립트에 넣으면 성능이 나빠진 커밋도 찾을 수 있다.
```

## 자주 하는 실수

```text
bisect reset 을 잊는다 -> detached HEAD 에 남는다. 항상 reset 으로 끝낸다.
테스트 스크립트를 저장소에 커밋한다 -> 과거 커밋으로 가면 사라진다.
good/bad 를 반대로 지정한다 -> 엉뚱한 결과가 나온다. start <bad> <good> 순서.
테스트가 불안정하다(flaky) -> bisect 결과도 틀린다. 먼저 재현이 확실한 테스트를 만든다.
```

## 방금 배운 개념

```text
git bisect start / bad / good     이진 탐색으로 범위를 절반씩 줄인다.
git bisect run <스크립트>          종료코드로 자동 판정한다 (0=good, 1~124=bad, 125=skip).
git bisect log / replay           판정 내역을 저장·재현·공유할 수 있다.
git bisect reset                  반드시 이것으로 끝낸다.
검증 스크립트는 추적 대상 밖에 둔다.
```

## 다음 단계와 연결

지금까지는 히스토리를 **읽는** 기술이었습니다.
다음은 히스토리를 **다시 쓰는** 기술입니다. 되돌릴 수 없으니 실습 폴더에서만 하세요.

→ [03. 히스토리에서 비밀키 완전 제거](03-remove-secret-history.md)

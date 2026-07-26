# 07. rebase --onto와 안전한 강제 push

## 이번 단계에서 만들 결과

```text
featureA 위에 쌓인 featureB 를, featureA 커밋만 빼고 main 위로 옮긴다
일반 push 가 거부되는 것을 확인한 뒤 --force-with-lease 로 올린다
동료가 그 브랜치에 커밋한 상황에서 --force-with-lease 가 거부하는 것을 확인한다
동료 커밋을 살려서 정리한다
```

## 왜 필요한가

### rebase --onto

브랜치를 브랜치 위에 쌓아 작업하는 일은 흔합니다. 그런데 아래쪽 브랜치가 폐기되면 곤란해집니다.

```text
main ── featureA(A-1, A-2) ── featureB(B-1, B-2)
             ↑
        리뷰에서 반려되어 폐기됨. 하지만 featureB 는 살려야 한다.
```

`git rebase main featureB` 로는 안 됩니다. A-1, A-2 까지 따라옵니다.

```text
git rebase --onto <새 기준> <옮기지 않을 마지막 커밋> <옮길 브랜치>

git rebase --onto main featureA featureB
                 │      │        └ 이 브랜치를
                 │      └ featureA 이후 커밋만 골라서
                 └ main 위에 붙인다
```

### --force-with-lease

rebase는 해시를 바꾸므로 이미 push한 브랜치는 일반 push가 거부됩니다.
여기서 `--force` 를 쓰면 그 사이 동료가 올린 커밋을 **말없이 지웁니다.**

```text
git push --force              무조건 덮어쓴다. 동료 커밋이 사라진다.
git push --force-with-lease   내가 아는 원격 상태(origin/브랜치)와 실제가 같을 때만 덮어쓴다.
                              다르면 거부한다. 강제 push 가 필요할 때의 기본값.
```

## 상황 만들기

실제 원격 대신 로컬 bare 저장소를 origin으로 씁니다.

```bash
mkdir -p /home/git/lab/hard/07 && cd /home/git/lab/hard/07
git init -q --bare -b main origin.git
git clone -q ./origin.git work

cd work
git config user.name "나"; git config user.email me@example.com
printf 'print("app")\n' > app.py
git add -A && git commit -q -m "chore: c1 초기 커밋"
printf 'def core(): return 1\n' > core.py
git add -A && git commit -q -m "feat: c2 코어"
git push -q -u origin main

git switch -qc featureA
printf 'FORMAT = "%%s"\n' > log_format.py
git add -A && git commit -q -m "feat: A-1 로그 포맷"
printf 'def rotate(): pass\n' > log_rotate.py
git add -A && git commit -q -m "feat: A-2 로그 회전"
git push -q -u origin featureA

git switch -qc featureB
printf 'def count(): return 0\n' > metrics.py
git add -A && git commit -q -m "feat: B-1 지표 수집"
printf 'def view(): return "chart"\n' > metrics_view.py
git add -A && git commit -q -m "feat: B-2 지표 화면"
git push -q -u origin featureB
cd ..

# 동료의 작업 폴더
git clone -q ./origin.git other
git -C other config user.name "동료"
git -C other config user.email teammate@example.com

# 동료가 featureB 에 커밋을 push 하는 상황 재현 스크립트
cat > simulate-other.sh <<'EOF'
#!/usr/bin/env bash
set -e
cd "$(dirname "$0")/other"
git fetch -q origin
git switch -q -C featureB origin/featureB
printf -- '- 동료가 남긴 설계 메모\n' > other.txt
git add other.txt
git commit -q -m "docs: 동료의 메모"
git push -q origin featureB
echo "동료가 featureB 에 'docs: 동료의 메모' 커밋을 push 했습니다."
EOF
chmod +x simulate-other.sh

ls
cd work
git log --oneline --graph --all --decorate
```

```text
* 5e6f7a8 (HEAD -> featureB, origin/featureB) feat: B-2 지표 화면
* 4d5e6f7 feat: B-1 지표 수집
* 3c4d5e6 (origin/featureA, featureA) feat: A-2 로그 회전
* 2b3c4d5 feat: A-1 로그 포맷
* 1a2b3c4 (origin/main, main) feat: c2 코어
* 0a1b2c3 chore: c1 초기 커밋
```

`featureB` 가 `featureA` 위에 쌓여 있고, 셋 다 origin에 push된 상태입니다.

## 1. featureB 만 main 위로 옮기기

```bash
git rebase --onto main featureA featureB
```

```text
Successfully rebased and updated refs/heads/featureB.
```

```bash
git log --oneline --graph --all --decorate
```

```text
* 9a8b7c6 (HEAD -> featureB) feat: B-2 지표 화면
* 8f7e6d5 feat: B-1 지표 수집
| * 5e6f7a8 (origin/featureB) feat: B-2 지표 화면       <- 서버는 아직 옛 상태
| * 4d5e6f7 feat: B-1 지표 수집
| * 3c4d5e6 (origin/featureA, featureA) feat: A-2 로그 회전
| * 2b3c4d5 feat: A-1 로그 포맷
|/
* 1a2b3c4 (origin/main, main) feat: c2 코어
* 0a1b2c3 chore: c1 초기 커밋
```

```bash
git log --oneline main..featureB
ls
```

```text
9a8b7c6 feat: B-2 지표 화면
8f7e6d5 feat: B-1 지표 수집        <- A-1, A-2 가 없다

app.py  core.py  metrics.py  metrics_view.py     <- log_*.py 도 없다
```

성공입니다. 내 로컬 브랜치는 `main` 바로 위에 붙었습니다.

## 2. 일반 push 가 거부되는 것 확인

```bash
git push origin featureB
```

```text
To ./origin.git
 ! [rejected]        featureB -> featureB (non-fast-forward)
error: failed to push some refs to './origin.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart.
```

**거부 메시지를 꼭 읽으세요.** `non-fast-forward` = "서버 것이 내 것의 조상이 아니다".
Git은 항상 원인과 다음 할 일을 알려줍니다.

## 3. 안전한 강제 push

```bash
git push --force-with-lease origin featureB
```

```text
 + 5e6f7a8...9a8b7c6 featureB -> featureB (forced update)
```

성공했습니다. `+` 표시가 강제 갱신을 뜻합니다.

```bash
git log --oneline --graph --all --decorate
```

```text
origin/featureB 가 내 커밋을 가리킨다.
```

## 4. 동료가 그 브랜치에 커밋한 상황 만들기

```bash
cd ..
bash simulate-other.sh
cd work
```

```text
동료가 featureB 에 'docs: 동료의 메모' 커밋을 push 했습니다.
```

나는 아직 이 사실을 모릅니다.

```bash
git log origin/featureB --oneline
```

```text
9a8b7c6 feat: B-2 지표 화면        <- 내가 마지막으로 본 서버 상태 (옛 정보)
```

## 5. 모른 채 커밋하고 다시 강제 push

```bash
printf 'def summary(): return {}\n' > metrics_sum.py
git add metrics_sum.py
git commit -q -m "feat: B-3 마무리"
git push --force-with-lease origin featureB
```

```text
To ./origin.git
 ! [rejected]        featureB -> featureB (stale info)
error: failed to push some refs to './origin.git'
```

**`stale info` — 이것이 이 문서의 핵심 장면입니다.**

```text
내가 아는 origin/featureB 는 9a8b7c6 인데, 실제 서버는 그 뒤로 움직였다.
--force-with-lease 는 그 불일치를 감지하고 거부했다.
--force 를 썼다면 동료의 커밋이 조용히 사라졌을 것이다.
```

이 거부는 고마운 거부입니다.

## 6. 동료 커밋을 살려서 정리

```bash
git fetch origin
git log origin/featureB --oneline
```

```text
1b2c3d4 docs: 동료의 메모          <- 동료 커밋을 확인했다
9a8b7c6 feat: B-2 지표 화면
8f7e6d5 feat: B-1 지표 수집
```

```bash
git log --oneline --graph --all --decorate
```

내 커밋(B-3)을 동료 커밋 위로 옮깁니다.

```bash
git rebase origin/featureB
git log --oneline -4
```

```text
7a8b9c0 feat: B-3 마무리           <- 동료 커밋 위로 옮겨졌다
1b2c3d4 docs: 동료의 메모
9a8b7c6 feat: B-2 지표 화면
8f7e6d5 feat: B-1 지표 수집
```

이제 fast-forward이므로 강제가 필요 없습니다.

```bash
git push origin featureB
```

```text
   1b2c3d4..7a8b9c0  featureB -> featureB      <- + 표시가 없다 = 일반 push
```

## 스스로 확인

```bash
git log origin/featureB --oneline
```

```text
7a8b9c0 feat: B-3 마무리
1b2c3d4 docs: 동료의 메모          <- 동료 커밋이 살아있다
9a8b7c6 feat: B-2 지표 화면
8f7e6d5 feat: B-1 지표 수집
```

```bash
git log origin/featureB --oneline | grep 'A-1\|A-2' || echo "featureA 커밋 없음 OK"
git merge-base main featureB                    # main 의 최신 커밋과 같아야 한다
git rev-parse main                              # 위와 비교
git rev-parse featureB origin/featureB          # 두 해시가 같다
git status -sb                                  # ahead/behind 없음
ls                                              # log_*.py 가 없다
```

## 더 엄격한 방법

`--force-with-lease` 는 원격 추적 브랜치를 기준으로 판단합니다. 그래서 함정이 하나 있습니다.

```text
git fetch 직후에 --force-with-lease 를 쓰면
origin/featureB 가 이미 동료 커밋으로 갱신되어 있어서 그대로 덮어쓸 수 있다.
```

더 안전한 방법:

```bash
# 내가 아는 해시를 명시한다
git push --force-with-lease=featureB:9a8b7c6 origin featureB

# 또는 (Git 2.30+) "가져온 것을 실제로 내 브랜치에 반영했는지" 까지 확인
git push --force-if-includes --force-with-lease origin featureB
```

기본값으로 설정해 두면 좋습니다.

```bash
git config --global push.useForceIfIncludes true
```

`--force` 를 아예 못 쓰게 막는 방법도 있습니다.

```bash
git config --global alias.fpush "push --force-with-lease"
```

## 공유 브랜치를 rebase 해야 한다면

```text
1. 팀에 먼저 알린다 (이 단계를 빼면 기술적으로 옳아도 사고다)
2. 그 브랜치에서 작업 중인 사람이 없는지 확인한다
3. rebase 후 --force-with-lease 로 push
4. 동료에게 대응 방법을 알린다:
     git fetch origin
     git reset --hard origin/<브랜치>     (로컬 작업이 없을 때)
     또는 git rebase origin/<브랜치>       (로컬 커밋이 있을 때)
```

main 같은 기본 브랜치는 GitHub의 브랜치 보호로 강제 push를 아예 금지하는 것이 정석입니다(hard/08).

## 자주 하는 실수

```text
거부되자 반사적으로 --force 를 쓴다 -> 동료 작업이 사라진다. 팀에서 신뢰를 잃는 가장 빠른 길이다.
stale info 를 오류로 오해한다 -> 보호 장치가 동작한 것이다. fetch 후 확인하면 된다.
rebase --onto 인자 순서를 헷갈린다 -> <새기준> <제외할 지점> <옮길 브랜치> 순서.
공유 브랜치를 예고 없이 rebase 한다 -> 팀 전체가 충돌 지옥에 빠진다.
```

## 방금 배운 개념

```text
git rebase --onto <새기준> <제외지점> <브랜치>   특정 구간의 커밋만 다른 곳으로 옮긴다.
non-fast-forward 거부 = 서버에 내가 모르는 커밋이 있다.
--force-with-lease   내가 아는 원격 상태와 실제가 같을 때만 덮어쓴다. stale info 로 막아준다.
--force-if-includes  가져온 것을 실제로 반영했는지까지 확인한다 (Git 2.30+).
동료 커밋을 발견하면 fetch -> rebase -> 일반 push 로 정리한다.
```

## 다음 단계와 연결

로컬 훅은 `--no-verify` 로, 강제 push는 습관으로 우회됩니다.
**강제할 수 있는 곳은 서버**입니다. 마지막 문서는 CI와 브랜치 보호입니다.

→ [08. GitHub Actions CI와 브랜치 보호](08-actions-ci.md)

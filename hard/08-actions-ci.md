# 08. GitHub Actions CI와 브랜치 보호 [GitHub]

## 이번 단계에서 만들 결과

```text
push/PR 마다 테스트를 실행하는 워크플로를 만든다
일부러 실패시켜 PR 에 빨간 X 를 띄우고 로그를 읽는다
고쳐서 초록 체크로 바꾼다
검사를 통과하지 않으면 main 에 병합할 수 없게 만든다
```

## 왜 필요한가

hard/06에서 만든 훅은 이렇게 우회됩니다.

```text
git commit --no-verify
```

hard/07의 강제 push도 습관 하나로 사고가 납니다.

```text
강제할 수 있는 곳은 로컬이 아니라 서버다.
```

GitHub Actions는 push/PR 이벤트마다 워크플로를 실행하고, 결과를 PR의 **상태 검사(status check)** 로 붙입니다.
브랜치 보호 규칙과 묶으면 "검사 통과 없이는 main에 병합 불가"를 만들 수 있습니다.

```text
로컬 훅 = 빠른 1차 방어 (초 단위, 우회 가능)
CI      = 최종 방어     (분 단위, 우회 불가)
둘 다 두는 것이 표준이다.
```

## 준비

easy/06에서 만든 GitHub 저장소를 사용합니다.

```bash
mkdir -p /home/git/lab/hard/08 && cd /home/git/lab/hard/08
git clone git@github.com:<계정>/git-practice.git ci
cd ci
git switch -c feature/ci
```

## 1. 테스트 스크립트 만들기 (일부러 실패하게)

```bash
mkdir -p tests
cat > tests/run.sh <<'EOF'
#!/usr/bin/env bash
set -e
out=$(python3 -c 'print(2+3)')
[ "$out" = "6" ] || { echo "기대값 6, 실제값 $out"; exit 1; }
echo "모든 테스트 통과"
EOF
chmod +x tests/run.sh

bash tests/run.sh; echo "종료코드: $?"
```

```text
기대값 6, 실제값 5
종료코드: 1
```

기대값을 일부러 틀리게 두었습니다. CI가 실패를 잡아내는지 먼저 확인하기 위해서입니다.

```text
CI 의 판정 기준은 종료코드다. 0이면 성공, 그 외는 실패.
set -e 는 중간 명령이 실패하면 즉시 종료하게 만든다.
```

## 2. 워크플로 작성

```bash
mkdir -p .github/workflows
cat > .github/workflows/test.yml <<'EOF'
name: test

on:
  push:
  pull_request:

jobs:
  run-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: 테스트 실행
        run: bash tests/run.sh
EOF
cat .github/workflows/test.yml
```

한 줄씩:

```text
name              Actions 탭에 표시될 워크플로 이름
on: push          push 될 때 실행
on: pull_request  PR 이 열리거나 갱신될 때 실행
jobs.run-tests    작업 이름. 이 이름이 PR 의 상태 검사 이름이 된다
runs-on           실행 환경 (GitHub 가 제공하는 리눅스 가상 머신)
actions/checkout  내 저장소 코드를 그 가상 머신에 내려받는 공식 액션. 거의 항상 첫 줄이다
run               실행할 명령
```

파일 위치는 반드시 `.github/workflows/*.yml` 이어야 합니다.

## 3. push 하고 PR 만들기

```bash
git add tests .github
git commit -m "ci: 테스트 워크플로 추가"
git push -u origin feature/ci
```

출력된 링크로 PR을 만듭니다.

```text
1. base: main  <-  compare: feature/ci
2. 제목: ci: 테스트 워크플로 추가
3. Create pull request
```

## 4. 실패 확인하고 로그 읽기 (중요)

```text
1. PR 화면 하단을 보면 "Some checks were not successful" 와 빨간 X 가 보인다
2. Details 클릭 -> 실패한 스텝(테스트 실행) 클릭
3. 로그를 읽는다
```

```text
Run bash tests/run.sh
기대값 6, 실제값 5
Error: Process completed with exit code 1.
```

```text
CI 로그 읽기는 실무에서 매일 하는 일이다.
"어느 스텝에서" "무슨 출력을 내고" "종료코드 몇으로" 실패했는지 세 가지를 찾으면 된다.
```

Actions 탭에서도 실행 이력을 볼 수 있습니다.

```text
저장소 -> Actions -> test -> 실행 목록
```

## 5. 고쳐서 초록으로 만들기

```bash
sed -i 's/= "6"/= "5"/' tests/run.sh
bash tests/run.sh; echo "종료코드: $?"
```

```text
모든 테스트 통과
종료코드: 0
```

```text
CI 에 올리기 전에 로컬에서 먼저 돌려보는 것이 기본이다. CI 는 확인용이지 시험장이 아니다.
```

```bash
git commit -am "fix: 테스트 기대값 수정"
git push
```

PR 화면을 새로 고치면:

```text
All checks have passed      <- 초록 체크
```

**빨강 → 초록** 을 직접 경험하는 것이 이 문서의 목표입니다.

## 6. 브랜치 보호 설정

이제 검사를 통과하지 않으면 병합할 수 없게 만듭니다.

```text
1. 저장소 -> Settings -> Rules -> Rulesets -> New ruleset -> New branch ruleset
   (또는 Settings -> Branches -> Add branch protection rule)
2. Ruleset Name: protect-main
3. Enforcement status: Active
4. Target branches -> Add target -> Include default branch  (= main)
5. Rules 에서 체크:
      Require a pull request before merging     (main 직접 push 금지)
      Require status checks to pass
        -> 검색창에 run-tests 를 입력해 추가
6. Create
```

권장 추가 옵션:

```text
Block force pushes                   강제 push 금지 (hard/07 사고 방지)
Require branches to be up to date     병합 전 main 최신 상태 반영 강제
Require conversation resolution       리뷰 코멘트 해결 후 병합
Require approvals: 1                  최소 1명 승인 (혼자 실습할 때는 끄는 게 편하다)
```

## 7. 보호가 동작하는지 확인

main에 직접 push를 시도합니다.

```bash
git switch main
printf -- '- 직접 수정\n' >> README.md
git commit -am "docs: 직접 수정"
git push
```

```text
! [remote rejected] main -> main (protected branch hook declined)
```

**서버가 거부합니다.** 로컬 훅과 달리 `--no-verify` 로 우회할 수 없습니다.

```bash
git reset --hard origin/main     # 실습 정리
```

## 8. PR 병합하고 동기화

```text
PR 화면 -> Merge pull request (초록 체크가 있어야 버튼이 활성화된다) -> Confirm -> Delete branch
```

```bash
git switch main
git pull
git log --oneline -3
git fetch --prune
git branch -D feature/ci
ls .github/workflows tests
```

## 스스로 확인

```text
Actions 탭에 실패 1건 + 성공 1건이 남아있다   <- 빨강과 초록을 모두 경험했다
PR 이 Merged 로 닫혀 있다
main 에 .github/workflows/test.yml 과 tests/run.sh 가 있다
main 직접 push 가 거부된다
```

```bash
git log --oneline -1 main
git show HEAD --stat
```

GitHub CLI가 있으면 명령으로도 확인할 수 있습니다.

```bash
# gh run list --limit 5
# gh pr list --state merged
```

## 알아두면 좋은 것

이벤트를 실무형으로 다듬기:

```yaml
on:
  pull_request:
  push:
    branches: [main]
```

```text
push 와 pull_request 를 둘 다 조건 없이 넣으면 같은 커밋에 검사가 두 번 붙는다.
보통 "PR 에서는 항상, push 는 main 만" 으로 쓴다.
```

여러 버전에서 동시에 검사(matrix):

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python: ["3.10", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
      - run: bash tests/run.sh
```

기타:

```text
커밋 메시지에 [skip ci]      그 커밋의 워크플로 실행을 건너뛴다
Actions 탭 -> Re-run jobs   실패한 워크플로 재실행
Secrets                     Settings -> Secrets and variables -> Actions
                            ${{ secrets.MY_TOKEN }} 으로 사용. 로그에 노출되지 않는다
워크플로 파일은 그 브랜치에 있으면 실행된다 (기본 브랜치가 아니어도 된다)
```

## 자주 하는 실수

```text
파일 위치가 틀렸다 -> 반드시 .github/workflows/ 아래여야 한다. .github/workflow (단수) 는 동작하지 않는다.
YAML 들여쓰기를 탭으로 넣는다 -> YAML 은 공백만 허용한다.
스크립트에 실행 권한이 없다 -> bash tests/run.sh 처럼 인터프리터로 실행하면 권한과 무관하다.
로컬 확인 없이 CI 로 시행착오한다 -> 커밋 수십 개가 쌓이고 느리다. 로컬에서 먼저 돌린다.
브랜치 보호를 걸고 상태 검사 이름을 잘못 지정한다 -> 영원히 pending 이 되어 병합이 막힌다.
  (job 이름 또는 실제 표시되는 검사 이름을 그대로 써야 한다)
```

## 방금 배운 개념

```text
.github/workflows/*.yml 이 push/PR 이벤트마다 실행된다.
판정 기준은 종료코드다. 0이면 성공.
actions/checkout 으로 코드를 내려받고 run 으로 명령을 실행한다.
상태 검사 + 브랜치 보호 = 검사 통과 없이는 병합 불가.
브랜치 보호는 서버가 강제하므로 --no-verify 로 우회할 수 없다.
로컬 훅은 1차 방어, CI 는 최종 방어다.
```

## 코스 완주

여기까지 22개 문서를 끝냈습니다. 이제 할 수 있는 일:

```text
커밋을 의도한 단위로 만들고 상황에 맞는 방법으로 되돌린다
충돌을 직접 해결하고, 히스토리를 목적에 맞게 정리한다
PR 로 협업하고, 사고가 나면 복구하고, 원인 커밋을 찾아낸다
실수를 훅과 CI 로 자동으로 막는다
```

다음에 필요한 것은 명령 지식이 아니라 **팀 규칙**입니다.

```text
브랜치 전략      trunk-based (짧은 브랜치 + 빠른 병합) / git-flow (릴리스 브랜치 분리)
커밋 메시지      Conventional Commits (feat/fix/docs/...)
PR 규칙          크기 제한, 리뷰어 수, 병합 방식(squash 통일 등)
릴리스           태그 + Releases + 자동 배포
```

무엇을 택하든 이 코스에서 배운 도구로 구현됩니다.

## 한 번 더 볼 곳

```text
easy/README.md    3단 구조 · 브랜치는 이름표 · 커밋한 것은 복구된다
normal/README.md  push한 커밋의 해시는 바꾸지 않는다
hard/README.md    위험도 지도 (안전 / 조심 / 위험)
```

문서마다 끝에 **방금 배운 개념**과 **자주 하는 실수**가 정리되어 있습니다.
1년 뒤에 다시 볼 때는 그 두 절만 훑어도 됩니다.

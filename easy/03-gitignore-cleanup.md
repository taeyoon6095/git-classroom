# 03. .gitignore와 추적 해제

## 이번 단계에서 만들 결과

```text
.gitignore 로 빌드 산출물과 비밀 파일을 무시하게 만든다
이미 커밋된 그 파일들을, 디스크에는 남긴 채 추적만 해제한다
파일 이름 변경을 Git이 "이름 변경"으로 인식하게 한다
```

## 왜 필요한가

`.gitignore` 에 대한 가장 흔한 오해가 하나 있습니다.

```text
.gitignore 는 "아직 추적되지 않은 파일" 에만 효과가 있다.
이미 커밋된 파일은 .gitignore 에 적어도 계속 추적된다.
```

이미 들어간 파일을 빼려면 `git rm --cached` 로 **추적을 끊어야** 합니다.
빌드 산출물이 계속 커밋에 섞여 diff를 더럽히거나, 실수로 올라간 API 키를 정리해야 할 때 쓰는 명령입니다.

## 상황 만들기

```bash
mkdir -p /home/git/lab/easy/03 && cd /home/git/lab/easy/03
git init -q -b main
mkdir -p src docs build
printf 'print("서비스 시작")\n' > src/main.py
printf '사용 설명서\n\n1. 실행: python src/main.py\n' > docs/guide.txt
printf 'build finished at 10:22\n' > build/output.log
printf '2026-07-01 INFO 서버 시작\n' > app.log
printf 'API_KEY=sk-do-not-commit-1234\n' > secret.env
printf '# 샘플 서비스\n' > README.md
git add -A && git commit -q -m "chore: 초기 커밋(정리 안 된 상태)"
git ls-files
```

```text
README.md
app.log            <- 실행 로그. 커밋되면 안 된다
build/output.log   <- 빌드 산출물. 커밋되면 안 된다
docs/guide.txt
secret.env         <- API 키. 절대 커밋되면 안 된다
src/main.py
```

`git ls-files` 는 **추적 중인 파일 목록**입니다. 정리 전후로 비교하기 좋습니다.

## 1. .gitignore 만들기

```bash
cat > .gitignore <<'EOF'
build/
*.log
secret.env
EOF
git add .gitignore
cat .gitignore
```

`.gitignore` 자체도 **커밋해야** 합니다. 커밋하지 않으면 나만 적용되고 팀원에게는 아무 효과가 없습니다.

규칙 문법:

```text
build/     폴더 전체 (뒤에 / 를 붙이면 폴더만)
*.log      확장자가 .log 인 모든 파일
secret.env 파일 이름 그대로
!keep.log  ! 로 시작하면 예외 (무시하지 않음)
docs/*.tmp 특정 폴더 아래만
```

## 2. 효과가 없는 것을 확인하기

무시 규칙을 적었으니 로그 파일은 이제 안 보여야 할 것 같습니다. 확인해 봅니다.

```bash
echo '2026-07-01 INFO 요청 처리' >> app.log
git status -s
```

```text
A  .gitignore
 M app.log      <- .gitignore 에 *.log 를 적었는데도 여전히 보인다
```

이미 추적 중인 파일이므로 `.gitignore` 가 통하지 않습니다.

**이것이 이 단계의 핵심 장면입니다.**

## 3. 추적만 해제하기

```bash
git rm --cached -r build
git rm --cached app.log secret.env
```

```text
rm 'build/output.log'
rm 'app.log'
rm 'secret.env'
```

파일이 지워진 것처럼 보이지만 디스크에는 그대로 있습니다. 반드시 확인하세요.

```bash
ls -a
cat secret.env
```

```text
API_KEY=sk-do-not-commit-1234     <- 파일은 살아있다
```

```text
--cached 를 빼면 (git rm secret.env) 디스크에서도 지워진다. 이 차이가 중요하다.
폴더는 -r 이 필요하다.
```

## 4. 이름 바꾸기

```bash
git mv docs/guide.txt docs/GUIDE.md
git status -s
```

```text
R  docs/guide.txt -> docs/GUIDE.md     <- R = renamed
D  app.log
D  build/output.log
D  secret.env
A  .gitignore
```

`mv` + `git add` 로 해도 Git이 알아서 rename으로 인식하는 경우가 많지만, `git mv` 를 쓰면 확실합니다.

## 5. 한 커밋으로 정리

```bash
git commit -m "chore: 산출물·비밀파일 추적 해제 및 문서 정리"
git status
```

```text
nothing to commit, working tree clean     <- 무시된 파일은 이제 보이지 않는다
```

## 스스로 확인

추적 목록에서 빠졌는지:

```bash
git ls-files
```

```text
.gitignore
README.md
docs/GUIDE.md
src/main.py
```

파일은 디스크에 남아있는지:

```bash
ls -a
```

무시되고 있는 파일 목록:

```bash
git status --ignored -s
```

어느 규칙 때문에 무시되는지:

```bash
git check-ignore -v app.log
```

```text
.gitignore:2:*.log      app.log
```

## 중요: 추적 해제는 과거를 지우지 않는다

```bash
git log --all --oneline -- secret.env
git show HEAD~1:secret.env
```

```text
API_KEY=sk-do-not-commit-1234     <- 과거 커밋에는 그대로 남아있다
```

```text
추적 해제는 "지금부터 안 본다" 일 뿐이다.
이미 push된 비밀키는 clone 한 사람 모두가 과거 커밋에서 볼 수 있다.
진짜 제거는 히스토리를 다시 써야 한다 -> hard/03
그리고 무엇보다, 유출된 키는 즉시 폐기·재발급하는 것이 1순위다.
```

## 자주 하는 실수

```text
--cached 를 빼서 파일이 디스크에서 사라진다.
폴더에 -r 을 안 붙여서 실패한다.
.gitignore 를 만들었으니 이미 올라간 키가 안전하다고 착각한다.
.gitignore 자체를 커밋하지 않아 팀원에게 적용되지 않는다.
```

## 방금 배운 개념

```text
.gitignore 는 추적되지 않은 파일에만 적용된다.
git rm --cached <파일>   추적만 해제. 디스크 파일은 유지.
git ls-files             지금 추적 중인 파일 목록.
git check-ignore -v      어느 규칙이 이 파일을 무시하는지 알려준다.
git mv                   이름 변경을 rename 으로 기록한다.
추적 해제는 과거 커밋을 건드리지 않는다.
```

## 다음 단계와 연결

여기까지는 "커밋 전"을 다뤘습니다.
다음은 **이미 만들어진 커밋**을 되돌리는 세 가지 방법입니다. 상황에 따라 답이 다릅니다.

→ [04. 커밋 되돌리기 3종](04-undo-three-ways.md)

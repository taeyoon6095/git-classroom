# 02. 스테이지 다루기와 되돌리기

## 이번 단계에서 만들 결과

```text
수정한 파일 3개 중 1개만 골라 커밋한 상태
1개는 수정을 유지한 채 예약만 취소
1개는 수정 자체를 폐기
```

## 왜 필요한가

`git diff` 가 두 종류라는 것을 모르면 반드시 한 번은 이렇게 헤맵니다.

```text
"내가 방금 고친 게 git diff 에 안 보이는데?"
```

이유는 하나입니다. 이미 `add` 해서 스테이지로 넘어갔기 때문입니다.

```text
git diff           작업 폴더  <->  스테이지     (= 아직 add 안 한 변경)
git diff --staged  스테이지   <->  마지막 커밋  (= add 했지만 커밋 안 한 변경)
git diff HEAD      작업 폴더  <->  마지막 커밋  (= 둘 다)
```

그리고 되돌리기도 두 종류입니다. 이름이 비슷해서 사고가 잦습니다.

```text
git restore --staged <파일>   예약만 취소. 파일 내용은 그대로.        복구 가능
git restore <파일>            파일 내용을 커밋 상태로 덮어쓴다.       복구 불가
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/easy/02 && cd /home/git/lab/easy/02
git init -q -b main
printf 'def greet():\n    print("hello")\n' > app.py
printf 'debug: false\nport: 8080\n' > config.yml
printf '# 연습 프로젝트\n\n간단한 인사 프로그램입니다.\n' > README.md
git add -A && git commit -q -m "chore: 프로젝트 초기 설정"

# 세 파일을 수정하고, 그중 둘만 add 해 둔 상태를 만든다
printf 'def greet():\n    print("안녕하세요, Git!")\n' > app.py
printf 'debug: true\nport: 8080\n' > config.yml
printf '# 연습 프로젝트\n\n간단한 인사 프로그램입니다.\nTODO: 이 줄은 실수로 넣은 문장이라 지워질 예정\n' > README.md
git add app.py config.yml
git status -s
```

```text
M  app.py        <- 앞칸 M = 스테이지에 있음
M  config.yml
 M README.md     <- 뒤칸 M = 작업 폴더에만 있음
```

`git status -s` 의 **두 칸**이 각각 스테이지와 작업 폴더입니다. 이 표시를 읽을 수 있으면 절반은 끝났습니다.

## 1. 무엇이 어디에 있는지 눈으로 보기

가장 중요한 단계입니다. 세 명령을 차례로 실행하고 결과를 비교하세요.

```bash
git status
git diff
git diff --staged
```

```text
git diff          -> README.md 의 수정만 보인다
git diff --staged -> app.py, config.yml 의 수정이 보인다
```

같은 저장소인데 보이는 내용이 다릅니다. 비교 대상이 다르기 때문입니다.

## 2. 예약만 취소하기 (내용은 유지)

`config.yml` 은 이번 커밋에 넣지 않기로 했습니다. 수정 내용은 살려야 합니다.

```bash
git restore --staged config.yml
git status -s
```

```text
M  app.py
 M config.yml     <- 뒤칸으로 옮겨졌다. 수정은 그대로 있다
 M README.md
```

확인:

```bash
git diff config.yml
```

```text
-debug: false
+debug: true      <- 수정 내용이 살아있다
```

## 3. 수정 자체를 폐기하기

`README.md` 의 수정은 잘못된 것이었습니다. 파일을 마지막 커밋 상태로 되돌립니다.

```bash
git restore README.md
cat README.md
```

```text
# 연습 프로젝트

간단한 인사 프로그램입니다.
```

TODO 줄이 사라졌습니다.

> 이 명령은 **되돌릴 수 없습니다.** Git이 그 수정을 기록한 적이 없기 때문입니다.
> 실무에서 `git restore <파일>` 은 항상 한 번 더 생각하고 실행하세요.
> 파일명을 빼고 `git restore` 만 치면 전체가 대상이 됩니다. 더 위험합니다.

## 4. 남은 것만 커밋

```bash
git commit -m "feat: 인사말을 한국어로 변경"
```

```text
[main 3c4d5e6] feat: 인사말을 한국어로 변경
 1 file changed, 1 insertion(+), 1 deletion(-)
```

## 스스로 확인

```bash
git log --oneline
git show --name-only --format= HEAD
```

```text
app.py            <- 이것만 커밋되었다
```

```bash
git status -s
```

```text
 M config.yml     <- 수정은 남아있고, 커밋되지 않았다
```

이 상태가 목표입니다.

## 조각 단위로 골라 담기 (한 번 해보기)

파일 하나 안에서도 일부 줄만 골라 add할 수 있습니다. 실무에서 매우 자주 씁니다.

```bash
printf 'def greet():\n    print("안녕하세요, Git!")\n\ndef bye():\n    print("안녕히 가세요")\n' > app.py
git add -p app.py
```

```text
Stage this hunk [y,n,q,a,d,e,p,P,?]?
  y = 담는다   n = 건너뛴다   q = 그만   d = 이 파일의 나머지도 건너뛴다   ? = 도움말
```

변경 덩어리(hunk)가 둘 이상으로 쪼개질 수 있을 때만 `s`(split) 선택지가 함께 나옵니다.
선택지가 기억나지 않으면 `?` 를 누르세요. 각 글자의 뜻을 그 자리에서 보여줍니다.

## 자주 하는 실수

```text
restore 와 restore --staged 를 헷갈려 작업을 날린다. 가장 흔한 사고다.
add 후 파일을 또 고쳤는데 그대로 커밋 -> add 시점 내용만 들어간다. 다시 add 해야 한다.
git diff 가 비었다고 수정이 없다고 판단 -> --staged 를 확인하지 않았을 뿐이다.
```

## 방금 배운 개념

```text
git status -s 의 두 칸 = 앞칸은 스테이지, 뒤칸은 작업 폴더.
git diff           아직 add 하지 않은 변경.
git diff --staged  add 했지만 커밋하지 않은 변경.
git restore --staged <파일>  예약만 취소. 내용은 살아있다.
git restore <파일>           내용을 커밋 상태로 되돌린다. 복구 불가.
git add -p         파일 안에서 일부 줄만 골라 담는다.
```

## 다음 단계와 연결

지금은 "커밋할 것을 고르는" 연습이었습니다.
다음은 애초에 **커밋되면 안 되는 파일**(빌드 산출물, 비밀키)을 다루는 방법입니다.

→ [03. .gitignore와 추적 해제](03-gitignore-cleanup.md)

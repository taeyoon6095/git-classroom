# 05. 브랜치와 빨리감기 병합

## 이번 단계에서 만들 결과

```text
feature/login 브랜치에서 커밋 2개를 만든다
main 으로 돌아가 병합한다 (병합 커밋 없이, 일직선으로)
역할이 끝난 브랜치를 삭제한다
```

## 왜 필요한가

브랜치는 폴더 복사가 아닙니다.

```text
브랜치 = 커밋 하나를 가리키는 이름표 (40바이트 파일 한 개)
```

그래서 만들고 지우는 비용이 사실상 0입니다. "일단 브랜치 따고 시작"이 표준 습관인 이유입니다.

그리고 `main` 이 제자리에 있는 동안 브랜치만 앞으로 나갔다면, 합칠 것이 없습니다.
이름표만 앞으로 옮기면 끝입니다. 이것을 **fast-forward(빨리감기)** 라고 합니다.

## 상황 만들기

```bash
mkdir -p /home/git/lab/easy/05 && cd /home/git/lab/easy/05
git init -q -b main
printf '<h1>쇼핑몰</h1>\n' > index.html
git add -A && git commit -q -m "feat: 메인 페이지 추가"
printf 'body { font-family: sans-serif; }\n' > style.css
git add -A && git commit -q -m "style: 기본 스타일 추가"
git log --oneline --graph --all --decorate
```

```text
* 2b3c4d5 (HEAD -> main) style: 기본 스타일 추가
* 1a2b3c4 feat: 메인 페이지 추가
```

`git log --oneline --graph --all --decorate` 는 이 코스에서 가장 많이 쓰는 명령입니다. 별칭을 만들어 두세요.

```bash
git config --global alias.lg "log --oneline --graph --all --decorate"
git lg
```

## 1. 브랜치 만들고 이동

```bash
git switch -c feature/login
git branch
```

```text
* feature/login
  main
```

`-c` = create. 생성과 이동을 한 번에 합니다. (예전 방식은 `git checkout -b`)

여기서 중요한 관찰:

```bash
git log --oneline
ls
```

```text
커밋 목록도, 파일도 그대로다.
```

브랜치 생성만으로는 **아무것도 복사되지 않습니다.** 이름표 하나가 늘었을 뿐입니다.

```bash
cat .git/refs/heads/feature/login
cat .git/refs/heads/main
```

```text
두 파일의 내용(커밋 해시)이 같다. 같은 커밋을 가리키는 두 이름표다.
cat .git/HEAD 를 보면 지금 어느 이름표에 서 있는지 알 수 있다.
```

## 2. 브랜치에서 커밋 2개 만들기

```bash
printf '<form id="login"></form>\n' > login.html
git add login.html && git commit -q -m "feat: 로그인 화면 추가"

printf 'function validate(){ return true }\n' > login.js
git add login.js && git commit -q -m "feat: 로그인 검증 로직 추가"

git lg
```

```text
* 5e6f7a8 (HEAD -> feature/login) feat: 로그인 검증 로직 추가
* 4d5e6f7 feat: 로그인 화면 추가
* 2b3c4d5 (main) style: 기본 스타일 추가     <- main 은 제자리
* 1a2b3c4 feat: 메인 페이지 추가
```

`main` 이 두 커밋 뒤에 남아 있는 것이 보입니다.

## 3. main 으로 돌아가 보기

```bash
git switch main
ls
```

```text
index.html  style.css     <- login.html, login.js 가 사라졌다
```

파일이 삭제된 것이 아닙니다. `main` 커밋 시점의 모습으로 작업 폴더가 바뀐 것입니다.

```bash
git switch -           # 직전 브랜치로 되돌아가기
ls                     # login 파일들이 돌아왔다
git switch main
```

## 4. 병합 (fast-forward)

```bash
git merge feature/login
```

```text
Updating 2b3c4d5..5e6f7a8
Fast-forward
 login.html | 1 +
 login.js   | 1 +
 2 files changed, 2 insertions(+)
```

`Fast-forward` 라는 단어를 확인하세요. 병합 커밋이 만들어지지 않았습니다.

```bash
git lg
```

```text
* 5e6f7a8 (HEAD -> main, feature/login) feat: 로그인 검증 로직 추가
* 4d5e6f7 feat: 로그인 화면 추가
* 2b3c4d5 style: 기본 스타일 추가
* 1a2b3c4 feat: 메인 페이지 추가
```

두 이름표가 같은 커밋을 가리키고, 히스토리는 일직선입니다.

## 5. 브랜치 삭제

```bash
git branch -d feature/login
git branch
```

```text
Deleted branch feature/login (was 5e6f7a8).
* main
```

`-d` 는 **병합된 브랜치만** 지웁니다. 병합되지 않았으면 Git이 막아줍니다.

```text
-d  안전 삭제 (병합 확인)
-D  강제 삭제 (확인 없이)
```

## 스스로 확인

```bash
git branch                            # main 만 남았다
git rev-list --count HEAD             # 4
git log --merges --oneline            # 아무것도 안 나온다 (= 병합 커밋 없음)
ls                                    # index.html style.css login.html login.js
git status                            # clean
```

`git log --merges` 가 비어 있으면 fast-forward로 병합된 것입니다.

## 실험: 병합 커밋이 생기는 경우

fast-forward가 되지 않는 상황을 직접 만들어 보세요. 다음 문서(normal/01 충돌)의 예습이 됩니다.

```bash
git switch -c feature/banner
printf '<div class="banner">이벤트</div>\n' > banner.html
git add -A && git commit -q -m "feat: 배너 추가"

git switch main
printf '<footer>회사 정보</footer>\n' > footer.html
git add -A && git commit -q -m "feat: 푸터 추가"      # main 도 앞으로 나갔다

git merge --no-edit feature/banner
git lg
```

```text
*   병합 커밋이 생겼다 (부모가 2개)
|\
| * feat: 배너 추가
* | feat: 푸터 추가
|/
```

양쪽이 모두 앞서 나갔으므로 이름표만 옮길 수 없습니다. 그래서 합치는 지점(병합 커밋)이 필요합니다.

```bash
git log -1 --format=%P    # 부모 해시가 2개 출력된다
```

## 자주 하는 실수

```text
브랜치를 만들고 switch 를 안 해서 main 에 커밋한다 -> git branch 로 * 위치를 항상 확인.
브랜치 이름에 공백/한글을 쓴다 -> feature/login 처럼 슬래시로 구분하는 관례를 쓴다.
병합 후 브랜치를 안 지워서 수십 개가 쌓인다 -> 병합 즉시 -d.
-d 가 거부되자 바로 -D 를 쓴다 -> 먼저 git log <브랜치> 로 내용을 확인한다.
```

## 방금 배운 개념

```text
브랜치는 커밋을 가리키는 이름표 파일 하나다. 생성 비용이 없다.
git switch -c <이름>   생성 + 이동.  git switch -  직전 브랜치로.
fast-forward   main 이 제자리였다면 이름표만 앞으로 옮겨 병합이 끝난다.
양쪽이 모두 앞서 있으면 병합 커밋(부모 2개)이 생긴다.
git branch -d 는 병합된 브랜치만 지운다. -D 는 강제.
git log --oneline --graph --all --decorate 가 Git의 지도다.
```

## 다음 단계와 연결

여기까지는 내 컴퓨터 안의 일이었습니다.
다음은 그 저장소를 GitHub 서버에 올립니다. GitHub는 특별한 존재가 아니라 "또 하나의 저장소"입니다.

→ [06. GitHub에 처음 올리기](06-github-first-push.md)

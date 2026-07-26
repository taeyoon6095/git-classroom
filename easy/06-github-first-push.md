# 06. GitHub에 처음 올리기 [GitHub]

## 이번 단계에서 만들 결과

```text
GitHub에 내 저장소가 만들어지고, 커밋 3개가 웹에서 보인다
로컬 main 과 origin/main 이 짝(upstream)으로 등록된다
그 다음부터는 git push 만으로 올라간다
```

## 준비물

```text
GitHub 계정
인증 수단: SSH 키 또는 Personal Access Token
```

인증 수단이 없으면 여기서 먼저 만드세요. 둘 중 **하나만** 하면 됩니다.

### 방법 A. SSH 키 (한 번 등록하면 이후 입력이 없다. 권장)

```bash
ls ~/.ssh/id_ed25519.pub 2>/dev/null || ssh-keygen -t ed25519 -C "you@example.com"
# 저장 위치·암호를 묻습니다. 전부 Enter 로 넘어가도 됩니다.
cat ~/.ssh/id_ed25519.pub
```

출력된 한 줄(`ssh-ed25519 AAAA... you@example.com`)을 전부 복사해서:

```text
GitHub -> 우측 상단 프로필 -> Settings -> SSH and GPG keys
-> New SSH key -> Title 아무거나 -> Key 에 붙여넣기 -> Add SSH key
```

확인:

```bash
ssh -T git@github.com
```

```text
Hi <계정>! You've successfully authenticated, but GitHub does not provide shell access.
```

이 문장이 나오면 성공입니다. 처음 접속 시 `Are you sure you want to continue connecting?` 가 나오면 `yes` 입니다.
저장소 주소는 `git@github.com:<계정>/<저장소>.git` 형태를 씁니다.

### 방법 B. Personal Access Token (HTTPS를 쓸 때)

GitHub는 2021년 8월부터 **계정 비밀번호로는 push할 수 없습니다.** 토큰을 발급해 비밀번호 자리에 넣습니다.

```text
GitHub -> Settings -> Developer settings -> Personal access tokens
-> Tokens (classic) -> Generate new token (classic)
-> Note: git-practice / Expiration: 30 days
-> 권한(scope): repo 만 체크
-> Generate token -> 화면에 한 번만 보이는 토큰(ghp_...)을 복사해 둔다
```

push할 때 물어보면 이렇게 답합니다.

```text
Username: <GitHub 계정>
Password: ghp_... (토큰. 계정 비밀번호가 아니다)
```

매번 묻는 게 번잡하면 저장해 둘 수 있습니다.

```bash
git config --global credential.helper store   # ~/.git-credentials 에 평문 저장됨(개인 PC에서만)
```

저장소 주소는 `https://github.com/<계정>/<저장소>.git` 형태를 씁니다.

## 왜 필요한가

GitHub는 특별한 시스템이 아닙니다.

```text
GitHub = 접근 가능한 곳에 있는 또 하나의 Git 저장소
origin = 그 저장소 주소에 붙이는 관례적인 별명
```

그리고 ref가 세 종류로 구분된다는 것을 이해하면 push/pull이 헷갈리지 않습니다.

```text
main         내 로컬 브랜치.                        내가 커밋할 때 움직인다
origin/main  내가 마지막으로 확인한 서버의 main.     fetch/pull/push 할 때만 움직인다
서버의 main   실제 GitHub 위의 브랜치.               누구든 push하면 움직인다
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/easy/06 && cd /home/git/lab/easy/06
git init -q -b main
printf '# 나의 첫 GitHub 저장소\n\nGit 실습용 저장소입니다.\n' > README.md
git add -A && git commit -q -m "docs: README 추가"
mkdir -p src
printf 'def main():\n    print("안녕하세요")\n\nif __name__ == "__main__":\n    main()\n' > src/app.py
git add -A && git commit -q -m "feat: 실행 스크립트 추가"
printf '__pycache__/\n*.log\n' > .gitignore
git add -A && git commit -q -m "chore: gitignore 추가"
git log --oneline
```

커밋 3개가 있는 로컬 저장소가 준비되었습니다. 아직 원격은 없습니다.

```bash
git remote -v
```

```text
(아무것도 출력되지 않는다)
```

## 1. GitHub에서 빈 저장소 만들기

웹 브라우저에서:

```text
1. github.com 로그인 -> 우측 상단 + -> New repository
2. Repository name: git-practice
3. Public 또는 Private (아무거나)
4. 중요: "Add a README file", ".gitignore", "license" 초기화 옵션은 모두 체크 해제
5. Create repository
```

> **왜 초기화 옵션을 끄나요?** 서버에 커밋이 생기면 내 로컬 커밋과 조상이 달라져 첫 push가 거부됩니다.
> 실수로 체크했다면 이 문서 끝의 "자주 하는 실수"를 보세요.

만든 뒤 화면에 나오는 주소를 복사합니다.

```text
SSH:   git@github.com:<계정>/git-practice.git
HTTPS: https://github.com/<계정>/git-practice.git
```

## 2. 원격 등록

```bash
git remote add origin git@github.com:<계정>/git-practice.git
git remote -v
```

```text
origin  git@github.com:<계정>/git-practice.git (fetch)
origin  git@github.com:<계정>/git-practice.git (push)
```

fetch용과 push용 주소가 각각 보입니다(보통 같습니다).

주소를 잘못 넣었다면 지우지 않고 바꿀 수 있습니다.

```bash
git remote set-url origin <새주소>
```

## 3. upstream 등록 전 상태 확인

```bash
git branch -vv
```

```text
* main 3c4d5e6 chore: gitignore 추가      <- [origin/main] 표시가 없다
```

## 4. 첫 push

```bash
git push -u origin main
```

```text
Enumerating objects: 9, done.
...
To github.com:<계정>/git-practice.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

`-u` (= `--set-upstream`) 가 마지막 줄을 만들어 줍니다. "이 브랜치의 짝은 origin/main" 이라는 등록입니다.

```bash
git branch -vv
```

```text
* main 3c4d5e6 [origin/main] chore: gitignore 추가      <- 짝이 등록되었다
```

```bash
git log --oneline --all --decorate
```

```text
3c4d5e6 (HEAD -> main, origin/main) chore: gitignore 추가     <- 원격 추적 브랜치가 함께 보인다
```

## 5. 웹에서 확인

브라우저에서 저장소를 새로 고치면 파일과 커밋 3개가 보입니다.

```text
Code 탭      -> README.md, src/app.py, .gitignore
커밋 수 클릭 -> 커밋 3개의 메시지와 작성자
```

## 6. 두 번째 push는 옵션 없이

```bash
printf '\n- 첫 push 완료\n' >> README.md
git commit -am "docs: push 기록 추가"
git push
```

`-u` 로 짝을 등록해 뒀으므로 인자가 필요 없습니다.
`git commit -am` 은 "추적 중인 파일의 수정을 add하면서 커밋"입니다(새 파일은 포함되지 않습니다).

## 스스로 확인

```bash
git remote -v                                  # origin 이 등록되어 있다
git branch -vv                                 # [origin/main] 표시가 있다
git log --oneline --all --decorate -1          # HEAD -> main, origin/main 이 같은 커밋
git status -sb                                 # ## main...origin/main  (ahead/behind 없음)
```

`ahead`/`behind` 표시가 없으면 로컬과 서버가 같은 상태입니다.

```bash
git ls-remote origin
```

```text
서버에 있는 ref 목록을 직접 확인할 수 있다.
```

## 자주 하는 실수

```text
README 포함으로 저장소를 만들어 push가 거부된다
  -> 서버에 내가 모르는 커밋이 있기 때문. 아래 중 하나로 해결한다.
     git pull --rebase origin main   (서버 커밋 위로 내 커밋을 올린다. 이 방법을 권한다)
     또는 GitHub에서 저장소를 지우고 빈 저장소로 다시 만든다
  -> 참고: 그냥 git pull 을 쓰면 "refusing to merge unrelated histories" 가 난다.
     서로 다른 뿌리에서 시작한 히스토리라서 그렇다. --rebase 를 쓰거나
     git pull --allow-unrelated-histories origin main 으로 합친다.

HTTPS로 push할 때 비밀번호가 안 먹는다
  -> GitHub는 2021년부터 비밀번호 인증을 폐지했다. Personal Access Token 을 비밀번호 자리에 넣는다.

Permission denied (publickey)
  -> SSH 키가 GitHub에 등록되지 않았다. ssh -T git@github.com 으로 진단한다.

git push 만 했는데 "no upstream branch" 오류
  -> 첫 push 는 git push -u origin <브랜치> 로 짝을 등록해야 한다.
```

## 방금 배운 개념

```text
GitHub는 또 하나의 저장소이고, origin 은 그 주소의 별명이다.
git remote add / set-url / -v   원격 주소를 등록·변경·확인한다.
git push -u origin main         첫 push + upstream(짝) 등록.
origin/main 은 "내가 마지막으로 확인한 서버 상태" 를 가리키는 원격 추적 브랜치다.
git status -sb 의 ahead/behind 로 로컬과 서버의 차이를 읽는다.
```

## 다음 단계와 연결

지금은 내가 올리기만 했습니다.
실제 협업에서는 **남이 올린 것을 받아야** 합니다. 그때 fetch와 pull의 차이를 모르면 사고가 납니다.

→ [07. clone · fetch · pull 왕복](07-fetch-and-pull.md)

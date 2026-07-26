# 07. clone · fetch · pull 왕복 [GitHub]

## 이번 단계에서 만들 결과

```text
같은 저장소를 두 폴더에 두고, 한쪽에서 올린 것을 다른 쪽에서 받는다
fetch 직후에는 내 브랜치가 움직이지 않는 것을 눈으로 확인한다
받을 내용을 미리 확인한 뒤 pull 한다
```

## 왜 필요한가

```text
git fetch  서버 -> origin/main 만 갱신한다. 내 main 은 그대로. 언제 해도 안전하다.
git pull   fetch + merge. 내 main 이 움직인다.
```

이 차이를 모르면 이런 사고가 납니다.

```text
"pull 했더니 갑자기 병합 커밋이 생겼다"
"pull 했더니 충돌이 났는데 뭐가 들어온 건지 모르겠다"
```

권장 습관은 이것입니다.

```text
fetch -> 무엇이 들어올지 확인 -> pull (또는 merge/rebase 를 직접 선택)
```

## 준비

easy/06에서 만든 GitHub 저장소를 계속 사용합니다. 06을 먼저 끝내세요.

```bash
mkdir -p /home/git/lab/easy/07 && cd /home/git/lab/easy/07
```

## 1. 동료가 서버에 직접 커밋한 상황 만들기

**GitHub 웹에서** 직접 수정합니다. (실무에서도 오타 수정 정도는 웹에서 합니다)

```text
1. git-practice 저장소 -> README.md 클릭
2. 연필 아이콘(Edit) 클릭
3. 아래 줄을 추가
      웹에서 수정: 동료의 변경
4. Commit changes
```

이제 서버에는 내 로컬에 없는 커밋이 하나 있습니다.

## 2. clone 하기

```bash
git clone git@github.com:<계정>/git-practice.git cloned
cd cloned
```

```text
Cloning into 'cloned'...
remote: Enumerating objects: 12, done.
...
```

clone은 `.git` 을 통째로 복사합니다. 그래서 히스토리 전체가 함께 옵니다.

```bash
git log --oneline
git remote -v
git branch -vv
```

```text
웹에서 만든 커밋까지 들어와 있다.
origin 이 자동 등록되어 있다.
main 의 upstream 도 자동 설정되어 있다. (clone 은 push -u 가 필요 없다)
```

## 3. clone한 쪽에서 커밋하고 push

```bash
mkdir -p docs
printf -- '- clone 실습 노트\n' > docs/note.md
git add docs/note.md
git commit -m "docs: 실습 노트 추가"
git push
```

이제 서버에는 내 06 폴더가 모르는 커밋이 **둘**입니다(웹 수정 + 이 커밋).

## 4. fetch 만 해보기 (핵심 단계)

06 폴더로 이동합니다.

```bash
cd /home/git/lab/easy/06
git log --oneline -1
```

```text
자기가 마지막으로 만든 커밋만 보인다. 서버 상황을 아직 모른다.
```

fetch:

```bash
git fetch
```

```text
remote: Enumerating objects: 8, done.
...
   3c4d5e6..9a8b7c6  main       -> origin/main
```

마지막 줄을 읽으세요. **`origin/main` 만 갱신되었습니다.**

```bash
git status -sb
```

```text
## main...origin/main [behind 2]      <- 내가 2개 뒤처져 있다
```

```bash
git log --oneline --graph --all --decorate
```

```text
* 9a8b7c6 (origin/main) docs: 실습 노트 추가
* 8f7e6d5 웹에서 수정: 동료의 변경
* 3c4d5e6 (HEAD -> main) docs: push 기록 추가      <- 내 main 은 제자리다
```

내 `main` 은 움직이지 않았습니다. 이것이 fetch입니다.

받을 내용만 골라 보기:

```bash
git log HEAD..origin/main --oneline
```

```text
9a8b7c6 docs: 실습 노트 추가
8f7e6d5 웹에서 수정: 동료의 변경
```

내용까지 미리 보기:

```bash
git diff HEAD..origin/main
```

```text
A..B 는 "B에는 있고 A에는 없는" 이라는 뜻이다. 코드 리뷰 전에 자주 쓴다.
```

## 5. 이제 반영하기

```bash
git pull --ff-only
```

```text
Updating 3c4d5e6..9a8b7c6
Fast-forward
 README.md     | 1 +
 docs/note.md  | 1 +
```

`--ff-only` 는 "빨리감기만 허용, 병합 커밋을 만들 상황이면 차라리 실패하라"는 옵션입니다.
예상 못한 병합 커밋을 막아주므로 기본으로 삼을 만합니다.

```bash
git status -sb
git log --oneline -3
cat README.md
ls docs
```

```text
## main...origin/main       <- behind 표시가 사라졌다
두 변경이 모두 들어와 있다
```

아예 기본 설정으로 두려면:

```bash
git config --global pull.ff only
```

## 스스로 확인

```bash
# 06 폴더에서
git status -sb                                  # ahead/behind 없음
git log --oneline | grep '웹에서 수정'           # 동료 변경이 들어왔다
ls docs/note.md                                 # clone 쪽 변경도 들어왔다

# cloned 폴더에서
cd /home/git/lab/easy/07/cloned
git status -sb                                  # ahead/behind 없음
```

세 곳(서버, 06 폴더, cloned 폴더)이 모두 같은 커밋을 가리키면 성공입니다.

```bash
git rev-parse HEAD origin/main
```

```text
같은 해시가 두 번 출력된다.
```

## pull 이 rebase 를 하게 만들기

내 로컬 커밋이 있는 상태에서 서버에도 커밋이 있으면 병합 커밋이 생깁니다.
일직선을 유지하려면 rebase 방식으로 pull합니다.

```text
git pull --rebase          내 커밋을 서버 커밋 위로 옮겨 붙인다
git config --global pull.rebase true   (항상 이렇게 하고 싶다면)
```

무슨 일이 일어나는지는 normal/02에서 rebase를 배우고 나면 명확해집니다.

## 자주 하는 실수

```text
clone 한 폴더 안에서 또 clone 한다 -> 저장소 안에 저장소가 생겨 혼란해진다. pwd 를 확인한다.
pull 후 원하지 않는 병합 커밋이 생긴다 -> git config --global pull.ff only 로 예방한다.
fetch 를 위험한 명령이라고 생각해 안 쓴다 -> fetch 는 내 브랜치를 건드리지 않는다. 마음껏 써도 된다.
push 가 거부되면 바로 --force 를 쓴다 -> 남의 커밋이 사라진다. fetch 로 먼저 확인한다.
```

## 방금 배운 개념

```text
git clone   .git 을 통째로 복사한다. origin 과 upstream 이 자동 설정된다.
git fetch   origin/<브랜치> 만 갱신한다. 내 브랜치는 그대로. 안전하다.
git pull    fetch + merge. --ff-only / --rebase 로 방식을 고를 수 있다.
git status -sb 의 ahead/behind 로 서버와의 차이를 읽는다.
A..B 표기로 "아직 받지 않은 커밋" 만 골라 볼 수 있다.
```

## 다음 단계와 연결

여기까지가 혼자 쓰는 Git입니다.
다음 레벨은 남과 같은 파일을 동시에 고쳤을 때 벌어지는 일, 즉 **충돌**부터 시작합니다.

→ [normal 레벨 시작](../normal/README.md)

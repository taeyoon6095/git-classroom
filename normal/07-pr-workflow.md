# 07. Pull Request 협업 한 바퀴 [GitHub]

## 이번 단계에서 만들 결과

```text
feature 브랜치 -> push -> PR 생성 -> 리뷰 코멘트 -> 반영 커밋 -> squash merge -> 로컬 정리
실무에서 하루에 몇 번씩 도는 이 흐름을 한 번 완주한다
```

## 왜 필요한가

실무 GitHub 흐름은 거의 항상 이 모양입니다.

```text
main 에서 브랜치 따기
-> 작업하고 커밋
-> push
-> PR 생성
-> 리뷰
-> 병합
-> 브랜치 삭제
-> 로컬 동기화
```

`main` 에 직접 push하지 않는 이유는 셋입니다.

```text
1. 리뷰 없이 들어간 코드가 운영을 깬다
2. 무엇이 왜 바뀌었는지 기록이 남지 않는다
3. CI 검사(hard/08)를 걸 지점이 없다
```

## 준비

easy/06에서 만든 GitHub 저장소를 사용합니다.

```bash
mkdir -p /home/git/lab/normal/07 && cd /home/git/lab/normal/07
git clone git@github.com:<계정>/git-practice.git work
cd work
git log --oneline
```

## 1. 브랜치 따고 작업

```bash
git switch -c feature/coupon

cat > coupon.py <<'EOF'
def apply_coupon(price, rate=0.1):
    return round(price * (1 - rate))
EOF
git add coupon.py
git commit -m "feat: 쿠폰 적용 로직"

mkdir -p docs
printf -- '- apply_coupon(price, rate) 로 할인 금액을 계산합니다.\n' > docs/coupon.md
git add docs/coupon.md
git commit -m "docs: 쿠폰 사용법"

git log --oneline main..HEAD
```

```text
2b3c4d5 docs: 쿠폰 사용법
1a2b3c4 feat: 쿠폰 적용 로직
```

브랜치 이름 관례:

```text
feature/쿠폰-적용    새 기능
fix/로그인-오류      버그 수정
hotfix/결제-장애     운영 긴급 수정
chore/의존성-업데이트 잡일
```

## 2. push 하고 upstream 등록

```bash
git push -u origin feature/coupon
```

```text
remote:
remote: Create a pull request for 'feature/coupon' on GitHub by visiting:
remote:      https://github.com/<계정>/git-practice/pull/new/feature/coupon
remote:
 * [new branch]      feature/coupon -> feature/coupon
```

출력에 PR 생성 링크가 나옵니다. 그대로 열면 편합니다.

## 3. PR 생성

```text
1. 위 링크를 열거나, GitHub 저장소 -> Pull requests -> New pull request
2. base: main   <-   compare: feature/coupon
3. 제목: feat: 쿠폰 적용 로직 추가
4. 본문: 아래 세 가지를 쓴다
      무엇을 바꿨는지
      왜 바꿨는지
      어떻게 확인했는지
5. Create pull request
```

본문 예:

```text
## 무엇을
- apply_coupon(price, rate) 추가
- 사용법 문서 추가

## 왜
- 쿠폰 할인 금액 계산이 각 화면에 흩어져 있어 계산 결과가 달랐음

## 확인
- python3 -c "from coupon import apply_coupon; print(apply_coupon(10000))" -> 9000
```

> 리뷰어는 코드에서 "왜"를 알 수 없습니다. 세 줄이면 충분하니 반드시 쓰세요.

## 4. PR 화면 읽기

세 탭의 역할을 확인하세요.

```text
Conversation    설명, 코멘트, 상태 검사 결과가 시간순으로 쌓인다
Commits         이 PR에 포함된 커밋 목록
Files changed   변경된 파일의 diff. 리뷰는 여기서 한다
```

## 5. 스스로 리뷰하고 반영하기

```text
1. Files changed 탭
2. 코드 줄 번호 옆 + 버튼 클릭
3. 코멘트 작성: "반올림 정책을 문서에 명시해 주세요"
4. Add single comment
```

이제 코멘트를 반영하는 커밋을 추가합니다.

```bash
printf -- '- 반올림 정책: round() 사용\n' >> docs/coupon.md
git commit -am "docs: 반올림 정책 명시"
git push
```

PR 화면을 새로 고치면 **커밋이 자동으로 추가**되어 있습니다.

```text
PR 은 브랜치를 가리킨다. 브랜치에 push 하면 PR 이 자동으로 갱신된다.
PR 을 다시 만들 필요가 없다.
```

## 6. 병합

`Merge pull request` 버튼 옆 화살표를 눌러 방식을 고릅니다.

```text
Create a merge commit   브랜치 커밋 전부 + 병합 커밋 1개.  작업 맥락을 그대로 남긴다
Squash and merge        1개 커밋으로 압축.               커밋이 지저분한 기능 브랜치 (가장 흔함)
Rebase and merge        커밋들을 일직선으로 이어붙인다.    커밋 단위가 이미 깔끔할 때
```

이번에는 **Squash and merge** 를 선택합니다.

```text
1. Squash and merge 클릭
2. 커밋 메시지 정리 (기본값은 PR 제목 + 커밋 목록)
3. Confirm squash and merge
4. Delete branch 클릭 (원격 브랜치 삭제)
```

## 7. 로컬 정리

```bash
git switch main
git pull
git log --oneline -3
```

```text
9a8b7c6 feat: 쿠폰 적용 로직 추가 (#1)     <- 커밋 1개로 압축되어 들어왔다
...
```

내 커밋 3개가 서버에서는 1개가 되었습니다.

```bash
git branch -a
```

```text
* main
  feature/coupon
  remotes/origin/main
  remotes/origin/feature/coupon     <- 웹에서 지웠는데 아직 보인다
```

원격 추적 정보를 정리합니다.

```bash
git fetch --prune
git branch -a
```

```text
* main
  feature/coupon
  remotes/origin/main               <- origin/feature/coupon 이 사라졌다
```

로컬 브랜치 삭제:

```bash
git branch -d feature/coupon
```

```text
error: the branch 'feature/coupon' is not fully merged
```

**거부됩니다. 왜일까요?**

```text
squash merge 는 원격 main 에 새 커밋 1개를 만들었을 뿐이다.
내 로컬 커밋 3개는 그 커밋의 조상이 아니다.
Git 입장에서는 "아직 병합되지 않은 브랜치" 이므로 보호한다.
```

내용이 이미 들어간 것을 확인했으므로 강제 삭제합니다.

```bash
git branch -D feature/coupon
git branch
```

이 질문에 답할 수 있으면 이 문서를 이해한 것입니다.

## 스스로 확인

```bash
git branch                        # main 만
git branch -a                     # origin/feature/coupon 없음
git status -sb                    # ahead/behind 없음
ls coupon.py docs/coupon.md       # 변경이 main 에 들어와 있다
git log --oneline -1              # squash 커밋
```

GitHub 웹에서:

```text
Pull requests -> Closed 탭에 PR 이 Merged 로 남아있다
그 PR 안에 코멘트와 커밋 이력이 영구 보존된다 (이것이 PR 의 진짜 가치)
```

## 실무 팁

```bash
# 리뷰 중 main 이 앞서 나갔을 때 (rebase 로 따라가기)
git fetch origin
git rebase origin/main
git push --force-with-lease        # rebase 했으므로 강제가 필요하다 (hard/07)

# 남의 PR 을 내 로컬에서 확인하기
git fetch origin pull/12/head:pr-12
git switch pr-12
```

PR 크기 기준:

```text
좋은 PR = 한 가지 목적, 변경 400줄 이내, 리뷰 30분 이내
큰 PR 은 리뷰가 안 된다. 리뷰가 안 되면 PR 의 의미가 없다.
```

## 자주 하는 실수

```text
main 에서 바로 작업한다 -> 항상 git switch -c 로 시작하는 습관을 들인다.
PR 본문을 비워 둔다 -> 리뷰어가 의도를 모른다.
리뷰 반영을 새 PR 로 만든다 -> 같은 브랜치에 push 하면 자동 갱신된다.
병합 후 로컬 정리를 안 해 브랜치가 수십 개 쌓인다 -> fetch --prune + branch -d 를 루틴으로.
squash merge 후 -d 가 거부되자 뭔가 잘못됐다고 생각한다 -> 정상이다. -D 를 쓴다.
```

## 방금 배운 개념

```text
PR 은 브랜치를 가리킨다. push 하면 자동 갱신된다.
병합 방식 3가지: merge commit / squash / rebase. 팀 규칙에 따른다.
squash merge 후에는 로컬 브랜치가 -d 로 지워지지 않는다 (-D 를 쓴다).
git fetch --prune 으로 사라진 원격 브랜치의 추적 정보를 정리한다.
PR 의 가치는 병합이 아니라 기록(무엇을 왜 바꿨고 누가 무엇을 지적했는지)에 있다.
```

## 다음 단계와 연결

여기까지가 평소에 쓰는 Git입니다.
다음 레벨은 **사고가 났을 때** 쓰는 도구들입니다. 자주 쓰지 않지만, 그때 못 하면 큰일이 납니다.

→ [hard 레벨 시작](../hard/README.md)

# 06. 태그와 릴리스 표시

## 이번 단계에서 만들 결과

```text
과거 커밋에 v1.0.0, 현재 커밋에 v1.1.0 annotated 태그를 붙인다
lightweight 태그도 붙여 두 종류의 차이를 직접 확인한다
잘못 만든 태그를 삭제한다
```

## 왜 필요한가

```text
브랜치는 커밋이 쌓이면 앞으로 움직인다.
태그는 그 자리에 고정된다.
```

그래서 "고객에게 나간 버전이 정확히 이 커밋"을 표시하는 데 태그를 씁니다.
장애가 났을 때 `v1.0.0` 시점 코드를 즉시 꺼내 볼 수 있고, 릴리스 노트도 태그 사이 커밋 목록으로 만듭니다.

태그는 두 종류입니다.

```text
annotated (-a)   독립된 tag 객체. 만든 사람, 날짜, 메시지, (선택)서명을 담는다.  릴리스에는 이것.
lightweight      커밋을 가리키는 이름만.                                       임시 표시용.
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/normal/06 && cd /home/git/lab/normal/06
git init -q -b main
printf 'items = []\n' > shop.py
git add -A && git commit -q -m "chore: 프로젝트 시작"
printf 'def list_products(): return []\n' > product.py
git add -A && git commit -q -m "feat: 상품 목록"
printf 'def add(item): return True\n' > cart.py
git add -A && git commit -q -m "feat: 장바구니"
printf 'def order(cart): return "ok"\n' > order.py
git add -A && git commit -q -m "feat: 주문"
printf 'def apply(code): return 0.1\n' > coupon.py
git add -A && git commit -q -m "feat: 쿠폰"
git log --oneline
```

```text
5e6f7a8 feat: 쿠폰
4d5e6f7 feat: 주문
3c4d5e6 feat: 장바구니      <- 여기가 v1.0.0 이었다고 가정
2b3c4d5 feat: 상품 목록
1a2b3c4 chore: 프로젝트 시작
```

## 1. 과거 커밋에 annotated 태그

`feat: 장바구니` 커밋의 해시를 확인해 사용합니다.

```bash
CART=$(git log --format='%H' --grep '장바구니')
git tag -a v1.0.0 $CART -m "첫 정식 릴리스"
```

커밋 해시를 직접 써도 됩니다.

```text
git tag -a v1.0.0 3c4d5e6 -m "첫 정식 릴리스"
```

## 2. 현재 커밋에 annotated 태그

```bash
git tag -a v1.1.0 -m "쿠폰 기능 추가"
```

커밋을 생략하면 `HEAD` 에 붙습니다.

## 3. lightweight 태그

```bash
git tag nightly
```

`-a` 도 `-m` 도 없으면 lightweight입니다.

## 4. 두 종류의 차이 확인 (핵심)

목록:

```bash
git tag
git tag -n
```

```text
nightly         feat: 쿠폰                <- 커밋 메시지가 보인다 (자기 메시지가 없다)
v1.0.0          첫 정식 릴리스             <- 태그 메시지가 보인다
v1.1.0          쿠폰 기능 추가
```

객체 타입:

```bash
git cat-file -t v1.0.0
git cat-file -t nightly
```

```text
tag        <- annotated: 독립된 태그 객체다
commit     <- lightweight: 커밋을 직접 가리키는 이름일 뿐이다
```

내용:

```bash
git show v1.0.0 | head -20
```

```text
tag v1.0.0
Tagger: 이름 <mail>
Date:   ...

첫 정식 릴리스

commit 3c4d5e6...      <- 태그 객체 정보 뒤에 커밋이 이어진다
```

```bash
git cat-file -p v1.0.0
```

```text
object 3c4d5e6...
type commit
tag v1.0.0
tagger 이름 <mail> ...

첫 정식 릴리스
```

**태그 객체가 커밋을 가리키는 구조**가 그대로 보입니다.

## 5. 현재 위치를 태그로 표현

```bash
git describe --tags
```

```text
v1.1.0
```

커밋을 하나 더 만들고 다시 실행해 보세요.

```bash
printf 'def review(): return []\n' > review.py
git add -A && git commit -q -m "feat: 리뷰"
git describe --tags
```

```text
v1.1.0-1-g9a8b7c6
```

읽는 법:

```text
v1.1.0     가장 가까운 태그
-1-        그 태그 이후 커밋 1개
g9a8b7c6   현재 커밋 (g = git)
```

빌드 산출물에 버전을 새길 때 실무에서 이 값을 그대로 씁니다.

## 6. 릴리스 노트 재료 만들기

```bash
git log v1.0.0..v1.1.0 --oneline
```

```text
5e6f7a8 feat: 쿠폰
4d5e6f7 feat: 주문
```

```bash
git log v1.1.0..HEAD --oneline      # 다음 릴리스에 나갈 것
git diff v1.0.0 v1.1.0 --stat       # 변경 규모
```

## 7. 태그 삭제 연습

```bash
git tag v0.9.0 HEAD~4
git tag
git tag -d v0.9.0
git tag
```

```text
Deleted tag 'v0.9.0' (was 1a2b3c4)
```

## 8. 태그 시점 코드 보기

```bash
git switch --detach v1.0.0
ls
```

```text
cart.py  product.py  shop.py      <- order.py, coupon.py 가 없다 (당시 모습)
```

```text
detached HEAD 상태다. 브랜치가 아니라 커밋을 직접 보고 있다.
여기서 커밋하면 이름표가 없어 잃어버리기 쉽다.
```

돌아옵니다.

```bash
git switch main
```

## 스스로 확인

```bash
git tag                              # nightly, v1.0.0, v1.1.0 (v0.9.0 없음)
git cat-file -t v1.0.0               # tag
git cat-file -t nightly              # commit
git rev-parse v1.0.0^{commit}        # v1.0.0 이 가리키는 커밋 해시
git log --oneline --decorate -6      # 태그가 히스토리에 표시된다
```

## 원격에 올리기

```text
태그는 git push 로 올라가지 않는다. 별도로 올려야 한다.
```

```bash
git push origin v1.0.0        # 태그 하나만 (권장)
git push origin --tags        # 전부
git push origin --delete v0.9.0   # 원격 태그 삭제
```

원격이 없는 실습 폴더에서는 실행되지 않습니다. easy/06 저장소에서 시험해 보세요.

GitHub Releases는 이 태그를 기준으로 만들어집니다.

```text
GitHub -> Releases -> Draft a new release -> 태그 선택 -> 노트 작성 -> Publish
```

## 버전 번호 관례 (Semantic Versioning)

```text
v<major>.<minor>.<patch>

major  기존 사용법이 깨지는 변경
minor  기능 추가 (하위 호환)
patch  버그 수정

v1.2.3-rc.1  릴리스 후보
v1.2.3+build.5  빌드 메타데이터
```

## 자주 하는 실수

```text
git push 만 하고 태그가 안 올라간 것을 모른다 -> 태그는 별도 push.
이미 배포된 태그를 -f 로 이동시킨다 -> 남의 로컬과 어긋난다. 새 버전 태그를 만든다.
릴리스에 lightweight 태그를 쓴다 -> 누가 언제 만들었는지 기록이 남지 않는다. -a 를 쓴다.
태그 이름에 v 를 붙이는지 안 붙이는지 팀 안에서 섞인다 -> 규칙을 하나로 정한다.
```

## 방금 배운 개념

```text
git tag -a <이름> [커밋] -m "메시지"   annotated 태그. 릴리스용.
git tag <이름>                        lightweight 태그. 임시용.
git cat-file -t 로 tag / commit 을 구분해 두 종류를 확인할 수 있다.
git describe --tags   현재 위치를 "태그-커밋수-해시" 로 표현한다.
git log <태그>..<태그> 로 릴리스 노트 재료를 만든다.
태그는 push 로 자동 전송되지 않는다.
```

## 다음 단계와 연결

혼자 브랜치를 다루는 기술은 다 배웠습니다.
마지막은 실무에서 하루에 몇 번씩 하는 흐름, Pull Request입니다.

→ [07. Pull Request 협업 한 바퀴](07-pr-workflow.md)

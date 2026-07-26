# Git Classroom

Git과 GitHub를 실습으로 배우는 코스입니다.

읽고 외우는 순서가 아닙니다.
저장소를 직접 만들고, 일부러 망가뜨리고, 되돌리면서 익힙니다.

## 최종 결과물

이 과정을 끝내면 아래를 직접 할 수 있어야 합니다.

```text
1. 커밋을 의도한 단위로 만들고, 잘못된 커밋을 상황에 맞는 방법으로 되돌린다
2. 브랜치를 따고 병합하고, 충돌을 직접 해결한다
3. GitHub에 올리고 Pull Request로 협업한다
4. 사고가 났을 때 reflog로 복구하고, bisect로 원인 커밋을 찾는다
5. 훅과 GitHub Actions로 실수를 자동으로 막는다
```

## 구조

```text
/home/git/
├── easy/     README.md + 01~07   혼자 쓰는 Git 기본기
├── normal/   README.md + 01~07   브랜치 전략과 협업
├── hard/     README.md + 01~08   히스토리 수술과 자동화
└── lab/      실습으로 만드는 저장소가 여기 생긴다
```

## 순서

```text
easy -> normal -> hard
```

## 바로 시작

```bash
cd /home/git
cat easy/README.md
cat easy/01-repo-and-commit.md
```

## 학습 방식

각 문서는 같은 순서로 진행합니다.

```text
1. 이번 단계에서 만들 결과 확인
2. 왜 이 단계가 필요한지 이해
3. 상황 만들기 (문서의 bash 블록을 그대로 붙여넣는다)
4. 직접 명령 실행하기
5. 스스로 확인하기 (기대 출력과 비교)
6. 방금 쓴 명령이 어떤 개념인지 정리
7. 다음 단계와 어떻게 이어지는지 확인
```

문서 안의 **상황 만들기** 블록은 "사고가 난 저장소"를 만드는 코드입니다.
읽지 않고 그대로 붙여넣어도 됩니다. 배우는 부분은 그 다음입니다.

## 레벨

easy — 혼자 쓰는 Git 기본기

```text
저장소를 만들고 커밋한다.
스테이지를 다루고 잘못된 변경을 되돌린다.
브랜치를 따고 병합한다.
GitHub에 처음 올린다.
```

normal — 브랜치 전략과 협업

```text
충돌을 직접 해결한다.
rebase로 히스토리를 정리한다.
stash, cherry-pick, tag를 쓴다.
Pull Request로 한 바퀴 돈다.
```

hard — 히스토리 수술과 자동화

```text
reflog로 잃어버린 커밋을 복구한다.
bisect로 버그를 만든 커밋을 찾는다.
히스토리에서 비밀키를 완전히 제거한다.
worktree, submodule, 훅, GitHub Actions를 쓴다.
```

## 실습 폴더

문서는 `easy/`, `normal/`, `hard/` 에 있고, 직접 만드는 저장소는 여기에 둡니다.

```text
/home/git/lab/<레벨>/<번호>
```

예를 들어 easy 01은 `/home/git/lab/easy/01` 에서 실습합니다.
각 문서의 **상황 만들기** 블록이 이 폴더를 자동으로 만듭니다.

망가뜨려도 괜찮습니다. 폴더를 지우고 상황 만들기 블록을 다시 붙여넣으면 처음 상태로 돌아옵니다.

```bash
rm -rf /home/git/lab/easy/01     # 처음부터 다시 하고 싶을 때
```

## 시작 전 준비

Git 사용자 정보를 한 번만 설정합니다. 이게 없으면 첫 커밋부터 거부됩니다.

```bash
git config --global user.name  "이름"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "nano"
```

확인:

```bash
git --version
git config --global --list
```

편집기가 vim이면 저장·종료는 `Esc` 후 `:wq` 입니다. 이것 때문에 막히는 사람이 많으므로 위에서 `nano`로 바꿔두길 권합니다.

사고를 줄여주는 설정도 함께 해두면 좋습니다.

```bash
git config --global pull.ff only            # pull 이 예상 못한 병합 커밋을 만들지 않게
git config --global rerere.enabled true     # 같은 충돌 해결을 기억해 재사용
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.st "status -sb"
```

GitHub 계정이 필요한 문서는 제목에 `[GitHub]` 표시가 있습니다.

```text
easy/06, easy/07, normal/07, hard/08
```

SSH 키 또는 토큰 준비 방법은 `easy/06-github-first-push.md` 안에 있습니다.

## 시작하기 전에 알아둘 것 세 가지

이 세 문장만 이해하면 코스의 절반은 끝납니다. 자세한 설명은 각 문서에 있습니다.

```text
1. 작업 폴더 --add--> 스테이지 --commit--> 저장소
   add 는 저장이 아니라 "다음 커밋에 넣겠다" 는 예약이다.

2. 브랜치는 폴더 복사가 아니라 커밋을 가리키는 이름표(파일 한 줄)다.
   그래서 만들고 지우는 비용이 사실상 0이다.

3. 커밋한 것은 웬만해선 복구된다(reflog). 커밋하지 않은 것만 진짜로 사라진다.
   그러니 실습에서는 마음껏 망가뜨려도 된다.
```

## 막혔을 때

명령을 더 치기 전에 이 세 개를 먼저 보세요. Git은 대부분 다음에 할 일을 직접 알려줍니다.

```bash
git status                                   # 지금 어떤 상태인가
git log --oneline --graph --all --decorate   # 히스토리 지도
git reflog                                   # 내가 최근에 뭘 했나 (복구의 출발점)
```

그리고 각 문서 끝의 **자주 하는 실수** 절에 그 단계에서 실제로 자주 나는 사고가 정리되어 있습니다.

되돌리기가 헷갈릴 때:

```text
add 취소, 내용은 유지          git restore --staged <파일>
파일 수정 폐기 (복구 불가)      git restore <파일>
마지막 커밋 메시지·내용 수정     git commit --amend
커밋 취소, 변경은 남기기        git reset --soft HEAD~1
커밋과 변경 전부 폐기           git reset --hard HEAD~1
이미 push한 커밋 되돌리기       git revert <커밋>
다 날렸는데 복구               git reflog -> git reset --hard <해시>
병합·rebase 중단               git merge --abort / git rebase --abort
강제 push 가 필요할 때          git push --force-with-lease
```

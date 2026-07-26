# hard: 히스토리 수술과 자동화

hard는 "매일 쓰는 명령"이 아닙니다.

```text
1년에 몇 번, 하지만 그때 못 하면 큰일 나는 것들
```

그리고 대부분이 **되돌리기 어려운 작업**이라, 미리 연습해 둔 사람만 실전에서 손이 움직입니다.

## 이 레벨의 전제

```text
1. 커밋한 것은 웬만해선 복구된다 (01)          -> 그러니 겁내지 말 것
2. 커밋하지 않은 것은 복구되지 않는다           -> 위험한 작업 전에 커밋하거나 브랜치를 만들어 둘 것
3. 히스토리를 다시 쓰면 모든 해시가 바뀐다      -> 공유 저장소라면 사람 문제가 먼저다
                                                 (공지 -> 실행 -> 재clone 안내)
```

## 결과물

```text
reflog 로 되살린 커밋과 브랜치
bisect 로 찾아낸 범인 커밋
히스토리에서 완전히 제거된 비밀키
동시에 열린 두 작업 폴더 (worktree)
커밋을 막아주는 훅과, 병합을 막아주는 CI
```

## 순서

1. [01. reflog로 잃어버린 작업 복구](01-reflog-rescue.md)
2. [02. bisect로 버그 커밋 찾기](02-bisect-hunt.md)
3. [03. 히스토리에서 비밀키 완전 제거](03-remove-secret-history.md)
4. [04. worktree로 브랜치 두 개 동시에 열기](04-worktree-parallel.md)
5. [05. submodule로 외부 저장소 물리기](05-submodule-link.md)
6. [06. 훅으로 실수 막기](06-hooks-guard.md)
7. [07. rebase --onto와 안전한 강제 push](07-force-push-safely.md)
8. [08. GitHub Actions CI와 브랜치 보호 \[GitHub\]](08-actions-ci.md)

## 실습 폴더

```text
/home/git/lab/hard/<번호>
```

03, 07은 되돌리기 어려운 명령을 씁니다. 반드시 실습 폴더에서만 연습하세요.

## 위험도 지도

```text
안전 (언제든)      status  log  diff  show  fetch  branch  tag  stash  reflog  bisect
조심 (로컬 한정)    reset --hard   commit --amend   rebase   restore   clean -fd
위험 (공유 후)      push --force   filter-repo   공유 브랜치 rebase
```

## 막혔을 때

각 문서 끝의 **자주 하는 실수** 절을 먼저 보세요. 그리고 순서는 항상 같습니다.

```text
git status                                   지금 어떤 상태인가 (Git이 다음 할 일을 알려준다)
git log --oneline --graph --all --decorate   히스토리 지도
git reflog                                   내가 최근에 뭘 했나 (사고 복구의 출발점)
```

## 끝낸 뒤에

이제 필요한 것은 명령 지식이 아니라 **팀 규칙**입니다.
브랜치 전략, 커밋 메시지 컨벤션, PR 크기, 리뷰 문화 — 무엇을 택하든 이 코스에서 배운 도구로 구현됩니다.

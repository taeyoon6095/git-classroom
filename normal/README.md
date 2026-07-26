# normal: 브랜치 전략과 협업

easy가 "혼자 쓰는 Git"이었다면, normal은 **남과 같은 저장소를 쓰는 Git**입니다.

여기서 배우는 것은 명령이 아니라 **판단**입니다.

```text
merge 냐 rebase 냐
브랜치를 통째로 병합할까, 커밋 하나만 가져올까
커밋을 그대로 올릴까, 정리해서 올릴까
```

## 이 레벨을 지배하는 한 문장

```text
이미 push해서 남이 받아간 커밋의 해시는 바꾸지 않는다.
```

`rebase`, `rebase -i`, `commit --amend`, `cherry-pick` 은 모두 **새 커밋을 만드는(해시가 바뀌는)** 명령입니다.
내 로컬 브랜치에 쓰면 유용한 정리 도구, 공유 브랜치에 쓰면 팀 전체의 사고입니다.
이 경계를 몸에 익히는 것이 normal의 목적입니다.

## 결과물

```text
직접 해결한 병합 충돌
rebase 로 일직선으로 정리한 히스토리
어지러운 커밋 5개를 의미 단위 2개로 압축한 기록
Pull Request 를 만들고 리뷰하고 병합한 경험
```

## 순서

1. [01. 병합 충돌 해결](01-merge-conflict-fix.md)
2. [02. rebase로 히스토리 정리](02-rebase-linear.md)
3. [03. 대화형 rebase로 커밋 다듬기](03-rebase-interactive.md)
4. [04. stash로 급한 일 먼저 처리](04-stash-hotfix.md)
5. [05. cherry-pick으로 급한 수정만 이식](05-cherry-pick-one.md)
6. [06. 태그와 릴리스 표시](06-tag-and-release.md)
7. [07. Pull Request 협업 한 바퀴 \[GitHub\]](07-pr-workflow.md)

## 실습 폴더

```text
/home/git/lab/normal/<번호>
```

## 다음 단계

```text
../hard/README.md
```

# 05. submodule로 외부 저장소 물리기

## 이번 단계에서 만들 결과

```text
독립된 라이브러리 저장소를 app 의 libs/logger 경로에 서브모듈로 붙인다
부모 저장소가 파일이 아니라 "커밋 해시 하나(gitlink)" 만 저장하는 것을 확인한다
라이브러리를 업데이트하고, 부모에도 그 변경을 커밋한다 (두 단계)
서브모듈까지 함께 clone 한다
```

## 왜 필요한가

```text
사내 공통 라이브러리를 여러 프로젝트가 함께 쓴다
그 라이브러리는 독립적으로 버전 관리되어야 한다
하지만 각 프로젝트는 "검증된 특정 버전" 에 고정되어야 한다
```

복사해 넣으면 업데이트를 놓치고, 별도 관리하면 버전이 어긋납니다.
서브모듈은 "다른 저장소를 **특정 커밋에 고정**해서 내 저장소의 한 경로에 붙이는" 기능입니다.

핵심은 이것입니다.

```text
부모 저장소는 그 폴더의 파일을 저장하지 않는다.
커밋 해시 하나(gitlink, 파일 모드 160000)만 저장한다.
```

## 실습 환경 주의

```text
Git 2.38.1 이후 보안 패치로 로컬 경로(file 전송)를 통한 서브모듈 작업이 기본 차단된다.
실습에서는 -c protocol.file.allow=always 를 붙인다.
실제 https/ssh 주소에는 필요 없다.
```

## 상황 만들기

```bash
mkdir -p /home/git/lab/hard/05 && cd /home/git/lab/hard/05
mkdir -p lib-logger app

# 독립된 라이브러리 저장소
cd lib-logger
git init -q -b main
printf 'def info(msg):\n    print("[INFO]", msg)\n' > logger.py
printf '# lib-logger\n' > README.md
git add -A && git commit -q -m "feat: info 로거"
cd ..

# 라이브러리를 쓸 애플리케이션 저장소
cd app
git init -q -b main
printf 'print("app start")\n' > main.py
git add -A && git commit -q -m "chore: 앱 초기 커밋"
cd ..

ls
```

```text
app  lib-logger        <- 서로 독립된 두 저장소
```

## 1. 서브모듈 추가

```bash
cd app
git -c protocol.file.allow=always submodule add ../lib-logger libs/logger
```

```text
Cloning into '/home/git/lab/hard/05/app/libs/logger'...
done.
```

```bash
git status -s
```

```text
A  .gitmodules
A  libs/logger
```

두 개가 추가되었습니다.

## 2. 구조 확인 (이 문서의 핵심)

```bash
cat .gitmodules
```

```text
[submodule "libs/logger"]
	path = libs/logger
	url = ../lib-logger
```

`.gitmodules` 는 "어느 경로에 어느 저장소를 붙였는지"의 명세입니다. 이 파일은 커밋됩니다.

```bash
git ls-files -s libs/logger
```

```text
160000 8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e 0	libs/logger
```

**`160000`** 이 gitlink입니다. 일반 파일은 `100644`, 실행 파일은 `100755`, 폴더(tree)는 `040000` 입니다.
즉 Git은 이 경로에 **커밋 해시 하나**를 적어둔 것입니다.

```bash
git submodule status
```

```text
 8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e libs/logger (heads/main)
```

앞의 기호를 기억하세요.

```text
(없음)  기록된 커밋과 일치
-       초기화되지 않음 (내용이 비어있다)
+       기록된 커밋과 다름 (서브모듈이 다른 커밋에 있다)
U       충돌
```

커밋합니다.

```bash
git commit -q -m "chore: 로거 서브모듈 추가"
git show --stat HEAD
```

```text
 .gitmodules   | 3 +++
 libs/logger   | 1 +      <- 파일 내용이 아니라 한 줄(해시)만 들어갔다
```

파일 개수를 비교해 보세요.

```bash
git ls-files | head
```

```text
.gitmodules
libs/logger        <- logger.py 가 목록에 없다. 부모는 내용을 모른다
main.py
```

## 3. 라이브러리에 새 기능 추가

```bash
cd ../lib-logger
cat >> logger.py <<'EOF'

def warn(msg):
    print("[WARN]", msg)
EOF
git commit -q -am "feat: warn 로거 추가"
git log --oneline
```

이 시점에 `app` 쪽은 아직 옛 커밋에 고정되어 있습니다.

```bash
cd ../app
grep -c def libs/logger/logger.py
```

```text
1        <- 아직 info 만 있다
```

## 4. 서브모듈 포인터 올리기 (두 단계)

### 4-1. 서브모듈 안에서 원하는 커밋으로 이동

```bash
git -C libs/logger fetch origin
git -C libs/logger merge origin/main
grep -c def libs/logger/logger.py
```

```text
2        <- warn 이 들어왔다
```

한 번에 하는 방법도 있습니다.

```bash
# git submodule update --remote libs/logger
```

### 4-2. 부모 저장소에서 그 변경을 커밋

```bash
git status -s
```

```text
 m libs/logger        <- 소문자 m = 서브모듈 내부가 변경됨
```

```bash
git diff
```

```text
-Subproject commit 8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e
+Subproject commit 9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b
```

부모의 diff는 **파일 내용이 아니라 커밋 해시의 변화**로 보입니다.

```bash
git add libs/logger
git commit -q -m "chore: 로거 업데이트"
git submodule status
```

```text
두 단계가 필요한 이유:
서브모듈 커밋은 라이브러리 저장소의 일이고,
"우리 앱이 어느 버전을 쓰는가" 는 부모 저장소의 일이다.
4-2 를 잊으면 동료는 여전히 옛 버전을 받는다.
```

## 5. 서브모듈까지 함께 clone

```bash
cd ..
git -c protocol.file.allow=always clone --recurse-submodules app app-clone
```

```text
Cloning into 'app-clone'...
Submodule 'libs/logger' (...) registered for path 'libs/logger'
Cloning into '.../app-clone/libs/logger'...
```

```bash
grep def app-clone/libs/logger/logger.py
```

```text
def info(msg):
def warn(msg):        <- 최신 내용이 들어왔다
```

## 6. --recurse-submodules 없이 clone하면?

```bash
git clone -q app app-clone2
ls app-clone2/libs/logger
```

```text
(비어있다)
```

**빈 폴더입니다.** 실무에서 가장 자주 겪는 함정입니다.

```bash
cd app-clone2
git -c protocol.file.allow=always submodule update --init --recursive
ls libs/logger
cd ..
```

```text
git submodule update --init --recursive 로 나중에 채울 수 있다.
아예 기본으로 켜두려면:
git config --global submodule.recurse true
```

## 스스로 확인

```bash
cd app
git ls-files -s libs/logger | grep 160000     # gitlink 확인
git log --oneline                             # 서브모듈 추가 + 로거 업데이트 커밋
git submodule status                          # 앞에 기호 없음 = 일치
grep -c def libs/logger/logger.py             # 2
grep def ../app-clone/libs/logger/logger.py   # info, warn
```

## 서브모듈 제거 (3단계)

```bash
# git submodule deinit -f libs/logger      # 1. 작업 트리에서 해제
# git rm libs/logger                       # 2. 추적 제거 (.gitmodules 도 함께 정리됨)
# rm -rf .git/modules/libs/logger          # 3. 내부 저장소 삭제
# git commit -m "chore: 로거 서브모듈 제거"
```

세 단계를 다 해야 깨끗하게 지워집니다. 이것도 서브모듈이 번거롭다고 하는 이유 중 하나입니다.

## 서브모듈이 맞는 선택일까

```text
서브모듈이 적합한 경우
- 소스를 직접 수정하며 함께 개발하는 사내 공통 코드
- 패키지 매니저가 없는 언어/환경
- 특정 커밋에 정확히 고정해야 하는 경우

대안을 검토할 경우
- npm / pip / maven 등 패키지 매니저가 있다  -> 그쪽이 훨씬 편하다
- 히스토리를 합쳐도 된다                     -> git subtree
- 여러 모듈을 한 저장소에서 관리하고 싶다      -> monorepo
```

```text
서브모듈의 진짜 비용은 명령이 아니라 팀원이다.
clone 후 빈 폴더, 업데이트 누락, 분리된 PR 등으로 매번 누군가 막힌다.
쓰기로 결정했다면 README 에 clone 방법을 반드시 적어두자.
```

## 자주 하는 실수

```text
--recurse-submodules 없이 clone 하고 빌드 실패의 원인을 못 찾는다.
서브모듈에서 커밋만 하고 부모에서 커밋하지 않는다 -> 동료는 옛 버전을 받는다.
부모에서 서브모듈 폴더 안 파일을 직접 수정하고 부모에 커밋하려 한다 -> 서브모듈 저장소에서 커밋해야 한다.
서브모듈 안에서 detached HEAD 상태로 커밋한다 -> 브랜치를 먼저 체크아웃한다.
```

## 방금 배운 개념

```text
git submodule add <주소> <경로>   서브모듈을 붙인다. .gitmodules 와 gitlink 가 생긴다.
gitlink = 파일 모드 160000. 부모는 커밋 해시 하나만 저장한다.
git submodule status 의 기호: (없음) 일치 / - 미초기화 / + 불일치.
업데이트는 두 단계다: 서브모듈에서 이동 -> 부모에서 커밋.
clone --recurse-submodules 또는 submodule update --init --recursive.
```

## 다음 단계와 연결

지금까지는 사람이 조심해서 하는 일들이었습니다.
다음은 그 조심을 **자동화**합니다. 커밋 자체를 막는 훅부터 시작합니다.

→ [06. 훅으로 실수 막기](06-hooks-guard.md)

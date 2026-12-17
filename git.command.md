# Git 명령어 레퍼런스

> 기준 버전: **git 2.52** (Windows). 자세한 옵션은 `git <명령> -h`(요약) 또는 `git help <명령>`(전체 문서)으로 확인하세요.

---

## 0. 핵심 개념

```
작업 폴더(Working Dir) --add--> 스테이징(Index) --commit--> 로컬 저장소(Repo) --push--> 원격 저장소(Remote)
                      <------------------ checkout / restore ------------------   <--fetch/pull--
```

| 용어 | 의미 |
|---|---|
| Working Directory | 실제로 파일을 편집하는 폴더 |
| Staging Area (Index) | 다음 커밋에 들어갈 변경을 모아 두는 곳 |
| Commit | 스냅샷 1개 (고유 해시 ID를 가짐) |
| Branch | 커밋을 가리키는 움직이는 포인터 |
| HEAD | 현재 체크아웃한 위치 (보통 현재 브랜치) |
| Remote (`origin`) | GitHub 등 원격 저장소의 별칭 |

---

## 1. 설치 확인 · 초기 설정

```powershell
git --version

git config --global user.name  "이름"
git config --global user.email "이메일@example.com"
git config --global init.defaultBranch main      # 새 저장소 기본 브랜치를 main으로
git config --global core.autocrlf true           # Windows 줄바꿈(CRLF) 자동 변환
git config --global core.quotepath false         # 한글 파일명이 \354\240... 로 깨지지 않게
git config --global core.editor "code --wait"    # 커밋 메시지 편집기를 VS Code로

git config --list --show-origin                  # 전체 설정과 설정 파일 위치 확인
git config user.email                            # 특정 값 확인
```

> `--global`은 사용자 전체, 옵션 없이 쓰면 현재 저장소에만 적용됩니다.

---

## 2. 저장소 만들기 · 복제

| 명령 | 설명 |
|---|---|
| `git init` | 현재 폴더를 Git 저장소로 초기화 (`.git` 생성) |
| `git init myproj` | 새 폴더를 만들고 초기화 |
| `git clone <URL>` | 원격 저장소 복제 |
| `git clone <URL> 폴더명` | 지정한 폴더 이름으로 복제 |
| `git clone --depth 1 <URL>` | 최신 커밋만 얕게 복제 (빠름) |
| `git clone -b dev <URL>` | 특정 브랜치로 복제 |

---

## 3. 상태 확인 · 변경 내용 보기

| 명령 | 설명 |
|---|---|
| `git status` | 변경/스테이징/추적 안 된 파일 확인 |
| `git status -s` | 짧은 형식 (`M` 수정, `A` 추가, `??` 미추적) |
| `git diff` | 작업 폴더 vs 스테이징 (아직 add 안 한 변경) |
| `git diff --staged` | 스테이징 vs 마지막 커밋 (커밋될 내용) |
| `git diff HEAD` | 작업 폴더 vs 마지막 커밋 (전체 변경) |
| `git diff main..dev` | 두 브랜치 비교 |
| `git diff --stat` | 파일별 변경 줄 수 요약 |
| `git diff --word-diff` | 단어 단위 비교 (문서 수정 시 유용) |

---

## 4. 스테이징 · 커밋

| 명령 | 설명 |
|---|---|
| `git add 파일` | 특정 파일 스테이징 |
| `git add .` | 현재 폴더 이하 모든 변경 스테이징 |
| `git add -A` | 저장소 전체 변경(삭제 포함) 스테이징 |
| `git add -p` | 변경을 조각(hunk) 단위로 골라서 스테이징 |
| `git commit -m "메시지"` | 커밋 |
| `git commit -am "메시지"` | 추적 중인 파일을 add + commit (새 파일은 제외) |
| `git commit --amend` | 마지막 커밋 수정 (메시지/누락 파일) ⚠️ push 전에만 |
| `git commit --amend --no-edit` | 메시지는 그대로 두고 파일만 추가 |
| `git rm 파일` | 파일 삭제 + 스테이징 |
| `git rm --cached 파일` | Git 추적만 중지 (파일은 남김) |
| `git mv 이전 새이름` | 파일 이동/이름 변경 |

---

## 5. 되돌리기

| 상황 | 명령 |
|---|---|
| 작업 폴더의 수정 취소 (add 전) | `git restore 파일` |
| 스테이징 취소 (add 취소) | `git restore --staged 파일` |
| 파일을 특정 커밋 상태로 복원 | `git restore --source=<커밋> 파일` |
| 마지막 커밋 취소, 변경은 스테이징에 유지 | `git reset --soft HEAD~1` |
| 마지막 커밋 취소, 변경은 작업 폴더에 유지 | `git reset HEAD~1` (= `--mixed`) |
| 마지막 커밋과 변경 내용까지 완전히 삭제 ⚠️ | `git reset --hard HEAD~1` |
| 이미 push한 커밋을 되돌리는 새 커밋 생성 | `git revert <커밋>` |
| 추적 안 된 파일 삭제 (미리 보기) | `git clean -n` |
| 추적 안 된 파일·폴더 삭제 ⚠️ | `git clean -fd` |

> **원칙:** 이미 push해서 다른 사람과 공유한 커밋은 `reset` 대신 `revert`를 쓰세요.
> 실수로 `reset --hard`를 했다면 `git reflog`로 이전 위치를 찾아 복구할 수 있습니다 (12절).

---

## 6. 커밋 기록 보기

| 명령 | 설명 |
|---|---|
| `git log` | 전체 기록 |
| `git log --oneline` | 한 줄 요약 |
| `git log --oneline --graph --all` | 모든 브랜치를 그래프로 |
| `git log -5` | 최근 5개 |
| `git log -p 파일` | 파일의 변경 내용과 함께 |
| `git log --stat` | 커밋별 변경 파일 요약 |
| `git log --author="이름"` | 작성자로 필터 |
| `git log --since="2 weeks ago"` | 기간으로 필터 |
| `git log --grep="fix"` | 커밋 메시지 검색 |
| `git log -S "함수명"` | 코드에 해당 문자열이 추가/삭제된 커밋 검색 |
| `git show <커밋>` | 특정 커밋의 상세 내용 |
| `git show <커밋>:파일` | 특정 커밋 시점의 파일 내용 |
| `git blame 파일` | 줄마다 마지막으로 수정한 커밋/작성자 |
| `git shortlog -sn` | 작성자별 커밋 수 |

> 커밋 지정 방법: `HEAD`(현재), `HEAD~1`(1개 전), `HEAD~3`(3개 전), 해시 앞 7자리(`a1b2c3d`), 브랜치/태그 이름

---

## 7. 브랜치

| 명령 | 설명 |
|---|---|
| `git branch` | 로컬 브랜치 목록 (`*` = 현재) |
| `git branch -a` | 원격 브랜치 포함 목록 |
| `git branch -v` | 각 브랜치의 마지막 커밋과 함께 |
| `git branch 이름` | 브랜치 생성 (이동은 안 함) |
| `git switch 이름` | 브랜치 이동 |
| `git switch -c 이름` | 생성 + 이동 |
| `git switch -` | 직전 브랜치로 이동 |
| `git branch -m 새이름` | 현재 브랜치 이름 변경 |
| `git branch -d 이름` | 브랜치 삭제 (병합된 경우만) |
| `git branch -D 이름` | 강제 삭제 ⚠️ |
| `git branch --merged` | 현재 브랜치에 병합된 브랜치 목록 |

> `git checkout`은 브랜치 이동과 파일 복원을 모두 하는 옛 명령입니다. 지금은 역할이 분리된 `git switch`(브랜치)와 `git restore`(파일)를 권장합니다.

---

## 8. 병합 · 리베이스

| 명령 | 설명 |
|---|---|
| `git merge dev` | `dev`를 현재 브랜치에 병합 |
| `git merge --no-ff dev` | 항상 병합 커밋을 남김 |
| `git merge --squash dev` | `dev`의 변경을 한 덩어리로 스테이징 (커밋은 직접) |
| `git merge --abort` | 충돌 난 병합 취소 |
| `git rebase main` | 현재 브랜치의 커밋을 `main` 끝으로 옮겨 붙임 |
| `git rebase --continue` | 충돌 해결 후 계속 |
| `git rebase --abort` | 리베이스 취소 |
| `git rebase -i HEAD~3` | 최근 3개 커밋 정리 (합치기/순서 변경/메시지 수정) |
| `git cherry-pick <커밋>` | 다른 브랜치의 특정 커밋만 가져오기 |

### 충돌(conflict) 해결 순서

```powershell
git status                 # 충돌 파일 확인 (both modified)
# 파일을 열어 <<<<<<< / ======= / >>>>>>> 구간을 정리
git add 충돌파일
git commit                 # merge인 경우
git rebase --continue      # rebase인 경우
```

> ⚠️ 이미 push한 브랜치는 rebase하지 마세요 (기록이 바뀌어 동료의 저장소와 어긋남).

---

## 9. 원격 저장소 (GitHub 등)

| 명령 | 설명 |
|---|---|
| `git remote -v` | 원격 저장소 목록 |
| `git remote add origin <URL>` | 원격 저장소 연결 |
| `git remote set-url origin <URL>` | 원격 주소 변경 |
| `git remote remove origin` | 원격 연결 해제 |
| `git fetch` | 원격 변경을 받아오기만 함 (병합 안 함) |
| `git fetch --prune` | 원격에서 삭제된 브랜치 정리 |
| `git pull` | fetch + merge |
| `git pull --rebase` | fetch + rebase (기록을 깔끔하게) |
| `git push` | 현재 브랜치를 원격에 업로드 |
| `git push -u origin main` | 첫 push + 추적 브랜치 설정 (이후엔 `git push`만) |
| `git push origin --delete 브랜치` | 원격 브랜치 삭제 |
| `git push --force-with-lease` | 안전한 강제 push ⚠️ (`--force`보다 권장) |
| `git branch -u origin/main` | 현재 브랜치의 추적 대상 설정 |

### 처음 GitHub에 올리기

```powershell
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/<사용자>/<저장소>.git
git push -u origin main
```

---

## 10. 임시 저장 (stash)

| 명령 | 설명 |
|---|---|
| `git stash` | 현재 변경을 임시 저장하고 작업 폴더를 깨끗하게 |
| `git stash -u` | 추적 안 된 파일까지 저장 |
| `git stash push -m "메모"` | 메모와 함께 저장 |
| `git stash list` | 저장 목록 |
| `git stash show -p stash@{0}` | 저장된 내용 보기 |
| `git stash pop` | 최근 것을 꺼내 적용하고 목록에서 삭제 |
| `git stash apply stash@{1}` | 적용만 하고 목록에는 유지 |
| `git stash drop stash@{0}` | 삭제 |
| `git stash clear` | 전체 삭제 ⚠️ |

---

## 11. 태그 (버전 표시)

| 명령 | 설명 |
|---|---|
| `git tag` | 태그 목록 |
| `git tag v1.0` | 가벼운 태그 |
| `git tag -a v1.0 -m "릴리스 1.0"` | 주석 태그 (권장) |
| `git tag -a v0.9 <커밋>` | 과거 커밋에 태그 |
| `git push origin v1.0` | 태그 1개 push |
| `git push --tags` | 모든 태그 push |
| `git tag -d v1.0` | 로컬 태그 삭제 |
| `git push origin --delete v1.0` | 원격 태그 삭제 |

---

## 12. 문제 해결 · 복구

| 명령 | 설명 |
|---|---|
| `git reflog` | HEAD가 이동한 모든 기록 (삭제된 커밋 복구용) |
| `git reset --hard HEAD@{2}` | reflog에서 찾은 위치로 복구 |
| `git switch -c 복구 <해시>` | 잃어버린 커밋으로 새 브랜치 만들기 |
| `git bisect start` → `bad` / `good <커밋>` | 버그가 생긴 커밋을 이진 탐색 |
| `git fsck --lost-found` | 연결이 끊긴 객체 찾기 |

---

## 13. `.gitignore`

저장소 루트에 `.gitignore` 파일을 만들어 추적하지 않을 파일을 지정합니다.

```gitignore
# Python
__pycache__/
*.pyc
.venv/
.ipynb_checkpoints/

# 데이터 · 모델 (용량이 큰 파일)
*.pt
*.pth
data/*.csv

# 비밀 정보 — 절대 커밋하지 말 것
.env
*.key

# OS / 편집기
.DS_Store
Thumbs.db
.vscode/settings.json
```

| 명령 | 설명 |
|---|---|
| `git check-ignore -v 파일` | 어떤 규칙 때문에 무시되는지 확인 |
| `git rm -r --cached .` 후 `git add .` | `.gitignore`를 나중에 추가했을 때 이미 추적 중인 파일 정리 |

> ⚠️ API 키 같은 비밀 정보를 한 번이라도 커밋해서 push했다면, 커밋을 지워도 기록에 남습니다. **키를 즉시 폐기하고 새로 발급**하세요.

---

## 14. 편리한 별칭 (alias)

```powershell
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.sw switch
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "restore --staged"
```

사용 예: `git st`, `git lg`, `git unstage 파일`

---

## 15. 기타 유용한 명령

| 명령 | 설명 |
|---|---|
| `git grep "문자열"` | 추적 중인 파일에서 검색 |
| `git worktree add ../hotfix hotfix` | 같은 저장소의 다른 브랜치를 별도 폴더에 체크아웃 |
| `git archive -o code.zip HEAD` | 현재 커밋을 zip으로 내보내기 |
| `git submodule update --init --recursive` | 서브모듈 받아오기 |
| `git lfs install` / `git lfs track "*.pt"` | 대용량 파일을 Git LFS로 관리 (별도 설치 필요) |
| `git maintenance start` | 백그라운드 저장소 최적화 예약 |

---

## 16. 자주 쓰는 작업 흐름

### 기능 브랜치로 작업하기

```powershell
git switch main
git pull                          # 최신 상태로
git switch -c feature/login       # 기능 브랜치 생성
# ... 작업 ...
git add .
git commit -m "Add login form"
git push -u origin feature/login  # 원격에 올린 뒤 GitHub에서 Pull Request 생성
```

### 병합 후 정리

```powershell
git switch main
git pull
git branch -d feature/login
git fetch --prune
```

---

## 17. 위험한 명령 요약 ⚠️

| 명령 | 위험 |
|---|---|
| `git reset --hard` | 커밋 안 한 변경이 사라짐 |
| `git clean -fd` | 추적 안 된 파일이 영구 삭제됨 (휴지통에도 없음) |
| `git push --force` | 원격의 다른 사람 커밋을 덮어쓸 수 있음 → `--force-with-lease` 사용 |
| `git rebase` (push한 브랜치) | 공유된 기록이 바뀜 |
| `git commit --amend` (push 후) | 위와 같음 |
| `git branch -D` | 병합 안 된 커밋을 가진 브랜치 삭제 |
| `git stash clear` / `drop` | 임시 저장한 작업 삭제 |

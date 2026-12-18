# uv 명령어 레퍼런스

> 기준 버전: **uv 0.13** (Windows). 자세한 옵션은 `uv <명령> --help` 또는 `uv help <명령>`으로 확인하세요.
> 공식 문서: <https://docs.astral.sh/uv/>

uv는 Rust로 만든 **매우 빠른 파이썬 패키지·프로젝트 관리자**입니다. `pip`, `venv`, `pip-tools`, `pyenv`, `pipx`, `poetry`가 하던 일을 하나로 합쳤습니다.

---

## 0. 핵심 개념

```
pyproject.toml  --lock-->  uv.lock  --sync-->  .venv (가상환경)
 (원하는 패키지)          (정확한 버전 고정)     (실제 설치된 패키지)
```

| 파일·폴더 | 의미 | Git 커밋 |
|---|---|---|
| `pyproject.toml` | 프로젝트 정보와 의존성 목록 (사람이 편집) | O |
| `uv.lock` | 모든 패키지의 정확한 버전·해시 (uv가 관리, 직접 수정 X) | O |
| `.venv/` | 프로젝트 가상환경 | X (`.gitignore`) |
| `.python-version` | 프로젝트에서 쓸 파이썬 버전 | O |

- `uv add`, `uv run`, `uv sync`는 **lock 파일과 .venv를 자동으로 최신 상태로 맞춥니다.** 가상환경을 직접 활성화하지 않아도 됩니다.

---

## 1. 설치 · 업데이트

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
# 또는
winget install --id=astral-sh.uv -e
pip install uv

uv --version              # 버전 확인
uv self update            # uv 자체 업데이트 (설치 스크립트로 설치한 경우)
uv help                   # 명령 목록
```

---

## 2. 프로젝트 만들기

```powershell
uv init                   # 현재 폴더를 프로젝트로 (pyproject.toml, main.py, .python-version 생성)
uv init myproj            # 새 폴더 myproj 생성
uv init --lib mylib       # 라이브러리(패키지) 구조 (src/ 레이아웃)
uv init --app --package myapp   # 설치 가능한 앱 (CLI 진입점 포함)
uv init --python 3.12     # 파이썬 버전 지정
uv init --bare            # pyproject.toml만 생성
```

---

## 3. 의존성 관리 (add / remove)

```powershell
uv add requests                       # 패키지 추가 (pyproject + lock + .venv 모두 반영)
uv add "langchain>=1.7" openai        # 버전 조건, 여러 개 동시에
uv add "fastapi[standard]"            # extras 포함
uv add --dev pytest ruff              # 개발용 의존성 (dependency-groups.dev)
uv add --group notebook ipykernel     # 이름 있는 그룹
uv add --optional gpu torch           # 선택 의존성 (project.optional-dependencies)

uv add git+https://github.com/user/repo        # Git 저장소
uv add ./libs/mylib --editable                 # 로컬 패키지 (편집 모드)
uv add -r requirements.txt                     # requirements.txt 내용을 한 번에 추가

uv remove requests                    # 패키지 제거
uv remove --dev pytest

uv tree                               # 의존성 트리
uv tree --outdated                    # 최신 버전이 있는 패키지 표시
uv tree --invert --package numpy      # numpy를 누가 필요로 하는지
```

---

## 4. 동기화 · 잠금 (sync / lock)

```powershell
uv sync                           # uv.lock 기준으로 .venv 맞추기 (git clone 후 첫 명령)
uv sync --frozen                  # lock 파일을 갱신하지 않고 그대로 설치 (CI·Docker)
uv sync --locked                  # lock이 pyproject와 다르면 에러
uv sync --no-dev                  # 개발 의존성 제외
uv sync --group notebook          # 특정 그룹 포함
uv sync --all-extras              # 모든 optional 의존성 포함
uv sync --inexact                 # lock에 없는 패키지도 지우지 않음

uv lock                           # uv.lock 갱신 (설치는 안 함)
uv lock --upgrade                 # 모든 패키지를 조건 안에서 최신으로
uv lock --upgrade-package openai  # 특정 패키지만 업그레이드
uv lock --check                   # lock이 최신인지 확인만

uv export --format requirements-txt -o requirements.txt   # requirements.txt로 내보내기
uv export --no-dev --no-hashes -o requirements.txt
```

---

## 5. 실행 (run)

```powershell
uv run main.py                    # 프로젝트 .venv에서 스크립트 실행
uv run python                     # 프로젝트 환경의 파이썬 REPL
uv run python -m pytest           # 모듈 실행
uv run pytest -v                  # .venv에 설치된 명령 실행
uv run jupyter lab
uv run --env-file .env main.py    # .env 환경변수 로드

uv run --with rich main.py        # 이번 실행에만 임시로 패키지 추가
uv run --python 3.13 main.py      # 다른 파이썬 버전으로 실행
uv run --no-sync main.py          # 동기화 생략하고 바로 실행
uv run --package myapp main.py    # 워크스페이스의 특정 패키지에서
```

### 단일 파일 스크립트 (인라인 의존성)

```powershell
uv init --script hello.py --python 3.12   # 스크립트용 메타데이터 블록 생성
uv add --script hello.py requests rich    # 스크립트에 의존성 기록
uv run hello.py                           # 필요한 패키지를 임시 환경에 설치해 실행
```

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["requests", "rich"]
# ///
import requests
from rich import print
print(requests.get("https://httpbin.org/ip").json())
```

---

## 6. 파이썬 버전 관리 (python)

```powershell
uv python list                    # 설치 가능/설치된 버전
uv python list --only-installed
uv python install 3.12            # 파이썬 설치
uv python install 3.12 3.13       # 여러 개
uv python uninstall 3.12
uv python find 3.12               # 실행 파일 경로
uv python pin 3.12                # .python-version 파일에 고정
uv python upgrade 3.12            # 3.12 최신 패치 버전으로
uv python dir                     # uv가 관리하는 파이썬 설치 위치
```

---

## 7. 가상환경 (venv)

```powershell
uv venv                           # .venv 생성
uv venv --python 3.12             # 버전 지정
uv venv myenv                     # 이름 지정
uv venv --seed                    # pip/setuptools 포함해서 생성

# 활성화 (uv run을 쓰면 보통 필요 없음)
.venv\Scripts\Activate.ps1        # PowerShell
.venv\Scripts\activate.bat        # cmd
source .venv/Scripts/activate     # Git Bash
deactivate                        # 비활성화
```

> PowerShell에서 `Activate.ps1`이 막히면: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

---

## 8. pip 호환 인터페이스 (uv pip)

기존 `pip` 사용법 그대로, 훨씬 빠르게. **pyproject.toml/uv.lock은 건드리지 않습니다.**

```powershell
uv pip install requests
uv pip install -r requirements.txt
uv pip install -e .                       # 현재 프로젝트 편집 모드 설치
uv pip install torch --index-url https://download.pytorch.org/whl/cu128
uv pip uninstall requests
uv pip list                               # 설치된 패키지
uv pip list --outdated
uv pip show requests                      # 패키지 정보
uv pip freeze > requirements.txt
uv pip tree
uv pip check                              # 의존성 충돌 확인

uv pip compile requirements.in -o requirements.txt   # 버전 고정 파일 생성 (pip-tools)
uv pip sync requirements.txt              # 정확히 그 목록대로 맞춤 (없는 건 삭제)

uv pip install --system requests          # 가상환경 대신 시스템 파이썬에 설치
```

---

## 9. 도구 실행·설치 (tool / uvx)

pipx처럼 CLI 도구를 **프로젝트와 분리된 환경**에서 사용합니다.

```powershell
uvx ruff check .                  # 설치 없이 임시 실행 (= uv tool run)
uvx ruff@0.9.0 check .            # 버전 지정
uvx --from httpie http GET https://httpbin.org/get   # 패키지명 ≠ 명령명
uvx --with pandas jupyter lab     # 추가 패키지와 함께

uv tool install ruff              # 전역 설치 (PATH에 등록)
uv tool install "black>=24"
uv tool list                      # 설치된 도구
uv tool upgrade ruff
uv tool upgrade --all
uv tool uninstall ruff
uv tool update-shell              # 도구 경로를 PATH에 추가
uv tool dir                       # 도구 설치 위치
```

---

## 10. 빌드 · 배포

```powershell
uv build                          # dist/ 에 sdist(.tar.gz) + wheel(.whl) 생성
uv build --wheel
uv publish                        # PyPI 업로드 (토큰: --token 또는 UV_PUBLISH_TOKEN)
uv publish --index testpypi

uv version                        # 프로젝트 버전 확인
uv version 0.2.0                  # 버전 설정
uv version --bump minor           # 0.1.0 → 0.2.0 (major / minor / patch)
```

### 코드 품질 · 보안 (최신 uv)

```powershell
uv format                         # 프로젝트 코드 포맷팅 (내부적으로 Ruff 포매터 사용)
uv format -- --check              # 뒤에 붙인 인자는 포매터로 전달 (변경 없이 검사만)
uv check                          # 프로젝트 검사 실행
uv audit                          # 의존성의 알려진 보안 취약점 점검
uv workspace --help               # 워크스페이스(여러 패키지 묶음) 정보 확인
```

---

## 11. pyproject.toml 예시

```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "langchain>=1.7.0",
    "openai>=2.0",
]

[project.optional-dependencies]
gpu = ["torch>=2.6"]

[dependency-groups]
dev = ["pytest>=8", "ruff>=0.9"]
notebook = ["ipykernel"]

[tool.uv]
default-groups = ["dev", "notebook"]   # uv sync 시 기본 포함 그룹

# PyTorch CUDA 빌드를 별도 인덱스에서 받기
[[tool.uv.index]]
name = "pytorch-cu128"
url = "https://download.pytorch.org/whl/cu128"
explicit = true

[tool.uv.sources]
torch = { index = "pytorch-cu128" }
```

---

## 12. 캐시 · 설정

```powershell
uv cache dir                      # 캐시 위치 (Windows: %LOCALAPPDATA%\uv\cache)
uv cache clean                    # 전체 캐시 삭제
uv cache clean numpy              # 특정 패키지 캐시만
uv cache prune                    # 안 쓰는 캐시 정리
```

| 환경 변수 | 의미 |
|---|---|
| `UV_PYTHON` | 기본 파이썬 버전 |
| `UV_INDEX_URL` / `UV_DEFAULT_INDEX` | 기본 패키지 인덱스 |
| `UV_CACHE_DIR` | 캐시 위치 |
| `UV_PROJECT_ENVIRONMENT` | `.venv` 대신 쓸 가상환경 경로 |
| `UV_LINK_MODE=copy` | 하드링크 경고 시 (캐시와 프로젝트가 다른 드라이브) |
| `UV_NO_SYNC=1` | `uv run` 자동 동기화 끄기 |
| `UV_PUBLISH_TOKEN` | PyPI 업로드 토큰 |

---

## 13. Jupyter · VS Code 연동

```powershell
uv add --dev ipykernel            # 프로젝트 .venv를 노트북 커널로 사용
# VS Code: 노트북 우측 상단 "커널 선택" → Python 환경 → .venv 선택

uv run --with jupyter jupyter lab # 프로젝트 의존성 + jupyter로 실행

# 커널 이름 등록 (Jupyter Lab에서 선택용)
uv run python -m ipykernel install --user --name myproj
```

> 노트북 셀에서 패키지 설치: `!uv add 패키지` (pyproject에 기록) 또는 `!uv pip install 패키지`

---

## 14. pip / venv 와 비교

| 하고 싶은 것 | 기존 방식 | uv |
|---|---|---|
| 가상환경 생성 | `python -m venv .venv` | `uv venv` |
| 패키지 설치 | `pip install x` | `uv add x` (또는 `uv pip install x`) |
| 의존성 복원 | `pip install -r requirements.txt` | `uv sync` |
| 버전 고정 | `pip freeze > requirements.txt` | `uv lock` (자동) |
| 스크립트 실행 | 활성화 후 `python main.py` | `uv run main.py` |
| 파이썬 설치 | pyenv / 공식 설치 파일 | `uv python install 3.12` |
| CLI 도구 | `pipx install x` | `uv tool install x` / `uvx x` |

---

## 15. 문제 해결

| 증상 | 원인 · 해결 |
|---|---|
| `uv: command not found` / 인식 안 됨 | 설치 후 터미널 재시작, 또는 `%USERPROFILE%\.local\bin`이 PATH에 있는지 확인 |
| `No solution found when resolving dependencies` | 버전 조건 충돌 → 에러 메시지의 패키지 버전 조건을 완화, `uv tree`로 원인 추적 |
| `Failed to hardlink files; falling back to full copy` | 캐시와 프로젝트가 다른 드라이브 → 무시해도 됨, 또는 `UV_LINK_MODE=copy` |
| VS Code가 패키지를 못 찾음 (import 빨간 줄) | 인터프리터를 `.venv\Scripts\python.exe`로 선택 (Ctrl+Shift+P → Python: Select Interpreter) |
| `uv.lock` 충돌 (git merge) | 한쪽으로 해결한 뒤 `uv lock` 다시 실행 |
| `.venv` 가 꼬임 | `.venv` 폴더 삭제 후 `uv sync` |
| PyTorch가 CPU 버전으로 설치됨 | 11절처럼 `[[tool.uv.index]]` + `[tool.uv.sources]`로 CUDA 인덱스 지정 |
| 파일 사용 중이라 삭제/설치 실패 (Windows) | 실행 중인 Jupyter 커널·파이썬 프로세스 종료 후 재시도 |

---

## 16. 한눈에 보는 치트시트

| 하고 싶은 것 | 명령 |
|---|---|
| 새 프로젝트 | `uv init` |
| 패키지 추가 / 제거 | `uv add x` / `uv remove x` |
| 개발용 패키지 추가 | `uv add --dev x` |
| clone 후 환경 복원 | `uv sync` |
| 스크립트 실행 | `uv run main.py` |
| 패키지 업그레이드 | `uv lock --upgrade-package x` → `uv sync` |
| 의존성 트리 | `uv tree` |
| 파이썬 설치 / 고정 | `uv python install 3.12` / `uv python pin 3.12` |
| 도구 임시 실행 | `uvx ruff check .` |
| requirements.txt 내보내기 | `uv export -o requirements.txt` |
| 캐시 정리 | `uv cache clean` |

# uv 명령어 레퍼런스

> 기준 버전: **uv 0.13.15** (Windows). 정확한 옵션은 `uv <명령> --help`로 확인하세요.

uv는 Rust로 작성된 빠른 Python 패키지/프로젝트 관리 도구입니다. `pip`, `venv`, `pyenv`, `pipx`, `poetry`의 역할을 하나로 합친 도구라고 보면 됩니다.

---

## 1. 설치 · 업데이트

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

uv --version          # 버전 확인
uv self update        # uv 자체 업데이트
```

---

## 2. Python 버전 관리 (`uv python`)

| 명령 | 설명 |
|---|---|
| `uv python list` | 설치된/설치 가능한 Python 목록 |
| `uv python install 3.12` | Python 3.12 설치 |
| `uv python install 3.11 3.12` | 여러 버전 동시 설치 |
| `uv python uninstall 3.11` | 버전 삭제 |
| `uv python find 3.12` | 해당 버전 실행 파일 경로 찾기 |
| `uv python pin 3.12` | 현재 폴더에 `.python-version` 파일 생성(버전 고정) |
| `uv python dir` | uv가 관리하는 Python 설치 경로 |

> ⚠️ uv가 설치한 Python은 **externally managed**로 표시됩니다. 그 Python에 직접 `pip install`을 하면
> `externally-managed-environment` 오류가 납니다 → **가상환경(.venv)을 만들어서 설치하세요.** (아래 4, 8절 참고)

---

## 3. 프로젝트 관리 (권장 방식)

`pyproject.toml` + `uv.lock`으로 의존성을 관리합니다.

| 명령 | 설명 |
|---|---|
| `uv init` | 현재 폴더를 프로젝트로 초기화 |
| `uv init myproj` | `myproj` 폴더에 새 프로젝트 생성 |
| `uv init --python 3.12` | Python 버전을 지정해 생성 |
| `uv add numpy pandas` | 의존성 추가 (`pyproject.toml` 수정 + 설치) |
| `uv add "torch>=2.0"` | 버전 조건 지정 |
| `uv add --dev pytest` | 개발용 의존성 추가 |
| `uv add --group lint ruff` | 이름 있는 의존성 그룹에 추가 |
| `uv add -r requirements.txt` | requirements.txt의 패키지를 한 번에 추가 |
| `uv remove pandas` | 의존성 제거 |
| `uv sync` | lock 파일 기준으로 `.venv`를 정확히 맞춤 |
| `uv sync --no-dev` | 개발 의존성 제외하고 동기화 |
| `uv lock` | `uv.lock` 갱신 |
| `uv lock --upgrade` | 모든 패키지를 최신 허용 버전으로 갱신 |
| `uv lock --upgrade-package numpy` | 특정 패키지만 업그레이드 |
| `uv tree` | 의존성 트리 출력 |
| `uv export --format requirements-txt > requirements.txt` | lock 파일을 requirements.txt로 내보내기 |
| `uv version` | 프로젝트 버전 확인 |
| `uv version --bump minor` | 버전 올리기 (major / minor / patch) |

### 실행

```powershell
uv run python main.py        # 프로젝트 환경에서 실행 (필요하면 자동 sync)
uv run pytest                # 환경 안의 도구 실행
uv run --with rich main.py   # 일회성으로 패키지를 추가해서 실행
uv run --python 3.11 main.py # 특정 Python으로 실행
```

### 단일 스크립트 (PEP 723 인라인 메타데이터)

```powershell
uv init --script demo.py --python 3.12   # 스크립트 템플릿 생성
uv add --script demo.py requests         # 스크립트 파일 안에 의존성 기록
uv run demo.py                           # 의존성 자동 설치 후 실행
```

---

## 4. 가상환경 (`uv venv`)

| 명령 | 설명 |
|---|---|
| `uv venv` | 현재 폴더에 `.venv` 생성 |
| `uv venv --python 3.12` | 특정 Python 버전으로 생성 |
| `uv venv myenv` | 이름을 지정해서 생성 |
| `uv venv --seed` | pip/setuptools를 함께 설치 (pip을 직접 쓰고 싶을 때) |

활성화:

```powershell
.venv\Scripts\activate          # Windows PowerShell / cmd
source .venv/Scripts/activate   # Git Bash
source .venv/bin/activate       # macOS / Linux
deactivate                      # 비활성화
```

---

## 5. pip 호환 인터페이스 (`uv pip`)

기존 `pip` 사용법과 거의 같고 훨씬 빠릅니다. 기본적으로 현재 활성화된 가상환경(또는 `.venv`)에 설치합니다.

| 명령 | 설명 |
|---|---|
| `uv pip install numpy` | 패키지 설치 |
| `uv pip install -r requirements.txt` | 요구사항 파일로 설치 |
| `uv pip install -e .` | 현재 프로젝트를 편집 모드로 설치 |
| `uv pip uninstall numpy` | 패키지 삭제 |
| `uv pip list` | 설치된 패키지 목록 |
| `uv pip show numpy` | 패키지 상세 정보 |
| `uv pip freeze > requirements.txt` | 설치 목록 저장 |
| `uv pip compile requirements.in -o requirements.txt` | 버전이 고정된 requirements 생성 |
| `uv pip sync requirements.txt` | 환경을 파일과 정확히 일치시킴 (나머지 삭제) |
| `uv pip check` | 의존성 충돌 검사 |
| `uv pip tree` | 설치된 패키지의 의존성 트리 |
| `uv pip install --python .venv\Scripts\python.exe numpy` | 특정 인터프리터에 설치 |

PyTorch CPU 버전처럼 별도 인덱스가 필요한 경우:

```powershell
uv pip install torch --index-url https://download.pytorch.org/whl/cpu
```

---

## 6. 도구 실행 · 설치 (`uv tool`, `uvx`)

pipx처럼 CLI 도구를 격리된 환경에서 실행하거나 전역 설치합니다.

| 명령 | 설명 |
|---|---|
| `uvx ruff check .` | 설치하지 않고 바로 실행 (`uv tool run`의 단축형) |
| `uvx --from jupyterlab jupyter lab` | 패키지 이름과 명령 이름이 다를 때 |
| `uv tool install ruff` | 도구 전역 설치 |
| `uv tool list` | 설치된 도구 목록 |
| `uv tool upgrade ruff` / `--all` | 도구 업그레이드 |
| `uv tool uninstall ruff` | 도구 삭제 |
| `uv tool update-shell` | 도구 경로를 PATH에 추가 |

---

## 7. 코드 품질 · 보안

| 명령 | 설명 |
|---|---|
| `uv format` | Ruff로 프로젝트 코드 포맷팅 |
| `uv format --check` | 변경 없이 포맷 여부만 검사 |
| `uv format --diff` | 바뀔 내용을 diff로 표시 |
| `uv check` | 프로젝트 검사(타입 검사 포함) 실행 |
| `uv check --fix` | 안전한 수정 자동 적용 |
| `uv audit` | 의존성의 알려진 보안 취약점 검사 |
| `uv audit --no-dev` | 개발 의존성 제외하고 검사 |

---

## 8. Jupyter 노트북에서 쓰기 (VS Code)

`"requires the ipykernel package"` 오류가 날 때:

```powershell
# 방법 A: 프로젝트 방식
uv init
uv add --dev ipykernel
uv add numpy pandas matplotlib torch

# 방법 B: venv + pip 방식
uv venv
uv pip install ipykernel numpy pandas matplotlib torch
```

그다음 VS Code 노트북 오른쪽 위의 **커널 선택 → Python Environments → `.venv`** 를 고릅니다.

Jupyter Lab을 설치 없이 바로 띄우기:

```powershell
uv run --with jupyter jupyter lab
```

---

## 9. 빌드 · 배포

| 명령 | 설명 |
|---|---|
| `uv build` | sdist와 wheel 생성 (`dist/`) |
| `uv publish` | PyPI 등에 업로드 |
| `uv publish --index testpypi` | 다른 인덱스에 업로드 |

---

## 10. 워크스페이스 · 인증

| 명령 | 설명 |
|---|---|
| `uv workspace list` | 워크스페이스 멤버 목록 |
| `uv workspace dir` | 멤버 경로 출력 |
| `uv workspace metadata` | 워크스페이스 메타데이터 |
| `uv auth login <서비스>` | 비공개 인덱스 등에 로그인 |
| `uv auth logout <서비스>` | 로그아웃 |
| `uv auth token <서비스>` | 저장된 토큰 확인 |
| `uv auth dir` | 인증 정보 저장 경로 |

---

## 11. 캐시 · 자체 관리

| 명령 | 설명 |
|---|---|
| `uv cache dir` | 캐시 경로 |
| `uv cache clean` | 캐시 전체 삭제 |
| `uv cache clean numpy` | 특정 패키지 캐시만 삭제 |
| `uv cache prune` | 사용하지 않는 캐시 정리 |
| `uv self update` | uv 업데이트 |
| `uv generate-shell-completion powershell` | 셸 자동완성 스크립트 출력 |

---

## 12. 자주 쓰는 공통 옵션 · 환경변수

| 옵션 / 변수 | 설명 |
|---|---|
| `--python <버전/경로>` | 사용할 Python 지정 |
| `--no-cache` / `UV_NO_CACHE=1` | 캐시 사용 안 함 |
| `--cache-dir` / `UV_CACHE_DIR` | 캐시 위치 변경 |
| `--index-url` / `UV_INDEX_URL` | 기본 패키지 인덱스 변경 |
| `--extra-index-url` | 추가 인덱스 지정 |
| `--offline` | 네트워크 없이 캐시만 사용 |
| `--frozen` | lock 파일을 갱신하지 않고 그대로 사용 |
| `--locked` | lock 파일이 최신이 아니면 오류 |
| `-q` / `-v` | 출력 줄이기 / 자세히 |
| `UV_PYTHON_DOWNLOADS=never` | Python 자동 다운로드 끄기 |

---

## 13. pip / venv 명령 대응표

| 기존 방식 | uv |
|---|---|
| `python -m venv .venv` | `uv venv` |
| `pip install x` | `uv pip install x` 또는 `uv add x` |
| `pip install -r requirements.txt` | `uv pip install -r requirements.txt` |
| `pip freeze` | `uv pip freeze` |
| `pip-compile` | `uv pip compile` |
| `pipx run x` | `uvx x` |
| `pipx install x` | `uv tool install x` |
| `pyenv install 3.12` | `uv python install 3.12` |
| `poetry add x` | `uv add x` |
| `poetry install` | `uv sync` |
| `poetry run x` | `uv run x` |

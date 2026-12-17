# Ollama 명령어 레퍼런스

> 기준 버전: **ollama 0.40.22** (Windows). 정확한 옵션은 `ollama <명령> --help`로 확인하세요.
> 모델 이름(예: `llama3.2`, `gemma3`, `qwen3`)은 예시입니다. 최신 목록은 <https://ollama.com/library>에서 확인하세요.

Ollama는 LLM을 **내 PC에서 직접** 내려받아 실행하는 도구입니다. 인터넷·API 키·사용료 없이 모델을 쓸 수 있고, OpenAI와 같은 모양의 API도 제공합니다.

---

## 0. 구조 한눈에 보기

```
ollama (CLI)  ──요청──>  Ollama 서버 (127.0.0.1:11434)  ──>  모델 (~/.ollama/models)
Python openai 라이브러리 ──────────┘  (http://localhost:11434/v1)
```

- **서버**가 백그라운드에서 떠 있어야 CLI와 Python 코드가 동작합니다.
- Windows에서는 설치 후 트레이의 **Ollama 앱**이 서버를 자동으로 실행합니다.
- `Warning: could not connect to a running Ollama instance` → 서버가 꺼져 있다는 뜻 (8절 참고)

---

## 1. 설치 · 버전 확인

```powershell
# Windows: https://ollama.com/download 에서 설치 파일 실행
# 기본 설치 경로: C:\Users\<사용자>\AppData\Local\Programs\Ollama\ollama.exe

ollama --version        # 버전 확인 (-v)
ollama help             # 명령 목록
```

> PowerShell에서는 바로 되는데 Git Bash에서 `ollama: command not found`가 나오면 PATH 문제입니다.
> 새 터미널을 열거나, 전체 경로(`"/c/Users/<사용자>/AppData/Local/Programs/Ollama/ollama.exe"`)로 실행하세요.

---

## 2. 명령 전체 목록

| 명령 | 설명 |
|---|---|
| `ollama serve` | 서버 시작 (앱이 이미 실행 중이면 불필요) |
| `ollama run <모델>` | 모델 실행 (없으면 자동으로 내려받음) |
| `ollama pull <모델>` | 모델 내려받기 / 최신 버전으로 갱신 |
| `ollama list` (`ls`) | 내려받은 모델 목록 |
| `ollama ps` | 현재 메모리에 올라가 있는 모델 |
| `ollama stop <모델>` | 실행 중인 모델을 메모리에서 내리기 |
| `ollama show <모델>` | 모델 정보 (파라미터, 컨텍스트 길이, 템플릿 등) |
| `ollama create <이름> -f Modelfile` | Modelfile로 나만의 모델 만들기 |
| `ollama cp <원본> <새이름>` | 모델 복사 |
| `ollama rm <모델>` | 모델 삭제 (디스크 공간 확보) |
| `ollama push <사용자>/<모델>` | ollama.com에 모델 업로드 |
| `ollama signin` / `signout` | ollama.com 로그인 / 로그아웃 |
| `ollama launch` | Ollama 메뉴 또는 연동 도구 실행 |

---

## 3. 모델 내려받기 · 관리

```powershell
ollama pull llama3.2            # 기본 태그(latest) 내려받기
ollama pull gemma3:4b           # 크기(태그) 지정
ollama pull qwen3:8b

ollama list                     # 이름, ID, 크기, 수정일
ollama show llama3.2            # 상세 정보
ollama show llama3.2 --modelfile  # 모델의 Modelfile 보기
ollama cp llama3.2 my-llama     # 복사
ollama rm gemma3:4b             # 삭제
```

### 모델 이름 읽는 법

```
gemma3:4b-it-q4_K_M
│      │  │  └─ 양자화 방식 (작을수록 가볍고 정확도는 약간 낮음)
│      │  └──── it = instruction tuned (대화용)
│      └─────── 파라미터 수 (4B = 40억)
└────────────── 모델 이름
```

### 내 PC에 맞는 크기 고르기 (대략)

| 모델 크기 | 필요한 메모리 (RAM 또는 GPU VRAM) |
|---|---|
| 1B ~ 3B | 4 ~ 8 GB |
| 7B ~ 8B | 8 ~ 16 GB |
| 13B ~ 14B | 16 GB 이상 |
| 30B 이상 | 32 GB 이상 / 고성능 GPU |

---

## 4. 모델 실행 (`ollama run`)

```powershell
ollama run llama3.2                         # 대화 모드 진입
ollama run llama3.2 "보안 취약점 3가지만 알려줘"   # 한 번만 묻고 종료
ollama run llama3.2 --verbose               # 응답 속도(토큰/초) 표시
ollama run llama3.2 --format json "..."     # JSON 형식으로 응답
ollama run qwen3 --think=false              # 생각(thinking) 끄기 (지원 모델만)
ollama run qwen3 --think high               # 생각 강도 high / medium / low
ollama run qwen3 --hidethinking             # 생각 과정은 숨기고 답만 출력
ollama run llama3.2 --keepalive 30m         # 30분 동안 메모리에 유지
Get-Content log.txt | ollama run llama3.2 "이 로그를 요약해줘"   # 파일 내용 전달 (PowerShell)
```

| 옵션 | 설명 |
|---|---|
| `--verbose` | 응답 시간·토큰 속도 표시 |
| `--format json` | JSON으로 응답 |
| `--think` | 생각 모드: `true`/`false` 또는 `high`/`medium`/`low` |
| `--hidethinking` | 생각 과정 숨기기 |
| `--keepalive 5m` | 마지막 사용 후 메모리 유지 시간 (`0`이면 바로 내림) |
| `--nowordwrap` | 자동 줄바꿈 끄기 |
| `--dimensions N` | 임베딩 차원 자르기 (임베딩 모델 전용) |
| `--insecure` | 보안 연결이 아닌 레지스트리 허용 |

### 대화 모드 안에서 쓰는 명령 (`/`로 시작)

| 명령 | 설명 |
|---|---|
| `/?` 또는 `/help` | 도움말 |
| `/bye` | 종료 (`Ctrl + D`도 가능) |
| `/clear` | 대화 기록 지우기 |
| `/set system "당신은 보안 전문가입니다"` | 시스템 프롬프트 설정 |
| `/set parameter temperature 0.2` | 파라미터 변경 |
| `/set parameter num_ctx 8192` | 컨텍스트 길이 변경 |
| `/set think` / `/set nothink` | 생각 모드 켜기 / 끄기 |
| `/set verbose` | 속도 정보 표시 |
| `/show info` | 모델 정보 |
| `/load <모델>` | 다른 모델로 전환 |
| `/save <이름>` | 현재 설정을 새 모델로 저장 |
| `"""` | 여러 줄 입력 시작/끝 |
| `Ctrl + G` | 외부 편집기로 프롬프트 작성 (`OLLAMA_EDITOR`) |

---

## 5. 실행 중인 모델 확인 · 내리기

```powershell
ollama ps               # 이름, 크기, CPU/GPU 사용 비율, 남은 유지 시간
ollama stop llama3.2    # 메모리에서 내리기 (모델 파일은 그대로)
```

> `ollama ps`의 PROCESSOR가 `100% GPU`면 GPU로, `100% CPU`면 CPU로만 실행 중입니다. CPU만 쓰면 많이 느립니다.

---

## 6. 나만의 모델 만들기 (Modelfile)

`Modelfile`이라는 파일을 만듭니다.

```dockerfile
FROM llama3.2

# 시스템 프롬프트
SYSTEM """
당신은 IT 보안 전문가입니다.
시스템 보안에 대한 전문 지식을 제공하며 대처 방법을 함께 제시합니다.
"""

# 생성 파라미터
PARAMETER temperature 0.3
PARAMETER num_ctx 8192
```

```powershell
ollama create security-bot -f Modelfile
ollama run security-bot
```

| 지시어 | 설명 |
|---|---|
| `FROM` | 기반 모델 또는 GGUF/safetensors 파일 경로 (필수) |
| `SYSTEM` | 시스템 프롬프트 |
| `PARAMETER` | 생성 파라미터 (아래 표) |
| `TEMPLATE` | 프롬프트 템플릿 |
| `ADAPTER` | LoRA 어댑터 적용 |
| `MESSAGE` | 예시 대화 (`MESSAGE user ...` / `MESSAGE assistant ...`) |
| `LICENSE` | 라이선스 문구 |

| 자주 쓰는 PARAMETER | 의미 |
|---|---|
| `temperature` | 창의성 (0 = 일관됨, 1 이상 = 다양함) |
| `num_ctx` | 컨텍스트 길이 (토큰). 크면 메모리를 더 씀 |
| `top_p`, `top_k` | 샘플링 범위 |
| `num_predict` | 최대 생성 토큰 수 |
| `repeat_penalty` | 반복 억제 |
| `stop` | 생성을 멈출 문자열 |
| `seed` | 같은 결과 재현용 난수 시드 |

`create` 추가 옵션: `-q, --quantize <방식>` (safetensors 모델 양자화)

---

## 7. API로 쓰기

### 7-1. OpenAI 호환 방식 (Python, `1_3_ollama` 노트북 방식)

`1_2_gemini`와 똑같이 **`base_url`만 바꾸면** 됩니다. API 키는 필요 없지만 빈 값이면 안 되므로 아무 문자열이나 넣습니다.

```python
from openai import OpenAI

ollama = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

response = ollama.chat.completions.create(
    model="llama3.2",                     # ollama list 에 있는 이름
    messages=[
        {"role": "system", "content": "당신은 IT 보안 전문가입니다."},
        {"role": "user", "content": "현재 가장 대두되는 보안 이슈는?"},
    ],
)
print(response.choices[0].message.content)
```

`.env`로 관리하려면:

```
OLLAMA_URL=http://localhost:11434/v1
```

### 7-2. 전용 Python 라이브러리 (`pip install ollama`)

```python
import ollama

res = ollama.chat(model="llama3.2",
                  messages=[{"role": "user", "content": "안녕?"}])
print(res["message"]["content"])

ollama.list()                 # 모델 목록
ollama.pull("gemma3:4b")      # 내려받기
ollama.embed(model="nomic-embed-text", input="문장")   # 임베딩
```

### 7-3. REST API (curl / PowerShell)

| 엔드포인트 | 설명 |
|---|---|
| `POST /api/generate` | 한 번 묻고 답 받기 |
| `POST /api/chat` | 대화 (messages 배열) |
| `POST /api/embed` | 임베딩 |
| `GET /api/tags` | 내려받은 모델 목록 (= `ollama list`) |
| `GET /api/ps` | 실행 중인 모델 (= `ollama ps`) |
| `POST /api/show` | 모델 정보 |
| `POST /api/pull` | 모델 내려받기 |
| `DELETE /api/delete` | 모델 삭제 |
| `GET /api/version` | 서버 버전 |
| `POST /v1/chat/completions` | OpenAI 호환 채팅 |
| `GET /v1/models` | OpenAI 호환 모델 목록 |

```powershell
# 서버가 살아 있는지 확인
curl.exe http://localhost:11434/api/version

# 채팅 (스트리밍 끄기)
curl.exe http://localhost:11434/api/chat -d '{\"model\":\"llama3.2\",\"messages\":[{\"role\":\"user\",\"content\":\"안녕\"}],\"stream\":false}'

# PowerShell 방식
Invoke-RestMethod http://localhost:11434/api/chat -Method Post -ContentType 'application/json' -Body (@{
  model = 'llama3.2'; stream = $false
  messages = @(@{ role = 'user'; content = '안녕' })
} | ConvertTo-Json -Depth 5)
```

---

## 8. 환경변수 (설정)

Windows에서는 **설정 → 시스템 → 정보 → 고급 시스템 설정 → 환경 변수**에서 사용자 변수로 추가한 뒤, 트레이의 Ollama를 종료했다가 다시 실행해야 적용됩니다.

| 변수 | 설명 | 기본값 |
|---|---|---|
| `OLLAMA_HOST` | 서버 주소:포트 | `127.0.0.1:11434` |
| `OLLAMA_MODELS` | 모델 저장 폴더 (C 드라이브 공간이 부족할 때 변경) | `C:\Users\<사용자>\.ollama\models` |
| `OLLAMA_KEEP_ALIVE` | 모델을 메모리에 유지하는 시간 | `5m` |
| `OLLAMA_CONTEXT_LENGTH` | 기본 컨텍스트 길이 | 모델/버전마다 다름 |
| `OLLAMA_NUM_PARALLEL` | 모델 하나당 동시 요청 수 | 자동 |
| `OLLAMA_MAX_LOADED_MODELS` | 동시에 메모리에 올릴 모델 수 | 자동 |
| `OLLAMA_ORIGINS` | 브라우저 요청을 허용할 출처(CORS) | localhost |
| `OLLAMA_DEBUG` | `1`이면 자세한 로그 | 꺼짐 |
| `OLLAMA_NOHISTORY` | 대화 모드 입력 기록 저장 안 함 | 꺼짐 |
| `OLLAMA_EDITOR` | `Ctrl + G`로 열 편집기 | — |

> ⚠️ `OLLAMA_HOST=0.0.0.0`으로 바꾸면 같은 네트워크의 다른 PC에서도 접속할 수 있습니다. Ollama에는 기본 인증이 없으므로 공용 네트워크에서는 쓰지 마세요.

---

## 9. 문제 해결

| 증상 | 원인 / 해결 |
|---|---|
| `could not connect to a running Ollama instance` | 서버가 꺼져 있음 → 시작 메뉴에서 **Ollama** 실행, 또는 `ollama serve` |
| `Connection refused` (Python) | 위와 같음. `base_url`이 `http://localhost:11434/v1`인지 확인 (`/v1` 빠뜨리기 쉬움) |
| `model "xxx" not found` | `ollama pull xxx` 먼저 실행. `ollama list`의 이름과 정확히 같은지 확인 (태그 포함) |
| 응답이 너무 느림 | 모델이 너무 큼 → 작은 모델(1B~4B) 사용. `ollama ps`로 CPU/GPU 확인 |
| 메모리 부족 / 실행 실패 | 더 작은 모델이나 낮은 양자화 사용, `num_ctx` 줄이기, 다른 모델 `ollama stop` |
| `address already in use` (`ollama serve`) | 이미 앱이 서버를 실행 중 → `serve` 필요 없음 |
| C 드라이브 공간 부족 | `ollama rm`으로 안 쓰는 모델 삭제, 또는 `OLLAMA_MODELS`로 저장 위치 변경 |
| 로그 확인 | `%LOCALAPPDATA%\Ollama\server.log` (탐색기 주소창에 입력) |

---

## 10. 자주 쓰는 흐름

```powershell
ollama --version                 # 1. 설치 확인
curl.exe http://localhost:11434  # 2. "Ollama is running" 이 나오면 서버 정상
ollama pull llama3.2             # 3. 모델 받기
ollama run llama3.2 "안녕"        # 4. 터미널에서 테스트
ollama list                      # 5. 모델 이름 확인 → Python 코드의 model= 에 그대로 사용
```

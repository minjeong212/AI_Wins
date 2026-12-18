# Docker 명령어 레퍼런스

> 기준 버전: **Docker 29.2 / Docker Compose v5.0** (Windows, Docker Desktop). 자세한 옵션은 `docker <명령> --help`로 확인하세요.
> 이미지 이름(예: `python:3.12-slim`, `postgres:17`, `nginx`)은 예시입니다. 공식 이미지는 <https://hub.docker.com>에서 찾을 수 있습니다.

Docker는 프로그램과 실행 환경(OS 라이브러리, 언어 런타임, 패키지)을 **컨테이너**라는 상자에 담아, 어느 PC에서나 똑같이 실행되게 해 주는 도구입니다.

---

## 0. 핵심 개념

```
Dockerfile  --build-->  이미지(Image)  --run-->  컨테이너(Container)
                           ↑    ↓ push/pull
                     레지스트리(Docker Hub 등)
```

| 용어 | 의미 |
|---|---|
| Image | 실행 환경의 읽기 전용 템플릿 (클래스에 비유) |
| Container | 이미지를 실행한 인스턴스 (객체에 비유). 지우면 내부 변경은 사라짐 |
| Dockerfile | 이미지를 만드는 레시피 파일 |
| Registry | 이미지 저장소 (Docker Hub, GHCR 등) |
| Tag | 이미지 버전 이름 (`python:3.12` 의 `3.12`, 생략 시 `latest`) |
| Volume | 컨테이너가 지워져도 남는 데이터 저장소 |
| Network | 컨테이너끼리 통신하는 가상 네트워크 |
| Compose | 여러 컨테이너를 `compose.yaml` 하나로 정의·실행하는 도구 |

---

## 1. 설치 확인 · 기본 정보

```powershell
# Windows: Docker Desktop 설치 (https://www.docker.com/products/docker-desktop)
# WSL 2 백엔드 사용 권장. Docker Desktop 앱이 켜져 있어야 명령이 동작합니다.

docker --version            # 버전
docker version              # 클라이언트/서버(엔진) 버전 상세
docker info                 # 엔진 상태, 컨테이너·이미지 개수, 저장 위치
docker compose version      # Compose 버전
docker run hello-world      # 설치 테스트용 컨테이너 실행
```

---

## 2. 이미지 (Image)

```powershell
docker pull python:3.12-slim          # 이미지 내려받기
docker images                         # 로컬 이미지 목록 (= docker image ls)
docker image ls -a                    # 중간 레이어 포함
docker search postgres                # Docker Hub 검색

docker image inspect python:3.12-slim # 상세 정보 (JSON)
docker history python:3.12-slim       # 레이어별 크기·명령

docker tag myapp:latest myapp:1.0     # 같은 이미지에 태그 추가
docker rmi myapp:1.0                  # 이미지 삭제 (= docker image rm)
docker image prune                    # 태그 없는(<none>) 이미지 삭제
docker image prune -a                 # 사용 중이 아닌 모든 이미지 삭제

docker save -o myapp.tar myapp:1.0    # 이미지를 파일로 저장 (오프라인 전달용)
docker load -i myapp.tar              # 파일에서 이미지 불러오기
```

---

## 3. 컨테이너 실행 (`docker run`)

```powershell
docker run nginx                              # 포그라운드 실행 (Ctrl+C로 종료)
docker run -d --name web -p 8080:80 nginx     # 백그라운드 + 이름 + 포트 연결
# → 브라우저에서 http://localhost:8080

docker run -it --rm python:3.12-slim bash     # 대화형 셸, 종료 시 컨테이너 자동 삭제
docker run --rm python:3.12-slim python -c "print('hi')"   # 명령 1회 실행
```

### 자주 쓰는 옵션

| 옵션 | 의미 | 예시 |
|---|---|---|
| `-d` | 백그라운드(detached) 실행 | `-d` |
| `-it` | 대화형 터미널 (`-i` + `-t`) | `-it ... bash` |
| `--rm` | 종료 시 컨테이너 자동 삭제 | `--rm` |
| `--name` | 컨테이너 이름 지정 | `--name db` |
| `-p 호스트:컨테이너` | 포트 연결 | `-p 8000:8000` |
| `-e KEY=VAL` | 환경 변수 | `-e POSTGRES_PASSWORD=pw` |
| `--env-file` | `.env` 파일에서 환경 변수 | `--env-file .env` |
| `-v 호스트경로:컨테이너경로` | 폴더 마운트 (바인드) | `-v ${PWD}:/app` |
| `-v 볼륨이름:경로` | 볼륨 마운트 | `-v pgdata:/var/lib/postgresql/data` |
| `-w` | 작업 디렉터리 | `-w /app` |
| `--network` | 연결할 네트워크 | `--network mynet` |
| `--restart` | 재시작 정책 | `--restart unless-stopped` |
| `--gpus all` | GPU 사용 (NVIDIA) | `--gpus all` |
| `-m` / `--cpus` | 메모리·CPU 제한 | `-m 2g --cpus 2` |

> PowerShell에서 현재 폴더는 `${PWD}`, Git Bash에서는 `"$(pwd)"`, cmd에서는 `%cd%` 입니다.

---

## 4. 컨테이너 관리

```powershell
docker ps                     # 실행 중인 컨테이너
docker ps -a                  # 종료된 것 포함 전체
docker ps -q                  # ID만 출력

docker stop web               # 정상 종료 (SIGTERM → 10초 후 SIGKILL)
docker start web              # 다시 시작
docker restart web            # 재시작
docker kill web               # 강제 종료
docker pause web / docker unpause web

docker rm web                 # 삭제 (정지 상태여야 함)
docker rm -f web              # 실행 중이어도 강제 삭제
docker container prune        # 정지된 컨테이너 모두 삭제

docker rename web web2        # 이름 변경
docker update --restart=no web   # 실행 중인 컨테이너 설정 변경
```

---

## 5. 컨테이너 들여다보기 · 접속

```powershell
docker logs web               # 로그 출력
docker logs -f web            # 실시간 따라가기 (Ctrl+C로 빠져나옴)
docker logs --tail 100 -t web # 마지막 100줄 + 타임스탬프

docker exec -it web bash      # 실행 중인 컨테이너에 셸 접속 (bash 없으면 sh)
docker exec web ls /app       # 명령 1회 실행

docker inspect web            # 상세 정보 (IP, 마운트, 환경변수 등)
docker inspect -f "{{.NetworkSettings.IPAddress}}" web
docker port web               # 포트 매핑 확인
docker top web                # 컨테이너 내부 프로세스
docker stats                  # CPU/메모리 사용량 실시간
docker diff web               # 이미지 대비 변경된 파일

docker cp web:/app/log.txt .  # 컨테이너 → 호스트 파일 복사
docker cp .\config.json web:/app/   # 호스트 → 컨테이너
```

---

## 6. 볼륨 (Volume) · 데이터 보존

```powershell
docker volume create pgdata           # 볼륨 생성
docker volume ls                      # 목록
docker volume inspect pgdata          # 상세 (실제 저장 위치)
docker volume rm pgdata               # 삭제
docker volume prune                   # 사용 안 하는 볼륨 삭제 (⚠ 데이터 영구 삭제)
```

| 방식 | 문법 | 용도 |
|---|---|---|
| 명명 볼륨 | `-v pgdata:/data` | DB 데이터 등 Docker가 관리하는 영구 저장 |
| 바인드 마운트 | `-v ${PWD}\src:/app/src` | 개발 중 코드 실시간 반영 |
| 읽기 전용 | `-v ${PWD}:/app:ro` | 컨테이너가 수정 못 하게 |

---

## 7. 네트워크 (Network)

```powershell
docker network ls                     # 목록 (기본: bridge, host, none)
docker network create mynet           # 사용자 정의 네트워크 생성
docker network inspect mynet
docker network connect mynet web      # 기존 컨테이너를 네트워크에 연결
docker network disconnect mynet web
docker network rm mynet
docker network prune
```

- 같은 **사용자 정의 네트워크**에 있는 컨테이너는 **컨테이너 이름으로** 서로 접속할 수 있습니다. (예: `postgresql://db:5432`)
- 컨테이너 안에서 **호스트 PC**의 서비스에 접속할 때는 `host.docker.internal` 을 사용합니다.
  (예: 호스트의 Ollama → `http://host.docker.internal:11434`)

---

## 8. Dockerfile · 이미지 빌드

### Dockerfile 예시 (Python + uv)

```dockerfile
FROM python:3.12-slim

# uv 설치 (공식 이미지에서 바이너리 복사)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

WORKDIR /app

# 의존성 먼저 복사 → 코드만 바뀌면 이 레이어는 캐시 재사용
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

COPY . .

ENV PYTHONUNBUFFERED=1
EXPOSE 8000
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 주요 지시어

| 지시어 | 의미 |
|---|---|
| `FROM` | 베이스 이미지 |
| `WORKDIR` | 작업 디렉터리 (없으면 생성) |
| `COPY` / `ADD` | 파일 복사 (`ADD`는 URL·압축 해제 지원, 보통 `COPY` 권장) |
| `RUN` | 빌드 시 명령 실행 (패키지 설치 등) |
| `ENV` | 환경 변수 |
| `ARG` | 빌드 시에만 쓰는 변수 (`--build-arg`) |
| `EXPOSE` | 사용하는 포트 문서화 (실제 연결은 `-p`) |
| `CMD` | 컨테이너 시작 시 기본 명령 (run 시 덮어쓰기 가능) |
| `ENTRYPOINT` | 항상 실행되는 명령 (`CMD`는 인자로 붙음) |
| `USER` | 실행 사용자 (보안상 root 대신 권장) |
| `VOLUME` | 볼륨 마운트 지점 선언 |
| `HEALTHCHECK` | 상태 점검 명령 |

### `.dockerignore` (빌드에서 제외할 파일)

```
.venv
__pycache__
*.pyc
.git
.env
*.ipynb_checkpoints
```

### 빌드 명령

```powershell
docker build -t myapp:1.0 .                   # 현재 폴더 Dockerfile로 빌드
docker build -t myapp -f docker\Dockerfile .  # Dockerfile 위치 지정
docker build --no-cache -t myapp .            # 캐시 없이 처음부터
docker build --build-arg VERSION=2 -t myapp . # ARG 값 전달
docker build --platform linux/amd64 -t myapp .  # 대상 플랫폼 지정

docker run -d -p 8000:8000 --env-file .env myapp:1.0
```

---

## 9. Docker Compose

### `compose.yaml` 예시 (앱 + PostgreSQL)

```yaml
services:
  app:
    build: .
    ports:
      - "8000:8000"
    env_file: .env
    environment:
      DATABASE_URL: postgresql://user:pw@db:5432/appdb
    volumes:
      - ./src:/app/src        # 개발용 코드 마운트
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pw
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 5s
      retries: 5

volumes:
  pgdata:
```

### Compose 명령

```powershell
docker compose up                 # 전체 실행 (포그라운드)
docker compose up -d              # 백그라운드 실행
docker compose up -d --build      # 이미지 다시 빌드 후 실행
docker compose up -d app          # 특정 서비스만

docker compose ps                 # 서비스 상태
docker compose logs -f app        # 로그 따라가기
docker compose exec app bash      # 서비스 컨테이너에 접속
docker compose run --rm app pytest   # 일회성 명령 실행

docker compose stop               # 정지 (컨테이너 유지)
docker compose start              # 다시 시작
docker compose restart app
docker compose down               # 정지 + 컨테이너·네트워크 삭제
docker compose down -v            # + 볼륨까지 삭제 (⚠ DB 데이터 삭제)

docker compose build              # 이미지만 빌드
docker compose pull               # 이미지 최신으로 받기
docker compose config             # 최종 설정(변수 치환 결과) 확인
docker compose watch              # 파일 변경 시 자동 동기화/재빌드 (develop.watch 설정 필요)
docker compose -f compose.prod.yaml up -d   # 다른 파일 사용
```

---

## 10. 레지스트리 (Docker Hub 등)

```powershell
docker login                              # Docker Hub 로그인
docker login ghcr.io -u <깃허브아이디>     # GitHub Container Registry (비밀번호 자리에 PAT)

docker tag myapp:1.0 <아이디>/myapp:1.0   # 레지스트리 형식으로 태그
docker push <아이디>/myapp:1.0            # 업로드
docker pull <아이디>/myapp:1.0            # 다른 PC에서 받기

docker logout
```

---

## 11. 정리 (디스크 확보)

```powershell
docker system df                  # 이미지·컨테이너·볼륨·캐시 용량
docker system prune               # 정지 컨테이너 + 안 쓰는 네트워크 + dangling 이미지 + 빌드 캐시
docker system prune -a            # + 사용 안 하는 모든 이미지
docker system prune -a --volumes  # + 볼륨 (⚠ 데이터까지 삭제)
docker builder prune              # 빌드 캐시만 삭제

# 모든 컨테이너 강제 삭제 (PowerShell)
docker rm -f $(docker ps -aq)
```

> Windows(WSL 2)에서는 prune 후에도 가상 디스크(`.vhdx`) 크기가 바로 줄지 않을 수 있습니다. Docker Desktop → Settings → Resources에서 디스크를 정리하세요.

---

## 12. 실전 예시

```powershell
# PostgreSQL
docker run -d --name pg -p 5432:5432 -e POSTGRES_PASSWORD=pw -v pgdata:/var/lib/postgresql/data postgres:17
docker exec -it pg psql -U postgres

# Redis
docker run -d --name redis -p 6379:6379 redis:7
docker exec -it redis redis-cli ping      # → PONG

# Qdrant (벡터 DB)
docker run -d --name qdrant -p 6333:6333 -v qdrant_data:/qdrant/storage qdrant/qdrant
# → 대시보드: http://localhost:6333/dashboard

# Ollama (GPU)
docker run -d --name ollama --gpus all -p 11434:11434 -v ollama:/root/.ollama ollama/ollama
docker exec -it ollama ollama run llama3.2

# 현재 폴더를 마운트해서 파이썬 스크립트 실행
docker run --rm -v ${PWD}:/app -w /app python:3.12-slim python main.py

# Jupyter
docker run -d --name jupyter -p 8888:8888 -v ${PWD}:/home/jovyan/work quay.io/jupyter/scipy-notebook
docker logs jupyter                       # 토큰이 포함된 접속 URL 확인
```

---

## 13. 문제 해결

| 증상 | 원인 · 해결 |
|---|---|
| `error during connect ... pipe/dockerDesktopLinuxEngine` | Docker Desktop이 꺼져 있음 → 앱 실행 후 엔진이 뜰 때까지 대기 |
| `port is already allocated` | 호스트 포트 사용 중 → 다른 포트 사용(`-p 8081:80`) 또는 `docker ps`로 기존 컨테이너 정지 |
| `Conflict. The container name "/web" is already in use` | 같은 이름의 컨테이너 존재 → `docker rm -f web` |
| 컨테이너가 바로 종료됨 (`Exited (0)` / `(1)`) | 실행할 프로세스가 끝났거나 에러 → `docker logs <이름>` 확인 |
| `exec: "bash": not found` | 경량 이미지(alpine 등)에 bash 없음 → `sh` 사용 |
| 컨테이너에서 `localhost`로 호스트 서비스 접속 불가 | 컨테이너의 localhost는 자기 자신 → `host.docker.internal` 사용 |
| 앱이 컨테이너 밖에서 접속 안 됨 | 앱이 `127.0.0.1`에 바인딩됨 → `0.0.0.0`으로 실행 |
| 바인드 마운트 경로 오류 (Windows) | 경로에 공백·한글 → 따옴표로 감싸기: `-v "${PWD}:/app"` |
| 빌드가 매번 오래 걸림 | 의존성 파일을 먼저 COPY하여 레이어 캐시 활용, `.dockerignore`로 `.venv`·`.git` 제외 |
| `no space left on device` | `docker system df` 확인 후 `docker system prune` |

---

## 14. 한눈에 보는 치트시트

| 하고 싶은 것 | 명령 |
|---|---|
| 이미지 받기 | `docker pull 이미지` |
| 컨테이너 실행 | `docker run -d --name 이름 -p 호스트:컨테이너 이미지` |
| 실행 중 목록 | `docker ps` (전체 `-a`) |
| 로그 보기 | `docker logs -f 이름` |
| 컨테이너 접속 | `docker exec -it 이름 bash` |
| 정지 / 삭제 | `docker stop 이름` / `docker rm -f 이름` |
| 이미지 빌드 | `docker build -t 이름:태그 .` |
| Compose 실행 / 종료 | `docker compose up -d` / `docker compose down` |
| 용량 정리 | `docker system prune` |

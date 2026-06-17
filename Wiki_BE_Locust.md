# Locust 부하 테스트 기초

> FastAPI 서버 및 HuggingFace Inference Endpoint 부하 테스트에 필요한 핵심 개념 정리.  
> Locust 핵심 구성 요소와 실전 패턴 위주로 설명한다.

---

## 1. 부하 테스트란?

**실제 사용자 트래픽을 가상으로 발생시켜** 서버의 한계 성능·병목 지점을 사전에 파악하는 과정.

```
부하 테스트 없이 배포 시:
  실제 트래픽 급증 → 서버 응답 지연 → 503 오류 → 서비스 장애

부하 테스트 후 배포 시:
  최대 처리 가능 RPS 파악 → 병목 지점 개선 → 안정적 서비스
```

### 부하 테스트가 백엔드 / Devops에게 필수적인 이유

장애 예방: 대규모 이벤트나 마케팅 시 서버가 터지는 현상을 방지.

비용 최적화: 우리 서비스에 필요한 적정 서버 스펙(AWS 인스턴스 크기 등)을 파악하여 인프라 비용 절감.

병목 구간 발견: 데이터베이스 인덱싱 미비, 느린 API 쿼리, 메모리 누수 등 시스템의 약점을 사전에 파악

### 1.1 주요 측정 지표

| 지표                          | 설명                                | 목표 기준 (예시) |
| ----------------------------- | ----------------------------------- | ---------------- |
| **RPS** (Requests Per Second) | 초당 처리 요청 수                   | 높을수록 좋음    |
| **Response Time (p50)**       | 전체 요청의 50%가 이 시간 이내 응답 | < 500ms          |
| **Response Time (p99)**       | 전체 요청의 99%가 이 시간 이내 응답 | < 2000ms         |
| **Failure Rate**              | 실패 응답 비율                      | < 1%             |
| **Concurrent Users**          | 동시 접속 가상 사용자 수            | 목표치 설정      |

---

## 2. 설치 및 기본 실행

```bash
pip install locust

# 설치 확인
locust --version
# locust 2.x.x
```

### 2.1 기본 실행 명령어

```bash
# Web UI 모드 (기본) — 브라우저에서 http://localhost:8089 접속
locust -f locustfile.py

# 특정 host 지정
locust -f locustfile.py --host http://localhost:8000

# Headless 모드 (CLI만 사용, CI/CD 자동화용)
locust -f locustfile.py \
  --host http://localhost:8000 \
  --users 100 \          # 가상 사용자 수
  --spawn-rate 10 \      # 초당 사용자 증가 수
  --run-time 60s \       # 테스트 실행 시간
  --headless \           # Web UI 없이 실행
  --csv=results          # 결과를 CSV로 저장
```

---

## 3. 핵심 구성 요소

### 3.1 디렉터리 구조

```
load-test/
├── locustfile.py          ← 기본 테스트 시나리오
├── locustfile_llm.py      ← LLM 엔드포인트 테스트
├── locustfile_distributed.py  ← 분산 테스트
└── results/               ← CSV 결과 파일
    ├── results_stats.csv
    └── results_failures.csv
```

### 3.2 User 클래스

**가상 사용자 한 명의 행동을 정의**하는 클래스. `HttpUser`를 상속받아 작성한다.

```python
# locustfile.py

from locust import HttpUser, task, between

class FastAPIUser(HttpUser):
    # wait_time: 각 태스크 실행 사이 대기 시간 (초)
    # between(1, 3) → 1~3초 사이 랜덤 대기
    wait_time = between(1, 3)

    # host: --host 옵션으로 덮어쓸 수 있음
    host = "http://localhost:8000"

    @task
    def get_health(self):
        self.client.get("/health")

    @task(3)                          # 가중치 3 → 다른 task보다 3배 자주 실행
    def predict(self):
        self.client.post(
            "/predict",
            json={"text": "안녕하세요, 테스트 요청입니다."},
        )
```

### 3.3 @task 데코레이터

```python
from locust import HttpUser, task, between

class APIUser(HttpUser):
    wait_time = between(0.5, 2)

    @task(1)             # 가중치 1: 실행 빈도 낮음
    def get_items(self):
        """상품 목록 조회"""
        self.client.get("/api/items")

    @task(3)             # 가중치 3: 가장 자주 실행
    def search_items(self):
        """상품 검색 (가장 많이 사용되는 기능)"""
        self.client.get(
            "/api/search",
            params={"q": "노트북", "limit": 10},
            name="/api/search?q=[query]",  # name: 통계 그룹핑용 이름 (URL 변수 통합)
        )

    @task(2)
    def create_order(self):
        """주문 생성"""
        response = self.client.post(
            "/api/orders",
            json={"item_id": 1, "quantity": 2},
            headers={"Authorization": f"Bearer {self.token}"},
        )
        # 응답 코드 검증
        if response.status_code != 201:
            response.failure(f"주문 생성 실패: {response.status_code}")
```

> **💡 팁**: `name` 파라미터로 URL 패턴을 그룹핑하지 않으면 `/api/items/1`, `/api/items/2`가 각각 별도 통계로 분산되어 결과 분석이 어렵다. `/api/items/[id]` 형식으로 통합한다.

### 3.4 on_start / on_stop

```python
from locust import HttpUser, task, between

class AuthenticatedUser(HttpUser):
    wait_time = between(1, 2)

    def on_start(self):
        """가상 사용자 생성 시 1회 실행 — 로그인, 초기화 등"""
        response = self.client.post(
            "/auth/login",
            json={"username": "testuser", "password": "testpass"},
        )
        data = response.json()
        # 발급받은 토큰을 인스턴스 변수에 저장
        self.token = data.get("access_token", "")
        self.user_id = data.get("user_id", 1)

    def on_stop(self):
        """가상 사용자 종료 시 1회 실행 — 로그아웃, 정리 등"""
        self.client.post(
            "/auth/logout",
            headers={"Authorization": f"Bearer {self.token}"},
        )

    @task
    def get_profile(self):
        """on_start에서 저장한 토큰 사용"""
        self.client.get(
            f"/users/{self.user_id}/profile",
            headers={"Authorization": f"Bearer {self.token}"},
            name="/users/[id]/profile",
        )
```

---

## 4. 실전 예시 — FastAPI 부하 테스트

### 4.1 FastAPI 예시 서버

```python
# main.py (테스트 대상 서버)
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class PredictRequest(BaseModel):
    text: str

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/predict")
def predict(req: PredictRequest):
    # 실제로는 모델 추론 로직
    return {"input": req.text, "result": "긍정"}

@app.get("/items/{item_id}")
def get_item(item_id: int):
    return {"item_id": item_id, "name": f"상품_{item_id}"}
```

### 4.2 FastAPI 전용 locustfile

```python
# locustfile.py

from locust import HttpUser, task, between
import random

class FastAPIUser(HttpUser):
    wait_time = between(0.5, 2)
    host = "http://localhost:8000"

    def on_start(self):
        """초기 연결 확인"""
        response = self.client.get("/health")
        if response.status_code != 200:
            self.environment.runner.quit()   # 서버 이상 시 테스트 중단

    @task(5)
    def predict_text(self):
        """주요 추론 엔드포인트 — 가장 높은 가중치"""
        texts = [
            "이 제품 정말 좋아요!",
            "배송이 너무 느려서 실망했어요.",
            "가격 대비 품질이 훌륭합니다.",
        ]
        self.client.post(
            "/predict",
            json={"text": random.choice(texts)},
        )

    @task(2)
    def get_item(self):
        """상품 조회"""
        item_id = random.randint(1, 100)
        self.client.get(
            f"/items/{item_id}",
            name="/items/[id]",   # URL 파라미터 통합
        )

    @task(1)
    def health_check(self):
        self.client.get("/health")
```

---

## 5. LLM Inference Endpoint 부하 테스트

### 5.1 HuggingFace Endpoint + TGI/vLLM 테스트

```python
# locustfile_llm.py

from locust import HttpUser, task, between, constant
import json
import os

# 테스트용 다양한 입력 (실제 사용 패턴 반영)
TEST_PROMPTS = [
    "### 질문:\n반품은 어떻게 하나요?\n\n### 답변:\n",
    "### 질문:\n배송 기간이 얼마나 걸리나요?\n\n### 답변:\n",
    "### 질문:\n사이즈 교환이 가능한가요?\n\n### 답변:\n",
]

class LLMUser(HttpUser):
    # LLM은 응답이 느리므로 wait_time을 짧게 설정
    wait_time = constant(0)   # 대기 없이 즉시 다음 요청
    host = os.getenv("ENDPOINT_URL", "http://localhost:8080")

    def on_start(self):
        self.headers = {
            "Authorization": f"Bearer {os.getenv('HF_TOKEN', '')}",
            "Content-Type": "application/json",
        }

    @task(1)
    def generate_text(self):
        """TGI /generate 엔드포인트 테스트"""
        import random
        payload = {
            "inputs": random.choice(TEST_PROMPTS),
            "parameters": {
                "max_new_tokens": 128,   # 테스트 시 짧게 설정
                "temperature": 0.7,
                "do_sample": True,
            }
        }
        with self.client.post(
            "/generate",
            json=payload,
            headers=self.headers,
            catch_response=True,    # 응답 수동 검증
        ) as response:
            if response.status_code == 200:
                data = response.json()
                if "generated_text" not in data:
                    response.failure("generated_text 필드 없음")
                else:
                    response.success()
            elif response.status_code == 503:
                response.failure("서버 과부하 (503)")
            else:
                response.failure(f"오류: {response.status_code}")

    @task(1)
    def chat_completion(self):
        """OpenAI 호환 /v1/chat/completions 엔드포인트 테스트"""
        import random
        payload = {
            "model": "tgi",
            "messages": [
                {"role": "system", "content": "당신은 친절한 상담 AI입니다."},
                {"role": "user", "content": random.choice(TEST_PROMPTS)},
            ],
            "max_tokens": 128,
            "temperature": 0.7,
        }
        with self.client.post(
            "/v1/chat/completions",
            json=payload,
            headers=self.headers,
            catch_response=True,
        ) as response:
            if response.status_code == 200:
                response.success()
            else:
                response.failure(f"오류: {response.status_code}, body: {response.text[:100]}")
```

> **💡 팁**: LLM 부하 테스트 시 `max_new_tokens`를 실제 운영값보다 짧게(128 이하) 설정한다. 긴 생성은 응답 시간이 과도하게 늘어나 정확한 처리량 측정이 어렵다.

---

## 6. Master/Worker 분산 테스트

### 6.1 분산 구조

```
단일 머신의 한계:
  Locust 1개 프로세스 → CPU 병목 → 초당 최대 수백 req 생성 한계

분산 구조:
  Master (1개) ─── 테스트 조율, 결과 집계, Web UI 제공
      ├── Worker 1 ─ 실제 요청 생성 (가상 사용자 담당)
      ├── Worker 2 ─ 실제 요청 생성
      └── Worker N ─ 실제 요청 생성
  → Worker 수만큼 처리 가능 사용자 수 확장
```

### 6.2 실행 방법

```bash
# 1. Master 실행 (Web UI 포함)
locust -f locustfile.py --master --host http://your-api-server.com

# 2. Worker 실행 (각 서버 또는 터미널에서)
locust -f locustfile.py --worker --master-host 127.0.0.1

# Worker 여러 개 실행 (같은 머신, 멀티코어 활용)
locust -f locustfile.py --worker --master-host 127.0.0.1 &
locust -f locustfile.py --worker --master-host 127.0.0.1 &
locust -f locustfile.py --worker --master-host 127.0.0.1 &

# Headless 분산 실행 (CI/CD 자동화)
# Master
locust -f locustfile.py --master --headless \
  --users 500 --spawn-rate 50 --run-time 120s \
  --csv=results/dist_test

# Worker (별도 터미널)
locust -f locustfile.py --worker --master-host 127.0.0.1
```

### 6.3 Docker Compose 분산 테스트

```yaml
# docker-compose.yml

version: "3"
services:
  master:
    image: locustio/locust
    ports:
      - "8089:8089" # Web UI 포트
    volumes:
      - ./locustfile.py:/mnt/locust/locustfile.py
    command: -f /mnt/locust/locustfile.py --master --host http://api-server:8000

  worker:
    image: locustio/locust
    volumes:
      - ./locustfile.py:/mnt/locust/locustfile.py
    command: -f /mnt/locust/locustfile.py --worker --master-host master
    deploy:
      replicas: 4 # Worker 4개 실행
    depends_on:
      - master
```

```bash
# Docker Compose로 분산 테스트 실행
docker-compose up --scale worker=4
# → http://localhost:8089 접속 후 Web UI에서 사용자 수 설정 및 시작
```

---

## 7. 결과 분석 및 CSV 출력

### 7.1 CSV 결과 파일

```bash
locust -f locustfile.py --headless \
  --users 100 --spawn-rate 10 --run-time 60s \
  --host http://localhost:8000 \
  --csv=results/load_test   # 결과 파일 prefix

# 생성 파일:
# results/load_test_stats.csv         ← 엔드포인트별 통계
# results/load_test_failures.csv      ← 실패 요청 목록
# results/load_test_stats_history.csv ← 시간별 통계 변화
```

### 7.2 stats.csv 주요 컬럼

```
Type        : 요청 메서드 (GET, POST)
Name        : 엔드포인트 경로
Request Count  : 총 요청 수
Failure Count  : 실패 수
Median Response Time  : p50 응답 시간 (ms)
95%ile Response Time  : p95 응답 시간 (ms)
99%ile Response Time  : p99 응답 시간 (ms)
Average Response Time : 평균 응답 시간 (ms)
Min Response Time     : 최소 응답 시간 (ms)
Max Response Time     : 최대 응답 시간 (ms)
Average Content Size  : 평균 응답 크기 (bytes)
Requests/s    : 초당 요청 처리 수 (RPS)
Failures/s    : 초당 실패 수
```

### 7.3 성능 기준 판단 예시

```python
# results/load_test_stats.csv 분석 체크포인트

판단 기준 예시 (서비스별 상이):
  RPS             >= 목표치           → 통과
  p99 응답 시간   <= 2000ms           → 통과
  실패율          <= 1% (Failure/s)   → 통과
  에러 유형       5xx 없어야 함        → 통과

자주 보이는 오류와 원인:
  ConnectionRefusedError → 서버 다운 또는 포트 오류
  504 Gateway Timeout    → 서버 처리 시간 초과, 타임아웃 설정 확인
  503 Service Unavailable → 서버 과부하, Scale Out 필요
  429 Too Many Requests  → Rate Limit 초과, 엔드포인트 정책 확인
```

> **💡 팁**: 부하 테스트는 **점진적으로** 사용자 수를 늘려가며 어느 지점에서 p99가 급격히 증가하는지 확인한다. 그 지점이 서버의 실질적 한계 용량이다.

---

## 참고: 주요 명령어 요약

```bash
# 기본 Web UI 실행
locust -f locustfile.py --host http://localhost:8000

# Headless 자동 실행
locust -f locustfile.py --headless \
  --host http://localhost:8000 \
  --users 200 \
  --spawn-rate 20 \
  --run-time 120s \
  --csv=results/test

# 분산 - Master
locust -f locustfile.py --master --host http://api-server.com

# 분산 - Worker
locust -f locustfile.py --worker --master-host <MASTER_IP>

# Docker Compose 분산
docker-compose up --scale worker=4
```

## 참고: 트러블슈팅 체크리스트

```
요청이 모두 실패할 때
1. [ ] --host URL이 정확한가? (http:// 포함 여부 확인)
2. [ ] 대상 서버가 실행 중인가?
3. [ ] 방화벽 또는 ACG에서 Locust 실행 머신의 IP가 허용되어 있는가?

응답 시간이 갑자기 급증할 때
4. [ ] 서버 CPU/메모리 사용률 확인 (nvidia-smi, htop)
5. [ ] DB 커넥션 풀 고갈 아닌가?
6. [ ] LLM 엔드포인트라면 max_new_tokens를 줄여 테스트

분산 Worker가 Master에 연결 안 될 때
7. [ ] Master IP/포트(5557)가 방화벽에서 허용되어 있는가?
8. [ ] --master-host가 Master의 실제 IP인가? (127.0.0.1은 로컬 전용)
```

## 참고: 시각화 방법

### 1. 대화형 대시보드 및 동적 발표용: Plotly

장점: 발표 중 마우스를 올려 정확한 동시 접속자 수(Users)나 TPS(초당 트랜잭션 수), 95% 응답 시간(ms)을 직접 찍어서 보여줄 수 있어 설득력이 높습니다.

추천 차트: X축을 시간(Timestamp)으로 두고 Y축에 RPS와 Failures/s를 이중 축으로 겹쳐 그린 꺾은선 그래프.

### 2. 슬라이드 삽입용 정적 이미지: Seaborn

장점: 디자인이 깔끔하고 색감이 세련되어 PPT나 보고서에 정적 이미지로 박아 넣기에 가장 좋습니다.

추천 차트: 전체 테스트 기간 동안의 응답 시간 분포를 보여주는 박스 플롯(Box Plot)이나 바이올린 플롯(Violin Plot). (예: "특정 API의 응답 속도 편차가 심하다"는 점을 한눈에 증명 가능)

### 3. 빠른 코드 구현: Pandas 내장 시각화

장점: 사실 Pandas 라이브러리 자체에도 Matplotlib 기반 시각화 기능이 내장되어 있습니다. df.plot() 한 줄로도 기본적인 흐름을 빠르게 뽑아낼 수 있습니다.

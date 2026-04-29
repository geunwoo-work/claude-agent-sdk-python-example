# SessionStore 레퍼런스 어댑터

> **인터페이스 검증용 레퍼런스 구현. 패키징되어 있지 않고, 프로덕션 코드로 유지보수되지도 않는다.**

[`SessionStore`](https://github.com/anthropics/claude-agent-sdk-python/blob/main/src/claude_agent_sdk/types.py) 프로토콜의 레퍼런스 구현 모음이다 — 자기 프로젝트에 그대로 복사해 쓰고, 백엔드 클라이언트를 설치한 뒤, `run_session_store_conformance`로 검증하면 된다.

이 어댑터들은 SDK 패키지(`src/`)가 아닌 `examples/`에 위치한다. 무거운 옵셔널 의존성을 SDK 본체에 끌어들이지 않기 위해서다. 원본 SDK 저장소의 테스트 스위트가 이 어댑터들을 import해서 돌려보며, `SessionStore` 프로토콜이 in-memory 디폴트 너머까지도 일반화됨을 증명한다. 여기 있는 어댑터는 모두 13개 conformance 계약을 통과한다.

## 자기 어댑터를 검증하기

이 어댑터를 자기 프로젝트로 복사하든, 새로 작성하든 — `SessionStore` 프로토콜의 동작 계약을 만족하는지 다음 conformance harness로 단언하라.

```python
import pytest
from claude_agent_sdk.testing import run_session_store_conformance

@pytest.mark.asyncio
async def test_my_store_conformance():
    await run_session_store_conformance(lambda: MyStore(...))
```

## 예제 테스트 실행 (원본 SDK 저장소 기준)

원본 [`anthropics/claude-agent-sdk-python`](https://github.com/anthropics/claude-agent-sdk-python) 저장소에서 옵셔널 `[examples]` 의존성 그룹을 설치한 뒤 단위 테스트를 돌린다. 각 테스트는 `importorskip`을 쓰므로, 그룹이 미설치된 환경에서는 자동 skip된다 — 기본 CI는 영향받지 않는다.

```bash
pip install -e '.[dev,examples]'
pytest tests/test_example_s3_session_store.py \
       tests/test_example_redis_session_store.py \
       tests/test_example_postgres_session_store.py -v
```

S3와 Redis는 in-process mock(`moto`, `fakeredis`)을 쓰지만, Postgres는 live-only다. 세 백엔드 모두 live e2e 스위트는 해당 `SESSION_STORE_*` 환경변수가 설정되지 않으면 skip된다 — 자세한 건 아래 각 섹션 참고.

## 프로덕션 체크리스트

이 어댑터들은 레퍼런스 코드다. 프로덕션 환경에서 돌리기 전에 아래 항목들을 점검하라.

### 모든 어댑터에 공통

- `run_session_store_conformance`는 *정합성*을 증명할 뿐, *복원력*은 증명하지 않는다 — 예상 처리량 하에서 직접 부하 테스트할 것.
- `append()` 실패는 로그로 기록되고 `MirrorErrorMessage`를 발행하지만, 대화 자체는 절대 막지 않는다. 조용히 미러링이 끊기는 사고를 막으려면 이 메시지를 모니터링하라.

### S3

- 버킷/프리픽스에 필요한 IAM action: `s3:PutObject`, `s3:GetObject`, `s3:ListBucket`, `s3:DeleteObject`.
- 파트 파일 정렬은 **클라이언트 측 wall clock**을 쓴다. 여러 writer 인스턴스의 시계 편차가 1초를 넘으면 `load()` 결과 순서가 어긋날 수 있다. NTP를 쓰거나 세션당 단일 writer 정책을 둘 것.
- 보관 기간 관리는 S3 라이프사이클 정책으로 처리하라 — SDK는 자동 삭제하지 않는다.
- 한 세션의 파트 파일이 1000개를 넘어가면 `load()`가 페이지네이션은 정상적으로 처리하지만 지연이 선형으로 늘어난다. 주기적 컴팩션을 고려하라.

### Redis

- `maxmemory-policy noeviction`을 설정하라 (또는 전용 DB를 쓰라) — eviction이 발생하면 세션 데이터가 조용히 사라진다.
- 리스트는 무제한이다. TTL이 필요하면 서브클래스에서 `EXPIRE`를 구현하라.
- Redis Cluster: 같은 `{project_key}:{session_id}` 프리픽스를 가진 키들은 동일 슬롯으로 해시되어야 한다 — Cluster를 쓴다면 `{...}` 해시 태그로 감쌀 것.
- `project_key`나 `session_id`를 SDK 밖에서 직접 만든다면 `:` (키 구분자)를 포함하지 못하게 하라 — 충돌 시 키 간에 데이터가 섞인다. SDK 자체의 `project_key_for_directory()`와 UUID session ID는 이미 안전하다.

### Postgres

- `asyncpg` 풀 크기는 동시 세션 수 이상으로 잡고, 커넥션을 길게 잡는 요청 핸들러 코드와 풀을 공유하지 마라.
- `jsonb`는 키 순서를 재정렬한다 — 계약상 안전하지만, entry를 바이트 비교하지 마라.
- `DELETE WHERE mtime < ...` 같은 보관 기간 잡을 추가하라 — 테이블이 무제한으로 커진다.

---

## S3 — `s3_session_store.py`

JSONL 파트 파일로 트랜스크립트를 저장한다.

```
s3://{bucket}/{prefix}{project_key}/{session_id}/part-{epochMs13}-{rand6}.jsonl
```

`append()`는 새 파트를 한 개 쓰고, `load()`는 list → sort → concat 한다.

### 설치

`boto3`는 `claude-agent-sdk`의 의존성이 **아니다** — 직접 설치한다.

```bash
pip install claude-agent-sdk boto3
```

### 사용법

```python
import anyio
import boto3

from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query
from my_project.stores import S3SessionStore  # 자기 프로젝트로 복사한 사본

store = S3SessionStore(
    bucket="my-claude-sessions",
    prefix="transcripts",
    client=boto3.client("s3", region_name="us-east-1"),
)


async def main() -> None:
    async for message in query(
        prompt="Hello!",
        options=ClaudeAgentOptions(session_store=store),
    ):
        # 메시지가 자동으로 S3에 미러링된다.
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


anyio.run(main)
```

### S3로부터 resume

```python
async for message in query(
    prompt="Continue where we left off",
    options=ClaudeAgentOptions(
        session_store=store,
        resume="previous-session-id",
    ),
):
    ...
```

### 보관 기간

이 어댑터는 객체를 자체적으로 절대 삭제하지 않는다. 컴플라이언스 요구사항에 맞춰 트랜스크립트를 만료시키려면 버킷/프리픽스에 [S3 라이프사이클 정책](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)을 걸어둘 것.

`delete()`도 구현되어 있지만(세션 전체 파트 삭제), SDK에서 `delete_session_via_store()`를 호출할 때만 발화한다.

`CLAUDE_CONFIG_DIR` 아래 로컬 디스크 트랜스크립트는 별개로 CLI의 `cleanupPeriodDays` 설정에 따라 정리된다.

### 테스트

단위 테스트는 [`moto`](https://github.com/getmoto/moto)로 S3를 in-process mock한다.

```bash
pytest tests/test_example_s3_session_store.py -v
```

### 라이브 S3 e2e

실제 S3 호환 백엔드에 대해 라이브 e2e 스위트를 돌리려면 `SESSION_STORE_S3_*` 환경변수를 세팅하라. 그러면 테스트가 unskip된다. 빠른 로컬 MinIO 예시:

```bash
docker run -d -p 9000:9000 minio/minio server /data
# 버킷 한 번 생성:
docker run --rm --network host minio/mc \
    sh -c 'mc alias set local http://localhost:9000 minioadmin minioadmin && mc mb local/test'

SESSION_STORE_S3_ENDPOINT=http://localhost:9000 \
SESSION_STORE_S3_BUCKET=test \
SESSION_STORE_S3_ACCESS_KEY=minioadmin \
SESSION_STORE_S3_SECRET_KEY=minioadmin \
    pytest tests/test_example_s3_session_store_live.py -v
```

매 실행마다 랜덤 키 프리픽스를 쓰고 teardown에서 그 아래를 모두 삭제한다.

이 어댑터는 TypeScript SDK의 [`examples/session-stores/s3/`](https://github.com/anthropics/claude-agent-sdk-typescript/tree/main/examples/session-stores/s3)를 미러링한다.

---

## Redis — `redis_session_store.py`

[`redis-py`](https://github.com/redis/redis-py)의 `redis.asyncio` 클라이언트를 백엔드로 쓴다.

### 설치

```bash
pip install claude-agent-sdk redis
```

### 사용법

```python
import redis.asyncio as redis
from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query

from redis_session_store import RedisSessionStore

store = RedisSessionStore(
    client=redis.Redis(host="localhost", port=6379, decode_responses=True),
    prefix="transcripts",
)

async for message in query(
    prompt="Hello!",
    options=ClaudeAgentOptions(session_store=store),
):
    if isinstance(message, ResultMessage) and message.subtype == "success":
        print(message.result)
```

클라이언트는 **반드시** `decode_responses=True`로 만들어야 한다 — 어댑터가 `LRANGE` 결과의 각 원소를 `json.loads`하며 `bytes`가 아닌 `str`을 기대한다.

### 키 스킴

```
{prefix}:{project_key}:{session_id}             list   — 메인 트랜스크립트 entry (각각 JSON)
{prefix}:{project_key}:{session_id}:{subpath}   list   — 서브에이전트 트랜스크립트
{prefix}:{project_key}:{session_id}:__subkeys   set    — 이 세션 아래의 subpath 집합
{prefix}:{project_key}:__sessions               zset   — session_id → mtime(ms)
```

`append()`는 `RPUSH` 한 번 + 인덱스 갱신을 단일 `MULTI`로 묶는다. `load()`는 `LRANGE 0 -1`이다.

### 보관 기간

이 어댑터는 키를 자체적으로 만료시키지 않는다. 컴플라이언스 요구사항에 맞춰 트랜스크립트를 만료시키려면 [Redis 키 만료](https://redis.io/docs/latest/commands/expire/)를 설정하거나 자기 프리픽스를 주기적으로 sweep하라.

`delete()`도 구현되어 있지만(서브패스 리스트와 인덱스 entry까지 cascade), SDK에서 `delete_session_via_store()`를 호출할 때만 발화한다.

`CLAUDE_CONFIG_DIR` 아래 로컬 디스크 트랜스크립트는 별개로 CLI의 `cleanupPeriodDays` 설정에 따라 정리된다.

### Redis로부터 resume

```python
async for message in query(
    prompt="Continue where we left off",
    options=ClaudeAgentOptions(
        session_store=store,
        resume="previous-session-id",
    ),
):
    ...
```

### 테스트

단위 테스트는 [`fakeredis`](https://github.com/cunla/fakeredis-py)로 Redis를 in-process mock한다.

```bash
pytest tests/test_example_redis_session_store.py -v
```

### 라이브 Redis e2e

별도 테스트 모듈이 **실제** Redis 서버를 상대로 어댑터를 검증한다. `SESSION_STORE_REDIS_URL`이 세팅되지 않으면 skip된다.

```bash
docker run -d -p 6379:6379 redis:7-alpine
SESSION_STORE_REDIS_URL=redis://localhost:6379/0 \
    pytest tests/test_example_redis_session_store_live.py -v
```

매 실행마다 랜덤 `test-{hex}` 프리픽스 아래 쓰고, teardown에서 `SCAN`/`DEL`로 정리한다.

이 어댑터는 TypeScript SDK의 `RedisSessionStore` 레퍼런스 구현을 미러링한다.

---

## Postgres — `postgres_session_store.py`

네이티브 asyncio Postgres 드라이버 [`asyncpg`](https://github.com/MagicStack/asyncpg)를 백엔드로 쓴다.

### 설치

```bash
pip install claude-agent-sdk asyncpg
```

### 사용법

```python
import asyncpg
from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query

from postgres_session_store import PostgresSessionStore

pool = await asyncpg.create_pool("postgresql://...")
store = PostgresSessionStore(pool=pool)
await store.create_schema()  # idempotent CREATE TABLE IF NOT EXISTS

async for message in query(
    prompt="Hello!",
    options=ClaudeAgentOptions(session_store=store),
):
    if isinstance(message, ResultMessage) and message.subtype == "success":
        print(message.result)
```

### 스키마

트랜스크립트 entry당 한 행. `seq`(`bigserial`)가 `(project_key, session_id, subpath)` 키 안에서 entry 순서를 결정한다.

```sql
CREATE TABLE IF NOT EXISTS claude_session_store (
  project_key text   NOT NULL,
  session_id  text   NOT NULL,
  subpath     text   NOT NULL DEFAULT '',
  seq         bigserial,
  entry       jsonb  NOT NULL,
  mtime       bigint NOT NULL,
  PRIMARY KEY (project_key, session_id, subpath, seq)
);
CREATE INDEX IF NOT EXISTS claude_session_store_list_idx
  ON claude_session_store (project_key, session_id) WHERE subpath = '';
```

`append()`는 `INSERT ... SELECT unnest($entries::jsonb[])` 한 번이고, `load()`는 `SELECT entry ... ORDER BY seq`다.

참고: 이 스키마는 TypeScript SDK의 Postgres 레퍼런스 어댑터와 다르다 (TS 쪽은 기본 테이블명이 `claude_session_entries`, 메인 트랜스크립트의 subpath sentinel이 `''`이 아닌 `NULL`, `mtime`이 epoch-ms 대신 `created_at TIMESTAMPTZ`다). 두 SDK가 한 Postgres 테이블을 공유하려면 단일 스키마로 먼저 정렬해야 한다.

### JSONB 키 순서

entry는 `jsonb`로 저장되며, 읽어올 때 **객체 키 순서가 재정렬된다** (짧은 키 먼저, 같으면 바이트 순). 이는 `SessionStore` 계약이 명시적으로 허용하는 동작이다 — `load()`는 *deep-equal*만 보장하지 *byte-equal*은 보장하지 않는다. SDK는 저장된 entry를 바이트 비교하지 않으며, `*_from_store` 읽기 헬퍼는 재직렬화 시 `"type"`을 첫 키로 끌어올려 SDK의 lite-parse 태그 스캔이 깨지지 않게 한다. 바이트 안정 저장이 필요하면 컬럼을 `json` (텍스트 그대로 보존) 또는 `text`로 바꾸면 된다.

### 보관 기간

이 어댑터는 행을 자체적으로 절대 삭제하지 않는다. 컴플라이언스 요구사항에 맞춰 만료시키려면 스케줄 잡으로 `DELETE FROM claude_session_store WHERE mtime < $cutoff`를 돌리거나 테이블을 `mtime` 기준으로 파티셔닝하라.

`delete()`도 구현되어 있지만(서브패스 행까지 cascade), SDK에서 `delete_session_via_store()`를 호출할 때만 발화한다.

`CLAUDE_CONFIG_DIR` 아래 로컬 디스크 트랜스크립트는 별개로 CLI의 `cleanupPeriodDays` 설정에 따라 정리된다.

### Postgres로부터 resume

```python
async for message in query(
    prompt="Continue where we left off",
    options=ClaudeAgentOptions(
        session_store=store,
        resume="previous-session-id",
    ),
):
    ...
```

### 라이브 Postgres e2e

`moto`/`fakeredis`에 견줄 만한 in-process Postgres mock이 없으므로, Postgres 테스트는 실제 서버를 상대로 **live-only**로 돌아간다. `SESSION_STORE_POSTGRES_URL`이 세팅되지 않으면 자동 skip된다.

```bash
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:16-alpine

SESSION_STORE_POSTGRES_URL=postgresql://postgres:postgres@localhost:5432/postgres \
    pytest tests/test_example_postgres_session_store.py -v
```

매 실행마다 랜덤 suffix 테이블을 만들고 teardown에서 `DROP`하므로, 대상 DB는 깨끗한 상태로 남는다.

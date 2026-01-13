# Architecture

이 프로젝트는 크게 2개의 흐름으로 나뉩니다.

- **Search API Flow**: 사용자의 검색 요청을 받아 Elasticsearch 기반(하이브리드)으로 결과를 반환
- **Worker Flow**: RabbitMQ로 전달되는 도서 변경 이벤트를 소비해 Elasticsearch 색인을 갱신

---

## 1) Search API Flow (일반/AI 공통)

```mermaid
flowchart LR
  U[User] --> API[Search API]
  API --> ES[Elasticsearch]
  ES --> API
  API --> U
```
- 일반 검색/AI 검색 모두 "최종 후보 도서 검색" 단계에서 Elasticsearch를 호출
- AI 검색은 후보 생성 이후 추가적으로 Reranker, Gemini API를 호출하여 결과를 가공

---

## 2) AI Search Flow (Ollama + Reranker + Gemini)

```mermaid
sequenceDiagram
  participant U as User
  participant API as Search API
  participant OL as Ollama(Embedding)
  participant ES as Elasticsearch
  participant RR as Reranker
  participant GM as Gemini 2.5 Flash
  participant RDS as Redis(Cache)

  U->>API: GET /api/search/ai?query=...
  API->>RDS: 캐시 조회
  alt cache hit
    RDS-->>API: 캐시된 응답
    API-->>U: 응답 반환
  else cache miss
    API->>OL: 쿼리 임베딩 생성
    OL-->>API: 임베딩 벡터
    API->>ES: 후보 도서 검색
    ES-->>API: 후보 도서 리스트
    API->>RR: 리랭킹 요청
    RR-->>API: 리랭킹된 도서 리스트
    API->>GM: 추천 사유 생성
    GM-->>API: 추천 사유
    API->>RDS: 캐시 저장
    API-->>U: 응답 반환
  end
```
- 사용자가 AI 검색을 요청하면 먼저 Redis 캐시를 조회
- 캐시 미스 시 Ollama로 쿼리 임베딩 생성 → Elasticsearch로 후보 도서 검색 → Reranker로 리랭킹 → Gemini로 추천 사유 생성 → Redis에 캐시 저장 → 사용자에게 응답 반환
- 캐시 히트 시 Redis에서 바로 응답 반환

---

## 3) Worker Flow (RabbitMQ -> ES 반영)

```mermaid
flowchart TB
  RMQ[RabbitMQ]

  subgraph LANES[ ]
    direction TB

    subgraph UP[Upsert]
      direction LR
      UQ[Upsert Q] -->|consume| WU[Worker] --> EMB[Embed Ollama] --> ESU[ES Upsert] -->|ok| UACK[ACK]
      EMB -->|fail| URQ[Upsert Retry Q max3]
      ESU -->|fail| URQ
      URQ -->|requeue| UQ
      URQ -->|exceeded| UDLQ[Upsert DLQ]
    end

    subgraph DEL[Delete]
      direction LR
      DQ[Delete Q] -->|consume| WD[Worker] --> ESD[ES Delete] -->|ok| DACK[ACK]
      ESD -->|fail| DRQ[Delete Retry Q max3]
      DRQ -->|requeue| DQ
      DRQ -->|exceeded| DDLQ[Delete DLQ]
    end
  end

  RMQ --> UQ
  RMQ --> DQ

```
- RabbitMQ로부터 도서 등록/수정/삭제 메시지를 수신
- 등록/수정 시 Ollama로 임베딩 생성 후 Elasticsearch에 Upsert
- 삭제 시 Elasticsearch에 Delete 요청
- 처리 실패 시 최대 3회 재시도 후, 재시도 초과 시 DLQ(Dead Letter Queue)로 메시지 이동

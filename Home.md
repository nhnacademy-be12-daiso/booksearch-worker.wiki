# Search Service

도서 검색(기본/AI) API와, 도서 데이터 변경(등록/수정/삭제)을 Elasticsearch에 반영하는 **RabbitMQ 기반 Worker**를 함께 담은 Spring Boot 프로젝트입니다.  
검색 API는 **하이브리드 검색(BM25 + Vector)** 흐름을 기반으로 하고, Worker는 **임베딩 생성(Ollama) + ES Upsert/Delete + Retry/DLQ** 처리를 담당합니다.

---

## What this repository provides

### 1) Search API
- **일반 검색**: 하이브리드 검색(BM25 + Vector) 기반 도서 검색
- **AI 검색**: Ollama 임베딩 + Reranker + Gemini 연동으로 개인 맞춤형 추천 및 설명 생성
- **Redis 캐싱**: AI 검색 결과 캐싱으로 성능 최적화
- **할인 정책 적용**: Redis 캐싱 기반 할인율/정책 적용 후 최종 가격 계산

### 2) Worker (RabbitMQ 기반)
- 도서 등록/수정 메시지 처리 → 임베딩 생성(Ollama) → Elasticsearch **Upsert**
- 도서 삭제 메시지 처리 → Elasticsearch **Delete**
- 실패 시 **최대 3회 재시도** + 초과 시 **DLQ 처리**

### 3) Testing
- JUnit5 + Mockito 기반 단위/통합 테스트
- SonarQube로 품질 관리 및 테스트 커버리지(목표: 80%+)

---

## Documentation
1. [Tech Stack](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/Tech-Stack): 사용된 기술 스택 및 라이브러리
2. [Architecture & Search Pipeline](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/Architecture-Search-Pipeline): 시스템 아키텍처 및 검색 파이프라인 흐름
3. [Design Logs](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/Decision-Log): 주요 설계 결정 및 배경
    - [DL-01. 검색 파이프라인 개선: 리랭킹 도입 및 일반/AI 검색 분리](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-01-remove-rerank-from-basic-search)
    - [DL-02. 캐시 전략 재정의: 일반 검색 제외, AI 검색만 의미 기반 캐싱](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-02-cache-strategy-only-ai)
    - [DL-03. RabbitMQ 기반 Worker 도입: 도서 변경 이벤트 비동기 처리](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-03-async-ai-analysis-rollback)
    - [DL-04. 외부 API 실패 시 검색 결과 공백 방지: 단계별 Fallback](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-04-fallback-when-external-api-fails)
    - [DL-05. 리랭킹 입력 Top-N 제한(50 → 10)](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-05-rerank-topn-10)
    - [DL-06. Gemini 호출 축소(Top 5 + 200자 제한)로 429/timeout 완화](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-06-gemini-top5-limit)

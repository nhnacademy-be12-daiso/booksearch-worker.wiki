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

## Where to start
1. [Quickstart](Quickstart) 로 로컬 실행 / 최소 동작 확인
2. [Architecture](Architecture) 로 전체 흐름 이해
3. [Search API](Search-API) / [Worker](Worker) 로 상세 동작 확인
4. [Testing Strategy](Testing-Strategy) 로 테스트 구성 확인

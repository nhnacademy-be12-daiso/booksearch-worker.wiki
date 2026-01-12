# Search Service

이 위키는 `daiso-book` 프로젝트에서 **검색 도메인(Search)을** 담당하며,
검색 품질과 응답 속도, 그리고 외부 의존성(Embedding / Rerank / LLM)의 실패를 어떻게 다뤘는지
**고민 과정(Decision)과 결과(적용 내용)를** 기록한 문서입니다.

> 목표: “AI를 붙였다”보다, **검색이 끊기지 않게 만들기**와  
> **사용자 체감이 큰 구간에 리소스를 집중하는 설계**를 보여주는 것

---

## 주요 내용
- **Architecture & Search Pipeline**: 전체 흐름(일반 검색 / AI 검색 / Worker / Cache)을 한 번에 보기
- **Decision Log**: 성능/안정성 문제를 어떻게 정의하고 어떤 트레이드오프로 해결했는지
- **Tech Stack**: 사용 기술과 선택 이유

---

## 목차 
1. [Architecture & Search Pipeline](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/Architecture-Search-Pipeline): 시스템 아키텍처 및 검색 파이프라인 흐름
2. [Decision-Log](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/Decision-Log): 주요 설계 결정 및 배경
    - [DL-01. 검색 파이프라인 개선: 리랭킹 도입 및 일반/AI 검색 분리](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-01-remove-rerank-from-basic-search)
    - [DL-02. 캐시 전략 재정의: 일반 검색 제외, AI 검색만 의미 기반 캐싱](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-02-cache-strategy-only-ai)
    - [DL-03. RabbitMQ 기반 Worker 도입: 도서 변경 이벤트 비동기 처리](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-03-async-ai-analysis-rollback)
    - [DL-04. 외부 API 실패 시 검색 결과 공백 방지: 단계별 Fallback](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-04-fallback-when-external-api-fails)
    - [DL-05. 리랭킹 입력 Top-N 제한(50 → 10)](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-05-rerank-topn-10)
    - [DL-06. Gemini 호출 축소(Top 5 + 200자 제한)로 429/timeout 완화](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/DL-06-gemini-top5-limit)
3. [Tech Stack](https://github.com/nhnacademy-be12-daiso/booksearch-worker/wiki/Tech-Stack): 사용된 기술 스택 및 라이브러리

---

## 핵심 결정 요약
- 일반 검색에서 리랭킹 제거: 핵심 경로 응답성 확보
- AI 검색만 캐싱: Komoran 기반 키워드 추출 + 정렬로 의미 중심 캐시 키 구성
- 외부 API 실패 시 fallback: 결과 공백 방지(최소 결과 보장)
- Rerank Top-N 제한(50 → 10): 체감 품질 유지 + 지연 케이스 감소
- Gemini Top-M 제한(Top 5) + 200자 제한: 429/timeout 빈도 완화

➡️ 자세한 내용은 Decision Log에서 확인할 수 있습니다.

---

## 관련 링크
- Project Repo: https://github.com/nhnacademy-be12-daiso
- Worker/Search Repo(Wiki 기준): https://github.com/nhnacademy-be12-daiso/booksearch-worker
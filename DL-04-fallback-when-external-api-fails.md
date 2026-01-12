# DL-04. 외부 API 실패 시 검색 결과 공백 방지: 단계별 Fallback

## 배경 / 문제
검색 파이프라인에서 embedding/rerank/LLM 같은 외부 의존성이 있다.  
초기에는 외부 API가 실패해도 그 결과를 그대로 다음 단계에 넘기는 방식이었는데, 이 경우 **검색 결과가 비는 상황**이 발생했다.

예: rerank/LLM 실패 → 빈 리스트/파싱 실패 → 최종 응답이 빈 결과

## 목표
- 외부 API가 실패하더라도 **최소한의 검색 결과는 항상 반환**한다.
- 실패가 발생한 지점만 품질이 떨어지고, **핵심 기능(검색 결과 제공)은 유지**한다.

## 결정
외부 API 호출 직전의 후보 리스트를 **fallback 스냅샷**으로 유지하고,
외부 호출이 실패하면 최대 3회 재시도 후, “직전 리스트 상태”로 되돌려 응답한다.

## 구현 요약
- 각 단계(임베딩 → ES → rerank → LLM)에서 실패 가능성을 가정
- 실패 시:
  - 임베딩 실패: 벡터 제외(키워드 기반으로 진행)
  - rerank 실패: 기존 후보 유지(기본 점수/정렬 유지)
  - LLM 실패: AI 설명 없이 결과만 반환

## 결과 / 관찰
- 외부 API 오류가 나도 **검색 결과가 아예 없어지는 케이스가 사라짐**
- “최소 결과 보장”이 되면서 사용자 경험이 안정화됨

## 트레이드오프
- (단점) 외부 단계 실패 시 품질(정렬/설명)은 떨어짐
- (장점) 핵심 기능(검색 결과 제공)은 항상 유지

## 관련 코드/설정(증빙)
- 전체 fallback 흐름: `search/service/SearchService.java`
- 외부 호출 공통 클라이언트/재시도: `search/component/AiClient.java`
- 리랭킹: `search/component/ai/RerankingClient.java`
- LLM 분석/추천: `search/component/ai/LlmAnalysisClient.java`
- timeout 설정: `src/main/resources/application.yml`

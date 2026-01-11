# Decision Log

검색 도메인에서 성능/안정성/사용자 체감을 기준으로 내린 의사결정 기록입니다.  
각 문서는 **문제 → 대안 → 결정 → 결과(체감) → 트레이드오프 → 근거 코드** 순서로 정리했습니다.

## 목록
- [DL-01. 일반 검색에서 리랭킹 제거](./DL-01-remove-rerank-from-basic-search.md)
- [DL-02. 캐시 전략 재정의: 일반 검색 제외, AI 검색만 의미 기반 캐싱](./DL-02-cache-strategy-only-ai.md)
- [DL-03. "AI 분석 비동기 붙이기" 실험 후 보류(원복)](./DL-03-async-ai-analysis-rollback.md)
- [DL-04. 외부 API 실패 시 검색 결과 공백 방지: 단계별 Fallback](./DL-04-fallback-when-external-api-fails.md)
- [DL-05. 리랭킹 입력 Top-N 제한(50 → 10)](./DL-05-rerank-topn-10.md)
- [DL-06. Gemini 호출 축소(Top 5 + 200자 제한)로 429/timeout 완화](./DL-06-gemini-top5-limit.md)

## 공통 원칙
- **핵심 경로(검색 결과 반환)**는 항상 살아있게 유지한다.
- 외부 의존성(embedding/rerank/LLM)은 실패 가능성이 있으므로 **단계별로 degrade/fallback** 한다.
- 수치가 없더라도, “왜 그렇게 판단했는지”와 “어떤 리스크를 줄였는지”를 코드/설정으로 증빙한다.

# Tech Stack

## Backend
- Java 21: 프로그래밍 언어
- Spring Boot: 애플리케이션 프레임워크
- Spring Web: REST API 구현
- Spring WebFlux: 외부 API 호출
- Spring Data Elasticsearch + Elasticsearch Java Client: Elasticsearch 연동
- Redis: 캐싱 및 할인 정책 관리
- RabbitMQ (Spring AMQP): 메시지 큐 기반 비동기 처리

## AI / 검색 관련
- 하이브리드 검색: 텍스트 + 벡터 임베딩 기반 후보 검색
- Ollama API: 도서 메타데이터 기반 임베딩 생성 (bge-m3)
- Reranker API: 후보 도서 리랭킹
- Gemini API 2.5 Flash: 개인 맞춤형 추천 및 간단한 설명 생성

## 기타
- JUnit5, Mockito: 단위 테스트 및 통합 테스트
- SonarQube: 코드 품질 관리 및 테스트 커버리지 분석
- Lombok: 코드 간결화
- Komoran: 한글 형태소 분석기

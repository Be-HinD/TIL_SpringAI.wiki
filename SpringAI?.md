## Spring AI 프레임워크란?
-> Spring AI의 핵심은 근본적인 과제인 기업의 데이터와 API를 AI에 연결시키는 것. (여기서 기업은 개별 종속된 애플리케이션을 의미함)

## Spring AI 특징
- Spring AI는 Claude, OpenAI 등과 같은 다양한 모델을 지원.
- 또한 채팅, 임베딩, Text To Image, Audio, TTS 등의 다양한 유형을 지원.
- Spring 프레임워크의 의도에 따라 Spring AI 또한 POJO 형태의 사용을 장려하고 있으며, AI 모델 출력 또한 구조화된 POJO에 매핑.
- Vector 데이터베이스 드라이버도 다수 지원하며 이식 용이성이 상당히 높은것으로 추정. (RAG도 당연히 지원)
- 도구/함수 호출 지원, AI 모델 평가(할루시네이션 방지) 지원.


## ChatClinet API
- AI 채팅 모델(LLM)과 통신하기 위한 Fluent API로 WebClient 및 RestClient와 유사함.
- 해당 API 적용을 위한 의존성 등의 세팅 파악중.

## Advisors API
- 추가 학습 필요.
- 이식성 증가에 필요.
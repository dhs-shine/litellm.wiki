- turn_off_message_logging은 전역 설정. callback이 여러개라면 일괄로 적용됨 https://docs.litellm.ai/docs/proxy/logging#redact-messages-response-content
- s3 callback은 원본 input / output 포함 log 저장해야 함
- langfuse callback은 input / output redact된 log 저장해야 함
- langfuse만 redact 처리 하기 위한 옵션 추가
- 원래 langfuse callback 구현이 chat completions metadata로 mask_input, mask_output이라는 값을 받으면 마스킹 되는데, 그 부분에다 새로운 환경변수 정의해서 같이 처리함
- https://github.com/dhs-shine/litellm/commit/49c61a530778a541ba0df4b3a8fe5115867f28f2
![image](https://github.com/user-attachments/assets/7fc22365-00bb-46f8-b6b1-29957911c418)

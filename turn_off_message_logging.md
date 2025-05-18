- turn_off_message_logging은 전역 설정. callback이 여러개라면 일괄로 적용됨 https://docs.litellm.ai/docs/proxy/logging#redact-messages-response-content
- s3는 원본 input / output 포함 log
- langfuse는 input / output redact된 log
- 저장하기 위해서 langfuse 전용 turn_off_message_logging 옵션 추가
- 원래 metadata로 mask_input, mask_output 받으면 마스킹 되는데, 거기다 추가 환경변수로 처리함
- https://github.com/dhs-shine/litellm/commit/49c61a530778a541ba0df4b3a8fe5115867f28f2
![image](https://github.com/user-attachments/assets/7fc22365-00bb-46f8-b6b1-29957911c418)

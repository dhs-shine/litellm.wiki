litellm_settings의 turn_off_message_logging 변수에 대해서 얘기해보자. 이 옵션이 켜졌을 때 메시지 부분에 마스킹이 되는건 어느 시점인지 알고싶어. 왜냐하면 나는 callback으로 langfuse와 s3를 등록할건데, s3에는 메시지 마스킹을 하지 않고 저장하고 langfuse에는 메시지 마스킹을 해서 저장하고 싶거든. 

turn_off_message_logging_langfuse라는 새로운 옵션을 추가해서, 전역 turn_off_message_logging을 off로 했더라도 langfuse만 message logging off가능하게 해줄 수 있을까?

아주 좋은 질문입니다! 아래에 핵심 내용을 정리하고, 어떻게 구현하면 될지 설계 방향까지 안내드리겠습니다.
1. 현재 메시지 마스킹(로그 비활성화) 동작 방식
litellm_settings.turn_off_message_logging이 True이면, 모든 콜백(예: s3, langfuse 등)에 메시지/응답이 마스킹되어 전달됩니다.
마스킹은 redact_message_input_output_from_logging 함수에서 처리되며, 이 함수는 내부적으로 should_redact_message_logging을 통해 마스킹 여부를 결정합니다.
이 결정은 전역 옵션, 헤더, 그리고 standard_callback_dynamic_params(콜백별 동적 파라미터)에 따라 이루어집니다.
2. 콜백별로 마스킹 분기(예: langfuse만 마스킹) 가능성
현재 구조는 콜백별로 마스킹을 분기하지 않습니다. 즉, 한 번 마스킹이 결정되면 모든 콜백에 동일하게 적용됩니다.
콜백별로 분기하려면, 각 콜백 실행 시점에 별도의 마스킹 옵션을 확인해야 합니다.
3. 원하는 동작
s3에는 원본 메시지 저장
langfuse에는 마스킹된 메시지 저장
4. 설계 방향: turn_off_message_logging_langfuse 옵션 추가
(1) StandardCallbackDynamicParams에 옵션 추가
Apply
(2) 마스킹 분기 로직 추가
should_redact_message_logging 함수에서, 콜백 이름(예: "langfuse")을 인자로 받아서,
standard_callback_dynamic_params에 turn_off_message_logging_langfuse가 있으면 그 값을 우선 적용하도록 분기.
예시(핵심 로직):
Apply
그리고 langfuse 콜백 실행 시점에만 이 옵션을 True로 넘기면 됩니다.
5. 실제 동작 흐름
전역 turn_off_message_logging은 False로 두고,
콜백 등록 시 langfuse만 turn_off_message_logging_langfuse=True로 동적 파라미터에 넣어서 호출하면,
s3에는 원본 메시지, langfuse에는 마스킹된 메시지가 저장됩니다.
6. 결론
구현은 충분히 가능합니다.
핵심은 should_redact_message_logging에 콜백 이름을 인자로 넘기고, 콜백별로 동적 파라미터를 확인하는 분기만 추가하면 됩니다.
StandardCallbackDynamicParams에 새 옵션을 추가하는 것도 문제 없습니다.
추가 구현이 필요하다면, 실제 코드 패치 예시도 바로 제공해드릴 수 있습니다.
원하시면 "실제 코드 패치 예시"를 요청해주세요!

진행 시켜

변경 사항을 모두 적용했습니다.
요약
StandardCallbackDynamicParams에 turn_off_message_logging_langfuse 옵션을 추가했습니다.
메시지 마스킹 함수(should_redact_message_logging, redact_message_input_output_from_logging)에 콜백 이름 인자를 추가하여, langfuse 콜백일 때만 별도 옵션(turn_off_message_logging_langfuse)을 우선 적용하도록 했습니다.
실제 콜백 실행부에서 langfuse 콜백에는 마스킹된 결과, s3 등 다른 콜백에는 원본 메시지를 전달하도록 분기 처리했습니다.
이제 다음과 같이 사용하면 됩니다:
전역 turn_off_message_logging은 False로 두고,
langfuse 콜백에만 turn_off_message_logging_langfuse=True를 동적 파라미터로 전달하면,
s3에는 원본 메시지, langfuse에는 마스킹된 메시지가 저장됩니다.
테스트나 추가 확인이 필요하면 말씀해 주세요!
litellm_settings의 turn_off_message_logging 변수에 대해서 얘기해보자.
이 옵션이 켜졌을 때 메시지 부분에 마스킹이 되는건 어느 시점인지 알고싶어.
왜냐하면 나는 callback으로 langfuse와 s3를 등록할건데, s3에는 메시지 마스킹을 하지 않고 저장하고 langfuse에는 메시지 마스킹을 해서 저장하고 싶거든.
그래서 수정할 포인트가 어디인지 찾는게 목적이야.



Roo가 이 디렉토리에서 turn_off_message_logging을(를) 검색하고 싶어합니다:


turn_off_message_logging 변수가 켜지면 메시지 마스킹은 주로 litellm/litellm_core_utils/redact_messages.py 파일에서 발생합니다. search_files 결과에서 보듯이, 이 파일의 redact_messages 함수는 litellm.turn_off_message_logging == True일 때 메시지, 프롬프트, 입력, 응답을 로깅에서 제거한다고 명시하고 있습니다. 이 과정은 데이터를 제자리에서 수정(in-place modification)합니다.

이는 메시지 마스킹이 콜백이 호출되기 전에 발생할 가능성이 높다는 것을 시사합니다. 즉, turn_off_message_logging이 켜져 있으면 모든 콜백(langfuse, s3 포함)에 마스킹된 데이터가 전달될 것입니다.

langfuse에는 마스킹된 메시지를, s3에는 마스킹되지 않은 메시지를 보내려면 turn_off_message_logging 설정을 사용하기보다는, 콜백 로직 자체에서 메시지 마스킹을 조건부로 처리해야 할 수 있습니다.

마스킹이 정확히 콜백 호출 전에 일어나는지 확인하기 위해 [litellm/litellm_core_utils/redact_messages.py](vscode-webview://0as6gutlkq8rhn41lf17vebelpkglcp2m7164vcn1qldeiugi68a/litellm/litellm_core_utils/redact_messages.py) 파일의 내용을 더 자세히 살펴보겠습니다.


Roo가 이 파일을 읽고 싶어합니다:


litellm/litellm_core_utils/redact_messages.py 파일 내용을 확인한 결과, redact_message_input_output_from_logging 함수가 메시지 마스킹을 수행하며, 이 함수는 model_call_details와 result 객체를 제자리에서 수정합니다.

이 마스킹 로직이 콜백이 호출되기 전에 적용된다면, 모든 콜백은 마스킹된 데이터를 받게 됩니다. 사용자께서는 S3에는 마스킹되지 않은 데이터를, Langfuse에는 마스킹된 데이터를 보내고 싶어 하시므로, 마스킹이 콜백 호출 전에 발생하는지 확인하는 것이 중요합니다.

마스킹이 로깅 및 콜백 처리 흐름의 어느 시점에서 발생하는지 파악하기 위해, 로깅 관련 핵심 파일인 litellm/litellm_core_utils/litellm_logging.py의 내용을 살펴보겠습니다. 이 파일에서 redact_message_input_output_from_logging 함수가 어디에서 호출되는지 확인하면 마스킹 시점을 알 수 있습니다.


Roo가 이 파일을 읽고 싶어합니다:


litellm/litellm_core_utils/litellm_logging.py 파일 내용을 확인했습니다. redact_message_input_output_from_logging 함수는 이 파일의 Logging 클래스 내에서 여러 곳에서 호출됩니다.

특히, Logging 클래스의 pre_call (litellm/litellm_core_utils/litellm_logging.py:696) 및 post_call (litellm/litellm_core_utils/litellm_logging.py:921) 메서드에서 호출되는 것을 확인했습니다. 이 메서드들은 LLM 호출 전후에 실행되는 로깅 관련 핵심 부분입니다.

pre_call에서 마스킹이 발생한다면, 입력 메시지가 마스킹될 것입니다. post_call에서 마스킹이 발생한다면, 응답 메시지가 마스킹될 것입니다. 두 경우 모두 콜백이 호출되기 전에 마스킹이 이루어질 가능성이 높습니다.

사용자의 요구사항(S3에는 마스킹되지 않은 데이터, Langfuse에는 마스킹된 데이터)을 만족시키려면, turn_off_message_logging 전역 설정을 사용하는 대신 개별 콜백에서 메시지 마스킹을 제어해야 합니다.

이를 위한 수정 포인트는 다음과 같습니다.

litellm.turn_off_message_logging 설정을 끕니다.
S3 로거와 Langfuse 로거가 호출되는 부분을 찾습니다.
Langfuse 로거를 호출하기 전에 메시지 마스킹 로직을 적용합니다. S3 로거를 호출할 때는 마스킹을 적용하지 않습니다.
Langfuse 로거와 S3 로거가 호출되는 부분을 찾기 위해 LangFuseLogger와 S3Logger를 검색해 보겠습니다.


Roo가 이 디렉토리에서 (LangFuseLogger|S3Logger)을(를) 검색하고 싶어합니다:


search_files 결과에서 LangFuseLogger와 S3Logger가 [litellm/litellm_core_utils/litellm_logging.py](vscode-webview://0as6gutlkq8rhn41lf17vebelpkglcp2m7164vcn1qldeiugi68a/litellm/litellm_core_utils/litellm_logging.py) 파일에서 초기화되고 사용되는 것을 확인했습니다.

특히 litellm/litellm_core_utils/litellm_logging.py:1627 근처에서 s3Logger가 초기화되고 사용되는 부분이 보입니다. 또한 litellm/litellm_core_utils/litellm_logging.py:2712 근처에서 langFuseLogger가 초기화되는 것을 알 수 있습니다.

이 파일에서 콜백이 실제로 호출되는 로직을 더 자세히 살펴봐야 합니다. Logging 클래스 내에서 success_handler 또는 async_success_handler와 같은 메서드가 콜백을 실행할 가능성이 높습니다. 이 메서드들에서 redact_message_input_output_from_logging 호출과 각 로거 호출 간의 순서를 확인해야 합니다.

[litellm/litellm_core_utils/litellm_logging.py](vscode-webview://0as6gutlkq8rhn41lf17vebelpkglcp2m7164vcn1qldeiugi68a/litellm/litellm_core_utils/litellm_logging.py) 파일의 success_handler 및 async_success_handler 메서드 부분을 읽어보겠습니다.


Roo가 이 파일을 읽고 싶어합니다:


litellm/litellm_core_utils/litellm_logging.py 파일의 success_handler (litellm/litellm_core_utils/litellm_logging.py:1321) 및 async_success_handler (litellm/litellm_core_utils/litellm_logging.py:1795) 메서드를 확인했습니다.

두 메서드 모두 콜백을 호출하기 전에 redact_message_input_output_from_logging 함수를 호출하는 것을 명확히 볼 수 있습니다.

success_handler: litellm/litellm_core_utils/litellm_logging.py:1376
async_success_handler: litellm/litellm_core_utils/litellm_logging.py:1885
이는 litellm.turn_off_message_logging이 True로 설정되어 있으면, 모든 콜백(Langfuse, S3 포함)에 마스킹된 메시지가 전달된다는 것을 의미합니다.

사용자의 요구사항(S3에는 마스킹되지 않은 데이터, Langfuse에는 마스킹된 데이터)을 달성하기 위한 수정 포인트는 다음과 같습니다.

litellm.turn_off_message_logging 설정을 False로 유지하거나 명시적으로 False로 설정합니다.
litellm/litellm_core_utils/litellm_logging.py 파일의 success_handler 및 async_success_handler 메서드 내에서 Langfuse 로거(langfuse)를 호출하는 부분을 찾습니다.
Langfuse 로거 호출 직전에 메시지 마스킹 로직(redact_message_input_output_from_logging 또는 유사한 로직)을 적용합니다. 이때, 마스킹은 Langfuse 로거에 전달될 데이터에만 적용되어야 합니다. S3 로거 호출 부분에는 마스킹 로직을 추가하지 않습니다.
Langfuse 로거 호출 부분은 success_handler의 [litellm/litellm_core_utils/litellm_logging.py](vscode-webview://0as6gutlkq8rhn41lf17vebelpkglcp2m7164vcn1qldeiugi68a/litellm/litellm_core_utils/litellm_logging.py):1533 근처와 async_success_handler에 있을 것입니다.

수정을 위해 litellm/litellm_core_utils/litellm_logging.py 파일을 수정하겠습니다. async_success_handler 메서드 내에서 Langfuse 로거 호출 전에 마스킹 로직을 추가하는 diff를 생성합니다.


Roo가 이 파일을 읽고 싶어합니다:


litellm/litellm_core_utils/litellm_logging.py 파일의 success_handler 메서드에서 Langfuse 로거 호출 부분을 확인했습니다. 이제 async_success_handler 메서드에서 Langfuse 로거 호출 부분을 찾아보겠습니다.


Roo가 이 파일을 읽고 싶어합니다:


[litellm/litellm_core_utils/litellm_logging.py](vscode-webview://0as6gutlkq8rhn41lf17vebelpkglcp2m7164vcn1qldeiugi68a/litellm/litellm_core_utils/litellm_logging.py) 파일의 async_success_handler 메서드에서 CustomLogger 인스턴스를 처리하는 부분을 확인했습니다. 현재 로직은 CustomLogger에 대해 redact_message_input_output_from_custom_logger를 호출한 후 async_logging_hook를 호출합니다.

사용자의 요구사항을 만족시키기 위해 다음과 같이 수정해야 합니다.

async_success_handler 메서드에서 전역 redact_message_input_output_from_logging 호출을 제거합니다.
isinstance(callback, CustomLogger) 블록 내에서 현재 콜백이 Langfuse 로거인지 확인합니다.
Langfuse 로거인 경우에만 메시지 마스킹 로직을 적용하고 async_logging_hook에 전달합니다.
Langfuse 로거가 아닌 다른 CustomLogger (예: S3 로거)의 경우에는 마스킹되지 않은 데이터를 async_logging_hook에 전달합니다.
이를 위해 async_success_handler 메서드를 수정하는 diff를 생성하겠습니다.


Roo가 이 파일을 편집하고 싶어합니다:
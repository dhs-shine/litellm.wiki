## router.py의 get_available_deployment() 메서드

- parallel_request_limiter_v2의 async_pre_call_hook이 먼저 호출됨
![image](https://github.com/user-attachments/assets/6c6f981a-b059-4edb-a7cc-3c56fbeea384)

- lowest_tpm_rpm_v2의async_get_available_deployments는 그보다 아래에서 routing_strategy에 의해 각각 동작. 현재 쓰고 있는건 usabe-based-routing-v2
![image](https://github.com/user-attachments/assets/be638cb5-6096-456d-a762-64ad947f4442)
- config.yaml의 model_list아래 litellm_params의 rpm을 걸어두었을 때 실제 에러 발생시키는 부분은
![image](https://github.com/user-attachments/assets/bb3a7553-7cb2-40e5-b49a-c728bcf986b2)
- lazy exception으로 동일하게 처리 가능할지?

## lowest_tpm_rpm_v2 async_get_available_deployments에서 error catch 되는 시점
![image](https://github.com/user-attachments/assets/b8f6d36c-5fe7-45e2-b50f-28d412c5b491)

## parallel_request_limiter_v2
![image](https://github.com/user-attachments/assets/9761dd7f-0d52-462c-b01f-63cf0fb28798)


# 기준 브랜치
https://github.com/dhs-shine/litellm/tree/rate_limit_model_per_key_fallback_1.72.0-stable

# 동작상 문제점
- model_list의 litellm_prams에 등록된 rpm 설정에 따른 global rate limit 제한 시 fallback은 정상 동작함
- litellm_settings의 cache를 true로 변경해서 유저별 rate limit 제약을 걸면 429 에러만 발생시키고 fallback은 동작하지 않음
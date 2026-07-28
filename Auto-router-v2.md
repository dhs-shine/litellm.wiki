Searched for "complexity_router"
Listed directory complexity_router
Viewed config.py:1-400
Viewed config.py:400-464
Viewed complexity_router.py:1-400
Viewed complexity_router.py:401-800
Viewed complexity_router.py:801-1117
Searched for "init_complexity_router_deployment"
Searched for "async_pre_routing_hook"
Viewed router.py:10980-11040

제시해주신 LiteLLM의 **Auto Router v2 (Complexity Router)** 공식 발표 및 문서 내용과 관련하여, `litellm-custom` 코드베이스 내에 실제 구현되어 있는 오토라우터의 아키텍처 및 내부 작동 원리를 매우 상세하게 분석해 드립니다.

---

# LiteLLM Auto Router (Complexity Router v2) 구현 상세 분석

`litellm-custom` 내의 Auto Router 기능은 주로 [`litellm/router_strategy/complexity_router/`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router) 디렉토리와 [`litellm/router.py`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router.py)에 통합 구현되어 있습니다.

---

## 1. 핵심 모듈 구성 및 파일 역할

| 구분 | 파일 경로 | 설명 |
| :--- | :--- | :--- |
| **Routing Engine** | [`complexity_router.py`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py) | [ComplexityRouter](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L125-L1117) 클래스 구현. 키워드 검사, 휴리스틱 스코어링, LLM 분류, 세션 어피니티, 톰슨 샘플링 연동 등 모든 라우팅 판단을 실행 |
| **Config Schema** | [`config.py`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/config.py) | [ComplexityRouterConfig](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/config.py#L251-L461), [ComplexityTier](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/config.py#L16-L22), 키워드 기본값, 가중치, 임계값 및 Pydantic Validator 정의 |
| **Router Binding** | [`router.py`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router.py#L7642-L7695) | Proxy/SDK 수준에서 모델명이 `auto_router/complexity_router`일 때 `ComplexityRouter`를 등록하고 [`async_pre_routing_hook`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router.py#L11008-L11040)을 통해 라우팅 수행 |

---

## 2. 4단계 티어(Tier) 체계 및 모델 맵핑

Auto Router는 요청의 복잡도를 아래의 4단계 티어로 분류합니다:

1. **`SIMPLE`**: 인사말, 단순 팩트 조회, 짧은 질의 (예: `claude-haiku-4-5`, `gpt-4o-mini`)
2. **`MEDIUM`**: 일상적인 설명, 가벼운 코드/기술 질의 (예: `gpt-4o`)
3. **`COMPLEX`**: 복잡한 코드 작성, 아키텍처 설계, 다단계 기술 업무 (예: `claude-sonnet-5`)
4. **`REASONING`**: 논리적 증명, 깊은 추론, 오픈엔드 분석 (예: `claude-opus-5`, `gpt-5.5`)

---

## 3. 라우팅 파이프라인 및 실행 흐름

클라이언트 요청이 들어오면 [`ComplexityRouter.async_pre_routing_hook()`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L937-L1015)에서 다음 **5단계 우선순위 파이프라인**을 거쳐 최종 라우팅 모델을 산출합니다.

```mermaid
flowchart TD
    A[요청 수신] --> B{Session Affinity 활성화 & session_id 존재?}
    B -- Yes --> C[캐시된 핀 모델 조회]
    C --> D{Escalation 키워드 감지?}
    D -- Yes --> E[상위 티어 모델로 에스컬레이션 핀]
    D -- No --> F[기존 Pinned Model 반환 & TTL 갱신]
    B -- No --> G{Keyword Tier Rule 매칭?}
    G -- Yes (Lexical/Semantic) --> H[규칙 지정 Tier 결정]
    G -- No --> I{classifier_type == 'llm'?}
    I -- Yes --> J[LLM Classifier 호출 - Structured Output]
    J -- 실패 시 Fallback --> K[Heuristic Scorer 라우팅]
    I -- No --> K[7차원 Heuristic Scorer 점수 계산]
    K --> L[Score -> Tier 매핑]
    H --> M{Adaptive Router / Pool?}
    L --> M
    M -- Adaptive True --> N[Thompson Sampling 기반 모델 선택]
    M -- Pool (List) --> O[Random Choice 선택]
    M -- Single Pin --> P[단일 지정 모델 선택]
    E --> Q[최종 모델 반환]
    F --> Q
    N --> Q
    O --> Q
    P --> Q
```

### **1단계: Session Affinity (세션 고정 및 프롬프트 캐시 보존)**
- **동작 방식**: `session_affinity: true` (기본값) 일 때, 요청 메타데이터의 `session_id`와 호출자의 `user_api_key_hash`를 결합하여 라우팅 캐시 키[`_get_session_affinity_cache_key()`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L929-L935)를 만듭니다.
- **효과**: 첫 번째 턴에서 결정된 모델을 세션 동안 유지시킴으로써 Provider 측 프롬프트 캐시(Prompt Cache)의 유실을 막고, Anthropic의 Thinking block 등 모델 간 컨텍스트 비호환 오류를 방지합니다.

### **2단계: Escalation Triggering (강제 티어 상향)**
- 프롬프트에 `LITELLM ESCALATE` (기본값) 등의 에스컬레이션 문구가 포함되어 있다면 [`_escalation_triggered()`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L677-L686)가 작동하여 현재 세션/결정된 티어를 한 단계 높은 티어(`SIMPLE` → `MEDIUM` → `COMPLEX` → `REASONING`)로 즉시 강제 상향시킵니다.

### **3단계: Keyword Tier Rules Override (키워드 기반 강제 지정)**
- **Lexical Matching (`_lexical_tier_override`)**: `keyword_tier_rules`에 설정된 단어를 정규식 단어 경계(`\bkw\b`)로 검사합니다. 여러 키워드가 매칭되면 가장 높이가 높은 Severity 티어가 선택됩니다.
- **Semantic Matching (`_semantic_tier_override`)**: `semantic_keyword_matching: true` 인 경우 LiteLLM 임베딩 모델([`LiteLLMRouterEncoder`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L750-L753))을 사용해 Cosine Similarity로 매칭하며, 여러 키워드에 의한 의미 희석을 막기 위해 `max` aggregation을 적용합니다.

### **4단계: Tier Classification (복잡도 분류)**
사전 키워드 규칙에 해당하지 않을 경우 다음 2가지 알고리즘 중 하나로 티어를 분류합니다:

1. **Heuristic Scorer ([`classify()`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L289-L385), <1ms / Zero API Call)**:
   7가지 차원의 지표를 스코어링하여 가중 합산(`weighted_score`)합니다:
   - `tokenCount` (10%): 15 토큰 미만(-1.0) 또는 400 토큰 초과(+1.0)
   - `codePresence` (30%): `def`, `class`, `sql`, `api`, `kubernetes` 등 코드 키워드
   - `reasoningMarkers` (25%): `step by step`, `think through` 등 추론 마커. **(단, reasoning 마커가 2개 이상이면 점수와 상관없이 `REASONING` 티어로 즉시 확정)**
   - `technicalTerms` (25%): `architecture`, `concurrency`, `encryption` 및 사용자가 지정한 `custom_technical_keywords`
   - `simpleIndicators` (5%): `what is`, `hello`, `thanks` 등 단순 질의 (-1.0 감점)
   - `multiStepPatterns` (3%): `first...then`, `1.`, `a)` 등 다단계 패턴
   - `questionComplexity` (2%): 물음표(`?`) 3개 초과 여부

   구해진 점수는 [`tier_boundaries`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/config.py#L214-L218) (`simple_medium: 0.15`, `medium_complex: 0.35`, `complex_reasoning: 0.60`) 지점에 맞춰 최종 티어를 결정합니다.

2. **LLM Classifier ([`aclassify()`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L387-L442))**:
   - `classifier_type: "llm"` 설정 시, 지정된 소형 모델(예: `claude-haiku-4-5`)에 프롬프트를 보내어 [TierClassification](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L52-L55) Structured Output을 받아 티어를 정합니다.
   - 타임아웃, Empty response, 스키마 오류 발생 시 자동으로 안전하게 **Heuristic Scorer로 Fallback**됩니다.

### **5단계: Tier Pool & Adaptive (Thompson Sampling) Selection**
티어가 결정되면 해당 티어의 모델 풀에서 최종 라우팅 대상을 뽑습니다:
- **Single String**: 지정된 단일 모델 반환
- **List Pool**: 후보 리스트 중 균등 무작위 선택 (`random.choice`)
- **Adaptive Mode (`adaptive: true`)**: Multi-Armed Bandit 기반의 Thompson Sampling([`_soft_floor_pick()`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L574-L675))을 켜서 모델의 품질(Quality)과 비용(Cost) 간의 밸런스를 스스로 학습하며 최적의 모델을 피킹합니다.

---

## 4. 엔터프라이즈 및 안정성 제어 요소

1. **예산 이중 차감 방지 (`_classifier_call_metadata`)**:
   - 내부 LLM Classifier 호출이나 Semantic Embedding 호출 시, 부모 요청의 `user_api_key_budget_reservation` 메타데이터를 제거([`_sanitize_user_api_key_auth`](file:///Users/dhsshin/Documents/LLMOps/litellm-custom/litellm/router_strategy/complexity_router/complexity_router.py#L96-L101))하여 내부 서브콜이 사용자/팀의 예산 카운터를 중복 차감하거나 왜곡하는 문제를 방지합니다.
2. **원인 추적 로깅 (`cause=` 태깅)**:
   - 라우팅 결정 시 로그에 `cause=complexity_scorer`, `cause=literal_keyword_match`, `cause=semantic_keyword_match`, `cause=llm_classifier`, `cause=session_affinity_pin` 등 원인을 명확하게 태깅하여 후속 디버깅을 용이하게 만듭니다.
3. **Litellm Params Alias 전달**:
   - Auto Router 자체에 명시된 `drop_params`나 `cache_control_injection_points` 설정이 픽된 하위 모델 요청으로 누락 없이 병합(Merge)되어 전달됩니다.
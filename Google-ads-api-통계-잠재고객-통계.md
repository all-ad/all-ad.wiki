**중요:** 이 기능은 허용 목록에 있는 계정에서만 사용할 수 있습니다. 이 기능에 액세스해야 하는 경우 Google 담당자에게 문의하세요.
[**`[AudienceInsightsService](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko)에 대한 모든 요청에는 비율 한도가 있습니다. 그러나 [**`[generateAudienceCompositionInsights](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights) 및 [**`[generateSuggestedTargetingInsights](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatesuggestedtargetinginsights)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatesuggestedtargetinginsights)의 경우 다른 잠재고객 통계 방법보다 하루에 허용되는 요청 수가 적습니다. 자세한 내용은 [[할당량](https://developers.google.com/google-ads/api/docs/best-practices/quotas?hl=ko)](https://developers.google.com/google-ads/api/docs/best-practices/quotas?hl=ko) 문서를 참고하세요.

[**`[AudienceInsightsService](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko)를 사용하면 사용자가 Google 잠재고객 통계 데이터를 독점 도구에 통합할 수 있습니다. 미디어 대행사와 미디어 계획자는 이 데이터를 통해 인구통계, 관심분야, 온라인 행동 등 타겟층에 대해 더 깊이 이해할 수 있습니다.

잠재고객 통계를 사용하면 사용자가 잠재고객, 카테고리, 주제, 브랜드를 한눈에 신속하게 파악할 수 있습니다. 관련 주제에 대한 사용자 행동을 분석함으로써 고객은 이러한 잠재고객 통계를 사용하여 소비자가 가지고 있는 연관성과 인식을 조명하여 잠재고객에 대한 새로운 유용한 통계를 얻을 수 있습니다.

이 API에는 다음과 같은 세 가지 주요 사용 사례가 있습니다.

- **잠재고객 세분화 및 파악:** 소비자의 고유한 관심분야와 행동을 파악하여 브랜드의 신규 잠재고객을 식별하고, 잠재고객 캐릭터를 개발하고, 잠재고객 세분화 전략을 세분화합니다.
- **캠페인 계획에 정보 제공:** 데이터 출력을 YouTube 타겟층으로 변환하여 계획에 반영합니다. 고객이 타겟팅할 잠재고객의 잠재적 도달범위를 파악하여 미디어 캠페인을 계획할 수 있도록 지원합니다. 고객이 잠재고객 세그먼트 간의 중복을 측정하여 캠페인의 잠재적 도달범위를 극대화할 수 있습니다.
- **광고 소재 메시지 개발:** 타겟층이 가장 중요하게 생각하는 사항을 파악한 후 광고 소재 메시지를 타겟층에 맞게 조정합니다.

# 자격요건

[**`[AudienceInsightsService](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko)을 이용하려면 파트너가 다음 조건을 충족해야 합니다.

- [[Insights Finder](https://ads.google.com/intl/en_us/home/tools/insights-finder/?hl=ko)](https://ads.google.com/intl/en_us/home/tools/insights-finder/?hl=ko)에 대한 기존 액세스 권한 또는 액세스 권한을 받을 수 있는 자격요건
- API를 통합할 계획 도구 또는 사용자 인터페이스가 있어야 합니다.
- 미디어 계획 목적 또는 기타 관련 사용 사례에 API를 사용합니다.
- 사전 심사 평가를 완료합니다.
- 데이터 사용량 요구사항을 준수하고 주기적인 데이터 감사를 받으려는 의지가 있어야 합니다.
- 데이터 사용 요구사항을 법적으로 시행하는 데이터 라이선스 계약에 서명합니다.
- Google Ads API [[서비스 약관](https://developers.google.com/google-ads/api/terms?hl=ko)](https://developers.google.com/google-ads/api/terms?hl=ko)에 동의합니다.

자세한 내용은 Google 담당자에게 문의하세요.

# 잠재고객 구성 통계 생성

[**`[generateAudienceCompositionInsights](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights) 메서드는 요청된 관심분야 잠재고객을 나타내는 속성 목록과 각 속성의 잠재고객 점유율과 기준 잠재고객의 점유율을 비교하는 측정항목이 포함된 [**`[GenerateAudienceCompositionInsightsResponse](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateAudienceCompositionInsightsResponse?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateAudienceCompositionInsightsResponse?hl=ko)를 반환합니다.

잠재고객의 타겟 국가를 제공해야 합니다. 구성 통계를 검색하는 데 지원되는 측정기준 목록은 [**`[GenerateAudienceCompositionInsightsRequest](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateAudienceCompositionInsightsRequest?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateAudienceCompositionInsightsRequest?hl=ko)의 **`dimensions`** 필드 설명에 나열되어 있습니다.

이 방법을 사용하면 '타겟층이 일반인에 비해 관심이 높은 주요 관심분야는 무엇이며 일반인에 비해 이러한 관심분야에 관심을 가질 가능성이 얼마나 더 높은가요?'와 같은 질문에 답할 수 있습니다.

# 잠재고객 중복 통계 생성

[**`[generateAudienceOverlapInsights](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudienceoverlapinsights)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudienceoverlapinsights) 메서드는 잠재적 YouTube 도달범위와 지정된 기본 속성의 도달범위 간의 중복을 추정하여 잠재고객 속성 목록이 포함된 [**`[GenerateAudienceOverlapInsightsResponse](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateAudienceOverlapInsightsResponse?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateAudienceOverlapInsightsResponse?hl=ko)를 반환합니다.

타겟 국가와 기본 속성을 제공해야 합니다. 연령대, 성별, 관심분야 세그먼트, 구매 의도 세그먼트가 잠재고객 측정기준으로 지원됩니다.

이 방법을 사용하면 '미국에서 스포츠 팬과 음악 애호가를 모두 타겟팅할 때 잠재고객 규모가 얼마나 증가하나요?'와 같은 질문에 답할 수 있습니다.

# 유용한 정보 찾기 보고서 생성

[**`[generateInsightsFinderReport](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateinsightsfinderreport)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateinsightsfinderreport) 메서드는 [**`[GenerateInsightsFinderReportRequest](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateInsightsFinderReportRequest?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateInsightsFinderReportRequest?hl=ko)에 지정된 주어진 입력을 기반으로 [[Insights Finder](https://ads.google.com/intl/en_us/home/tools/insights-finder/?hl=ko)](https://ads.google.com/intl/en_us/home/tools/insights-finder/?hl=ko)에 저장된 보고서를 만들고 Insights Finder 사용자 인터페이스에서 해당 보고서를 열 수 있는 외부 액세스 링크가 포함된 [**`[GenerateInsightsFinderReportResponse](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateInsightsFinderReportResponse?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateInsightsFinderReportResponse?hl=ko)를 반환합니다.

# 추천 타겟팅 통계 생성

[**`[generateSuggestedTargetingInsights](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatesuggestedtargetinginsights)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatesuggestedtargetinginsights) 메서드는 요청된 잠재고객과 관련된 타겟팅 통계 (예: 타겟팅 가능한 잠재고객) 모음을 반환합니다.

요청된 잠재고객은 구조화된 형식 [**`[InsightsAudienceDefinition](https://developers.google.com/google-ads/api/reference/rpc/v19/InsightsAudienceDefinition?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/InsightsAudienceDefinition?hl=ko) 또는 텍스트 설명 [**`[InsightsAudienceDescription](https://developers.google.com/google-ads/api/reference/rpc/v19/InsightsAudienceDescription?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/InsightsAudienceDescription?hl=ko) 형식일 수 있습니다.

[**`[generateAudienceCompositionInsights](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights) 메서드는 관련 개별 속성 세그먼트에 대한 통계를 반환하고 [**`[generateSuggestedTargetingInsights](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatesuggestedtargetinginsights)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatesuggestedtargetinginsights)는 타겟팅 가능한 Google 잠재고객 세그먼트에 대한 추천 및 통계를 반환합니다.

이 방법을 사용하면 '낚시를 좋아하는 30대 아빠를 타겟팅할 수 있는 잠재고객을 추천해 줘'와 같은 질문에 답할 수 있습니다.

# 타겟팅 추천 측정항목 생성

[**`[generateTargetingSuggestionMetrics](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatetargetingsuggestionmetrics)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatetargetingsuggestionmetrics) 메서드는 [**`[GenerateTargetingSuggestionMetricsRequest](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateTargetingSuggestionMetricsRequest?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateTargetingSuggestionMetricsRequest?hl=ko)에서 요청된 각 잠재고객 정의에 대해 도달할 수 있는 잠재적 YouTube 인구가 포함된 [**`[GenerateTargetingSuggestionMetricsResponse](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateTargetingSuggestionMetricsResponse?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GenerateTargetingSuggestionMetricsResponse?hl=ko)를 반환합니다.

이 방법을 사용하면 '미국에서 캠핑에 관심이 있는 18세 이상의 남성 중 YouTube에서 도달할 수 있는 사용자는 몇 명인가요?'와 같은 질문에 답할 수 있습니다.

# 잠재고객 통계 속성 목록

[**`[listAudienceInsightsAttributes](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#listaudienceinsightsattributes)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#listaudienceinsightsattributes) 메서드는 요청된 측정기준에 사용할 수 있는 속성 목록이 포함된 [**`[ListAudienceInsightsAttributesResponse](https://developers.google.com/google-ads/api/reference/rpc/v19/ListAudienceInsightsAttributesResponse?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ListAudienceInsightsAttributesResponse?hl=ko)를 반환합니다.

예를 들어 요청에서 관심분야 사용자 관심분야가 측정기준으로 선택되면 '스포츠 팬' 또는 '음악 애호가'와 같이 지원되는 관심분야 목록이 반환됩니다. 단일 요청에 여러 측정기준을 설정할 수 있습니다.

이 검색 가능성 기능에서 반환된 속성은 다른 [**`[AudienceInsightsService](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko) 기능의 입력으로 사용할 수 있습니다.

# 통계 사용 가능 날짜 목록

[**`[listInsightsEligibleDates](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#listinsightseligibledates)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#listinsightseligibledates) 메서드는 잠재고객 통계 데이터를 사용할 수 있는 'YYYY-MM' 형식의 월 목록이 포함된 [**`[ListInsightsEligibleDatesResponse](https://developers.google.com/google-ads/api/reference/rpc/v19/ListInsightsEligibleDatesResponse?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ListInsightsEligibleDatesResponse?hl=ko)를 반환합니다.

응답에는 요청에 **`date_month`**가 설정되지 않은 경우 [**`[generateAudienceCompositionInsights](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights) 메서드에 사용될 '지난 30일'을 나타내는 실제 날짜도 포함됩니다.
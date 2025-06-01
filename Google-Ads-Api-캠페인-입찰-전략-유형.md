<html>
<body>
<!--StartFragment--><p><a href="https://support.google.com/google-ads/answer/2472725?hl=ko">입찰 전략</a>은 단일 캠페인의 표준 전략으로 사용하거나 여러 캠페인에서 <a href="https://support.google.com/google-ads/answer/6263072?hl=ko">포트폴리오 전략</a>으로 사용할 수 있습니다.</p>
<p>Google Ads API에서 모든 입찰 전략은 다음 중 하나 또는 둘 다를 사용하여 관리됩니다.</p>
<ul>
<li>캠페인 수준의 표준 전략에 관한 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko"><strong><code>Campaign</code></strong></a> 객체의 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_bidding_strategy"><strong><code>campaign_bidding_strategy</code></strong></a> 연합 필드입니다.</li>
<li>계정 수준의 포트폴리오 전략을 위한 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko"><strong><code>BiddingStrategy</code></strong></a> 객체입니다.</li>
</ul>
<p>모든 입찰 전략은 유형과 일치하고 관련 입찰가를 포함하는 단일 입찰 스킴으로 정의됩니다.</p>
<p>아래 표에서 <strong>유효한 컨텍스트</strong> 열은 특정 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyTypeEnum.BiddingStrategyType?hl=ko"><strong><code>BiddingStrategyType</code></strong></a> 및 일치하는 입찰 스킴을 <strong>표준</strong> 또는 <strong>포트폴리오</strong> 전략의 컨텍스트에서 사용할 수 있는지 여부를 나타냅니다.</p>

BiddingStrategyType | 입찰 방식 | 유효한 컨텍스트 | 설명
-- | -- | -- | --
COMMISSION | Commission | Standard | 호텔 캠페인에서만 사용할 수 있습니다.
FIXED_CPM | FixedCpm | Standard | 고정 1,000회 노출당비용의 수동 입찰 전략입니다.
MANUAL_CPA | ManualCpa | Standard | 광고주가 광고주 지정 액션별로 입찰가를 설정할 수 있습니다. 이 유형의 전략은 지역 서비스 캠페인에서만 사용할 수 있습니다.
MANUAL_CPC | ManualCpc | Standard | 클릭수에 중점: 최대 CPC 입찰가를 사용합니다.
MANUAL_CPM | ManualCpm | Standard | CPM (1,000회 노출당비용)디스플레이 네트워크 전용 캠페인에서만 사용할 수 있습니다.
검색 캠페인에서 이 입찰 스킴을 사용하면 OperationAccessDeniedError.OPERATION_NOT_PERMITTED_FOR_CAMPAIGN_TYPE이 발생합니다. |   |   |  
MANUAL_CPV | ManualCpv | Standard | 수동 조회당비용 (CPV)
MAXIMIZE_CONVERSIONS | MaximizeConversions | Standard | 타겟 CPA(선택사항)를 사용하여 전환수를 최대화합니다.검색 캠페인에서만 사용할 수 있습니다.
MAXIMIZE_CONVERSION_VALUE | MaximizeConversionValue | Standard | 타겟 광고 투자수익(ROAS)(선택사항)을 사용하여 전환 가치를 극대화합니다.
~~PAGE_ONE_PROMOTED~~ | PageOnePromoted | 포트폴리오 | 검색 결과 위치 타겟더 이상 사용되지 않습니다. 대신 **TARGET_IMPRESSION_SHARE**를 사용하세요.
PERCENT_CPC | PercentCpc | Standard | 클릭당비용 (CPC) 비율입니다.
TARGET_CPA | TargetCpa | 포트폴리오 | 타겟 전환당비용 (CPA): 자격요건을 충족해야 합니다.
표준 타겟 CPA 동작의 경우 타겟 CPA와 함께 **MaximizeConversions**를 사용하세요. |   |   |  
TARGET_CPM | TargetCpm | Standard | 타겟 1,000회 노출당비용 (CPM)입니다.
TARGET_CPV | TargetCpv | Standard | 타겟 조회당비용 (CPV)
TARGET_IMPRESSION_SHARE | TargetImpressionShare | 포트폴리오표준 | 타겟 노출 점유율
~~TARGET_OUTRANK_SHARE~~ | TargetOutrankShare | 포트폴리오 | 경쟁 광고보다 높은 순위를 얻은 노출 비율 타겟더 이상 사용되지 않습니다. 대신 **TARGET_IMPRESSION_SHARE**를 사용하세요.
TARGET_ROAS | TargetRoas | 포트폴리오 | 타겟 광고 투자수익(ROAS): 자격요건을 충족해야 합니다.
표준 타겟 ROAS 동작의 경우 타겟 ROAS와 함께 **MaximizeConversionValue**를 사용하세요. |   |   |  
TARGET_SPEND | TargetSpend | 포트폴리오표준 | 클릭수 최대화 평균 일일 예산을 설정하면 Google Ads 시스템에서 예산 내에서 최대한 많은 클릭이 발생하도록 최대 클릭당비용 (CPC) 입찰가를 대신 설정합니다.


<p>잘못된 컨텍스트에서 입찰 스킴을 사용하려고 하면 오류가 발생합니다. 예를 들면 다음과 같습니다.</p>
<ul>
<li>표준 전략의 컨텍스트에서 포트폴리오 전용 입찰 스킴을 사용하면 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingErrorEnum.BiddingError?hl=ko#invalid_anonymous_bidding_strategy_type"><strong><code>BiddingError.INVALID_ANONYMOUS_BIDDING_STRATEGY_TYPE</code></strong></a> 오류가 발생합니다.</li>
<li>포트폴리오 전략 컨텍스트에서 표준 전용 입찰 스킴을 사용하면 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyErrorEnum.BiddingStrategyError?hl=ko#bidding_strategy_not_supported"><strong><code>BiddingStrategyError.BIDDING_STRATEGY_NOT_SUPPORTED</code></strong></a> 오류가 발생합니다.</li>
</ul>
<h1>입찰 전략 추천</h1>
<p>Google Ads API는 캠페인 입찰 전략을 최적화하는 데 도움이 되는 여러 가지 <a href="https://support.google.com/google-ads/answer/3448398?hl=ko">추천</a> 유형을 제공합니다. 예를 들어 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#maximize_conversions_opt_in_recommendation"><strong><code>MAXIMIZE_CONVERSIONS_OPT_IN</code></strong></a> 유형의 경우 캠페인에 전환수 최대화 입찰 전략을 사용하는 것이 좋습니다. 새 입찰 전략을 사용하면 캠페인의 예산이 현재 예산으로 제한되는 경우 추천에 새로운 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation.MaximizeConversionsOptInRecommendation?hl=ko#recommended_budget_amount_micros">예산 금액</a>도 제공됩니다.</p>
<p>입찰 최적화에 추천을 사용하는 한 가지 이점은 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko"><strong><code>Recommendation</code></strong></a>가 추천을 적용한 결과 실적이 어떻게 달라질지 추정하는 데 사용할 수 있는 예측 측정항목을 제공한다는 것입니다. 이러한 예측 측정항목은 맞춤 콘텐츠의 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#impact"><strong><code>impact</code></strong></a> 필드에서 직접 값을 사용하여 기준 측정항목과 비교할 수 있습니다.</p>
<p>Google Ads API에서 추천을 사용하는 방법에 관한 추가 추천 유형 및 안내는 <a href="https://developers.google.com/google-ads/api/docs/recommendations?hl=ko">최적화 점수 및 추천</a> 가이드를 참고하세요.</p>
<!-- notionvc: b91f8a9d-52ab-4f1b-9d7d-bf90e61e1124 --><!--EndFragment-->
</body>
</html>[[입찰 전략](https://support.google.com/google-ads/answer/2472725?hl=ko)](https://support.google.com/google-ads/answer/2472725?hl=ko)은 단일 캠페인의 표준 전략으로 사용하거나 여러 캠페인에서 [[포트폴리오 전략](https://support.google.com/google-ads/answer/6263072?hl=ko)](https://support.google.com/google-ads/answer/6263072?hl=ko)으로 사용할 수 있습니다.

Google Ads API에서 모든 입찰 전략은 다음 중 하나 또는 둘 다를 사용하여 관리됩니다.

- 캠페인 수준의 표준 전략에 관한 [**`[Campaign](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko) 객체의 [**`[campaign_bidding_strategy](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_bidding_strategy)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_bidding_strategy) 연합 필드입니다.
- 계정 수준의 포트폴리오 전략을 위한 [**`[BiddingStrategy](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko) 객체입니다.

모든 입찰 전략은 유형과 일치하고 관련 입찰가를 포함하는 단일 입찰 스킴으로 정의됩니다.

아래 표에서 **유효한 컨텍스트** 열은 특정 [**`[BiddingStrategyType](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyTypeEnum.BiddingStrategyType?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/[BiddingStrategyType](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyTypeEnum.BiddingStrategyType?hl=ko)Enum.BiddingStrategyType?hl=ko) 및 일치하는 입찰 스킴을 **표준** 또는 **포트폴리오** 전략의 컨텍스트에서 사용할 수 있는지 여부를 나타냅니다.

| [**BiddingStrategyType**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyTypeEnum.BiddingStrategyType?hl=ko) | **입찰 방식** | **유효한 컨텍스트** | **설명** |
| --- | --- | --- | --- |
| **`COMMISSION`** | [**`[Commission](https://developers.google.com/google-ads/api/reference/rpc/v19/Commission?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Commission?hl=ko) | **Standard** | 호텔 캠페인에서만 사용할 수 있습니다. |
| **`FIXED_CPM`** | [**`[FixedCpm](https://developers.google.com/google-ads/api/reference/rpc/v19/FixedCpm?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/FixedCpm?hl=ko) | **Standard** | 고정 1,000회 노출당비용의 수동 입찰 전략입니다. |
| **`MANUAL_CPA`** | [**`[ManualCpa](https://developers.google.com/google-ads/api/reference/rpc/v19/ManualCpa?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ManualCpa?hl=ko) | **Standard** | 광고주가 광고주 지정 액션별로 입찰가를 설정할 수 있습니다. 이 유형의 전략은 지역 서비스 캠페인에서만 사용할 수 있습니다. |
| **`MANUAL_CPC`** | [**`[ManualCpc](https://developers.google.com/google-ads/api/reference/rpc/v19/ManualCpc?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ManualCpc?hl=ko) | **Standard** | 클릭수에 중점: 최대 CPC 입찰가를 사용합니다. |
| **`MANUAL_CPM`** | [**`[ManualCpm](https://developers.google.com/google-ads/api/reference/rpc/v19/ManualCpm?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ManualCpm?hl=ko) | **Standard** | CPM (1,000회 노출당비용)디스플레이 네트워크 전용 캠페인에서만 사용할 수 있습니다.
검색 캠페인에서 이 입찰 스킴을 사용하면 [**`[OperationAccessDeniedError.OPERATION_NOT_PERMITTED_FOR_CAMPAIGN_TYPE](https://developers.google.com/google-ads/api/reference/rpc/v19/OperationAccessDeniedErrorEnum.OperationAccessDeniedError?hl=ko#operation_not_permitted_for_campaign_type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/OperationAccessDeniedErrorEnum.OperationAccessDeniedError?hl=ko#operation_not_permitted_for_campaign_type)이 발생합니다. |
| **`MANUAL_CPV`** | [**`[ManualCpv](https://developers.google.com/google-ads/api/reference/rpc/v19/ManualCpv?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ManualCpv?hl=ko) | **Standard** | 수동 조회당비용 (CPV) |
| **`MAXIMIZE_CONVERSIONS`** | [**`[MaximizeConversions](https://developers.google.com/google-ads/api/reference/rpc/v19/MaximizeConversions?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/MaximizeConversions?hl=ko) | **Standard** | 타겟 CPA(선택사항)를 사용하여 전환수를 최대화합니다.검색 캠페인에서만 사용할 수 있습니다. |
| **`MAXIMIZE_CONVERSION_VALUE`** | [**`[MaximizeConversionValue](https://developers.google.com/google-ads/api/reference/rpc/v19/MaximizeConversionValue?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/MaximizeConversionValue?hl=ko) | **Standard** | 타겟 광고 투자수익(ROAS)(선택사항)을 사용하여 전환 가치를 극대화합니다. |
| **`~~PAGE_ONE_PROMOTED~~`** | **`PageOnePromoted`** | **포트폴리오** | 검색 결과 위치 타겟더 이상 사용되지 않습니다. 대신 **`TARGET_IMPRESSION_SHARE`**를 사용하세요. |
| **`PERCENT_CPC`** | [**`[PercentCpc](https://developers.google.com/google-ads/api/reference/rpc/v19/PercentCpc?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/PercentCpc?hl=ko) | **Standard** | 클릭당비용 (CPC) 비율입니다. |
| **`TARGET_CPA`** | [**`[TargetCpa](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetCpa?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetCpa?hl=ko) | **포트폴리오** | 타겟 전환당비용 (CPA): [[자격요건](https://support.google.com/google-ads/answer/6268632?hl=ko)](https://support.google.com/google-ads/answer/6268632?hl=ko)을 충족해야 합니다.
표준 타겟 CPA 동작의 경우 타겟 CPA와 함께 **`MaximizeConversions`**를 사용하세요. |
| **`TARGET_CPM`** | [**`[TargetCpm](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetCpm?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetCpm?hl=ko) | **Standard** | 타겟 1,000회 노출당비용 (CPM)입니다. |
| **`TARGET_CPV`** | [**`[TargetCpv](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetCpv?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetCpv?hl=ko) | **Standard** | 타겟 조회당비용 (CPV) |
| **`TARGET_IMPRESSION_SHARE`** | [**`[TargetImpressionShare](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetImpressionShare?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetImpressionShare?hl=ko) | **포트폴리오표준** | 타겟 노출 점유율 |
| **`~~TARGET_OUTRANK_SHARE~~`** | **`TargetOutrankShare`** | **포트폴리오** | 경쟁 광고보다 높은 순위를 얻은 노출 비율 타겟더 이상 사용되지 않습니다. 대신 **`TARGET_IMPRESSION_SHARE`**를 사용하세요. |
| **`TARGET_ROAS`** | [**`[TargetRoas](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetRoas?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetRoas?hl=ko) | **포트폴리오** | 타겟 광고 투자수익(ROAS): [[자격요건](https://support.google.com/google-ads/answer/6268637?hl=ko)](https://support.google.com/google-ads/answer/6268637?hl=ko)을 충족해야 합니다.
표준 타겟 ROAS 동작의 경우 타겟 ROAS와 함께 **`MaximizeConversionValue`**를 사용하세요. |
| **`TARGET_SPEND`** | [**`[TargetSpend](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetSpend?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetSpend?hl=ko) | **포트폴리오표준** | [[클릭수 최대화](https://support.google.com/google-ads/answer/6268626?hl=ko)](https://support.google.com/google-ads/answer/6268626?hl=ko) 평균 일일 예산을 설정하면 Google Ads 시스템에서 예산 내에서 최대한 많은 클릭이 발생하도록 최대 클릭당비용 (CPC) 입찰가를 대신 설정합니다. |

잘못된 컨텍스트에서 입찰 스킴을 사용하려고 하면 오류가 발생합니다. 예를 들면 다음과 같습니다.

- 표준 전략의 컨텍스트에서 포트폴리오 전용 입찰 스킴을 사용하면 [**`[BiddingError.INVALID_ANONYMOUS_BIDDING_STRATEGY_TYPE](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingErrorEnum.BiddingError?hl=ko#invalid_anonymous_bidding_strategy_type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingErrorEnum.BiddingError?hl=ko#invalid_anonymous_bidding_strategy_type) 오류가 발생합니다.
- 포트폴리오 전략 컨텍스트에서 표준 전용 입찰 스킴을 사용하면 [**`[BiddingStrategyError.BIDDING_STRATEGY_NOT_SUPPORTED](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyErrorEnum.BiddingStrategyError?hl=ko#bidding_strategy_not_supported)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyErrorEnum.BiddingStrategyError?hl=ko#bidding_strategy_not_supported) 오류가 발생합니다.

# 입찰 전략 [추천](https://support.google.com/google-ads/answer/3448398?hl=ko)

Google Ads API는 캠페인 입찰 전략을 최적화하는 데 도움이 되는 여러 가지 [추천](https://support.google.com/google-ads/answer/3448398?hl=ko) 유형을 제공합니다. 예를 들어 [**`[MAXIMIZE_CONVERSIONS_OPT_IN](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#maximize_conversions_opt_in_recommendation)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#maximize_conversions_opt_in_recommendation) 유형의 경우 캠페인에 전환수 최대화 입찰 전략을 사용하는 것이 좋습니다. 새 입찰 전략을 사용하면 캠페인의 예산이 현재 예산으로 제한되는 경우 추천에 새로운 [[예산 금액](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation.MaximizeConversionsOptInRecommendation?hl=ko#recommended_budget_amount_micros)](https://developers.google.com/google-ads/api/reference/rpc/v19/[Recommendation](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko).MaximizeConversionsOptInRecommendation?hl=ko#recommended_budget_amount_micros)도 제공됩니다.

입찰 최적화에 추천을 사용하는 한 가지 이점은 [**`Recommendation`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko)가 추천을 적용한 결과 실적이 어떻게 달라질지 추정하는 데 사용할 수 있는 예측 측정항목을 제공한다는 것입니다. 이러한 예측 측정항목은 맞춤 콘텐츠의 [**`[impact](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#impact)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#impact) 필드에서 직접 값을 사용하여 기준 측정항목과 비교할 수 있습니다.

Google Ads API에서 추천을 사용하는 방법에 관한 추가 추천 유형 및 안내는 [[최적화 점수 및 추천](https://developers.google.com/google-ads/api/docs/recommendations?hl=ko)](https://developers.google.com/google-ads/api/docs/recommendations?hl=ko) 가이드를 참고하세요.
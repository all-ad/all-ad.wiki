# 문제 해결

전환을 관리하려면 종종 상호 종속된 여러 도구와 프로세스가 포함된 복잡한 통합이 필요합니다. 이 가이드에서는 API에서 이해할 수 없는 오류가 발생했거나 UI에 표시되는 측정항목이나 진단에 대해 혼란스러운 경우와 같이 발생한 문제를 해결하기 위해 취할 수 있는 세부적인 단계를 제공합니다.

**중요:** API에서 가져오기 응답이 성공했다고 해서 반드시 전환 기여도가 부여되었다는 의미는 아닙니다. 가져오기가 완료된 후의 데이터 불일치에 관한 자세한 내용은 [이 고객센터 도움말](https://support.google.com/google-ads/answer/13321563?hl=ko#Datadiscrepanciesaftersuccessfulupload)을 참고하세요.

# Google Ads UI에서 측정항목 읽기

Google Ads UI는 가져오기 날짜별로 전환 측정항목을 정리하지 **않으므로** UI의 보고서를 사용하여 가져오기 결과를 확인하면 혼동을 줄 수 있습니다. 가져오기 상태를 확인하려면 [오프라인 진단](https://developers.google.com/google-ads/api/docs/conversions/upload-summaries?hl=ko)부터 시작하세요. Google Ads UI에서 [리드 확보용 향상된 전환](https://support.google.com/google-ads/answer/15249267?hl=ko) 및 [웹용 향상된 전환](https://support.google.com/google-ads/answer/11954870?hl=ko)에 대한 진단에 관해 자세히 알아볼 수도 있습니다.

# 리드 확보용 향상된 전환 문제

이 섹션에서는 리드의 향상된 전환을 가져올 때 발생하는 일반적인 문제를 해결하는 방법을 설명합니다.

### 일반적인 실수

| **오류** |  |
| --- | --- |
| [**`NO_CONVERSION_ACTION_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#no_conversion_action_found) | 지정된 전환 액션이 사용 설정되지 않았거나 요청의 `client_id` 필드에 지정된 고객 계정에서 액세스할 수 없습니다. 업로드의 전환 액션이 사용 설정되어 있고 업로드 요청을 전송하는 고객이 소유하고 있는지 확인합니다.
요청의 GCLID가 요청에 지정된 전환 액션에 액세스할 수 없는 고객 계정에 속하는 경우에도 이 오류가 발생할 수 있습니다. [**`click_view`**](https://developers.google.com/google-ads/api/fields/v19/click_view?hl=ko) 리소스를 사용하여 GCLID가 클라이언트 계정에 속하는지 확인할 수 있습니다. **`click_view.gclid`** 및 **`segments.date`**로 필터링하는 쿼리를 제출하면 됩니다. 여기서 날짜는 클릭이 발생한 날짜입니다. |
| [**`INVALID_CONVERSION_ACTION_TYPE`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#invalid_conversion_action_type) | 지정된 전환 액션의 유형이 리드 확보용 향상된 전환에 유효하지 않습니다. 업로드 요청에 지정된 **`ConversionAction`**의 유형이 **`UPLOAD_CLICKS`**인지 확인합니다. |
| [**`CUSTOMER_NOT_ENABLED_ENHANCED_CONVERSIONS_FOR_LEADS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#customer_not_enabled_enhanced_conversions_for_leads) | 전환 설정에서 리드 확보용 향상된 전환을 사용 설정했는지 확인합니다. [기본 요건](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/leads-setup?hl=ko#accept_terms) 가이드에서 이에 관한 안내를 확인하세요. |
| [**`DUPLICATE_ORDER_ID`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#duplicate_order_id) | 가져온 이벤트에 주문 ID가 동일한 전환이 여러 개 포함되어 있어 처리되지 않았습니다. 주문 ID가 고유한지 확인한 후 다시 시도해 주세요. |
| [**`CLICK_NOT_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#click_not_found) | 제공된 사용자 식별자와 일치하는 클릭이 없습니다. Google Ads API는 [**`UploadClickConversionsRequest`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UploadClickConversionsRequest?hl=ko#debug_enabled)에서 **`debug_enabled`**이 **`true`**인 경우에만 이 오류를 반환합니다.**참고:** 이 오류가 대부분의 전환에서 발생하지 않는 한 경고로 취급합니다.
전환에서 이 경고가 발생하면 Google Ads API는 [오프라인 데이터 진단](https://developers.google.com/google-ads/api/docs/conversions/upload-summaries?hl=ko)의 **`successful_event_count`**에 이를 포함합니다. Google Ads API에는 이 경고의 빈도를 모니터링할 수 있도록 [**`alerts`**](https://developers.google.com/google-ads/api/reference/rpc/v19/OfflineConversionUploadClientSummary?hl=ko#alerts%5B%5D) 컬렉션에 **`CLICK_NOT_FOUND`** 항목이 포함되어 있습니다.
클릭이 Google Ads 캠페인에서 발생하지 않은 경우 이 오류가 발생할 수 있습니다. 예를 들어 [SA360](https://marketingplatform.google.com/about/search-ads-360/?hl=ko) 또는 [DV360](https://marketingplatform.google.com/about/display-video-360/?hl=ko)에서 가져올 수 있습니다. 그 밖의 가능한 원인은 다음과 같습니다.
• 업로드 고객은 [Google Ads 전환 고객](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/leads-setup?hl=ko#conversion_tracking_setup)과 다릅니다.
• 리드 양식에 [태그 지정](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/leads-setup?hl=ko#tagging)이 올바르게 구성되지 않았습니다.
• 업로드된 데이터가 올바르게 [정규화 및 해싱](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/leads?hl=ko#prepare-data)되지 않았습니다.
업로드 고객이 Google Ads 전환 고객과 다른 드문 경우 이 오류는 업로드 고객이 고객 데이터 약관에 동의했지만 게재 고객이 동의하지 않았음을 의미할 수 있습니다.[**`customer`**](https://developers.google.com/google-ads/api/fields/v19/customer?hl=ko) 리소스를 쿼리하고 **`customer.offline_conversion_tracking_info.accepted_customer_data_terms`** 필드를 확인하여 계정이 고객 데이터 약관에 동의했는지 확인할 수 있습니다. |

### 측정항목 불일치

다음과 같은 일반적인 문제에 유의하세요.

- 다양한 이유로 Google의 처리 파이프라인에서 전환이 누락될 수 있으며 이러한 전환은 복구할 수 없습니다. 자세한 내용은 [업로드 완료 후 데이터 불일치](https://support.google.com/google-ads/answer/13321563?hl=ko#Datadiscrepanciesaftersuccessfulupload) 도움말을 참고하세요.
- Google 태그가 웹페이지에 올바르게 설정되어 있고 리드 양식 제출 시 실행되는지 다시 한번 확인합니다. 양식 제출 시 태그가 실행되지 **않거나** 잘못된 데이터를 전송하는 경우 업로드된 전환에 기여도가 낮거나 기여도가 표시되지 않을 수 있습니다. 리드 확보용 향상된 전환을 위해 [Google 태그 구성](https://support.google.com/google-ads/answer/11021502?hl=ko) 및 [Google 태그 관리자 구성](https://support.google.com/google-ads/answer/11347292?hl=ko)에 관한 고객센터 도움말을 검토하세요.
- 웹페이지에 Google 태그가 *없는 상태에서* 리드 확보용 향상된 전환을 사용하는 경우 각 전환에서 [ClickConversion.gclid](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko#gclid) 필드를 설정하여 전환 가져오기에 GCLID를 포함해야 **합니다**.
- 업로드에서 **동의**를 올바르게 지정했는지 확인합니다. 계정의 기본 동의 설정을 지정하거나(Google Ads UI에서 **도구 -> 데이터 관리 도구 -> 동의 설정**을 클릭) 업로드된 각 전환에서 [ClickConversion.consent](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko#consent) 필드를 설정하면 됩니다.

### 캠페인 실적 문제

전환을 업로드하는 데 기술적 문제가 없고 표시되는 측정항목에 문제가 없지만 리드 확보를 위한 향상된 전환을 구현한 후 예상되는 캠페인 실적 개선 또는 '실적 상승'이 보이지 않으면 [Google Ads 제품 지원팀](https://support.google.com/google-ads/gethelp?hl=ko)에 문의하세요.

# 웹용 향상된 전환 문제

이 섹션에서는 웹용 향상된 전환을 가져올 때 발생하는 일반적인 문제를 해결하는 방법을 중점적으로 설명합니다.

### 일반적인 실수

| **오류** |  |
| --- | --- |
| [**`CONVERSION_NOT_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#conversion_not_found) | 제공된 전환 액션 및 전환 식별자 쌍 또는 **`order_id`**의 전환을 찾을 수 없습니다. 요청의 **`customer_id`**에 지정된 [Google Ads 전환 고객](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web-setup?hl=ko#conversion_tracking_setup)의 Google Ads 전환인지 확인합니다.또한 [**`gclid`**](https://support.google.com/google-ads/answer/9744275?hl=ko) 대신 **`gbraid`** 또는 **`wbraid`**가 채워진 클릭으로 인한 전환이 아닌지 확인합니다. Google Ads에서는 이러한 전환에 웹용 향상된 전환을 지원하지 않습니다. |
| [**`CUSTOMER_NOT_ACCEPTED_CUSTOMER_DATA_TERMS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#customer_not_accepted_customer_data_terms) | 요청의 **`customer_id`**에 대해 고객 데이터 약관에 동의하지 않았습니다. [기본 요건](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web-setup?hl=ko#accept_terms) 가이드에서 이에 관한 안내를 확인하세요. |
| [**`CONVERSION_ALREADY_ENHANCED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#conversion_already_enhanced) | 이 전환은 이미 지정된 **`order_id`** 및 **`conversion_action`**로 조정되었습니다. 각 전환에 고유한 **`order_id`**를 제공해야 합니다. |
| [**`CONVERSION_ACTION_NOT_ELIGIBLE_FOR_ENHANCEMENT`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#conversion_action_not_eligible_for_enhancement) | 제공된 **`conversion_action`**가 웹용 향상된 전환에 사용할 수 없습니다. Google Ads UI에서 요청에 참조된 전환 액션의 **향상된 전환 사용 설정** 체크박스를 선택해야 합니다. [고객센터](https://support.google.com/google-ads/answer/13261987?hl=ko#setup_enhanced_conversions)에서 자세한 안내를 확인하세요. |

# 일반 전환 관리 문제

다음과 같은 일반적인 문제에 유의하세요.

- enum 필드를 **`UNKNOWN`**로 설정하려고 하면 **`RequestError.INVALID_ENUM_VALUE`** 오류가 발생합니다. 이는 광고주가 동의가 이루어졌는지 알 수 없는 경우 **`consent`**를 지정할 때 발생하는 일반적인 문제입니다. **`consent`**의 상태를 알 수 없는 경우 **`DENIED`**로 설정해야 합니다.
- [앱 전환](https://developers.google.com/google-ads/api/docs/conversions/create-conversion-actions?hl=ko#app_conversions) 또는 [Firebase 및 서드 파티 앱 애널리틱스](https://developers.google.com/google-ads/api/docs/conversions/create-conversion-actions?hl=ko#firebase_and_third-party_app_analytics)의 전환 액션을 만들 때는 만들 때만 **`app_id`** 필드를 변경할 수 있으며, 전환 액션이 생성된 후에는 이 필드를 변경할 수 없습니다.
- 전환 액션을 만들 때는 [**`ConversionAction.attribution_model_settings.attribution_model`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction.AttributionModelSettings?hl=ko#attribution_model) 필드를 [**`GOOGLE_ADS_LAST_CLICK`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AttributionModelEnum.AttributionModel?hl=ko#google_ads_last_click) 또는 [**`GOOGLE_SEARCH_ATTRIBUTION_DATA_DRIVEN`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AttributionModelEnum.AttributionModel?hl=ko#google_search_attribution_data_driven)로만 설정할 수 있습니다. 다른 옵션을 사용하면 [**`CANNOT_SET_RULE_BASED_ATTRIBUTION_MODELS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionErrorEnum.ConversionActionError?hl=ko#cannot_set_rule_based_attribution_models) 오류가 발생합니다. 다른 기여 분석 모델의 지원 중단을 발표하는 [블로그 게시물](https://ads-developers.googleblog.com/2023/04/first-click-linear-time-decay-and.html)에서 자세한 내용을 확인하세요.
- **`click_through_lookback_window_days`** 필드의 허용 범위는 유형이 **`AD_CALL`** 및 **`WEBSITE_CALL`**인 전환 액션의 경우 **`[1, 60]`**입니다. 대부분의 다른 전환 액션의 허용 범위는 **`[1, 30]`**입니다.
- 대부분의 전환 액션의 경우 **`view_through_lookback_window_days`** 필드의 허용 범위는 **`[1, 30]`**입니다. **`AD_CALL`** 및 **`WEBSITE_CALL`** 유형의 전환 액션의 경우 이 필드는 *설정 해제*되어야 합니다.
- 전환 액션에서 **`include_in_conversion_metrics`** 필드를 설정하거나 업데이트하면 **`FieldError.IMMUTABLE_FIELD`** 오류가 발생합니다. 대신 [전환 목표 가이드](https://developers.google.com/google-ads/api/docs/conversions/goals/overview?hl=ko)에 설명된 대로 **`primary_for_goal`** 필드를 설정합니다.
- **`WEBSITE_CALL`** 또는 **`AD_CALL`** 유형의 전환 액션을 만들 때는 [**`value_settings.always_use_default_value`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction.ValueSettings?hl=ko#always_use_default_value)을 **`true`**로 설정해야 합니다. **`false`** 값을 지정하면 **`INVALID_VALUE`** 오류가 발생합니다.

### 일반적인 실수

| **오류** |  |
| --- | --- |
| [**`INVALID_CONVERSION_ACTION_TYPE`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#invalid_conversion_action_type) | 지정된 전환 액션의 [유형](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko)이 클릭 전환 업로드에 유효하지 않습니다. 업로드 요청에 지정된 **`ConversionAction`**의 유형이 **`UPLOAD_CLICKS`**인지 확인합니다. |
| [**`NO_CONVERSION_ACTION_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#no_conversion_action_found) | 지정된 전환 액션이 사용 설정되지 않았거나 업로드 중인 **`customer_id`** 내에 없음 [전환 설정에 관한 정보를 가져와](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#conversion_tracking_setup) 업로드의 전환 액션이 사용 설정되어 있고 업로드 요청의 **`customer_id`**가 소유하고 있는지 확인합니다. |
| [**`TOO_RECENT_CONVERSION_ACTION`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#too_recent_conversion_action) | 전환 액션이 새로 생성됩니다. 액션이 생성된 후 6시간 이상 기다린 후 실패한 전환을 다시 시도합니다. |
| [**`INVALID_CUSTOMER_FOR_CLICK`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#invalid_customer_for_click) | 요청의 **`customer_id`**가 클릭 시 [Google Ads API 전환 계정](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko)이었던 고객 ID와 다릅니다. 요청의 **`customer_id`**를 올바른 고객으로 업데이트합니다. |
| [**`EVENT_NOT_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#event_not_found) | Google Ads에서 클릭 ID와 **`customer_id`**의 조합을 찾을 수 없습니다. [**`customer_id`** 요구사항](https://developers.google.com/google-ads/api/docs/conversions/troubleshooting?hl=ko#construct_the_request)을 검토하고 올바른 Google Ads 계정을 사용하여 업로드하고 있는지 확인합니다. |
| [**`DUPLICATE_CLICK_CONVERSION_IN_REQUEST`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#duplicate_click_conversion_in_request) | 요청에 포함된 여러 전환의 클릭 ID, **`conversion_date_time`**, **`conversion_action`** 조합이 동일합니다. 요청에서 중복 전환을 삭제합니다. |
| [**`CLICK_CONVERSION_ALREADY_EXISTS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#click_conversion_already_exists) | 클릭 ID, **`conversion_date_time`**, **`conversion_action`**의 조합이 동일한 전환이 이전에 업로드되었습니다. 업로드를 다시 시도 중이고 이전에 이 변환이 성공한 경우 이 오류를 무시합니다. 이전에 업로드한 전환 외에도 다른 전환을 추가하려면 이전에 업로드한 전환이 중복되지 않도록 **`ClickConversion`**의 **`conversion_date_time`**를 조정하세요. |
| [**`EVENT_NOT_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#event_not_found) | Google Ads에서 클릭 ID와 **`customer_id`**의 조합을 찾을 수 없습니다. [**`customer_id`** 요구사항](https://developers.google.com/google-ads/api/docs/conversions/troubleshooting?hl=ko#construct_the_request)을 검토하고 올바른 Google Ads 계정을 사용하여 업로드하고 있는지 확인합니다. |
| [**`EXPIRED_EVENT`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#expired_event) | 가져온 클릭이 **`click_through_lookback_window_days`** 필드에 지정된 기간 전에 발생했습니다. **`click_through_lookback_window_days`**를 변경하면 [변경 후에 기록된 클릭에만 영향을 미치므로](https://support.google.com/google-ads/answer/3123169?hl=ko) 전환 확인 기간을 변경해도 특정 클릭에 대한 이 오류가 해결되지 않습니다. 적절한 경우 전환 확인 기간이 더 긴 다른 작업으로 **`conversion_action`**를 변경합니다. |
| [**`CONVERSION_PRECEDES_EVENT`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#conversion_precedes_event) | **`conversion_date_time`**는 클릭 날짜와 시간보다 이전입니다. **`conversion_date_time`**를 이후 값으로 업데이트합니다. |
| [**`GBRAID_WBRAID_BOTH_SET`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#gbraid_wbraid_both_set) | **`ClickConversion`**에는 **`gbraid`** 및 **`wbraid`** 모두에 설정된 값이 있습니다. 클릭 ID를 하나만 사용하도록 전환을 업데이트하고 여러 클릭을 하나의 전환으로 결합하지 않도록 합니다. 각 클릭에는 클릭 ID가 하나만 있습니다. |
| [**`VALUE_MUST_BE_UNSET`**](https://developers.google.com/google-ads/api/reference/rpc/v19/FieldErrorEnum.FieldError?hl=ko#value_must_be_unset) | **`GoogleAdsError`**의 [**`location`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsError?hl=ko#location)를 확인하여 다음 문제 중 어떤 문제가 오류를 일으켰는지 확인합니다.
• **`ClickConversion`**에는 **`gclid`** 값과 **`gbraid`** 또는 **`wbraid`** 중 하나 이상이 설정되어 있습니다. 클릭 ID를 하나만 사용하도록 전환을 업데이트하고 여러 클릭을 하나의 전환으로 결합하지 않도록 합니다. 각 클릭에는 클릭 ID가 하나만 있습니다.
• **`ClickConversion`**에는 **`gbraid`** 또는 **`wbraid`**에 설정된 값과 **`custom_variables`** 값이 있습니다. Google Ads에서는 **`gbraid`** 또는 **`wbraid`** 클릭 ID가 있는 전환에 맞춤 변수를 지원하지 않습니다. 전환의 **`custom_variables`** 필드를 설정 해제합니다. |
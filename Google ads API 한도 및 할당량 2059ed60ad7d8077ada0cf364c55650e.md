# API 한도 및 할당량

Google Ads API는 단일 변형 요청으로 전송할 수 있는 작업 수와 같은 API 작업에 제한을 적용합니다. 다음 표에는 알아야 할 몇 가지 중요한 한도와 할당량이 요약되어 있습니다.

| **요청 유형, 제한사항, 오류 코드** |  |  |
| --- | --- | --- |
| 기본 액세스 권한으로 수행할 수 있는 작업 | API 작업 15,000회/일 | [**`RESOURCE_EXHAUSTED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/QuotaErrorEnum.QuotaError?hl=ko#resource_exhausted) |
| 요청 변경 | 요청당 작업 10,000개 | [**`TOO_MANY_MUTATE_OPERATIONS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/RequestErrorEnum.RequestError?hl=ko#too_many_mutate_operations) |
| 계획 서비스 요청 | 1QPS | [**`RESOURCE_EXHAUSTED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/QuotaErrorEnum.QuotaError?hl=ko#resource_exhausted) |
| 전환 업로드 서비스 요청 | 요청당 전환 2,000개 | [**`TOO_MANY_CONVERSIONS_IN_REQUEST`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#too_many_conversions_in_request) |
| 결제 및 계정 예산 서비스 요청 | 변형 요청당 작업 1개 | [**`TOO_MANY_MUTATE_OPERATIONS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/RequestErrorEnum.RequestError?hl=ko#too_many_mutate_operations) |

### 일일 API 작업 한도

일일 API 사용량 한도는 개발자 토큰당 발생한 [API 작업](https://developers.google.com/google-ads/api/docs/rate-sheet?hl=ko#api_operations) 수를 기준으로 합니다. API 작업은 가져오기 요청과 수정 작업의 총합입니다. 일일 API 작업 한도는 개발자 토큰의 액세스 수준에 따라 다릅니다. [액세스 수준 및 허용되는 사용 가이드](https://developers.google.com/google-ads/api/docs/access-levels?hl=ko)에서는 각 액세스 수준의 API 작업 제한에 대해 간략히 설명합니다.

이 한도를 위반하는 요청은 [**`RESOURCE_EXHAUSTED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/QuotaErrorEnum.QuotaError?hl=ko#resource_exhausted) 오류와 함께 거부됩니다.

### gRPC 제한사항

모든 Google Ads API [클라이언트 라이브러리](https://developers.google.com/google-ads/api/docs/client-libs?hl=ko)는 요청과 응답을 생성하는 데 [gRPC](https://grpc.io/)를 사용합니다. 기본적으로 gRPC의 메시지 크기는 4MB이지만 클라이언트 라이브러리는 효율성을 높이기 위해 최대 메시지 크기를 **64MB**로 설정합니다.

응답은 이 한도를 초과해서는 안 됩니다. 예를 들어 필드가 많은 검색 요청은 크기가 64MB를 초과하는 응답을 생성할 수 있습니다. 이 제한을 방지하려면 선택한 필드 수를 줄이거나 [스트리밍](https://developers.google.com/google-ads/api/docs/reporting/streaming?hl=ko)을 사용하면 됩니다. 변형의 경우 요청당 더 적은 수의 작업을 전송합니다.

이 제한을 위반하는 요청은 [**`GoogleAdsError`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsError?hl=ko)를 생성하지 *않지만* **`429 Resource Exhausted`** gRPC 오류를 생성합니다. [gRPC 오류 코드 및 메시지 목록](https://github.com/grpc/grpc/blob/master/doc/statuscodes.md)을 참고하세요.

### 요청 변경

변형 요청은 사용자의 일일 작업 할당량에 반영되는 것 외에도 요청당 **10,000**개 이하의 작업을 포함할 수 없습니다.

이 제한을 위반하는 요청은 [**`TOO_MANY_MUTATE_OPERATIONS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/RequestErrorEnum.RequestError?hl=ko#too_many_mutate_operations) 오류와 함께 거부됩니다.

다음은 특정 서비스 및 요청 유형에 대한 추가 한도 및 고려사항입니다.

### 요청 검색

**`Search`** 또는 **`SearchStream`** 요청은 사용자의 일일 작업 할당량에 대해 하나의 작업으로 집계됩니다. **`SearchStream`** 요청 하나는 일괄 처리 수와 관계없이 하나의 API 작업으로 집계됩니다.

### 페이징된 요청

페이징된 요청 (예: 유효한 **`next_page_token`**가 포함된 요청)은 사용자의 일일 작업 할당량에 포함되지 않습니다. 그러나 만료되었거나 유효하지 않은 페이지 토큰이 포함된 페이징 요청은 예외를 생성하고 일일 작업 할당량에 반영됩니다.

페이지로 나누기에 관한 자세한 내용은 [결과 페이지로 나누기](https://developers.google.com/google-ads/api/docs/reporting/paging?hl=ko)를 참고하세요.

### 기타 유형의 요청

**`Get`**, **`Mutate`**, **`Search`** 또는 **`SearchStream`** 요청이 아닌 요청은 사용자의 일일 작업 할당량에 대해 하나의 작업으로 집계됩니다.

이러한 요청의 몇 가지 예는 다음과 같습니다.

- [**`BatchJobService.ListMutateJobResults`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BatchJobService?hl=ko#listbatchjobresults)
- [**`ConversionUploadService.UploadCallConversions`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadService?hl=ko#uploadcallconversions)
- [**`ConversionUploadService.UploadClickConversions`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadService?hl=ko#uploadclickconversions)
- [**`OfflineUserDataJobService.AddOfflineUserDataJobOperations`**](https://developers.google.com/google-ads/api/reference/rpc/v19/OfflineUserDataJobService?hl=ko#addofflineuserdatajoboperations)
- [**`OfflineUserDataJobService.CreateOfflineUserDataJob`**](https://developers.google.com/google-ads/api/reference/rpc/v19/OfflineUserDataJobService?hl=ko#createofflineuserdatajob)
- [**`UserDataService.UploadUserData`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UserDataService?hl=ko#uploaduserdata)

### API 예외를 반환하는 요청

[**`GoogleAdsFailure`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsFailure?hl=ko)로 거부된 요청도 사용자의 일일 작업 할당량에 반영됩니다.

네트워크 수준의 오류와 같이 실패하지만 [**`GoogleAdsFailure`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsFailure?hl=ko)를 반환하지 않는 요청은 서비스에 도달하지 않으므로 사용자의 일일 작업 할당량에 포함되지 않습니다. 네트워크 연결 실패가 이러한 예입니다.

### 키워드 계획 서비스

비용 및 복잡성으로 인해 다음 키워드 계획 서비스 방법에는 다른 유형의 요청과 별도의 한도가 적용됩니다.

- CID당 초당 **1**개의 요청으로 제한됩니다.
    - [**`KeywordPlanIdeaService.GenerateKeywordIdeas`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlanIdeaService?hl=ko#generatekeywordideas)
    - [**`KeywordPlanIdeaService.GenerateKeywordHistoricalMetrics`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlanIdeaService?hl=ko#generatekeywordhistoricalmetrics)
    - [**`KeywordPlanIdeaService.GenerateKeywordForecastMetrics`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlanIdeaService?hl=ko#generatekeywordforecastmetrics)
    
    이러한 제한사항을 위반하는 요청은 [**`RESOURCE_EXHAUSTED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/QuotaErrorEnum.QuotaError?hl=ko#resource_exhausted) 오류와 함께 거부됩니다.
    
- QPS 1은 60초당 60개의 요청으로 계산됩니다.
- CID당 초당 **2**개로 제한됩니다.
    - [**`KeywordPlanIdeaService.GenerateAdGroupTheme`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlanIdeaService?hl=ko#generateadgroupthemes)

키워드 계획을 만들 때 다음 제한사항에 유의하세요.

| **키워드 계획 객체** | **최대 수** |
| --- | --- |
| 계정당 [**`KeywordPlan`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlan?hl=ko)개 | 10,000 |
| [**`KeywordPlan`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlan?hl=ko)당 [**`KeywordPlanAdGroup`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlanAdGroup?hl=ko) | 200 |
| [**`KeywordPlan`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlan?hl=ko)당 [**`KeywordPlanAdGroupKeyword`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlanAdGroupKeyword?hl=ko) | 10,000 |
| [**`KeywordPlanCampaignKeyword`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlanCampaignKeyword?hl=ko) (제외 키워드) | 1,000 |
| [**`KeywordPlan`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlan?hl=ko)당 [**`KeywordPlanCampaign`**](https://developers.google.com/google-ads/api/reference/rpc/v19/KeywordPlanCampaign?hl=ko) | 1 |

### 잠재고객 통계 서비스

[**`AudienceInsightsService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko) 메서드 내의 다음 메서드에는 특정 할당량 한도가 적용됩니다.

- CID당 일일 요청이 약 **200**회로 제한됩니다.
    - [**`AudienceInsightsService.generateAudienceCompositionInsights`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generateaudiencecompositioninsights)
    - [**`AudienceInsightsService.generateSuggestedTargetingInsights`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatesuggestedtargetinginsights)
- 개발자 토큰당 초당 **2**개로 제한됩니다.
    - [**`AudienceInsightsService.generateTargetingSuggestionMetrics`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AudienceInsightsService?hl=ko#generatetargetingsuggestionmetrics)

### 전환 업로드 서비스

- 요청당 호출 또는 클릭 전환이 **2,000**개로 제한됩니다.
    - [**`ConversionUploadService.UploadCallConversions`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadService?hl=ko#uploadcallconversions)
    - [**`ConversionUploadService.UploadClickConversions`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadService?hl=ko#uploadclickconversions)
    
    이 한도를 위반하는 요청은 [**`TOO_MANY_CONVERSIONS_IN_REQUEST`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#too_many_conversions_in_request) 오류와 함께 거부됩니다.
    

### 전환 조정 업로드 서비스

- 요청당 전환 조정은 **2,000개**로 제한됩니다.
    - [**`ConversionAdjustmentUploadService.UploadConversionAdjustments`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadService?hl=ko#uploadconversionadjustments)
    
    이 한도를 위반하는 요청은 [**`TOO_MANY_ADJUSTMENTS_IN_REQUEST`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#too_many_adjustments_in_request) 오류와 함께 거부됩니다.
    

### 결제 및 계정 예산 서비스

- 변형은 월별 인보이스로 구성된 계정에 대해서만 할 수 있습니다.
    
    이 제한을 위반하는 요청은 [**`MUTATE_NOT_ALLOWED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/MutateErrorEnum.MutateError?hl=ko#mutate_not_allowed) 오류와 함께 거부됩니다.
    
- 변형 요청에는 **1**개의 작업만 허용됩니다.
    
    이 제한을 위반하는 요청은 [**`TOO_MANY_MUTATE_OPERATIONS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/RequestErrorEnum.RequestError?hl=ko#too_many_mutate_operations) 오류와 함께 거부됩니다.
    
- 동일한 계정의 예산 순서를 변경할 때마다 최소 **12**시간 이상 기다려야 합니다. 12시간이 지나기 전에 변경하면 복구할 수 없는 오류가 발생할 수 있으며, 이 경우 Google Ads 계정 담당자만 해결할 수 있습니다.

### 고객 계정 초대

[**`CustomerUserAccessService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CustomerUserAccessService?hl=ko)를 사용하여 신규 사용자를 기존 고객 계정에 초대할 수 있습니다. 이 기능은 다른 사용자에게 초대 이메일을 보내므로 오용될 수 있으므로 다음과 같은 제한사항이 있습니다.

- 사용자는 동일한 고객 계정에 대해 대기 중인 초대를 두 번 이상 받을 수 없습니다. 이미 대기 중인 초대가 있는 사용자에게 초대를 보내라는 후속 요청이 있으면 [**`ACCESS_INVITATION_ERROR_EMAIL_ADDRESS_ALREADY_HAS_PENDING_INVITATION`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AccessInvitationErrorEnum.AccessInvitationError?hl=ko#email_address_already_has_pending_invitation) 오류가 반환됩니다.
- 고객 계정에는 한 번에 대기 중인 초대가 *70개*를 초과할 수 없습니다. 이 값을 초과하게 하는 요청이 전송되면 [**`ACCESS_INVITATION_ERROR_PENDING_INVITATIONS_LIMIT_EXCEEDED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AccessInvitationErrorEnum.AccessInvitationError?hl=ko#pending_invitations_limit_exceeded) 오류가 반환됩니다.

### 사용자 데이터

사용자 데이터는 [**`UserDataService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UserDataService?hl=ko) 및 [**`OfflineUserDataJobService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/OfflineUserDataJobService?hl=ko)로 관리됩니다. 지정된 생성 또는 삭제 [**`UserData`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UserData?hl=ko) 작업에서 각 [**`user_identifiers`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UserData?hl=ko#user_identifiers%5B%5D) 세트는 단일 사용자에만 해당해야 합니다.

이를 적용하기 위해 **`UserData`** 세트에 **`user_identifiers`**가 20개를 초과하면 [**`OfflineUserDataJobError.TOO_MANY_USER_IDENTIFIERS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/OfflineUserDataJobErrorEnum.OfflineUserDataJobError?hl=ko#too_many_user_identifiers) 또는 [**`UserDataError.TOO_MANY_USER_IDENTIFIERS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UserDataErrorEnum.UserDataError?hl=ko#too_many_user_identifiers) 오류가 반환됩니다.

작업 수와 관계없이 최대 100,000개의 사용자 식별자가 허용됩니다.

### 기타 유형의 한도

요청에 항목이 너무 많은 반복 필드(예: 작업 목록)는 [**`REQUEST_SIZE_LIMIT_EXCEEDED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/SizeLimitErrorEnum.SizeLimitError?hl=ko#request_size_limit_exceeded) 오류를 일으킬 수 있습니다. 이 오류 메시지는 다른 문제로 인해 발생할 수도 있습니다.

이 제한사항이 발생하고 반복 필드를 사용하는 요청을 실행하는 경우 수정 요청에 작업 목록을 배포하여 반복 필드의 항목 수를 줄여보세요.

[GAQL](https://developers.google.com/google-ads/api/docs/query/overview?hl=ko) 쿼리를 실행할 때 **`IN`** 절 내의 최대 항목 수는 20,000개입니다. 이 한도를 초과하면 [**`FILTER_HAS_TOO_MANY_VALUES`**](https://developers.google.com/google-ads/api/reference/rpc/v19/QueryErrorEnum.QueryError?hl=ko#filter_has_too_many_values) 오류가 반환됩니다.
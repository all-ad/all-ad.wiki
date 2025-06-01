전환을 기록하려면 Google Ads 전환 계정에서 전환 추적을 사용 설정해야 합니다. 이 가이드에서는 전환 추적이 사용 설정되어 있는지 확인하고, 아직 사용 설정되어 있지 않은 경우 사용 설정하고, 기존 전환 액션에 대한 정보를 검색하는 방법을 자세히 설명합니다.

또한 대부분의 전환 액션을 추적하려면 추가 단계가 필요합니다. 다양한 전환 액션 유형 및 요구사항에 관한 자세한 내용은 [[전환 액션 만들기 가이드](https://developers.google.com/google-ads/api/docs/conversions/create-conversion-actions?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/create-conversion-actions?hl=ko)를 참고하세요.

# 전환 추적을 위해 웹사이트 설정하기

오프라인 전환 가져오기 통합을 시작하는 경우 첫 번째 단계는 [[리드 확보용 향상된 전환을 위한 Google 태그 구성](https://support.google.com/google-ads/answer/11021502?hl=ko)](https://support.google.com/google-ads/answer/11021502?hl=ko) 가이드의 단계에 따라 리드 확보용 향상된 전환을 추적하도록 웹사이트를 구성하는 것입니다. [[리드 확보용 향상된 전환을 위해 Google 태그 관리자 구성](https://support.google.com/google-ads/answer/11347292?hl=ko)](https://support.google.com/google-ads/answer/11347292?hl=ko) 가이드의 단계에 따라 Google 태그 관리자를 사용하여 웹사이트를 구성할 수도 있습니다.

# Google Ads 전환 계정에서 전환 추적 사용 설정하기

### **전환 추적 설정에 대한 정보 검색**

[**`[ConversionTrackingSetting](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionTrackingSetting?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionTrackingSetting?hl=ko)의 [**`[Customer](https://developers.google.com/google-ads/api/fields/v19/customer?hl=ko)`**](https://developers.google.com/google-ads/api/fields/v19/customer?hl=ko) 리소스를 쿼리하여 계정의 전환 추적 설정을 확인하고 전환 추적이 사용 설정되어 있는지 확인할 수 있습니다. [**`[GoogleAdsService.SearchStream](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko#searchstream)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko#searchstream)를 사용하여 다음 쿼리를 실행합니다.

```
SELECT
  customer.conversion_tracking_setting.google_ads_conversion_customer,
  customer.conversion_tracking_setting.conversion_tracking_status,
  customer.conversion_tracking_setting.conversion_tracking_id,
  customer.conversion_tracking_setting.cross_account_conversion_tracking_id
FROM customer

```

**`google_ads_conversion_customer`** 필드는 이 고객의 전환을 생성하고 관리하는 Google Ads 계정을 나타냅니다. [[교차 계정 전환 추적](https://support.google.com/google-ads/answer/3030657?hl=ko)](https://support.google.com/google-ads/answer/3030657?hl=ko)을 사용하는 고객의 경우 관리자 계정의 ID입니다. Google Ads 전환 고객 ID는 전환을 생성하고 관리하기 위한 Google Ads API 요청에서 **`customer_id`**로 제공되어야 합니다. 전환 추적이 사용 설정되지 않은 경우에도 이 필드는 채워집니다.

[**`[conversion_tracking_status](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionTrackingStatusEnum.ConversionTrackingStatus?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionTrackingStatusEnum.ConversionTrackingStatus?hl=ko) 필드는 전환 추적이 사용 설정되어 있는지, 계정에서 교차 계정 전환 추적을 사용하고 있는지 나타냅니다.

### **Google Ads 전환 고객 아래에서 전환 액션 만들기**

**`conversion_tracking_status`** 값이 **`NOT_CONVERSION_TRACKED`**이면 계정에 전환 추적이 사용 설정되어 있지 않습니다. 다음 예와 같이 Google Ads 전환 계정에서 [**`[ConversionAction](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)를 하나 이상 만들어 전환 추적을 사용 설정합니다. 또는 사용 설정하려는 전환 유형에 관한 [[고객센터](https://support.google.com/google-ads/answer/1722054?hl=ko#choose)](https://support.google.com/google-ads/answer/1722054?hl=ko#choose)의 안내에 따라 UI에서 전환 액션을 만들 수 있습니다.

향상된 전환은 Google Ads API를 통해 전송될 때 자동으로 사용 설정되지만 Google Ads UI를 통해 사용 중지할 수 있습니다.

**코드 예**

[[**자바](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#%EC%9E%90%EB%B0%94)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#%EC%9E%90%EB%B0%94)[[C#](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#c)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#c)[[PHP](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#php)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#php)[[Python](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#python)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#python)[[Ruby](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#ruby)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#ruby)[[Perl](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#perl)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#perl)**

```
def main(client, customer_id):
    conversion_action_service = client.get_service("ConversionActionService")

    # Create the operation.
    conversion_action_operation = client.get_type("ConversionActionOperation")

    # Create conversion action.
    conversion_action = conversion_action_operation.create

    # Note that conversion action names must be unique. If a conversion action
    # already exists with the specified conversion_action_name, the create
    # operation will fail with a ConversionActionError.DUPLICATE_NAME error.
    conversion_action.name = f"Earth to Mars Cruises Conversion {uuid.uuid4()}"
    conversion_action.type_ = (
        client.enums.ConversionActionTypeEnum.UPLOAD_CLICKS
    )
    conversion_action.category = (
        client.enums.ConversionActionCategoryEnum.DEFAULT
    )
    conversion_action.status = client.enums.ConversionActionStatusEnum.ENABLED
    conversion_action.view_through_lookback_window_days = 15

    # Create a value settings object.
    value_settings = conversion_action.value_settings
    value_settings.default_value = 15.0
    value_settings.always_use_default_value = True

    # Add the conversion action.
    conversion_action_response = (
        conversion_action_service.mutate_conversion_actions(
            customer_id=customer_id,
            operations=[conversion_action_operation],
        )
    )

    print(
        "Created conversion action "
        f'"{conversion_action_response.results[0].resource_name}".'
    )add_conversion_action.py

```

**`conversion_action_type`**가 올바른 [**`[ConversionActionType](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko) 값으로 설정되어 있는지 확인합니다. Google Ads API에서 전환 액션을 만드는 방법에 관한 자세한 내용은 [[전환 액션 만들기](https://developers.google.com/google-ads/api/docs/conversions/create-conversion-actions?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/create-conversion-actions?hl=ko)를 참고하세요.

### **기존 전환 액션 가져오기**

다음 쿼리를 실행하여 기존 전환 액션의 세부정보를 검색할 수 있습니다. 요청의 고객 ID가 위에 식별한 Google Ads 전환 고객으로 설정되어 있고 전환 액션 유형이 올바른 [**`[ConversionActionType](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko) 값으로 설정되어 있는지 확인합니다.

```
SELECT
  conversion_action.resource_name,
  conversion_action.name,
  conversion_action.status
FROM conversion_action
WHERE conversion_action.type = 'INSERT_CONVERSION_ACTION_TYPE'

```

# [교차 계정 전환 추적](https://support.google.com/google-ads/answer/3030657?hl=ko)

[교차 계정 전환 추적](https://support.google.com/google-ads/answer/3030657?hl=ko)을 사용하는 경우 [**`[ConversionActionService](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionService?hl=ko)는 다음 전환 액션을 반환합니다.

- 계정에서 교차 계정 전환 추적에 사용하는 관리자 계정에서 정의한 모든 전환 액션
- 시스템에서 정의한 액션, 관리자가 소유한 액션(관리자가 나중에 연결을 해제하더라도 해당)을 포함하여 고객이 통계를 누적한 모든 전환 액션
- 고객이 자신의 계정에서 정의한 모든 작업
- 연결된 Google 애널리틱스 속성에서 생성된 애널리틱스 전환 여기에는 Google Ads로 가져오지 않은 애널리틱스 전환의 액션([**`[HIDDEN](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionStatusEnum.ConversionActionStatus?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionStatusEnum.ConversionActionStatus?hl=ko) 상태)이 포함됩니다.

[**`[v19.1](https://developers.google.com/google-ads/api/docs/release-notes?hl=ko#v1910_2025-04-16)`**](https://developers.google.com/google-ads/api/docs/release-notes?hl=ko#v1910_2025-04-16)부터 Google Ads API를 사용하여 클라이언트 계정을 *만들 때* 교차 전환 추적을 선택할 수 있습니다.

새 [**`[Customer](https://developers.google.com/google-ads/api/reference/rpc/v19/Customer?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Customer?hl=ko)를 만들 때 [**`[conversion_tracking_setting.google_ads_conversion_customer](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionTrackingSetting?hl=ko#google_ads_conversion_customer)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionTrackingSetting?hl=ko#google_ads_conversion_customer)를 고객 계정을 대신하여 전환 액션을 관리해야 하는 관리자 계정의 리소스 이름으로 설정합니다. 또한 이 관리자 계정은 새 고객 계정에 대한 **`create`** 요청을 실행하는 계정이어야 합니다.

*기존* 고객 계정에 교차 전환 추적을 선택하려면 [[이 안내](https://support.google.com/google-ads/answer/3061730?hl=ko)](https://support.google.com/google-ads/answer/3061730?hl=ko)에 따라 Google Ads UI를 사용해야 합니다.

# 전환 액션 만들기

전환을 측정하려면 추적하려는 전환 액션의 [**`[type](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/[ConversionAction](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)TypeEnum.ConversionActionType?hl=ko)에 [**`ConversionAction`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)를 설정합니다. 예를 들어 온라인 구매와 전화 통화에는 서로 다른 전환 액션이 필요합니다.

API에서 새 전환 액션을 설정하는 가장 좋은 방법은 [[아래의 전환 액션 추가 코드 예시](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#code_example)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#code_example)를 사용하는 것입니다. 이 샘플은 모든 백그라운드 인증 작업을 처리하고 [**`[ConversionAction](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko) 만들기를 안내합니다.

또한 대부분의 전환 액션을 추적하려면 추가 단계가 필요합니다. 예를 들어 웹사이트에서 전환을 추적하려면 웹사이트의 전환 페이지에 [**[태그](https://support.google.com/google-ads/answer/7548399?hl=ko)**](https://support.google.com/google-ads/answer/7548399?hl=ko)라는 코드 스니펫를 추가해야 합니다. 다른 전환 액션 유형의 자세한 요구사항은 [[고객센터 도움말](https://support.google.com/google-ads/answer/1722054?hl=ko#choose)](https://support.google.com/google-ads/answer/1722054?hl=ko#choose)을 참고하세요.

### 코드 예

다음 코드 예에서는 새 전환 액션을 만드는 과정을 안내합니다. 특히 [**`[type](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type)가 [**`[UPLOAD_CLICKS](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#upload_clicks)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#upload_clicks)로 설정된 전환 액션을 만듭니다. 이 방법은 **가져오기 > API 또는 업로드를 사용한 수동 가져오기 > 클릭에서 전환 추적**을 사용하여 새 전환 액션을 만드는 것과 동일한 Google Ads UI 흐름입니다. 또한 [**`[category](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#category)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#category)를 [**`[DEFAULT](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionCategoryEnum.ConversionActionCategory?hl=ko#default)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionCategoryEnum.ConversionActionCategory?hl=ko#default)로 설정합니다.

다음과 같은 기본 설정이 적용됩니다.

- Google Ads API는 [**`[primary_for_goal](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#primary_for_goal)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#primary_for_goal) 필드를 자동으로 설정하지만 이 필드를 명시적으로 설정하여 [[전환 목표와 결합](https://developers.google.com/google-ads/api/docs/conversions/goals/overview?hl=ko#conversion_action_settings)](https://developers.google.com/google-ads/api/docs/conversions/goals/overview?hl=ko#conversion_action_settings)될 때 전환 액션이 계정의 보고 및 입찰에 미치는 영향을 제어할 수 있습니다.
- Google Ads API는 [**`[counting_type](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#counting_type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#counting_type)를 자동으로 [**`[MANY_PER_CLICK](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionCountingTypeEnum.ConversionActionCountingType?hl=ko#many_per_click)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionCountingTypeEnum.ConversionActionCountingType?hl=ko#many_per_click)로 설정합니다. 자세한 내용은 [[전환 집계 옵션 정보](https://support.google.com/google-ads/answer/3438531?hl=ko)](https://support.google.com/google-ads/answer/3438531?hl=ko)를 참고하세요.
- Google Ads API는 [**`[attribution_model_settings](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#attribution_model_settings)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#attribution_model_settings) 필드를 [**`[AttributionModel](https://developers.google.com/google-ads/api/reference/rpc/v19/AttributionModelEnum.AttributionModel?hl=ko#google_search_attribution_data_driven)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AttributionModelEnum.AttributionModel?hl=ko#google_search_attribution_data_driven)의 **`GOOGLE_SEARCH_ATTRIBUTION_DATA_DRIVEN`** 값으로 설정하여 기여 분석 모델을 [[데이터 기반](https://support.google.com/google-ads/answer/6394265?hl=ko)](https://support.google.com/google-ads/answer/6394265?hl=ko)으로 설정합니다. 기여 분석 모델에 대한 자세한 내용은 이 [[고객센터 도움말](https://support.google.com/google-ads/answer/6259715?hl=ko)](https://support.google.com/google-ads/answer/6259715?hl=ko)을 참고하세요.

[[**자바](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#%EC%9E%90%EB%B0%94)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#%EC%9E%90%EB%B0%94)[[C#](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#c)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#c)[[PHP](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#php)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#php)[[Python](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#python)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#python)[[Ruby](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#ruby)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#ruby)[[Perl](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#perl)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#perl)**

```
def main(client, customer_id):
    conversion_action_service = client.get_service("ConversionActionService")

    # Create the operation.
    conversion_action_operation = client.get_type("ConversionActionOperation")

    # Create conversion action.
    conversion_action = conversion_action_operation.create

    # Note that conversion action names must be unique. If a conversion action
    # already exists with the specified conversion_action_name, the create
    # operation will fail with a ConversionActionError.DUPLICATE_NAME error.
    conversion_action.name = f"Earth to Mars Cruises Conversion {uuid.uuid4()}"
    conversion_action.type_ = (
        client.enums.ConversionActionTypeEnum.UPLOAD_CLICKS
    )
    conversion_action.category = (
        client.enums.ConversionActionCategoryEnum.DEFAULT
    )
    conversion_action.status = client.enums.ConversionActionStatusEnum.ENABLED
    conversion_action.view_through_lookback_window_days = 15

    # Create a value settings object.
    value_settings = conversion_action.value_settings
    value_settings.default_value = 15.0
    value_settings.always_use_default_value = True

    # Add the conversion action.
    conversion_action_response = (
        conversion_action_service.mutate_conversion_actions(
            customer_id=customer_id,
            operations=[conversion_action_operation],
        )
    )

    print(
        "Created conversion action "
        f'"{conversion_action_response.results[0].resource_name}".'
    )add_conversion_action.py

```

이 예시는 클라이언트 라이브러리의 리마케팅 폴더와 코드 예시 모음인 [[전환 액션 코드 추가 예시](https://developers.google.com/google-ads/api/samples/add-conversion-action?hl=ko)](https://developers.google.com/google-ads/api/samples/add-conversion-action?hl=ko)에서도 확인할 수 있습니다.

# 확인

Google Ads 및 Google Ads API는 다양한 전환 액션을 지원하므로 일부 유효성 검사 규칙은 액션의 [**`[type](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type)에 따라 다릅니다.

전환 액션을 만들 때 가장 흔히 발생하는 오류는 [**`[DUPLICATE_NAME](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionErrorEnum.ConversionActionError?hl=ko#duplicate_name)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionErrorEnum.ConversionActionError?hl=ko#duplicate_name)입니다. 각 전환 액션에 고유한 이름을 사용해야 합니다.

**`ConversionAction`** 필드를 설정하는 방법에 관한 몇 가지 도움말은 다음과 같습니다.

**모든 enum 필드**enum 필드를 **`UNKNOWN`**로 설정하려고 하면 **`RequestError.INVALID_ENUM_VALUE`** 오류가 발생합니다.**`app_idapp_id`** 속성은 변경할 수 없으며 새 앱 전환을 만들 때만 설정할 수 있습니다.**`attribution_model_settings`**이 옵션을 [[지원 중단된 옵션](https://ads-developers.googleblog.com/2023/04/first-click-linear-time-decay-and.html)](https://ads-developers.googleblog.com/2023/04/first-click-linear-time-decay-and.html)으로 설정하면 [**`[CANNOT_SET_RULE_BASED_ATTRIBUTION_MODELS](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionErrorEnum.ConversionActionError?hl=ko#cannot_set_rule_based_attribution_models)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionErrorEnum.ConversionActionError?hl=ko#cannot_set_rule_based_attribution_models) 오류가 발생합니다. Google Ads는 [**`[GOOGLE_ADS_LAST_CLICK](https://developers.google.com/google-ads/api/reference/rpc/v19/AttributionModelEnum.AttributionModel?hl=ko#google_ads_last_click)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AttributionModelEnum.AttributionModel?hl=ko#google_ads_last_click) 및 [**`[GOOGLE_SEARCH_ATTRIBUTION_DATA_DRIVEN](https://developers.google.com/google-ads/api/reference/rpc/v19/AttributionModelEnum.AttributionModel?hl=ko#google_ads_last_click)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AttributionModelEnum.AttributionModel?hl=ko#google_ads_last_click)만 지원합니다.**`click_through_lookback_window_days`**이 속성을 허용 범위를 벗어난 값으로 설정하면 **`RangeError.TOO_LOW`** 또는 **`RangeError.TOO_HIGH`** 오류가 발생합니다.
이 속성은 **`AD_CALL`** 또는 **`WEBSITE_CALL`** 전환 액션의 경우 **`[1,60]`** 범위에 있어야 합니다. 그 외 대부분의 전환 액션의 경우 허용되는 범위는 **`[1,30]`**입니다.**`include_in_conversions_metriccreate`** 또는 **`update`** 작업에서 이 값을 설정하면 **`FieldError.IMMUTABLE_FIELD`** 오류와 함께 실패합니다. 대신 [[전환 목표 가이드](https://developers.google.com/google-ads/api/docs/conversions/goals/overview?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/goals/overview?hl=ko)에 설명된 대로 **`primary_for_goal`**를 설정하세요.**`phone_call_duration_seconds`**통화가 아닌 전환 액션에 이 속성을 설정하려고 하면 **`FieldError.VALUE_MUST_BE_UNSET`** 오류가 발생합니다.**`typetype`** 속성은 변경할 수 없으며 새 전환을 만들 때만 설정할 수 있습니다.
[**`type`**가 **`UNKNOWN`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#unknown)인 전환 액션을 업데이트하면 **`MutateError.MUTATE_NOT_ALLOWED`** 오류가 발생합니다.**`value_settingsWEBSITE_CALL`** 또는 **`AD_CALL`** 전환 액션의 **`value_settings`**에는 **`always_use_default_value`**가 **`true`**로 설정되어야 합니다. 이 값을 만들거나 업데이트할 때 **`false`** 값을 지정하면 **`INVALID_VALUE`** 오류가 발생합니다.**`view_through_lookback_window_days`**이 속성을 허용 범위를 벗어난 값으로 설정하면 **`RangeError.TOO_LOW`** 또는 **`RangeError.TOO_HIGH`** 오류가 발생합니다. 대부분의 전환 액션의 허용 범위는 **`[1,30]`**입니다.
이 속성은 **`AD_CALL`** 또는 **`WEBSITE_CALL`** 전환 액션에서 설정할 수 없습니다. 값을 지정하면 **`VALUE_MUST_BE_UNSET`** 오류가 발생합니다.
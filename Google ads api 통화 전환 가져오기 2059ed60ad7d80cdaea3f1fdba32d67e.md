# 통화 전환 가져오기

Google Ads API를 사용하여 [오프라인 통화 전환](https://support.google.com/google-ads/answer/6275629?hl=ko)을 Google Ads로 가져와 광고가 전화 통화로 이어지는 경우와 이러한 전화 통화가 가치 있는 고객 액션으로 이어지는 경우를 추적할 수 있습니다.

Google Ads UI에 매핑하는 것은 **업로드** 전환 소스를 사용한 다음 **호출에서 발생한 전환**을 선택하는 것과 같습니다.

**중요:** 전환 가져오기의 기본 요건인 전환 추적 사용 설정에 관한 자세한 내용은 [시작 가이드](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko)를 참고하세요. 전환을 가져오기 전에 전환 추적을 사용 설정해야 합니다.

# 통화 전환 만들기

**`CallConversion`**를 만들 때 유의해야 할 사항은 다음과 같습니다.

- **`CallConversion`** 객체의 [**`consent`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CallConversion?hl=ko#consent) 필드를 채워야 합니다.
- [**`UploadCallConversionsRequest`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UploadCallConversionsRequest?hl=ko)의 **`partial_failure`** 속성은 항상 **`true`**로 설정해야 합니다. 유효한 작업과 실패한 작업을 동시에 처리할 때는 [부분 실패 가이드라인](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko)을 따르세요.
- 전환 가져오기 요청에 대한 응답 메시지로 [**`TOO_RECENT_CONVERSION_ACTION`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#too_recent_conversion_action) 또는 [**`TOO_RECENT_CALL`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#too_recent_call)가 표시되면 각각 6시간 또는 12시간 후에 실패한 행을 다시 시도합니다.
- 가져온 전환 통계가 Google Ads 계정에 표시되기까지 최대 3시간이 걸립니다.
    - 단일 요청에 동일한 전환에 대한 여러 작업이 포함된 경우 **`DUPLICATE_CALL_CONVERSION_IN_REQUEST`** 오류가 반환됩니다.
- 사용자가 Google 착신 전화번호를 직접 복사하여 전화를 걸면 전환을 기록할 수 없습니다.

# 통화 전환 가져오기

오프라인 통화 전환을 전환 액션과 연결하려면 발신번호 (전화번호), 전환 날짜 및 시간, 전환 액션 리소스 이름, 선택적으로 전환 가치 및 통화가 [**`ConversionUploadService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadService?hl=ko)에 필요합니다. 다양한 입력에 관한 자세한 내용은 [고객센터](https://support.google.com/google-ads/answer/6275629?hl=ko) 도움말을 참고하세요. [코드 예](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko#code_example)에서는 다양한 입력의 형식도 설명합니다.

**참고:** 통화에 [Google 착신 전화번호](https://support.google.com/google-ads/answer/2382961?hl=ko)가 연결되어 있지 않으면 모바일 클릭 투 콜 클릭을 전환으로 가져올 수 없습니다. Google 착신 전화번호가 없으면 Google에서 클릭이 전화로 이어진 후 전환으로 이어졌는지 확인할 수 없습니다. Google 착신 전화번호 없이 클릭을 가져오면 전환 액션에서 무시됩니다.

# 요구사항

[**`CallConversion`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CallConversion?hl=ko)를 가져올 때 다음 요구사항을 충족해야 합니다.

**`ConversionUploadError.INVALID_CONVERSION_ACTION`** 오류를 방지하려면 [**`conversion_action`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CallConversion?hl=ko#conversion_action) 속성이 다음과 같은 [**`ConversionAction`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)를 참조해야 합니다.

- **`ConversionActionType`**는 [**`UPLOAD_CALLS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#upload_calls)입니다.
- **`ConversionAction`**의 [**`status`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#status)는 **`ENABLED`**입니다. 그렇지 않으면 [**`NO_CONVERSION_ACTION_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadErrorEnum.ConversionUploadError?hl=ko#no_conversion_action_found) 오류와 함께 작업이 실패합니다.
- **`ConversionAction`**는 클릭의 Google Ads 계정의 Google Ads 전환 고객에 있습니다.

[**`ConversionAction.category`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#category)도 전환을 가장 잘 나타내는 카테고리로 설정하는 것이 좋습니다.

또한 다음 조건을 충족해야 합니다.

- *통화 시* 통화의 Google Ads 계정의 [Google Ads 전환 고객](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#enable_conversion_tracking)에서 전환 추적이 사용 설정되었습니다.
- [**`UploadCallConversionsRequest`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UploadCallConversionsRequest?hl=ko)의 **`customer_id`**는 호출의 Google Ads 계정에 있는 [Google Ads 전환 고객](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#enable_conversion_tracking)의 고객 ID여야 합니다. 그렇지 않으면 변환 가져오기에 **`ConversionUploadError.INVALID_CUSTOMER_FOR_CALL`** 오류가 발생합니다.
- **`conversion_value`**는 0보다 크거나 같아야 합니다.
- **`conversion_date_time`**에는 [지정된 시간대](https://developers.google.com/google-ads/api/data/codes-formats?hl=ko#timezone_ids)가 있어야 하며 형식은 **`yyyy-mm-dd HH:mm:ss+|-HH:mm`**입니다(예: **`2022-01-01 19:32:45-05:00`**(일광 절약 시간 무시)). 시간대는 유효한 값이면 무엇이든 될 수 있습니다. 계정의 시간대와 일치할 필요는 *없습니다*. 하지만 가져온 전환 데이터를 Google Ads UI의 전환 데이터와 비교하려는 경우 전환 수가 일치하도록 Google Ads 계정과 동일한 시간대를 사용하는 것이 좋습니다.

# 코드 예

[**자바](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko#perl)[cURL](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko#curl)**

```
def main(
    client,
    customer_id,
    conversion_action_id,
    caller_id,
    call_start_date_time,
    conversion_date_time,
    conversion_value,
    conversion_custom_variable_id,
    conversion_custom_variable_value,
    ad_user_data_consent,
):
    """Imports offline call conversion values for calls related to your ads.

    Args:
        client: An initialized GoogleAdsClient instance.
        customer_id: The client customer ID string.
        conversion_action_id: The ID of the conversion action to upload to.
        caller_id: The caller ID from which this call was placed. Caller ID is
            expected to be in E.164 format with preceding '+' sign,
            e.g. '+18005550100'.
        call_start_date_time: The date and time at which the call occurred. The
            format is 'yyyy-mm-dd hh:mm:ss+|-hh:mm',
            e.g. '2021-01-01 12:32:45-08:00'.
        conversion_date_time: The the date and time of the conversion (should be
            after the click time). The format is 'yyyy-mm-dd hh:mm:ss+|-hh:mm',
            e.g. '2021-01-01 12:32:45-08:00'.
        conversion_value: The conversion value in the desired currency.
        conversion_custom_variable_id: The ID of the conversion custom
            variable to associate with the upload.
        conversion_custom_variable_value: The str value of the conversion custom
            variable to associate with the upload.
        ad_user_data_consent: The consent status for ad user data for all
            members in the job.
    """
    # Get the ConversionUploadService client.
    conversion_upload_service = client.get_service("ConversionUploadService")

    # Create a call conversion in USD currency.
    call_conversion = client.get_type("CallConversion")
    call_conversion.conversion_action = client.get_service(
        "ConversionActionService"
    ).conversion_action_path(customer_id, conversion_action_id)
    call_conversion.caller_id = caller_id
    call_conversion.call_start_date_time = call_start_date_time
    call_conversion.conversion_date_time = conversion_date_time
    call_conversion.conversion_value = conversion_value
    call_conversion.currency_code = "USD"

    if conversion_custom_variable_id and conversion_custom_variable_value:
        conversion_custom_variable = client.get_type("CustomVariable")
        conversion_custom_variable.conversion_custom_variable = (
            conversion_custom_variable_id
        )
        conversion_custom_variable.value = conversion_custom_variable_value
        call_conversion.custom_variables.append(conversion_custom_variable)

    # Specifies whether user consent was obtained for the data you are
    # uploading. For more details. see:
    # https://www.google.com/about/company/user-consent-policy
    if ad_user_data_consent:
        call_conversion.consent.ad_user_data = client.enums.ConsentStatusEnum[
            ad_user_data_consent
        ]

    # Issue a request to upload the call conversion.
    # Partial failure MUST be enabled for this request.
    request = client.get_type("UploadCallConversionsRequest")
    request.customer_id = customer_id
    request.conversions = [call_conversion]
    request.partial_failure = True
    # NOTE: This request only uploads a single conversion, but if you have
    # multiple conversions to upload, it's most efficient to upload them in a
    # single request. See the following for per-request limits for reference:
    # https://developers.google.com/google-ads/api/docs/best-practices/quotas#conversion_upload_service
    upload_call_conversions_response = (
        conversion_upload_service.upload_call_conversions(request=request)
    )

    # Print any partial errors returned.
    if upload_call_conversions_response.partial_failure_error:
        print(
            "Partial error occurred: "
            f"'{upload_call_conversions_response.partial_failure_error.message}'"
        )

    # Print the result if valid.
    uploaded_call_conversion = upload_call_conversions_response.results[0]
    if uploaded_call_conversion.call_start_date_time:
        print(
            "Uploaded call conversion that occurred at "
            f"'{uploaded_call_conversion.call_start_date_time}' "
            f"for caller ID '{uploaded_call_conversion.caller_id}' "
            "to the conversion action with resource name "
            f"'{uploaded_call_conversion.conversion_action}'."
        )upload_call_conversion.py

```
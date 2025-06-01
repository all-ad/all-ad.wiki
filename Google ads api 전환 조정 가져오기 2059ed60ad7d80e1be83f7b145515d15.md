# 전환 조정 가져오기

전환이 이미 Google Ads에 보고된 후에는 나중에 Google Ads API에서 [전환을 조정](https://support.google.com/google-ads/answer/7686447?hl=ko)할 수 있습니다.

전환을 조정하려면 먼저 전환 액션을 [설정](https://developers.google.com/google-ads/api/docs/conversions/create-conversion-actions?hl=ko)하고 조정하려는 전환을 기록해야 합니다.

**경고:** 전환 조정은 유형이 [**`UNKNOWN`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#unknown)인 전환 액션에는 작동하지 않습니다. 전환 조정은 gclid 및 gbraid와 함께 작동하지만 wbraid와는 작동하지 않습니다.

# 코드 예

Google Ads API는 [거래 ID](https://support.google.com/google-ads/answer/6386790?hl=ko)라고도 하는 **`order_id`**를 사용하여 [**`ConversionAdjustmentUploadService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadService?hl=ko)로 조정할 전환을 식별하는 기능을 지원합니다.

**참고:** **`gclid_date_time_pair`**를 사용하여 전환을 식별할 수도 있지만 이 접근 방식은 **`order_id`**를 사용하는 것보다 내구성이 떨어지므로 권장하지 않습니다.

전환 조정에 필요한 **`conversion_action_id`**를 가져오려면 다음 중 하나를 실행합니다.

- Google Ads UI에서 전환 세부정보를 클릭할 때 URL에 있는 **`ctId`** 매개변수에서 값을 가져옵니다.
- **`conversion_action`** 보고서에서 Google Ads API에 [**`conversion_action.id`**](https://developers.google.com/google-ads/api/fields/v19/conversion_action?hl=ko#conversion_action.id)를 쿼리합니다.

[**자바](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko#perl)**

```
def main(
    client,
    customer_id,
    conversion_action_id,
    adjustment_type,
    order_id,
    adjustment_date_time,
    restatement_value=None,
):
    """The main method that creates all necessary entities for the example.

    Args:
        client: an initialized GoogleAdsClient instance.
        customer_id: a client customer ID.
        conversion_action_id: the ID of the conversion action to upload the
            adjustment to.
        adjustment_type: the adjustment type, e.g. " "RETRACTION, RESTATEMENT.
        order_id: the transaction ID of the conversion to adjust. Strongly
            recommended instead of using gclid and conversion_date_time.
        adjustment_date_time: the date and time of the adjustment.
        restatement_value: the adjusted value for adjustment type RESTATEMENT.
    """
    conversion_adjustment_type_enum = client.enums.ConversionAdjustmentTypeEnum
    # Determine the adjustment type.
    conversion_adjustment_type = conversion_adjustment_type_enum[
        adjustment_type
    ].value

    # Applies the conversion adjustment to the existing conversion.
    conversion_adjustment = client.get_type("ConversionAdjustment")
    conversion_action_service = client.get_service("ConversionActionService")
    conversion_adjustment.conversion_action = (
        conversion_action_service.conversion_action_path(
            customer_id, conversion_action_id
        )
    )
    conversion_adjustment.adjustment_type = conversion_adjustment_type
    conversion_adjustment.adjustment_date_time = adjustment_date_time

    # Sets the order_id to identify the conversion to adjust.
    conversion_adjustment.order_id = order_id

    # As an alternative to setting order_id, you can provide a
    # gclid_date_time_pair, but setting order_id instead is strongly recommended.
    # conversion_adjustment.gclid_date_time_pair.gclid = gclid
    # conversion_adjustment.gclid_date_time_pair.conversion_date_time = (
    #     conversion_date_time
    # )

    # Sets adjusted value for adjustment type RESTATEMENT.
    if (
        restatement_value
        and conversion_adjustment_type
        == conversion_adjustment_type_enum.RESTATEMENT.value
    ):
        conversion_adjustment.restatement_value.adjusted_value = float(
            restatement_value
        )

    # Uploads the click conversion. Partial failure should always be set to
    # true.
    service = client.get_service("ConversionAdjustmentUploadService")
    request = client.get_type("UploadConversionAdjustmentsRequest")
    request.customer_id = customer_id
    request.conversion_adjustments.append(conversion_adjustment)
    # Enables partial failure (must be true)
    request.partial_failure = True

    response = service.upload_conversion_adjustments(request=request)

    # Extracts the partial failure error if present on the response.
    if response.partial_failure_error:
        error_details = response.partial_failure_error.details

    for i, conversion_adjustment_result in enumerate(response.results):
        # If there's a GoogleAdsFailure in error_details at this position then
        # the uploaded operation failed and we print the error message.
        if error_details and error_details[i]:
            error_detail = error_details[i]
            failure_message = client.get_type("GoogleAdsFailure")
            # Parse the string into a GoogleAdsFailure message instance.
            # To access class-only methods on the message we retrieve its type.
            GoogleAdsFailure = type(failure_message)
            failure_object = GoogleAdsFailure.deserialize(error_detail.value)

            for error in failure_object.errors:
                # Construct and print a string that details which element in
                # the operation list failed (by index number) as well as the
                # error message and error code.
                print(
                    "A partial failure at index "
                    f"{error.location.field_path_elements[0].index} occurred "
                    f"\nError message: {error.message}\nError code: "
                    f"{error.error_code}"
                )
        else:
            print(
                "Uploaded conversion adjustment for conversion action "
                f"'{conversion_adjustment_result.conversion_action}' and order "
                f"ID '{conversion_adjustment_result.order_id}'."
            )upload_conversion_adjustment.py

```

# 요구사항

다음은 API에서 전환을 조정할 때 유의해야 할 몇 가지 요구사항 및 제한사항입니다.

- 전환 액션을 관리하는 계정만 조정을 가져올 수 있습니다. [전환 추적 설정 안내](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko#enable_conversion_tracking)를 사용하여 Google Ads 계정의 전환을 관리하는 계정을 확인하세요.
    
    다른 계정을 사용하여 조정을 가져오려고 하면 [**`NO_CONVERSION_ACTION_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#no_conversion_action_found) 오류가 발생합니다. 조정의 전환 액션이 사용 설정되지 않은 경우에도 이 오류가 발생합니다.
    
- Google Ads에서는 **`SALESFORCE`**, **`UPLOAD_CLICKS`** 또는 **`WEBPAGE`** 전환 액션 유형에 대해서만 전환 조정을 지원합니다. 전환 액션이 이러한 유형 중 하나가 아닌 전환에 대한 조정을 가져오려고 하면 [**`INVALID_CONVERSION_ACTION_TYPE`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#invalid_conversion_action_type) 오류가 발생합니다.
- 날짜와 시간을 지정하는 필드에는 [선택한 시간대](https://developers.google.com/google-ads/api/data/codes-formats?hl=ko#timezone_ids)가 필요하며, 이 시간대는 계정의 시간대와 다를 수 있습니다. 이러한 필드의 형식은 **`yyyy-mm-dd HH:mm:ss+|-HH:mm`**입니다 (예: **`2022-01-01 19:32:45-05:00`**, 일광 절약 시간 무시).
- 전환 액션을 만든 후 4~6시간 후에 전환을 조정하여 [**`TOO_RECENT_CONVERSION_ACTION`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#too_recent_conversion_action) 오류를 방지합니다.
- 전환을 가져오지 않았거나 가져왔지만 무효 또는 스팸으로 간주되어 삭제된 경우 조정이 [**`CONVERSION_NOT_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#conversion_not_found) 오류와 함께 실패합니다.
- 다음과 같은 조건에서 **`ConversionAdjustment`**에 **`order_id`**를 지정해야 합니다.
    - 전환 액션의 **`type`**는 **`WEBPAGE`**와 같습니다.
    - 조정 중인 원래 전환에 **`order_id`**가 할당되었습니다.
    
    대신 **`gclid_date_time_pair`**를 지정하면 작업이 각각 **`ConversionAdjustmentUploadError.MISSING_ORDER_ID_FOR_WEBPAGE`** 또는 **`ConversionAdjustmentUploadError.CONVERSION_NOT_FOUND`** 오류와 함께 실패합니다.
    
- **`ConversionAdjustment`**를 만들 때 [**`UploadConversionAdjustmentsRequest`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UploadConversionAdjustmentsRequest?hl=ko)의 **`partial_failure`** 속성은 항상 **`true`**로 설정해야 합니다. 유효한 작업과 실패한 작업을 동시에 처리할 때는 [부분 실패 가이드라인](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko)을 따르세요.
- 조정이 적용된 전환에 할당된 [**`ConversionAction`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)는 변경할 수 없습니다. 대신 [**`RETRACTION`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentTypeEnum.ConversionAdjustmentType?hl=ko#retraction)를 사용하여 이전 변환을 삭제하고 업데이트된 **`ConversionAction`**를 사용하여 새 변환을 가져옵니다. 타임스탬프는 수정할 필요가 없습니다. 자세한 내용은 [전환 조정에 대한 정보](https://support.google.com/google-ads/answer/7686447?hl=ko)를 참고하세요.
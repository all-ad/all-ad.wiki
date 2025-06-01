# 온라인 클릭 전환 관리

Google Ads API를 사용하여 Google Ads에서 온라인 클릭 전환을 관리할 수 있습니다. 온라인 클릭 전환을 사용하면 웹사이트를 통해 온라인에서 판매로 이어진 광고를 추적할 수 있습니다.

온라인 전환은 [Google 태그](https://support.google.com/google-ads/answer/11994839?hl=ko)를 사용하여 추적되지만 Google Ads API를 사용하여 조정하거나 개선할 수 있습니다.

이미 Google 태그를 설정했고 온라인 전환을 조정하려면 [전환 조정](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko) 페이지를 참고하세요. Google 태그를 설정했고 사용자 제공 데이터(다른 명칭: [웹용 향상된 전환](https://support.google.com/google-ads/answer/15713840?hl=ko))를 사용하여 온라인 전환을 개선하려면 계속 읽어보세요.

# 웹용 향상된 전환

다음 섹션에서는 **웹용 향상된 전환**이라고도 하는 온라인 클릭 전환을 개선하는 방법을 설명합니다.

웹용 향상된 전환을 사용하려면 사용자가 전환할 때 GCLID와 같은 클릭 식별자와 주문 ID를 Google Ads로 자동 전송하는 태그를 설정해야 합니다. [Google 태그 관리자](https://support.google.com/google-ads/answer/13262500?hl=ko), [Google 태그](https://support.google.com/google-ads/answer/13258081?hl=ko) 또는 Google Ads API를 통해 향상된 전환을 설정할 수 있습니다. Google Ads API를 사용하면 전환 이벤트와 동시에 전송하는 대신 전환 이벤트 후 24시간 이내에 퍼스트 파티 전환 데이터를 전송할 수 있습니다. 이를 통해 고객 데이터베이스나 CRM 시스템과 같은 다양한 소스에서 퍼스트 파티 데이터를 찾을 수 있습니다.

### 웹용 향상된 전환의 작동 방식

Google Ads API의 웹용 향상된 전환은 다음 흐름의 3단계를 보완합니다.

사용자가 전환할 때 해싱된 사용자 정보를 전송하는 대신 태그는 GCLID와 주문 ID만 전송하고 나중에 해싱된 데이터와 함께 주문 ID를 가져와 해싱된 사용자 정보를 전송합니다. 웹용 향상된 전환에 대해 자세히 알아보려면 [고객센터](https://support.google.com/google-ads/answer/9888656?hl=ko)를 참고하세요.

![](https://developers.google.com/static/google-ads/api/images/enhanced-conversions-web.png?hl=ko)

### 기본 요건

웹용 향상된 전환을 사용하려면 먼저 [고객 데이터 약관](https://support.google.com/adspolicy/answer/7475709?hl=ko)에 동의해야 합니다. Google Ads 전환 고객에게 다음 쿼리를 실행하여 고객 데이터 약관에 동의했는지 확인할 수 있습니다.

```
SELECT
  customer.id,
  customer.conversion_tracking_setting.accepted_customer_data_termsFROM customer

```

**`accepted_customer_data_terms`**가 **`false`**이면 [고객센터](https://support.google.com/google-ads/answer/13261987?hl=ko#setup_enhanced_conversions)의 안내에 따라 이 기본 요건을 완료하세요.

### 태그 지정 구성

[고객센터](https://support.google.com/google-ads/answer/12215519?hl=ko)의 안내에 따라 웹사이트의 태그를 구성할 수 있습니다. 전환 일치를 돕기 위해 전환 추적 태그에 [거래 ID (주문 ID)를 추가](https://support.google.com/google-ads/answer/6386790?hl=ko)하는 것도 좋습니다.

**API 구현**

다음은 Google Ads API에서 웹용 향상된 전환을 가져오는 전반적인 흐름입니다.

1. 이메일 주소, 전화번호, 우편 주소와 같은 [사용자 제공 데이터를 정규화하고 해싱](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#prepare-data)합니다.
2. 정규화되고 해싱된 사용자 제공 데이터로 [**`ConversionAdjustment`** 객체를 채웁니다](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#populate-conversions-adjustments).
3. [**`ConversionAdjustment`**](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#upload) 객체를 [**`ConversionAdjustmentUploadService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadService?hl=ko)로 가져옵니다.
4. [가져온 항목 검토하기](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web?hl=ko#review)

### 사용자 제공 데이터 정규화 및 해싱

개인 정보 보호를 위해 다음 데이터는 가져오기 전에 SHA-256을 사용하여 해싱해야 합니다.

- 이메일 주소
- 전화번호
- 이름
- 성
- 상세 주소

다음 데이터는 *해싱하지 마세요*.

- 국가
- 주
- 도시
- 우편번호

해싱 결과를 표준화하려면 이러한 값을 해싱하기 전에 다음을 실행해야 합니다.

- 선행 및 후행 공백을 삭제합니다.
- 텍스트를 소문자로 변환합니다.
- 전화번호는 [E164 표준](https://en.wikipedia.org/wiki/E.164)에 따른 형식으로 작성합니다.
- **`gmail.com`** 및 **`googlemail.com`** 이메일 주소의 도메인 이름 앞에 있는 모든 마침표 (**`.`**)를 삭제합니다.

[**자바](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#perl)**

```
def normalize_and_hash_email_address(email_address):
    """Returns the result of normalizing and hashing an email address.

    For this use case, Google Ads requires removal of any '.' characters
    preceding "gmail.com" or "googlemail.com"

    Args:
        email_address: An email address to normalize.

    Returns:
        A normalized (lowercase, removed whitespace) and SHA-265 hashed string.
    """
    normalized_email = email_address.strip().lower()
    email_parts = normalized_email.split("@")

    # Check that there are at least two segments
    if len(email_parts) > 1:
        # Checks whether the domain of the email address is either "gmail.com"
        # or "googlemail.com". If this regex does not match then this statement
        # will evaluate to None.
        if re.match(r"^(gmail|googlemail)\.com$", email_parts[1]):
            # Removes any '.' characters from the portion of the email address
            # before the domain if the domain is gmail.com or googlemail.com.
            email_parts[0] = email_parts[0].replace(".", "")
            normalized_email = "@".join(email_parts)

    return normalize_and_hash(normalized_email)

def normalize_and_hash(s):
    """Normalizes and hashes a string with SHA-256.

    Private customer data must be hashed during upload, as described at:
    https://support.google.com/google-ads/answer/9888656

    Args:
        s: The string to perform this operation on.

    Returns:
        A normalized (lowercase, removed whitespace) and SHA-256 hashed string.
    """
    return hashlib.sha256(s.strip().lower().encode()).hexdigest()upload_enhanced_conversions_for_web.py

```

### ConversionAdjustment 객체 채우기

다음 섹션에서는 주문 ID와 이메일 주소, 전화번호, 실제 주소의 식별자가 포함된 향상 조정을 구성하는 방법을 보여줍니다. 이때 필요한 경우 표준화 및 해싱이 적용됩니다. 권장사항은 가능한 경우 조정에 **`gclid`**를 포함하는 것입니다.

이 단계는 [전환 조정 가져오기](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko) 가이드와 거의 동일하지만 몇 가지 예외가 있습니다.

**참고:** [**`restatement_value`**](https://developers.google.com/google-ads/api/reference/rpc/v19/RestatementValue?hl=ko)는 무시됩니다. 전환 값을 다시 지정하려면 **`adjustment_type`**를 **`RESTATEMENT`**로 설정하여 별도의 작업을 전송합니다. 자세한 내용은 [조정 가이드](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko)를 참고하세요.

- 정규화되고 해싱된 사용자 데이터로 [**`user_identifiers`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustment?hl=ko#user_identifiers%5B%5D)를 채웁니다. 사용 가능한 사용자 식별자가 여러 개인 경우 최대 5개의 식별자마다 별도의 **`UserIdentifier`**를 만듭니다.

[**자바](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#perl)**

```
# Extracts user email, phone, and address info from the raw data, normalizes
# and hashes it, then wraps it in UserIdentifier objects. Creates a separate
# UserIdentifier object for each. The data in this example is hardcoded, but
# in your application you might read the raw data from an input file.

# IMPORTANT: Since the identifier attribute of UserIdentifier
# (https://developers.google.com/google-ads/api/reference/rpc/latest/UserIdentifier)
# is a oneof
# (https://protobuf.dev/programming-guides/proto3/#oneof-features), you must
# set only ONE of hashed_email, hashed_phone_number, mobile_id,
# third_party_user_id, or address_info. Setting more than one of these
# attributes on the same UserIdentifier will clear all the other members of
# the oneof. For example, the following code is INCORRECT and will result in
# a UserIdentifier with ONLY a hashed_phone_number:
#
# incorrectly_populated_user_identifier = client.get_type("UserIdentifier")
# incorrectly_populated_user_identifier.hashed_email = "...""
# incorrectly_populated_user_identifier.hashed_phone_number = "...""

raw_record = {
    # Email address that includes a period (.) before the Gmail domain.
    "email": "alex.2@example.com",
    # Address that includes all four required elements: first name, last
    # name, country code, and postal code.
    "first_name": "Alex",
    "last_name": "Quinn",
    "country_code": "US",
    "postal_code": "94045",
    # Phone number to be converted to E.164 format, with a leading '+' as
    # required.
    "phone": "+1 800 5550102",
    # This example lets you input conversion details as arguments, but in
    # reality you might store this data alongside other user data, so we
    # include it in this sample user record.
    "order_id": order_id,
    "conversion_action_id": conversion_action_id,
    "conversion_date_time": conversion_date_time,
    "currency_code": "USD",
    "user_agent": user_agent,
}

# Constructs the enhancement adjustment.
conversion_adjustment = client.get_type("ConversionAdjustment")
conversion_adjustment.adjustment_type = (
    client.enums.ConversionAdjustmentTypeEnum.ENHANCEMENT
)

# Creates a user identifier using the hashed email address, using the
# normalize and hash method specifically for email addresses.
email_identifier = client.get_type("UserIdentifier")
# Optional: Specifies the user identifier source.
email_identifier.user_identifier_source = (
    client.enums.UserIdentifierSourceEnum.FIRST_PARTY
)
# Uses the normalize and hash method specifically for email addresses.
email_identifier.hashed_email = normalize_and_hash_email_address(
    raw_record["email"]
)
# Adds the email identifier to the conversion adjustment.
conversion_adjustment.user_identifiers.append(email_identifier)

# Checks if the record has a phone number, and if so, adds a UserIdentifier
# for it.
if raw_record.get("phone") is not None:
    phone_identifier = client.get_type("UserIdentifier")
    phone_identifier.hashed_phone_number = normalize_and_hash(
        raw_record["phone"]
    )
    # Adds the phone identifier to the conversion adjustment.
    conversion_adjustment.user_identifiers.append(phone_identifier)

# Checks if the record has all the required mailing address elements, and if
# so, adds a UserIdentifier for the mailing address.
if raw_record.get("first_name") is not None:
    # Checks if the record contains all the other required elements of a
    # mailing address.
    required_keys = ["last_name", "country_code", "postal_code"]
    # Builds a new list of the required keys that are missing from
    # raw_record.
    missing_keys = [
        key for key in required_keys if key not in raw_record.keys()
    ]
    if len(missing_keys) > 0:
        print(
            "Skipping addition of mailing address information because the"
            f"following required keys are missing: {missing_keys}"
        )
    else:
        # Creates a user identifier using sample values for the user address,
        # hashing where required.
        address_identifier = client.get_type("UserIdentifier")
        address_info = address_identifier.address_info
        address_info.hashed_first_name = normalize_and_hash(
            raw_record["first_name"]
        )
        address_info.hashed_last_name = normalize_and_hash(
            raw_record["last_name"]
        )
        address_info.country_code = raw_record["country_code"]
        address_info.postal_code = raw_record["postal_code"]
        # Adds the address identifier to the conversion adjustment.
        conversion_adjustment.user_identifiers.append(address_identifier)upload_enhanced_conversions_for_web.py

```

- [**`order_id`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustment?hl=ko#order_id)를 조정할 전환의 주문 ID로 설정해야 합니다. 이 ID는 [태그](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web-setup?hl=ko#tagging)에서 전송한 주문 ID와 일치해야 합니다.
- [**`adjustment_type`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustment?hl=ko#adjustment_type)를 **`ENHANCEMENT`**로 설정합니다.
- [**`conversion_action`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustment?hl=ko#conversion_action)을 **`WEBPAGE`**의 **`type`**가 있는 **`ConversionAction`**의 리소스 이름으로 설정합니다.
- (선택사항) 가능하면 가장 정확한 측정을 위해 [**`gclid_date_time_pair`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustment?hl=ko#gclid_date_time_pair)을 채웁니다. 지정된 **`order_id`**로 전환이 발생한 날짜와 시간으로 **`conversion_date_time`**를 설정합니다. 시간대 오프셋을 포함하고 **`yyyy-mm-dd HH:mm:ss+|-HH:mm`** 형식을 사용합니다 (예: **`2022-01-01 19:32:45-05:00`**, 일광 절약 시간 무시).
- (선택사항) 전환 및 개선사항이 모두 동일 기기 기여 분석으로 간주되거나 모두 교차 기기 기여 분석으로 간주되도록 원래 전환을 전송한 요청의 사용자 에이전트에 [**`user_agent`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustment?hl=ko#user_agent)를 설정합니다.

[**자바](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#perl)**

```
conversion_action_service = client.get_service("ConversionActionService")
# Sets the conversion action.
conversion_adjustment.conversion_action = (
    conversion_action_service.conversion_action_path(
        customer_id, raw_record["conversion_action_id"]
    )
)

# Sets the order ID. Enhancements MUST use order ID instead of GCLID
# date/time pair.
conversion_adjustment.order_id = order_id

# Sets the conversion date and time if provided. Providing this value is
# optional but recommended.
if raw_record.get("conversion_date_time"):
    conversion_adjustment.gclid_date_time_pair.conversion_date_time = (
        raw_record["conversion_date_time"]
    )

# Sets optional fields where a value was provided
if raw_record.get("user_agent"):
    # Sets the user agent. This should match the user agent of the request
    # that sent the original conversion so the conversion and its
    # enhancement are either both attributed as same-device or both
    # attributed as cross-device.
    conversion_adjustment.user_agent = user_agentupload_enhanced_conversions_for_web.py

```

### 전환 가져오기 개선사항

**중요:** 향상된 전환은 원래 전환 후 24시간 이내에 가져와야 합니다. 시스템 시계 간의 차이로 인한 안전 마진을 확보하기 위해 24시간이 끝나기 최소 몇 분 전에 가져오는 것이 좋습니다.

[**자바](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/conversions/upload-online?hl=ko#perl)**

```
# Creates the conversion adjustment upload service client.
conversion_adjustment_upload_service = client.get_service(
    "ConversionAdjustmentUploadService"
)
# Uploads the enhancement adjustment. Partial failure should always be set
# to true.
# NOTE: This request only uploads a single conversion, but if you have
# multiple conversions to upload, it's still best to upload them in a single
# request. See the following for per-request limits for reference:
# https://developers.google.com/google-ads/api/docs/best-practices/quotas#conversion_upload_service
response = conversion_adjustment_upload_service.upload_conversion_adjustments(
    customer_id=customer_id,
    conversion_adjustments=[conversion_adjustment],
    # Enables partial failure (must be true).
    partial_failure=True,
)upload_enhanced_conversions_for_web.py

```

### 가져온 항목 검토하기

Enhanced Conversions API [진단 보고서](https://support.google.com/google-ads/answer/10036798?hl=ko)를 사용하여 웹용 향상된 전환이 효과적으로 작동하는지 확인하고 설정 문제를 진단하세요.

[오프라인 데이터 진단](https://developers.google.com/google-ads/api/docs/conversions/upload-summaries?hl=ko)을 사용하여 최근 가져온 항목의 전반적인 상태를 검토합니다.

**참고:** API에서 가져오기 응답이 성공했다고 해서 반드시 전환 기여도가 부여되었다는 의미는 아닙니다. 가져오기가 완료된 후의 데이터 불일치에 관한 자세한 내용은 [이 고객센터 도움말](https://support.google.com/google-ads/answer/13321563?hl=ko#Datadiscrepanciesaftersuccessfulupload)을 참고하세요.

캠페인의 전환 측정항목을 보고할 때는 [사용자 인터페이스 측정항목 매핑](https://developers.google.com/google-ads/api/docs/conversions/ui-mapping?hl=ko)을 참고하여 Google Ads UI 측정항목을 Google Ads API 보고 필드와 연결하세요. [**`conversion_action`**](https://developers.google.com/google-ads/api/fields/v19/conversion_action?hl=ko) 리소스를 쿼리하여 특정 전환 액션의 총 전환수 및 총 전환 가치를 확인할 수도 있습니다.

### 권장사항

웹용 향상된 전환을 구현할 때는 다음 권장사항을 따르세요.

### **고객 식별자 확인**

전환을 가져올 때 고객 ID는 전환 액션이 포함되어 있고 전환 추적을 실행하는 계정으로 설정해야 합니다. 이 설정을 확인하려면 게재 중인 Google Ads [**`Customer`**](https://developers.google.com/google-ads/api/fields/v19/customer?hl=ko) 리소스에서 [**`ConversionTrackingSetting`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionTrackingSetting?hl=ko)를 쿼리합니다. [**`GoogleAdsService.SearchStream`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko#searchstream)를 사용하여 다음 쿼리를 실행하여 **`customer.conversion_tracking_setting.google_ads_conversion_customer`**의 값을 찾습니다.

```
SELECT
  customer.conversion_tracking_setting.google_ads_conversion_customer,
  customer.conversion_tracking_setting.conversion_tracking_status,
  customer.conversion_tracking_setting.conversion_tracking_id,
  customer.conversion_tracking_setting.cross_account_conversion_tracking_id
FROM customer

```

전환을 가져오기 위한 요청에서 **`customer_id`**를 **`google_ads_conversion_customer`** 값으로 설정합니다.

### **식별자가 여러 개인 경우 모두 포함**

전환의 gclid가 있는 경우 성능을 개선하기 위해 **`user_identifiers`**와 함께 전송하는 것이 좋습니다. 또한 전환에 **`UserIdentifier`**가 2개 이상 있는 경우 모두 포함하면 일치 가능성이 높아집니다. 동일한 **`ConversionAdjustment`**에 모든 식별자를 포함합니다.

### **통합을 설정할 때 부분 실패 오류 검토**

웹 통합을 위해 향상된 전환을 처음 설정할 때 응답의 [**`partial_failure_error`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UploadConversionAdjustmentsRequest?hl=ko#partial_failure) 필드에서 부분 오류가 있는지 검토하고 해결합니다. 설정에 문제가 있는 경우 이 필드를 검사하여 문제를 조사하고 해결할 수 있습니다. 부분 실패 오류 처리와 관련된 자세한 내용과 예시는 전용 [부분 실패 가이드](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko)를 참고하세요.

부분 실패 오류에서 발생한 문제를 해결하고 통합이 완료되면 [오프라인 데이터 진단](https://developers.google.com/google-ads/api/docs/conversions/upload-summaries?hl=ko)을 사용하여 전환 상태를 정기적으로 검토합니다.

### **단일 요청으로 여러 조정 일괄 처리**

가져올 조정이 여러 개인 경우 조정마다 가져오기 요청을 전송하는 대신 작업을 하나의 [**`UploadConversionAdjustmentsRequest`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UploadConversionAdjustmentsRequest?hl=ko)로 일괄 처리합니다.

요청당 조정 수 한도는 [할당량 가이드](https://developers.google.com/google-ads/api/docs/best-practices/quotas?hl=ko#conversion_adjustment_upload_service)를 참고하세요. [오프라인 데이터 진단](https://developers.google.com/google-ads/api/docs/conversions/upload-summaries?hl=ko)이 동일한 논리적 작업 아래에 요청 집합을 그룹화하도록 하려면 모든 요청의 [**`job_id`**](https://developers.google.com/google-ads/api/reference/rpc/v19/UploadConversionAdjustmentsRequest?hl=ko#job_id)를 동일한 값으로 설정합니다.

### 문제 해결

Enhanced Conversions API [**진단 보고서**](https://support.google.com/google-ads/answer/10036798?hl=ko)를 사용하여 웹용 향상된 전환이 효과적으로 작동하는지 확인하고 설정 문제를 진단하세요.

### **일반적인 오류 디버그**

| **오류** |  |
| --- | --- |
| [**`CONVERSION_NOT_FOUND`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#conversion_not_found) | 제공된 전환 액션 및 전환 식별자 쌍 또는 **`order_id`**의 전환을 찾을 수 없습니다. 요청의 **`customer_id`**에 지정된 [Google Ads 전환 고객](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web-setup?hl=ko#conversion_tracking_setup)의 Google Ads 전환인지 확인합니다.또한 [**`gclid`**](https://support.google.com/google-ads/answer/9744275?hl=ko) 대신 **`gbraid`** 또는 **`wbraid`**가 채워진 클릭으로 인한 전환이 아닌지 확인합니다. Google Ads에서는 이러한 전환에 웹용 향상된 전환을 지원하지 않습니다. |
| [**`CUSTOMER_NOT_ACCEPTED_CUSTOMER_DATA_TERMS`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#customer_not_accepted_customer_data_terms) | 요청의 **`customer_id`**에 대해 고객 데이터 약관에 동의하지 않았습니다. [기본 요건](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web-setup?hl=ko#accept_terms) 가이드에서 이에 관한 안내를 확인하세요. |
| [**`CONVERSION_ALREADY_ENHANCED`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#conversion_already_enhanced) | 이 전환은 이미 지정된 **`order_id`** 및 **`conversion_action`**로 조정되었습니다. 각 전환에 고유한 **`order_id`**를 제공해야 합니다. |
| [**`CONVERSION_ACTION_NOT_ELIGIBLE_FOR_ENHANCEMENT`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAdjustmentUploadErrorEnum.ConversionAdjustmentUploadError?hl=ko#conversion_action_not_eligible_for_enhancement) | 제공된 **`conversion_action`**가 웹용 향상된 전환에 사용할 수 없습니다. Google Ads UI에서 요청에 참조된 전환 액션의 **향상된 전환 사용 설정** 체크박스를 선택해야 합니다. [고객센터](https://support.google.com/google-ads/answer/13261987?hl=ko#setup_enhanced_conversions)에서 자세한 안내를 확인하세요. |
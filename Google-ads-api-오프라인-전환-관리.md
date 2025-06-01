Google Ads API를 사용하여 오프라인 전환을 Google Ads로 가져와 전화 또는 영업사원을 통해 오프라인에서 판매로 이어진 광고를 추적할 수 있습니다.

전환 데이터 가져오기의 이점을 최대한 활용하려면 GCLID 및 사용자 제공 데이터를 활용하여 내구성과 실적을 극대화하는 리드 확보용 향상된 전환을 구현하는 것이 좋습니다.

**참고:** 사용자 제공 데이터를 수집하고 가져올 수 없는 경우 [[기존 오프라인 전환 가져오기 가이드](https://developers.google.com/google-ads/api/docs/conversions/legacy_oci_guide?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/legacy_oci_guide?hl=ko)에 따라 기존 오프라인 전환 가져오기를 구현할 수 있습니다.

# 향상된 전환

향상된 전환을 사용하면 이메일 주소, 이름, 집 주소, 전화번호와 같은 퍼스트 파티 전환 데이터로 전환을 보완하여 전환 측정의 정확성을 개선할 수 있습니다.

향상된 전환에는 두 가지 유형이 있습니다. 자세한 내용은 [[향상된 전환 정보](https://support.google.com/google-ads/answer/9888656?hl=ko)](https://support.google.com/google-ads/answer/9888656?hl=ko) 고객센터 도움말을 참고하세요.

다음 섹션에서는 **리드 확보용 향상된 전환**이라고도 하는 *오프라인* 전환을 개선하는 방법을 설명합니다.

### 리드 확보용 향상된 전환이란 무엇인가요?

리드 확보용 향상된 전환은 오프라인 전환 가져오기의 업그레이드 버전으로, 이메일 주소와 같은 사용자 제공 데이터를 사용하여 가져온 오프라인 전환 데이터를 보완하여 정확성과 입찰 실적을 개선합니다. 오프라인 전환을 가져올 때 제공된 해싱된 고객 데이터는 웹사이트에서 수집된 동일한 데이터(예: 리드 양식) 및 광고에 참여한 로그인한 고객과 매칭하여 Google Ads 캠페인의 기여도를 분석하는 데 다시 사용됩니다. 리드 확보용 향상된 전환의 작동 방식에 관한 자세한 내용은 [[리드 확보용 향상된 전환에 대한 정보](https://support.google.com/google-ads/answer/15713840?hl=ko)](https://support.google.com/google-ads/answer/15713840?hl=ko) 도움말을 참고하세요.

[[Google 태그](https://support.google.com/google-ads/answer/11021502?hl=ko)](https://support.google.com/google-ads/answer/11021502?hl=ko)를 사용하여 웹페이지에서 양식 제출 이벤트를 추적하는지에 따라 리드 확보용 향상된 전환을 구현하는 방법에는 두 가지가 있습니다. 최상의 성능과 내구성을 위해 리드 확보를 위한 향상된 전환에 Google 태그를 사용하는 것이 좋습니다.

- 처음부터 시작하는 경우 [[요구사항](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#prerequisites)](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#prerequisites) 섹션부터 시작하세요.
- 이미 오프라인 전환 가져오기를 설정했고 리드 확보용 향상된 전환으로 업그레이드하려면 [[태그 지정 구성](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#tagging)](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#tagging) 섹션부터 시작하는 것이 좋습니다.
- 이미 Google 태그를 설정했거나 Google 태그를 사용하지 않을 계획이며 Google Ads API 통합 작업을 시작하는 경우 [[API 구현](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#ecl-implementation)](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#ecl-implementation) 섹션으로 이동하세요.
- 사용자 제공 데이터를 가져올 수 없거나 전환에 외부 기여 분석을 사용해야 하는 경우 [[기존 오프라인 전환 가져오기 가이드](https://developers.google.com/google-ads/api/docs/conversions/legacy_oci_guide?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/legacy_oci_guide?hl=ko)를 참고하세요.

### 기본 요건

먼저 [[시작하기 섹션](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/getting-started?hl=ko)의 단계를 완료했는지 확인하세요.

리드 확보용 향상된 전환을 사용하려면 리드 확보용 향상된 전환을 선택하고 고객 데이터 약관에 동의해야 합니다. Google Ads 전환 고객에게 다음 쿼리를 실행하여 이러한 기본 요건이 이미 충족되었는지 확인할 수 있습니다.

```
SELECT
  customer.id,
  customer.conversion_tracking_setting.accepted_customer_data_terms,
  customer.conversion_tracking_setting.enhanced_conversions_for_leads_enabledFROM customer

```

**`accepted_customer_data_terms`** 또는 **`enhanced_conversions_for_leads_enabled`**가 **`false`**인 경우 [[고객센터](https://support.google.com/google-ads/answer/11021502?hl=ko#create)](https://support.google.com/google-ads/answer/11021502?hl=ko#create)의 안내에 따라 기본 요건을 완료하세요.

### 태그 지정 구성

[[고객센터](https://support.google.com/google-ads/answer/11021502?hl=ko#configure)](https://support.google.com/google-ads/answer/11021502?hl=ko#configure)의 안내에 따라 리드 확보용 향상된 전환을 사용 설정하도록 Google 태그를 구성합니다. Google 태그 관리자로 리드 확보용 향상된 전환을 설정하려면 다음 [[안내](https://support.google.com/google-ads/answer/11347292?hl=ko)](https://support.google.com/google-ads/answer/11347292?hl=ko)를 따르세요.

**API 구현**

다음은 Google Ads API를 사용하여 리드 확보용 향상된 전환을 가져오는 전반적인 흐름입니다.

1. 이메일 주소, 전화번호, 우편 주소와 같은 [[사용자 제공 데이터를 정규화하고 해싱](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#prepare-data)](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#prepare-data)합니다.
2. 정규화되고 해싱된 사용자 제공 데이터로 [**`ClickConversion`** 객체를 채웁니다](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#populate-click-conversions).
3. [**`[ConversionUploadService](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionUploadService?hl=ko)를 사용하여 Google Ads API에 [**`ClickConversion`** 객체를 가져옵니다](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko#upload).
4. [[가져온 항목 검토하기](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#review)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#review)

**사용자 제공 데이터 정규화 및 해싱**

개인 정보 보호를 위해 다음 데이터는 가져오기 전에 SHA-256을 사용하여 해싱해야 합니다.

- 이메일 주소
- 전화번호
- 이름
- 성
- 상세 주소

해싱 결과를 표준화하려면 이러한 값을 해싱하기 전에 다음을 실행해야 합니다.

- 선행 및 후행 공백을 삭제합니다.
- 텍스트를 소문자로 변환합니다.
- 전화번호는 [[E164 표준](https://en.wikipedia.org/wiki/E.164)](https://en.wikipedia.org/wiki/E.164)에 따른 형식으로 작성합니다.
- **`gmail.com`** 및 **`googlemail.com`** 이메일 주소의 도메인 이름 앞에 있는 모든 마침표 (**`.`**)를 삭제합니다.

다음 데이터는 *해싱하지 마세요*.

- 국가
- 주
- 도시
- 우편번호
### **코드 예**

이 예에서는 사용자 제공 데이터를 정규화하고 해싱하는 방법을 보여줍니다.

[[**자바](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#%EC%9E%90%EB%B0%94)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#%EC%9E%90%EB%B0%94)[[C#](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#c)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#c)[[PHP](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#php)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#php)[[Python](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#python)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#python)[[Ruby](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#ruby)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#ruby)[[Perl](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#perl)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#perl)**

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
    https://support.google.com/google-ads/answer/7474263

    Args:
        s: The string to perform this operation on.

    Returns:
        A normalized (lowercase, removed whitespace) and SHA-256 hashed string.
    """
    return hashlib.sha256(s.strip().lower().encode()).hexdigest()upload_enhanced_conversions_for_leads.py

```
### ClickConversion 객체 채우기

**`UploadClickConversionRequest`**의 [**`[ClickConversion](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko) 객체 모음은 가져오려는 전환 집합을 나타냅니다. **`ClickConversion`** 객체를 만들 때는 다음 세부정보에 유의하세요.

**`gclid`**[[GCLID](https://support.google.com/google-ads/answer/9744275?hl=ko)](https://support.google.com/google-ads/answer/9744275?hl=ko)는 사용자가 광고를 클릭하고 웹사이트로 이동할 때 URL 매개변수에서 캡처되는 클릭 식별자입니다.**중요:** [[리드 확보용 향상된 전환을 추적하도록 Google 태그를 설정](https://support.google.com/google-ads/answer/11021502?hl=ko)](https://support.google.com/google-ads/answer/11021502?hl=ko)한 경우에도 가져오기 요청에 GCLID를 포함하는 것이 좋습니다.**`[user_identifiers](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko#user_identifiers%5B%5D)`**리드 확보용 향상된 전환을 사용하는 경우 [**`user_identifiers`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko#user_identifiers%5B%5D) 필드를 정규화되고 해싱된 사용자 제공 데이터로 채워야 *합니다*. 사용 가능한 사용자 식별자가 여러 개인 경우 각 식별자(최대 5개)에 대해 별도의 **`UserIdentifier`**를 만듭니다.**중요:** 특정 전환에 대한 GCLID가 없더라도 해당 전환에 관한 *모든* 관련 데이터를 전송할 수 있으며 전송해야 합니다. 사용자 제공 데이터만 포함된 전환도 유용하며 캠페인 최적화에 긍정적인 영향을 줄 수 있습니다.**`conversion_date_time`**전환 날짜 및 시간입니다.
값에는 시간대가 지정되어야 하며 형식은 **`yyyy-mm-dd HH:mm:ss+|-HH:mm`**여야 합니다(예: **`2022-01-01 19:32:45-05:00`**(일광 절약 시간 무시)).
시간대는 유효한 값이면 무엇이든 될 수 있습니다. 계정의 시간대와 일치할 필요는 *없습니다*. 하지만 가져온 전환 데이터를 Google Ads UI의 전환 데이터와 비교하려는 경우 전환 수가 일치하도록 Google Ads 계정과 동일한 시간대를 사용하는 것이 좋습니다. 자세한 내용과 예시는 [[고객센터](https://support.google.com/google-ads/answer/7014069?hl=ko#prepare_data)](https://support.google.com/google-ads/answer/7014069?hl=ko#prepare_data)를 참고하고 유효한 시간대 ID 목록은 [[코드 및 형식](https://developers.google.com/google-ads/api/data/codes-formats?hl=ko#timezone_ids)](https://developers.google.com/google-ads/api/data/codes-formats?hl=ko#timezone_ids)을 확인하세요.**참고:** [[호텔 광고 수수료 (전환당지불)](https://support.google.com/google-ads/answer/9243945?hl=ko)](https://support.google.com/google-ads/answer/9243945?hl=ko)의 전환을 가져오는 경우 같은 달에 발생한 클릭에 대해서만 전환을 가져올 수 있습니다. 클릭이 발생한 다음 달 1일 오전 4시 (태평양 표준시) 이후에 가져온 전환은 무시됩니다.**`conversion_action`**오프라인 전환의 [**`[ConversionAction](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko) 리소스 이름입니다.
전환 액션의 **`type`**는 **`UPLOAD_CLICKS`**여야 하며 클릭과 연결된 Google Ads 계정의 Google Ads 전환 고객에 있어야 합니다.**`conversion_value`**전환의 가치입니다.**`currency_codeconversion_value`**의 [[통화 코드](https://developers.google.com/google-ads/api/data/codes-formats?hl=ko#currency_codes)](https://developers.google.com/google-ads/api/data/codes-formats?hl=ko#currency_codes)입니다.**`[consent](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko#consent)ClickConversion`** 객체의 [**`consent`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko#consent) 필드를 채우는 것이 **매우** 좋습니다. 설정하지 않으면 전환 기여도를 부여할 수 없습니다.**`order_id`**전환의 거래 ID라고도 합니다. 이 입력란은 선택사항이지만 [[조정](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments?hl=ko) 시 가져온 전환을 더 쉽게 참조할 수 있으므로 적극 권장됩니다. 가져오는 동안 설정하는 경우 조정 시 이를 사용해야 합니다. 거래 ID를 사용하여 중복 전환을 최소화하는 방법을 자세히 알아보려면 이 [[고객센터 도움말](https://support.google.com/google-ads/answer/6386790?hl=ko)](https://support.google.com/google-ads/answer/6386790?hl=ko)을 참고하세요.**`custom_variables`**[[맞춤 전환 변수](https://developers.google.com/google-ads/api/docs/conversions/conversion-custom-variables?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/conversion-custom-variables?hl=ko)의 값입니다.
Google Ads에서는 **`wbraid`** 또는 **`gbraid`**와 함께 맞춤 전환 변수를 지원하지 않습니다.**`conversion_environment`**이 전환이 기록된 환경을 나타냅니다. 예를 들면 **`APP`** 또는 **`WEB`**입니다.**`session_attributes_encoded` 및 `session_attributes_key_value_pairs`**세션 속성은 전환 기여 분석에 사용되는 집계된 식별자를 나타냅니다. 이는 클릭 식별자(예: GCLID 및 GBRAID) 및 리드 확보용 향상된 전환의 핵심인 사용자 제공 데이터와 함께 작동합니다. 세션 속성을 가져오는 방법에는 두 가지가 있습니다. 브라우저에서 JavaScript 코드로 생성된 인코딩된 토큰을 제공하거나 각 식별자에 개별 키-값 쌍을 제공하는 것입니다.
캠페인 실적을 극대화하려면 가능하면 모든 전환과 함께 클릭 식별자, 사용자 제공 데이터, 세션 속성을 가져오는 것이 좋습니다.
[[**자바](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#%EC%9E%90%EB%B0%94)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#%EC%9E%90%EB%B0%94)[[C#](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#c)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#c)[[PHP](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#php)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#php)[[Python](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#python)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#python)[[Ruby](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#ruby)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#ruby)[[Perl](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#perl)](https://developers.google.com/google-ads/api/docs/conversions/upload-offline?hl=ko#perl)**

`# Set one of the session_attributes_encoded or
# session_attributes_key_value_pairs fields if either are provided.
if session_attributes_encoded:
    click_conversion.session_attributes_encoded = session_attributes_encoded
elif session_attributes_dict:
    for key, value in session_attributes_dict.items():
        pair = client.get_type("SessionAttributeKeyValuePair")
        pair.session_attribute_key = key
        pair.session_attribute_value = value
        click_conversion.session_attributes_key_value_pairs.key_value_pairs.append(
            pair
        )[**[upload_enhanced_conversions_for_leads.py](https://github.com/googleads/google-ads-python/blob/26b54d411cf04b9f142767e1e993b86ebba8d72f/examples/remarketing/upload_enhanced_conversions_for_leads.py#L165-L176)**](https://github.com/googleads/google-ads-python/blob/26b54d411cf04b9f142767e1e993b86ebba8d72f/examples/remarketing/upload_enhanced_conversions_for_leads.py#L165-L176)`
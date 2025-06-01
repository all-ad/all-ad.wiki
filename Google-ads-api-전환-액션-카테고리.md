<html>
<body>
<!--StartFragment--><p>이 가이드에서는 Google Ads API를 사용하여 만들 수 있는 다양한 유형의 전환 액션 목록과 이러한 전환 액션이 Google Ads 웹 인터페이스에 매핑되는 방식에 관한 정보를 제공합니다.</p>
<p><strong>오프라인 전환</strong></p>
<p><a href="https://support.google.com/google-ads/answer/2998031?hl=ko">오프라인 전환</a>을 사용하면 사무실, 비즈니스 위치, 전화 등 오프라인에서 발생하는 전환 이벤트를 추적할 수 있습니다.</p>
<p>다음 표에는 Google Ads 웹 인터페이스의 각 <strong>소스</strong>에 사용할 상응하는 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko"><strong><code>ConversionActionType</code></strong></a> API 매개변수와 각 특정 전환 액션 유형에 관한 문서의 링크가 나와 있습니다.</p>

전환 액션 유형 | Google Ads 소스 | API 설정 가이드
-- | -- | --
UPLOAD_CLICKS | 클릭에서 발생한 전환 및 리드 확보를 위한 향상된 전환 추적 | **오프라인 클릭 전환 관리 가이드리드 확보용 향상된 전환 가이드**
UPLOAD_CALLS | 통화에서 전환 추적 | 통화 전환 가져오기 가이드
STORE_SALES | 오프라인 매장 판매 전환 추적 | 오프라인 매장 판매 전환 가져오기 가이드


<h3>Google 애널리틱스</h3>
<p><a href="https://support.google.com/google-ads/answer/2375435?hl=ko">연결된 Google 애널리틱스 속성</a>의 전환에는 다음 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type"><strong><code>type</code></strong></a> 값 중 하나가 적용됩니다.</p>
<ul>
<li>
<p>GA4 속성 전환:</p>
<ul>
<li><strong><code>GOOGLE_ANALYTICS_4_CUSTOM</code></strong></li>
<li><strong><code>GOOGLE_ANALYTICS_4_PURCHASE</code></strong></li>
</ul>
<p><a href="https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#google_analytics_4_settings"><strong><code>google_analytics_4_settings</code></strong></a> 필드에서 GA4 속성 ID, 속성 이름, 이벤트 이름을 가져올 수도 있습니다.</p>
</li>
</ul>
<p>GA4 속성 전환을 다음과 같이 변경할 수 있습니다.</p>
<ul>
<li><strong><code>status</code></strong> 필드를 **<code>HIDDEN</code>**에서 **<code>ENABLED</code>**로 수정하여 GA4 속성에서 Google Ads 계정으로 전환을 가져옵니다.</li>
<li><strong><code>primary_for_goal</code></strong> 및 <strong><code>category</code></strong> 필드를 수정하여 <a href="https://developers.google.com/google-ads/api/docs/conversions/goals/overview?hl=ko">Google Ads 입찰 및 보고서에 미치는 영향을 나타냅니다</a>.</li>
<li><strong><code>name</code></strong> 또는 **<code>value_settings</code>**를 업데이트합니다.</li>
<li><strong><code>remove</code></strong> 작업을 사용하여 Google Ads 계정에서 전환을 삭제합니다.</li>
</ul>
<p>가져온 GA4 전환의 다른 속성 또는 가져온 유니버설 애널리틱스 전환의 <em>모든</em> 속성을 수정하려고 하면 <strong><code>MUTATE_NOT_ALLOWED</code></strong> 오류가 발생합니다. Google Ads UI를 통해서만 이러한 변경사항을 적용할 수 있습니다.</p>
<h3>Firebase 및 서드 파티 앱 분석</h3>
<p><a href="https://support.google.com/google-ads/answer/7382633?hl=ko">서드 파티 앱 애널리틱스</a> 또는 <a href="https://support.google.com/google-ads/answer/6366292?hl=ko">Firebase</a> 전환을 가져오려면 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionService?hl=ko"><strong><code>ConversionActionService</code></strong></a>의 <strong><code>mutate</code></strong> 메서드를 사용하여 **<code>ConversionAction</code>**의 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#status"><strong><code>status</code></strong></a>를 **<code>HIDDEN</code>**에서 **<code>ENABLED</code>**로 변경합니다. 이러한 전환 액션에는 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#app_id"><strong><code>app_id</code></strong></a> 업데이트가 지원되지 않습니다.</p>
<ul>
<li><strong><code>FIREBASE_ANDROID_FIRST_OPEN</code></strong></li>
<li><strong><code>FIREBASE_ANDROID_IN_APP_PURCHASE</code></strong></li>
<li><strong><code>FIREBASE_ANDROID_CUSTOM</code></strong></li>
<li><strong><code>FIREBASE_IOS_FIRST_OPEN</code></strong></li>
<li><strong><code>FIREBASE_IOS_IN_APP_PURCHASE</code></strong></li>
<li><strong><code>FIREBASE_IOS_CUSTOM</code></strong></li>
<li><strong><code>THIRD_PARTY_APP_ANALYTICS_ANDROID_FIRST_OPEN</code></strong></li>
<li><strong><code>THIRD_PARTY_APP_ANALYTICS_ANDROID_IN_APP_PURCHASE</code></strong></li>
<li><strong><code>THIRD_PARTY_APP_ANALYTICS_ANDROID_CUSTOM</code></strong></li>
<li><strong><code>THIRD_PARTY_APP_ANALYTICS_IOS_FIRST_OPEN</code></strong></li>
<li><strong><code>THIRD_PARTY_APP_ANALYTICS_IOS_IN_APP_PURCHASE</code></strong></li>
<li><strong><code>THIRD_PARTY_APP_ANALYTICS_IOS_CUSTOM</code></strong></li>
</ul>
<h3>오프라인 매장 판매: 보고 기능을 사용하여 전환 액션으로 가져오기</h3>
<p>Google Ads API를 사용하여 <strong><code>STORE_SALES</code></strong> 또는 <strong><code>STORE_SALES_DIRECT_UPLOAD</code></strong> 전환 액션을 만들 수는 없지만 <a href="https://developers.google.com/google-ads/api/docs/conversions/upload-store-sales-transactions?hl=ko">오프라인 매장 판매 거래 가져오기</a>는 지원합니다.</p>
<ul>
<li><strong><code>STORE_SALES</code></strong></li>
<li><strong><code>STORE_SALES_DIRECT_UPLOAD</code></strong></li>
</ul>
<h3>읽기 전용 전환 액션 유형</h3>
<p>다음 전환 액션 유형은 Google Ads API에서 읽기 전용이며 보고 목적으로 제공됩니다.</p>
<ul>
<li><strong><code>ANDROID_APP_PRE_REGISTRATION</code></strong></li>
<li><strong><code>ANDROID_INSTALLS_ALL_OTHER_APPS</code></strong></li>
<li><strong><code>FLOODLIGHT_ACTION</code></strong></li>
<li><strong><code>FLOODLIGHT_TRANSACTION</code></strong></li>
<li><strong><code>GOOGLE_HOSTED</code></strong></li>
<li><strong><code>LEAD_FORM_SUBMIT</code></strong></li>
<li><strong><code>SALESFORCE</code></strong></li>
<li><strong><code>SEARCH_ADS_360</code></strong></li>
<li><strong><code>SMART_CAMPAIGN_AD_CLICKS_TO_CALL</code></strong></li>
<li><strong><code>SMART_CAMPAIGN_MAP_CLICKS_TO_CALL</code></strong></li>
<li><strong><code>SMART_CAMPAIGN_MAP_DIRECTIONS</code></strong></li>
<li><strong><code>SMART_CAMPAIGN_TRACKED_CALLS</code></strong></li>
<li><strong><code>STORE_VISITS</code></strong></li>
<li><strong><code>WEBPAGE_CODELESS</code></strong></li>
</ul>
<h3>알 수 없음</h3>
<p>Google Ads 계정에 다른 유형의 전환 액션이 포함된 경우 쿼리 및 보고서에서 <a href="https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type"><strong><code>ConversionAction.type</code></strong></a>이 **<code>UNKNOWN</code>**인 전환 액션을 반환할 수 있습니다. 이 API는 이러한 전환 액션의 관리를 지원하지 않지만 <strong><code>metrics.conversions</code></strong> 및 **<code>metrics.conversions_value</code>**와 같은 주요 전환 측정항목에 대한 완전한 결과를 제공하기 위해 보고서에 전환 액션을 반환합니다.</p>
<!-- notionvc: fc09c85a-dbad-47cc-a723-014bb908f78a --><!--EndFragment-->
</body>
</html>이 가이드에서는 Google Ads API를 사용하여 만들 수 있는 다양한 유형의 전환 액션 목록과 이러한 전환 액션이 Google Ads 웹 인터페이스에 매핑되는 방식에 관한 정보를 제공합니다.

**오프라인 전환**

[[오프라인 전환](https://support.google.com/google-ads/answer/2998031?hl=ko)](https://support.google.com/google-ads/answer/2998031?hl=ko)을 사용하면 사무실, 비즈니스 위치, 전화 등 오프라인에서 발생하는 전환 이벤트를 추적할 수 있습니다.

다음 표에는 Google Ads 웹 인터페이스의 각 **소스**에 사용할 상응하는 [**`[ConversionActionType](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko) API 매개변수와 각 특정 전환 액션 유형에 관한 문서의 링크가 나와 있습니다.

| **전환 액션 유형** | **Google Ads 소스** | **API 설정 가이드** |
| --- | --- | --- |
| **`UPLOAD_CLICKS`** | 클릭에서 발생한 전환 및 리드 확보를 위한 향상된 전환 추적 | [[**오프라인 클릭 전환 관리 가이드](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/upload-clicks?hl=ko)[[리드 확보용 향상된 전환 가이드](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/leads-setup?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/leads-setup?hl=ko)** |
| **`UPLOAD_CALLS`** | 통화에서 전환 추적 | [**[통화 전환 가져오기 가이드](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko)**](https://developers.google.com/google-ads/api/docs/conversions/upload-calls?hl=ko) |
| **`STORE_SALES`** | 오프라인 매장 판매 전환 추적 | [**[오프라인 매장 판매 전환 가져오기 가이드](https://developers.google.com/google-ads/api/docs/conversions/upload-store-sales-transactions?hl=ko)**](https://developers.google.com/google-ads/api/docs/conversions/upload-store-sales-transactions?hl=ko) |

# 온라인 (웹사이트) 전환

웹사이트 전환을 사용하면 온라인 판매, 링크 클릭, 페이지 조회, 가입과 같은 웹사이트 액션을 추적할 수 있습니다.

웹사이트에서 전환을 추적하려면 [**`[ConversionActionType](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/[ConversionAction](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)TypeEnum.ConversionActionType?hl=ko)을 **`WEBPAGE`**로 설정하여 [**`ConversionAction`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)를 만들고 웹사이트의 전환 페이지에 [**[태그](https://support.google.com/google-ads/answer/7548399?hl=ko)**](https://support.google.com/google-ads/answer/7548399?hl=ko)라는 코드 스니펫를 추가해야 합니다.

[**`[ConversionAction](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko)는 여러 유형의 웹사이트 전환을 포함하며, **`ConversionAction`**의 [[tag_snippets](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#tag_snippets%5B%5D)](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#tag_snippets%5B%5D) 필드에 나열된 각 [**`[TagSnippet](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko)의 [**`[type](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/[TagSnippet](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko)?hl=ko#type) 필드에 따라 API 내에서 구분됩니다.

[**`TagSnippet`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko)는 전환 액션을 추적하기 위해 웹사이트에 포함해야 하는 추적 코드를 제공합니다. **웹사이트** 및 **전화번호 클릭** 전환에는 결제 확인 또는 리드 양식 제출 페이지와 같이 전환 액션을 나타내는 웹페이지에 배치해야 하는 [**`[event_snippet](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#event_snippet)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#event_snippet)와 웹사이트의 모든 페이지에 설치해야 하는 [**`[global_site_tag](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#global_site_tag)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#global_site_tag)가 필요합니다. [**`[ConversionActionService](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionService?hl=ko)를 사용하여 이러한 두 속성을 모두 검색할 수 있습니다. 페이지에 태그를 지정하는 방법에 관한 자세한 내용은 [[고객센터](https://support.google.com/google-ads/answer/7548399?hl=ko)](https://support.google.com/google-ads/answer/7548399?hl=ko)를 참고하세요.

다음 표에는 Google Ads 웹 인터페이스의 각 **소스**에 사용할 상응하는 API 매개변수가 나와 있습니다.

| [**[추적 코드 유형](https://developers.google.com/google-ads/api/reference/rpc/v19/TrackingCodeTypeEnum.TrackingCodeType?hl=ko)**](https://developers.google.com/google-ads/api/reference/rpc/v19/TrackingCodeTypeEnum.TrackingCodeType?hl=ko) | **Google Ads 소스** |
| --- | --- |
| **`WEBPAGE`** | 웹사이트, 웹사이트 (Google 애널리틱스 (GA4)) |
| **`WEBPAGE_ONCLICK`** | 웹사이트, 웹사이트 (Google 애널리틱스 (GA4)) |
| **`CLICK_TO_CALL`** | 전화번호 클릭 |

**참고:** **`WEBPAGE`** 및 **`WEBPAGE_ONCLICK`**의 소스는 **웹사이트**와 동일합니다. 차이점은 웹 인터페이스의 [**[이벤트 스니펫](https://support.google.com/google-ads/answer/7548399?hl=ko#Eventsnippet)**](https://support.google.com/google-ads/answer/7548399?hl=ko#Eventsnippet) 옵션에 있습니다. **`WEBPAGE`**는 이 옵션의 **페이지 로드**에 해당하며 **`WEBPAGE_ONCLICK`**는 **클릭**에 해당합니다. 자세한 내용은 이 [[고객센터](https://support.google.com/google-ads/answer/6331304?hl=ko#zippy=,set-up-conversion-tracking-using-the-google-tag)](https://support.google.com/google-ads/answer/6331304?hl=ko#zippy=,set-up-conversion-tracking-using-the-google-tag) 도움말을 참고하세요.

# 앱 전환

앱 전환을 사용하면 [[Google Play 스토어](https://support.google.com/google-ads/answer/6255257?hl=ko)](https://support.google.com/google-ads/answer/6255257?hl=ko)에서 모바일 앱 설치 또는 인앱 구매를 추적할 수 있습니다.

다음 표에는 Google Ads 웹 인터페이스의 각 **소스**에 사용할 상응하는 [**`[ConversionActionType](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko) API 매개변수가 나와 있습니다.

| **전환 액션 유형** | **Google Ads 소스** |
| --- | --- |
| **`GOOGLE_PLAY_DOWNLOAD`** | Google Play > 설치 |
| **`GOOGLE_PLAY_IN_APP_PURCHASE`** | Google Play > 인앱 구매 |

[[Google 애널리틱스 4 속성](https://support.google.com/google-ads/answer/13823256?hl=ko)](https://support.google.com/google-ads/answer/13823256?hl=ko) 또는 [[서드 파티 앱 애널리틱스](https://support.google.com/google-ads/answer/7365001?hl=ko)](https://support.google.com/google-ads/answer/7365001?hl=ko)를 사용하여 다른 모바일 앱 액션을 추적하려면 [[추가 전환 액션 유형](https://developers.google.com/google-ads/api/docs/conversions/categories?hl=ko#additional_conversion_action_types)](https://developers.google.com/google-ads/api/docs/conversions/categories?hl=ko#additional_conversion_action_types)을 참고하세요.

**참고:** [**`[category](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#category)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#category) 필드도 지정하는 경우 전환 유형이 [**`[GOOGLE_PLAY_DOWNLOAD](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#google_play_download)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#google_play_download)인 경우에만 [**`[DOWNLOAD](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionCategoryEnum.ConversionActionCategory?hl=ko#download)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionCategoryEnum.ConversionActionCategory?hl=ko#download)로 설정합니다.

# 전화 통화 전환

[[전화 통화 전환 추적](https://support.google.com/google-ads/answer/6100664?hl=ko)](https://support.google.com/google-ads/answer/6100664?hl=ko)을 사용하면 광고에서 발생한 통화, 웹사이트에 표시된 전화번호로 걸려온 통화, 모바일 사이트의 전화번호 클릭을 추적할 수 있습니다.

다음 표에는 Google Ads 웹 인터페이스의 각 **소스**에 사용할 상응하는 [**`[ConversionActionType](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko) API 매개변수가 나와 있습니다.

| **전환 액션 유형** | **Google Ads 소스** |
| --- | --- |
| **`[AD_CALL](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#ad_call)`** | 전화번호 광고 확장이 사용된 광고 또는 통화 전용 광고에서 연결된 통화 |
| **`WEBSITE_CALL`** | 웹사이트의 전화번호로 걸려온 통화수 |
| **`CLICK_TO_CALL`** | 모바일 웹사이트 전화번호 클릭수 |

### **`AD_CALL`**

[**`AD_CALL`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#ad_call) 전환 액션은 Google Ads 웹 인터페이스에 [**[광고에서 발생한 통화](https://support.google.com/google-ads/answer/6095882?hl=ko)**](https://support.google.com/google-ads/answer/6095882?hl=ko) 전환으로 표시됩니다. **`AD_CALL`** 전환 액션을 만든 후 [**`[CallAsset](https://developers.google.com/google-ads/api/reference/rpc/v19/CallAsset?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CallAsset?hl=ko)를 만들 때 **`call_conversion_action`** 필드에 리소스 이름을 지정합니다. [[통화 확장 소재](https://support.google.com/google-ads/answer/2453991?hl=ko)](https://support.google.com/google-ads/answer/2453991?hl=ko)를 사용하면 광고에 전화번호를 직접 표시할 수 있습니다.

통화가 지정된 시간보다 오래 지속되면 전환으로 보고됩니다. 기본값은 60초입니다.

### **`[WEBSITE_CALL](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#website_call)`**

[**`WEBSITE_CALL`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#website_call) 전환 액션은 Google Ads 웹 인터페이스에 [**[웹사이트에서 걸린 전화](https://support.google.com/google-ads/answer/6095883?hl=ko)**](https://support.google.com/google-ads/answer/6095883?hl=ko) 전환으로 표시됩니다.

[**`[AD_CALL](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#ad_call)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#ad_call)와 달리 이 추적기는 웹사이트에 나열된 전화번호의 통화 추적을 위한 [[동적 Google 착신 전화번호](https://support.google.com/google-ads/answer/2382961?hl=ko)](https://support.google.com/google-ads/answer/2382961?hl=ko)를 가져오려면 웹사이트에 [**`[event_snippet](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#event_snippet)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#event_snippet) 및 [**`[global_site_tag](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#global_site_tag)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TagSnippet?hl=ko#global_site_tag)를 추가해야 합니다. 또한 [[전화번호 확장 소재](https://support.google.com/google-ads/answer/2453991?hl=ko)](https://support.google.com/google-ads/answer/2453991?hl=ko)를 설정하고 [[고객, 캠페인 또는 광고 그룹 수준에서 연결](https://developers.google.com/google-ads/api/docs/assets/overview?hl=ko)](https://developers.google.com/google-ads/api/docs/assets/overview?hl=ko)해야 합니다.

### **`[CLICK_TO_CALL](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#click_to_call)`**

[**`CLICK_TO_CALL`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#click_to_call) 전환 액션은 Google Ads 웹 인터페이스에서 [**[모바일 웹사이트의 전화번호 클릭](https://support.google.com/google-ads/answer/6095878?hl=ko)**](https://support.google.com/google-ads/answer/6095878?hl=ko) 전환으로 표시됩니다.

[**`[CLICK_TO_CALL](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#click_to_call)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#click_to_call) 유형은 실제 전화 통화를 추적하지 않는다는 점에서 [**`[AD_CALL](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#ad_call)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionTypeEnum.ConversionActionType?hl=ko#ad_call) 유형과 다릅니다. 대신 **`CLICK_TO_CALL`**는 휴대기기에서 전화번호를 클릭할 때만 추적합니다. 전화 통화를 추적하는 데 Google 착신 전화번호를 사용할 수 없는 경우에 유용합니다.

# [향상된 전환](https://support.google.com/google-ads/answer/9888656?hl=ko)

[향상된 전환](https://support.google.com/google-ads/answer/9888656?hl=ko)을 사용하면 이메일 주소, 이름, 집 주소, 전화번호와 같은 퍼스트 파티 전환 데이터로 기존 전환 태그를 보완하여 전환 측정의 정확성을 높일 수 있습니다.

다음 표에는 각 **향상된 전환 유형**에 사용할 상응하는 API 매개변수가 나와 있습니다.

| **전환 액션 유형** | **향상된 전환 유형** | **[API 설정 가이드](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/leads-setup?hl=ko)** |
| --- | --- | --- |
| **`UPLOAD_CLICKS`** | **리드 확보용 향상된 전환**웹사이트 리드 또는 방문자로부터 발생한 오프라인 거래의 측정을 개선합니다. | [**[API 설정 가이드](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web-setup?hl=ko)**](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/leads-setup?hl=ko) |
| **`WEBPAGE`** | **웹용 향상된 전환**온라인 전환 측정이 개선됩니다. | [**API 설정 가이드**](https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web-setup?hl=ko) |

# 추가 전환 액션 유형

Google Ads API를 사용하면 보고서에서 추가 유형의 전환 액션을 사용할 수 있지만 이러한 액션의 생성 또는 수정을 제한하거나 금지할 수 있습니다.

### SKAdNetwork 전환수

[[iOS 앱 캠페인](https://support.google.com/google-ads/answer/6247380?hl=ko)](https://support.google.com/google-ads/answer/6247380?hl=ko)을 운영하고 [[SKAdNetwork](https://support.google.com/google-ads/answer/14892597?hl=ko)](https://support.google.com/google-ads/answer/14892597?hl=ko)를 구현한 경우 다음 리소스를 사용하여 Google에 제공된 SKAdNetwork 데이터에 **`Customer`** 및 **`Campaign`** 수준에서 액세스할 수 있습니다.

| **보고서 필드** | **설명** |
| --- | --- |
| **`metrics.sk_ad_network_installs`** | Apple에서 보고한 설치 수입니다. 이 측정항목은 **`segments.sk_ad_network_conversion_value`** 및 날짜 관련 세그먼트의 조합으로만 세분화할 수 있습니다. |
| **`metrics.sk_ad_network_total_conversions`** | Apple에서 보고한 설치 및 기타 유형의 전환을 포함한 총 전환수입니다. 이 측정항목은 SKAdNetwork 관련 세그먼트와 날짜 관련 세그먼트로만 분류할 수 있습니다. |
| **`segments.sk_ad_network_ad_event_type`** | 특정 전환에 대해 발생한 이벤트 유형입니다. |
| **`segments.sk_ad_network_attribution_credit`** | 특정 전환에 기여도가 부여되는 방식 |
| **`segments.sk_ad_network_fine_conversion_value`** | Apple에서 보고한 전환 가치입니다. 이 세그먼트는 **`metrics.sk_ad_network_installs`**, **`metrics.sk_ad_network_total_conversions`** 이외의 측정항목에는 적용할 수 없으며 날짜 관련 세그먼트와만 결합할 수 있습니다.
Apple에서 **`0`** 값을 보고하면 **`0`** 값이 반환되고 그렇지 않으면 값이 반환되지 않습니다. [[필드 존재 여부](https://protobuf.dev/programming-guides/field_presence/)](https://protobuf.dev/programming-guides/field_presence/)를 확인하여 두 케이스를 구분합니다. |
| **`segments.sk_ad_network_coarse_conversion_value`** | 개별 전환의 대략적인 값입니다. |
| **`segments.sk_ad_network_postback_sequence_index`** | 특정 전환의 포스트백 위치(순서대로)입니다. |
| **`segments.sk_ad_network_source_app.sk_ad_network_source_app_id`** | iOS 스토어 키트 광고 네트워크 설치를 유도한 광고가 게재된 앱 ID입니다. |
| **`segments.sk_ad_network_source_domain`** | iOS 스토어 키트 광고 네트워크 설치를 유도한 광고가 게재된 웹사이트입니다. null 값은 이 세그먼트가 적용되지 않거나(예: iOS 외 캠페인) Apple에서 전송한 포스트백에 포함되지 않았음을 의미합니다. |
| **`segments.sk_ad_network_source_type`** | iOS 스토어 키트 광고 네트워크 설치를 유도한 광고가 게재된 소스 유형입니다. null 값은 이 세그먼트가 적용되지 않음을 의미합니다(예: iOS 외 캠페인). 또는 Apple에서 전송한 포스트백에 소스 도메인 또는 소스 앱이 없음을 의미합니다. |
| **`segments.sk_ad_network_user_type`** | 특정 전환을 생성한 사용자 유형입니다. |
| **`segments.sk_ad_network_redistributed_fine_conversion_value`** | 이 세그먼트의 전환 가치에는 전환 가치로 재분배된 null 값이 포함됩니다. 이 세그먼트는 Apple에서 반환한 관찰된 미세 전환 가치와 Google에서 모델링한 null 값의 합계를 나타냅니다. |
| **`segments.sk_ad_network_version`** | 사용된 iOS Store Kit Ad Network API 버전입니다. |

### Google 애널리틱스

[[연결된 Google 애널리틱스 속성](https://support.google.com/google-ads/answer/2375435?hl=ko)](https://support.google.com/google-ads/answer/2375435?hl=ko)의 전환에는 다음 [**`[type](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type) 값 중 하나가 적용됩니다.

- GA4 속성 전환:
    - **`GOOGLE_ANALYTICS_4_CUSTOM`**
    - **`GOOGLE_ANALYTICS_4_PURCHASE`**
    
    [**`[google_analytics_4_settings](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#google_analytics_4_settings)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#google_analytics_4_settings) 필드에서 GA4 속성 ID, 속성 이름, 이벤트 이름을 가져올 수도 있습니다.
    

GA4 속성 전환을 다음과 같이 변경할 수 있습니다.

- **`status`** 필드를 **`HIDDEN`**에서 **`ENABLED`**로 수정하여 GA4 속성에서 Google Ads 계정으로 전환을 가져옵니다.
- **`primary_for_goal`** 및 **`category`** 필드를 수정하여 [[Google Ads 입찰 및 보고서에 미치는 영향을 나타냅니다](https://developers.google.com/google-ads/api/docs/conversions/goals/overview?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/goals/overview?hl=ko).
- **`name`** 또는 **`value_settings`**를 업데이트합니다.
- **`remove`** 작업을 사용하여 Google Ads 계정에서 전환을 삭제합니다.

가져온 GA4 전환의 다른 속성 또는 가져온 유니버설 애널리틱스 전환의 *모든* 속성을 수정하려고 하면 **`MUTATE_NOT_ALLOWED`** 오류가 발생합니다. Google Ads UI를 통해서만 이러한 변경사항을 적용할 수 있습니다.

### Firebase 및 서드 파티 앱 분석

[[서드 파티 앱 애널리틱스](https://support.google.com/google-ads/answer/7382633?hl=ko)](https://support.google.com/google-ads/answer/7382633?hl=ko) 또는 [[Firebase](https://support.google.com/google-ads/answer/6366292?hl=ko)](https://support.google.com/google-ads/answer/6366292?hl=ko) 전환을 가져오려면 [**`[ConversionActionService](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionActionService?hl=ko)의 **`mutate`** 메서드를 사용하여 **`ConversionAction`**의 [**`[status](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#status)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#status)를 **`HIDDEN`**에서 **`ENABLED`**로 변경합니다. 이러한 전환 액션에는 [**`[app_id](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#app_id)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#app_id) 업데이트가 지원되지 않습니다.

- **`FIREBASE_ANDROID_FIRST_OPEN`**
- **`FIREBASE_ANDROID_IN_APP_PURCHASE`**
- **`FIREBASE_ANDROID_CUSTOM`**
- **`FIREBASE_IOS_FIRST_OPEN`**
- **`FIREBASE_IOS_IN_APP_PURCHASE`**
- **`FIREBASE_IOS_CUSTOM`**
- **`THIRD_PARTY_APP_ANALYTICS_ANDROID_FIRST_OPEN`**
- **`THIRD_PARTY_APP_ANALYTICS_ANDROID_IN_APP_PURCHASE`**
- **`THIRD_PARTY_APP_ANALYTICS_ANDROID_CUSTOM`**
- **`THIRD_PARTY_APP_ANALYTICS_IOS_FIRST_OPEN`**
- **`THIRD_PARTY_APP_ANALYTICS_IOS_IN_APP_PURCHASE`**
- **`THIRD_PARTY_APP_ANALYTICS_IOS_CUSTOM`**

### 오프라인 매장 판매: 보고 기능을 사용하여 전환 액션으로 가져오기

Google Ads API를 사용하여 **`STORE_SALES`** 또는 **`STORE_SALES_DIRECT_UPLOAD`** 전환 액션을 만들 수는 없지만 [[오프라인 매장 판매 거래 가져오기](https://developers.google.com/google-ads/api/docs/conversions/upload-store-sales-transactions?hl=ko)](https://developers.google.com/google-ads/api/docs/conversions/upload-store-sales-transactions?hl=ko)는 지원합니다.

- **`STORE_SALES`**
- **`STORE_SALES_DIRECT_UPLOAD`**

### 읽기 전용 전환 액션 유형

다음 전환 액션 유형은 Google Ads API에서 읽기 전용이며 보고 목적으로 제공됩니다.

- **`ANDROID_APP_PRE_REGISTRATION`**
- **`ANDROID_INSTALLS_ALL_OTHER_APPS`**
- **`FLOODLIGHT_ACTION`**
- **`FLOODLIGHT_TRANSACTION`**
- **`GOOGLE_HOSTED`**
- **`LEAD_FORM_SUBMIT`**
- **`SALESFORCE`**
- **`SEARCH_ADS_360`**
- **`SMART_CAMPAIGN_AD_CLICKS_TO_CALL`**
- **`SMART_CAMPAIGN_MAP_CLICKS_TO_CALL`**
- **`SMART_CAMPAIGN_MAP_DIRECTIONS`**
- **`SMART_CAMPAIGN_TRACKED_CALLS`**
- **`STORE_VISITS`**
- **`WEBPAGE_CODELESS`**

### 알 수 없음

Google Ads 계정에 다른 유형의 전환 액션이 포함된 경우 쿼리 및 보고서에서 [**`[ConversionAction.type](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionAction?hl=ko#type)이 **`UNKNOWN`**인 전환 액션을 반환할 수 있습니다. 이 API는 이러한 전환 액션의 관리를 지원하지 않지만 **`metrics.conversions`** 및 **`metrics.conversions_value`**와 같은 주요 전환 측정항목에 대한 완전한 결과를 제공하기 위해 보고서에 전환 액션을 반환합니다.
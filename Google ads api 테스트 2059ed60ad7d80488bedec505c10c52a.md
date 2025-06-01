# 테스트

테스트는 Google Ads API 통합을 성공적으로 구축하는 데 중요한 단계입니다. 초보자이든, 현재 앱을 유지관리 중이든, 기존 통합에 새 기능을 추가 중이든 관계없이 테스트가 필요합니다. 이 가이드에서는 Google Ads API 통합을 테스트하기 위한 몇 가지 권장사항을 설명합니다.

# 테스트 계정

[테스트 계정](https://developers.google.com/google-ads/api/docs/best-practices/test-accounts?hl=ko)은 개발 목적으로 사용할 수 있습니다. 테스트 계정에서 [모든 기능을 테스트할 수 있는 것은 아니지만](https://developers.google.com/google-ads/api/docs/best-practices/test-accounts?hl=ko#limitations) 애플리케이션 코드와 구성이 의도한 대로 작동하는지 확인하는 데 유용한 도구입니다.

# 개발을 위한 프로덕션 계정

테스트 계정 제한으로 인해 통합의 일부 기능을 테스트할 수 없는 경우 개발에 프로덕션 계정을 대신 사용할 수 있습니다. 개발을 위한 프로덕션 계정은 테스트 계정과 다음과 같은 점에서 다릅니다.

- 사용자가 볼 수 있는 광고 게재
- 유효한 URL 필요
- [광고 정책](https://support.google.com/adspolicy/answer/6008942?hl=ko)을 준수해야 함

프로덕션 계정은 광고를 게재하므로 실적 보고서를 테스트하고 Google Ads API의 다른 모든 기능을 사용할 수 있는 측정항목을 생성합니다.

동시에 개발에 이를 사용하려면 각별한 주의가 필요합니다. 다음 조치를 취하시는 것이 좋습니다.

- 개발 목적으로 액세스 권한이 필요한 사용자에게만 액세스 권한을 부여합니다.
- 낮은 고정 일일 계정 예산을 설정합니다.
- 테스트 계정을 사용할 수 없는 경우에만 프로덕션 계정을 개발에 사용합니다.

# 테스트 사용자 인증 정보

개발 계정을 수정하려고 할 때 실수로 프로덕션 계정이 수정될 위험을 최소화하려면 프로덕션 애플리케이션 사용자 인증 정보와 별도의 테스트 사용자 인증 정보 세트를 유지하는 것이 좋습니다.

개발 목적으로 별도의 새로고침 토큰을 만드는 것도 좋습니다.

갱신 토큰은 사용자가 앱이 자신을 대신하여 Google Ads API에 액세스하도록 승인할 때 [생성](https://developers.google.com/google-ads/api/docs/get-started/make-first-call?hl=ko#fetch_a_refresh_token)되므로 각 갱신 토큰에는 승인 사용자와 동일한 액세스 권한이 있습니다. 개발 계정에 액세스하는 데 사용되는 모든 새로고침 토큰이 프로덕션 계정을 관리하는 관리자 계정을 포함하여 프로덕션 계정에 액세스할 권한이 *없는* 사용자와 연결되어 있으면 실수로 테스트 새로고침 토큰을 사용하여 프로덕션 계정을 수정할 위험이 완화됩니다.

액세스는 사용되는 갱신 토큰에 종속되므로 테스트 갱신 토큰 이외의 테스트 사용자 인증 정보를 만들 필요가 없습니다. 프로덕션 계정에 액세스하는 데 사용되는 개발자 토큰, 클라이언트 ID, 클라이언트 비밀은 갱신 토큰이 다르다면 테스트 계정에 액세스하는 데 안전하게 사용할 수 있습니다.

**핵심 사항:** 개발 목적으로는 프로덕션 목적으로 사용되는 새로고침 토큰과 다른 새로고침 토큰을 사용하는 것이 좋습니다. 또한 개발 목적의 갱신 토큰은 [개발을 위한 프로덕션 계정](https://developers.google.com/google-ads/api/docs/best-practices/testing?hl=ko#production-accounts)이 아닌 한 프로덕션 계정에 액세스할 수 없습니다.

# 유효성 검사 요청

요청이 유효한지 테스트하기만 하면 되는 경우(예: 요청이 올바르게 구성되어 있고 정책을 위반하지 않는지 확인) **`GoogleAdsService.SearchStream`** 및 **`GoogleAdsService.Search`** 요청과 대부분의 수정 요청에 사용할 수 있는 [**`validate_only`**](https://developers.google.com/google-ads/api/docs/concepts/api-structure?hl=ko#mutate_validation) 필드를 사용하면 됩니다. [참조 문서](https://developers.google.com/google-ads/api/reference/rpc/v19/overview?hl=ko)를 참고하여 지정된 메서드에서 이 필드를 사용할 수 있는지 확인합니다.

# REST API

요청이 예상 출력을 생성하는지 확인하는 등의 임시 테스트의 경우 REST API를 사용하는 것이 가장 쉬운 방법인 경우가 많습니다. [REST 예시](https://developers.google.com/google-ads/api/rest/examples?hl=ko)에서 REST API에 요청할 때 cURL을 사용하는 방법을 알아보세요.
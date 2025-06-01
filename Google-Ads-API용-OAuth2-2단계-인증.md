Google Ads 승인은 [[Google Ads 계정에 2단계 인증](https://support.google.com/google-ads/answer/12864186?hl=ko)](https://support.google.com/google-ads/answer/12864186?hl=ko)을 사용 설정하는 것을 지원합니다. 다음 표는 2단계 인증을 사용 설정하는 세 가지 시나리오를 보여줍니다.

| **사용자가 자신의 Google 계정에 2단계 인증을 사용 설정함** | *사용자가 Google 계정에 2단계 인증을 사용 설정하도록 직접 결정할 수 있습니다.*
**2단계 인증이 사용 설정된 후**
[[OAuth2 인증 흐름](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko) 중에 Google은 갱신 토큰을 발급하기 전에 사용자에게 2단계 인증을 요청합니다. 갱신 토큰이 발행되면 API 호출에 필요한 액세스 토큰을 생성하는 데 사용할 수 있습니다.
**이전 갱신 토큰**
사용자가 2단계 인증을 사용 설정하기 전에 발급된 새로고침 토큰은 사용자가 2단계 인증을 사용 설정한 후에도 유효합니다. 갱신 토큰은 평소와 같이 유효한 액세스 토큰을 발급하는 데 사용할 수 있습니다. |
| --- | --- |
| **관리자가 Google Ads 계정 사용자에게 Google 계정에 [2단계 인증을 사용 설정](https://support.google.com/google-ads/answer/12865295?hl=ko)하도록 요구함** | *계정 관리자는 Google Ads 계정의 모든 사용자에게 Google 계정에서 [2단계 인증을 사용 설정](https://support.google.com/google-ads/answer/12865295?hl=ko)하도록 요구할 수 있습니다.*
**사용자가 2단계 인증을 사용 설정함**
[[OAuth2 인증 흐름](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko) 중에 Google은 갱신 토큰을 발급하기 전에 사용자에게 2단계 인증을 요청합니다. 갱신 토큰이 발행되면 API 호출에 필요한 액세스 토큰을 생성하는 데 사용할 수 있습니다.
**사용자가 2단계 인증을 사용 설정하지 않음**
인증 흐름 중에 사용자에게 2단계 인증 메시지가 표시되지 않습니다. 이 환경은 Google Ads 계정의 설정과는 무관합니다.
갱신 토큰이 발급되면 액세스 토큰을 발급하는 데 사용할 수 있습니다. 그러나 사용자가 Google 계정에서 2단계 인증을 사용 설정할 때까지 이 액세스 토큰을 사용하여 이루어진 API 호출은 [**`[TWO_STEP_VERIFICATION_NOT_ENROLLED](https://developers.google.com/google-ads/api/reference/rpc/v19/AuthenticationErrorEnum.AuthenticationError?hl=ko#two_step_verification_not_enrolled)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AuthenticationErrorEnum.AuthenticationError?hl=ko#two_step_verification_not_enrolled) 오류와 함께 실패합니다.
**이전 갱신 토큰**
이 규칙은 2단계 인증 요구사항이 적용되기 전에 발급된 새로고침 토큰에도 적용됩니다. 새로고침 토큰은 액세스 토큰을 생성하는 데 사용할 수 있지만, 사용자가 Google 계정에서 2단계 인증을 사용 설정할 때까지 이러한 액세스 토큰으로 이루어진 API 호출은 [**`[TWO_STEP_VERIFICATION_NOT_ENROLLED](https://developers.google.com/google-ads/api/reference/rpc/v19/AuthenticationErrorEnum.AuthenticationError?hl=ko#two_step_verification_not_enrolled)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AuthenticationErrorEnum.AuthenticationError?hl=ko#two_step_verification_not_enrolled) 오류와 함께 실패합니다. |
| **Google에서는 Google Ads 계정의 모든 사용자가 Google 계정에서 2단계 인증을 선택하도록 요구합니다. {:#require-2-step}** | *Google Ads 계정의 모든 사용자가 Google 계정에 2단계 인증을 사용 설정해야 하는 경우가 있습니다.*
**2단계 인증이 사용 설정된 후**
[[OAuth2 인증 흐름](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko) 중에 Google은 갱신 토큰을 발급하기 전에 사용자에게 2단계 인증을 요청합니다. 이 환경은 Google에서 Google Ads 계정의 모든 사용자에게 2단계 인증을 사용 설정하도록 선택했는지와는 무관합니다.
갱신 토큰이 발행되면 평소와 같이 API 호출에 필요한 액세스 토큰을 생성하는 데 사용할 수 있습니다.
**이전 갱신 토큰**
사용자가 2단계 인증을 사용 설정하기 전에 발급된 새로고침 토큰은 사용자가 2단계 인증을 사용 설정한 후에도 유효합니다. 갱신 토큰은 평소와 같이 유효한 액세스 토큰을 발급하는 데 사용할 수 있습니다.
이 액세스 토큰을 사용하여 이루어진 API 호출에는 **`TWO_STEP_VERIFICATION_NOT_ENROLLED`** 오류가 발생하지 않습니다. 2단계 인증 선택이 Google Ads 계정 관리자가 아닌 Google에서 시작했기 때문입니다. |
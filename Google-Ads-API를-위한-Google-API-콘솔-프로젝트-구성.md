<html>
<body>
<!--StartFragment--><p>Google Ads 사용자를 인증하고 승인하려면 Google의 OAuth2 서버에 액세스하기 위한 사용자 인증 정보가 필요합니다. 이 사용자 인증 정보는 Google에 앱을 식별하여 Google Ads 사용자를 관리하기 위한 OAuth 토큰을 생성할 수 있도록 합니다. Google OAuth2 사용자 인증 정보에 대한 액세스는 <a href="https://console.cloud.google.com/apis/credentials?hl=ko">Google API 콘솔</a>에서 관리됩니다.</p>
<p><strong>Cloud 프로젝트 권장사항을 다룬 동영상을 시청하세요.</strong></p>
<h1>Google OAuth 인증</h1>
<p>Google Ads API 범위의 사용자 인증 정보를 얻는 데 사용되는 모든 Google Cloud 앱은 사용자에게 <a href="https://support.google.com/cloud/answer/7454865?hl=ko">확인되지 않은 UI 화면</a>이 표시되지 않도록 <a href="https://support.google.com/cloud/answer/7454865?hl=ko#verification">Google OAuth 인증</a>을 거쳐야 합니다. 이 맥락에서 앱은 Google Cloud의 고유한 OAuth 2.0 클라이언트 ID로 정의됩니다.</p>
<p>이 확인은 <a href="https://developers.google.com/google-ads/api/docs/get-started/dev-token?hl=ko">개발자 토큰 승인 절차</a>의 일부로 진행되는 검토와 별개로 진행되며, Google Ads API 범위가 <a href="https://support.google.com/cloud/answer/9110914?hl=ko">민감한 범위</a>이므로 필요합니다.</p>
<p>Google 인증은 무료이며 일반적으로 영업일 기준 3~5일 이내에 완료됩니다. 이 정책은 모든 앱에 적용됩니다.</p>
<p>비즈니스 중단을 방지하려면 모든 앱이 최대한 빨리 Google OAuth 인증 절차를 거치는 것이 좋습니다.</p>
<h1>프로젝트 만들기</h1>
<p><a href="https://console.cloud.google.com/project?hl=ko">Google API 콘솔</a>로 이동합니다. <strong>프로젝트 만들기</strong>를 클릭하고 이름을 입력한 다음 <strong>만들기</strong>를 클릭합니다.</p>
<p><strong>핵심사항:</strong> 결제를 사용 설정한 경우(예: Google Cloud) 새 프로젝트의 결제 계정을 선택해야 합니다.
Google Ads API 사용은 무료이지만 Cloud 프로젝트의 총 개수에 할당량이 있습니다. 또는 무료 프로젝트 할당량이 포함된 새 Google 계정에 가입할 수 있습니다.</p>
<h1>프로젝트에서 Google Ads API 사용 설정</h1>
<p>프로젝트에 Google Ads API를 사용 설정하려면 다음 단계를 따르세요.</p>
<ol>
<li>Google API 콘솔에서 <a href="https://console.cloud.google.com/apis/library?hl=ko">API 라이브러리를 엽니다</a>. 메시지가 표시되면 프로젝트를 선택하거나 새 프로젝트를 만듭니다. API 라이브러리에는 사용 가능한 모든 API가 제품군 및 인기도별로 분류되어 있습니다.</li>
<li>목록에 Google Ads API가 표시되지 않으면 검색을 사용하여 찾습니다.</li>
<li>Google Ads API를 선택한 다음 <strong>사용 설정</strong> 버튼을 클릭합니다.</li>
</ol>
<h1>사용자 유형 및 게시 상태 선택</h1>
<p>API를 사용 설정한 후에는 프로젝트의 <strong>사용자 유형</strong> 및 <strong>게시 상태</strong>를 지정해야 합니다. 다음 표에는 이러한 설정의 각 조합에 관한 몇 가지 주요 속성과 제한사항이 요약되어 있습니다. 자세한 내용은 <a href="https://support.google.com/cloud/answer/10311615?hl=ko">Google Cloud Platform 문서</a>를 참고하세요.</p>

사용자 유형 | 게시 상태 | 제한사항
-- | -- | --
내부 | 테스트 | • Google Cloud 조직과 연결된 프로젝트에서만 사용할 수 있습니다.
• OAuth 동의 화면에 나열된 테스트 사용자로 제한되며 최대 100명까지 가능합니다. |   |  
• 테스트 사용자는 프로젝트와 연결된 Google Cloud 조직의 내부 사용자여야 합니다. |   |  
• 승인은 동의한 시점으로부터 7일 후에 만료됩니다. |   |  
외부 | 테스트 | • 모든 프로젝트에서 사용할 수 있습니다.
• OAuth 동의 화면에 나열된 테스트 사용자로 제한되며 최대 100명까지 가능합니다. |   |  
• 테스트 사용자는 Google 계정이 있는 모든 사용자일 수 있습니다. |   |  
• 승인은 동의한 시점으로부터 7일 후에 만료됩니다. |   |  
내부 | 프로덕션 단계 | • Google Cloud 조직과 연결된 프로젝트에서만 사용할 수 있습니다.
• 프로젝트와 연결된 Google Cloud 조직 내의 모든 사용자를 승인할 수 있습니다. |   |  
외부 | 프로덕션 단계 | • 모든 프로젝트에서 사용할 수 있습니다.
• Google 계정이 있는 모든 사용자를 승인할 수 있습니다. |   |  


<p><strong>핵심사항:</strong> 서버에서 실행할 앱을 개발하는 경우에도 데스크톱 앱 흐름을 선택할 수 있습니다. 차이점은 OAuth 승인이 로컬에서 완료되는지 원격에서 완료되는지에 있습니다. 데스크톱 흐름에서는 로컬 머신에서 승인을 완료해야 하지만 웹 흐름에서는 Google의 승인 서버에서 승인을 완료할 수 있습니다.</p>
<p>자세한 내용은 <a href="https://developers.google.com/identity/protocols/oauth2/native-app?hl=ko">데스크톱 앱</a> 또는 <a href="https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko">웹 앱</a>용 Google Identity Platform OAuth 문서를 참고하세요.</p>
<h1>클라이언트 ID 및 클라이언트 비밀번호 만들기</h1>
<p>앱 유형을 결정한 후 아래 안내에 따라 OAuth2 클라이언트 ID 및 클라이언트 보안 비밀을 생성합니다.</p>
<ol>
<li>
<p><a href="https://console.cloud.google.com/apis/credentials?hl=ko">사용자 인증 정보 페이지</a>를 엽니다. 이전에 만든 프로젝트를 선택하거나 새 프로젝트를 만듭니다.</p>
</li>
<li>
<p>사용자 인증 정보 화면에서 <strong>사용자 인증 정보 만들기</strong>를 클릭한 다음 <strong>OAuth 클라이언트 ID</strong>를 선택합니다.</p>
<ol>
<li>이전에 이 프로젝트에 OAuth 동의 화면을 구성하지 않은 경우 지금 구성하라는 메시지가 표시됩니다. <strong>동의 화면 구성</strong>을 클릭합니다.
<ol>
<li>사용자 유형을 선택하고 <strong>만들기</strong>를 클릭합니다.</li>
<li>초기 양식을 작성합니다. 필요한 경우 나중에 수정할 수 있습니다. 완료되면 <strong>저장</strong>을 클릭합니다.</li>
</ol>
</li>
<li>계속하려면 <strong>사용자 인증 정보 &gt; 사용자 인증 정보 만들기 &gt; OAuth 클라이언트 ID</strong>로 돌아갑니다.</li>
</ol>
</li>
<li>
<p>사용 사례에 따라 앱 유형으로 <strong>데스크톱 앱</strong> 또는 <strong>웹 애플리케이션</strong>을 선택합니다.</p>
</li>
<li>
<p>이름을 지정한 다음 <strong>만들기</strong>를 클릭합니다.</p>
</li>
<li>
<p>클라이언트 유형이 <strong>웹 애플리케이션</strong>인 경우 승인된 리디렉션 URI를 하나 이상 추가합니다.</p>
<p>클라이언트 라이브러리 예시의 기본 구성과 호환되는 로컬 테스트의 경우 **<code>http://127.0.0.1</code>**를 사용하세요.</p>
<p><strong>참고:</strong> 리디렉션 URI에 포트 번호를 추가하여 특정 포트로 사용을 제한할 수 있습니다. 포트를 설정하지 않으면 OAuth 클라이언트가 어떤 포트로든 리디렉션할 수 있습니다.</p>
<p><strong>데스크톱 앱</strong> 클라이언트의 경우에도 <a href="https://developers.google.com/identity/protocols/oauth2/native-app?hl=ko#redirect-uri_loopback">루프백 IP 리디렉션</a>을 사용하지만 URI는 Cloud 콘솔에서 명시적으로 구성되지 않습니다.</p>
</li>
<li>
<p>확인 페이지에서 <strong>클라이언트 ID</strong> 및 <strong>클라이언트 보안 비밀번호</strong>를 클립보드에 복사합니다. 클라이언트 라이브러리를 구성할 때 필요합니다. 나중에 사용자 인증 정보 페이지로 돌아가 이러한 세부정보를 검색할 수도 있습니다.</p>
<p><img src="https://developers.google.com/static/google-ads/api/images/oauth2-client-id-secret.png?hl=ko" alt=""></p>
</li>
</ol>
<!-- notionvc: fdd1d0db-bee7-49f7-bf0e-38ebe88dbafb --><!--EndFragment-->
</body>
</html>Google Ads 사용자를 인증하고 승인하려면 Google의 OAuth2 서버에 액세스하기 위한 사용자 인증 정보가 필요합니다. 이 사용자 인증 정보는 Google에 앱을 식별하여 Google Ads 사용자를 관리하기 위한 OAuth 토큰을 생성할 수 있도록 합니다. Google OAuth2 사용자 인증 정보에 대한 액세스는 [[Google API 콘솔](https://console.cloud.google.com/apis/credentials?hl=ko)](https://console.cloud.google.com/apis/credentials?hl=ko)에서 관리됩니다.

**Cloud 프로젝트 권장사항을 다룬 동영상을 시청하세요.**

# Google OAuth 인증

Google Ads API 범위의 사용자 인증 정보를 얻는 데 사용되는 모든 Google Cloud 앱은 사용자에게 [[확인되지 않은 UI 화면](https://support.google.com/cloud/answer/7454865?hl=ko)](https://support.google.com/cloud/answer/7454865?hl=ko)이 표시되지 않도록 [[Google OAuth 인증](https://support.google.com/cloud/answer/7454865?hl=ko#verification)](https://support.google.com/cloud/answer/7454865?hl=ko#verification)을 거쳐야 합니다. 이 맥락에서 앱은 Google Cloud의 고유한 OAuth 2.0 클라이언트 ID로 정의됩니다.

이 확인은 [[개발자 토큰 승인 절차](https://developers.google.com/google-ads/api/docs/get-started/dev-token?hl=ko)](https://developers.google.com/google-ads/api/docs/get-started/dev-token?hl=ko)의 일부로 진행되는 검토와 별개로 진행되며, Google Ads API 범위가 [[민감한 범위](https://support.google.com/cloud/answer/9110914?hl=ko)](https://support.google.com/cloud/answer/9110914?hl=ko)이므로 필요합니다.

Google 인증은 무료이며 일반적으로 영업일 기준 3~5일 이내에 완료됩니다. 이 정책은 모든 앱에 적용됩니다.

비즈니스 중단을 방지하려면 모든 앱이 최대한 빨리 Google OAuth 인증 절차를 거치는 것이 좋습니다.

# 프로젝트 만들기

[[Google API 콘솔](https://console.cloud.google.com/project?hl=ko)](https://console.cloud.google.com/project?hl=ko)로 이동합니다. **프로젝트 만들기**를 클릭하고 이름을 입력한 다음 **만들기**를 클릭합니다.

**핵심사항:** 결제를 사용 설정한 경우(예: Google Cloud) 새 프로젝트의 결제 계정을 선택해야 합니다.
Google Ads API 사용은 무료이지만 Cloud 프로젝트의 총 개수에 할당량이 있습니다. 또는 무료 프로젝트 할당량이 포함된 새 Google 계정에 가입할 수 있습니다.

# 프로젝트에서 Google Ads API 사용 설정

프로젝트에 Google Ads API를 사용 설정하려면 다음 단계를 따르세요.

1. Google API 콘솔에서 [[API 라이브러리를 엽니다](https://console.cloud.google.com/apis/library?hl=ko)](https://console.cloud.google.com/apis/library?hl=ko). 메시지가 표시되면 프로젝트를 선택하거나 새 프로젝트를 만듭니다. API 라이브러리에는 사용 가능한 모든 API가 제품군 및 인기도별로 분류되어 있습니다.
2. 목록에 Google Ads API가 표시되지 않으면 검색을 사용하여 찾습니다.
3. Google Ads API를 선택한 다음 **사용 설정** 버튼을 클릭합니다.

# 사용자 유형 및 게시 상태 선택

API를 사용 설정한 후에는 프로젝트의 **사용자 유형** 및 **게시 상태**를 지정해야 합니다. 다음 표에는 이러한 설정의 각 조합에 관한 몇 가지 주요 속성과 제한사항이 요약되어 있습니다. 자세한 내용은 [[Google Cloud Platform 문서](https://support.google.com/cloud/answer/10311615?hl=ko)](https://support.google.com/cloud/answer/10311615?hl=ko)를 참고하세요.

| **사용자 유형** | **게시 상태** | **제한사항** |
| --- | --- | --- |
| 내부 | 테스트 | • Google Cloud 조직과 연결된 프로젝트에서만 사용할 수 있습니다.
• OAuth 동의 화면에 나열된 테스트 사용자로 제한되며 최대 100명까지 가능합니다.
• 테스트 사용자는 프로젝트와 연결된 Google Cloud 조직의 내부 사용자여야 합니다.
• 승인은 동의한 시점으로부터 7일 후에 만료됩니다. |
| 외부 | 테스트 | • 모든 프로젝트에서 사용할 수 있습니다.
• OAuth 동의 화면에 나열된 테스트 사용자로 제한되며 최대 100명까지 가능합니다.
• 테스트 사용자는 Google 계정이 있는 모든 사용자일 수 있습니다.
• 승인은 동의한 시점으로부터 7일 후에 만료됩니다. |
| 내부 | 프로덕션 단계 | • Google Cloud 조직과 연결된 프로젝트에서만 사용할 수 있습니다.
• 프로젝트와 연결된 Google Cloud 조직 내의 모든 사용자를 승인할 수 있습니다. |
| 외부 | 프로덕션 단계 | • 모든 프로젝트에서 사용할 수 있습니다.
• Google 계정이 있는 모든 사용자를 승인할 수 있습니다. |

[[Google OAuth 인증](https://support.google.com/cloud/answer/7454865?hl=ko#verification)](https://support.google.com/cloud/answer/7454865?hl=ko#verification)을 완료하지 않으면 프로젝트의 **사용자 유형** 또는 **게시 상태**와 관계없이 다음과 같은 결과가 발생합니다.

- 승인 프로세스 중에 사용자에게 [[확인되지 않은 UI 화면](https://support.google.com/cloud/answer/7454865?hl=ko)](https://support.google.com/cloud/answer/7454865?hl=ko)이 표시됩니다.
- 사용자는 100명으로 제한됩니다.

# OAuth 동의 화면 구성

1. [[동의 화면 페이지](https://console.cloud.google.com/apis/credentials/consent?hl=ko)](https://console.cloud.google.com/apis/credentials/consent?hl=ko)를 열고 페이지 상단의 드롭다운 메뉴에서 프로젝트를 선택합니다.
2. **사용자 유형**을 선택하고 **만들기**를 클릭합니다.
3. 동의 화면 양식을 작성합니다. 필요한 경우 나중에 수정할 수 있습니다. 완료되면 **저장 후 계속**을 클릭합니다.
4. 다음 페이지에서 **범위 추가 또는 삭제**를 클릭합니다.
    - 아래로 스크롤하여 **수동으로 범위 추가** 아래의 필드에 다음을 입력합니다.
        
        ```
        https://www.googleapis.com/auth/adwords
        
        ```
        
    - **테이블에 추가**를 클릭합니다.
    - 프로젝트에서 요청할 다른 범위를 추가한 다음 **업데이트**를 클릭합니다.
    - **저장 후 계속**을 클릭합니다.
5. 프로젝트를 즉시 게시할 계획이 아니라면 테스트에 사용할 각 사용자 계정의 이메일 주소를 추가한 다음 **저장하고 계속**을 클릭합니다.
6. 요약 페이지를 검토하고 **대시보드로 돌아가기**를 클릭합니다.

애플리케이션과 승인 프로세스를 테스트한 후 대시보드로 돌아가 **앱 게시**를 클릭하여 **게시 상태**를 **테스트**에서 **프로덕션**으로 변경할 수 있습니다.

# 앱 유형 선택

Google Ads API에는 데스크톱 또는 웹이라는 두 가지 앱 유형 옵션이 있습니다. 다음 표를 참고하여 빌드하려는 앱에 가장 적합한 유형을 결정하세요.

| **이 앱 유형 선택** | **판단 기준** |
| --- | --- |
| **데스크톱 앱** | • 단일 최상위 관리자 계정을 사용하여 모든 Google Ads 계정을 관리하고 있습니다.
• 초보 사용자이거나 가장 간단한 설정으로 빠르게 시작하려는 경우
• 앱은 한 대의 머신에서만 Google 사용자를 인증합니다. |
| **웹 앱** | • 앱에 Google Ads 계정 데이터에 액세스할 수 있는 권한을 부여할 수 있는 사용자로 인증하려고 합니다.
• 예를 들어 서드 파티 계정을 관리하기 위해 여러 승인 사용자 인증 정보를 쉽게 생성하려고 합니다.
• 앱에 콜백 URL이 필요합니다. 콜백 URL은 [데스크톱 앱](https://developers.google.com/identity/protocols/oauth2/native-app?hl=ko) 흐름에서 지원되지 않습니다. |

**핵심사항:** 서버에서 실행할 앱을 개발하는 경우에도 데스크톱 앱 흐름을 선택할 수 있습니다. 차이점은 OAuth 승인이 로컬에서 완료되는지 원격에서 완료되는지에 있습니다. 데스크톱 흐름에서는 로컬 머신에서 승인을 완료해야 하지만 웹 흐름에서는 Google의 승인 서버에서 승인을 완료할 수 있습니다.

자세한 내용은 [데스크톱 앱](https://developers.google.com/identity/protocols/oauth2/native-app?hl=ko) 또는 [[웹 앱](https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko)](https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko)용 Google Identity Platform OAuth 문서를 참고하세요.

# 클라이언트 ID 및 클라이언트 비밀번호 만들기

앱 유형을 결정한 후 아래 안내에 따라 OAuth2 클라이언트 ID 및 클라이언트 보안 비밀을 생성합니다.

1. [[사용자 인증 정보 페이지](https://console.cloud.google.com/apis/credentials?hl=ko)](https://console.cloud.google.com/apis/credentials?hl=ko)를 엽니다. 이전에 만든 프로젝트를 선택하거나 새 프로젝트를 만듭니다.
2. 사용자 인증 정보 화면에서 **사용자 인증 정보 만들기**를 클릭한 다음 **OAuth 클라이언트 ID**를 선택합니다.
    1. 이전에 이 프로젝트에 OAuth 동의 화면을 구성하지 않은 경우 지금 구성하라는 메시지가 표시됩니다. **동의 화면 구성**을 클릭합니다.
        1. 사용자 유형을 선택하고 **만들기**를 클릭합니다.
        2. 초기 양식을 작성합니다. 필요한 경우 나중에 수정할 수 있습니다. 완료되면 **저장**을 클릭합니다.
    2. 계속하려면 **사용자 인증 정보 > 사용자 인증 정보 만들기 > OAuth 클라이언트 ID**로 돌아갑니다.
3. 사용 사례에 따라 앱 유형으로 **데스크톱 앱** 또는 **웹 애플리케이션**을 선택합니다.
4. 이름을 지정한 다음 **만들기**를 클릭합니다.
5. 클라이언트 유형이 **웹 애플리케이션**인 경우 승인된 리디렉션 URI를 하나 이상 추가합니다.
    
    클라이언트 라이브러리 예시의 기본 구성과 호환되는 로컬 테스트의 경우 **`http://127.0.0.1`**를 사용하세요.
    
    **참고:** 리디렉션 URI에 포트 번호를 추가하여 특정 포트로 사용을 제한할 수 있습니다. 포트를 설정하지 않으면 OAuth 클라이언트가 어떤 포트로든 리디렉션할 수 있습니다.
    
    **데스크톱 앱** 클라이언트의 경우에도 [[루프백 IP 리디렉션](https://developers.google.com/identity/protocols/oauth2/native-app?hl=ko#redirect-uri_loopback)](https://developers.google.com/identity/protocols/oauth2/native-app?hl=ko#redirect-uri_loopback)을 사용하지만 URI는 Cloud 콘솔에서 명시적으로 구성되지 않습니다.
    
6. 확인 페이지에서 **클라이언트 ID** 및 **클라이언트 보안 비밀번호**를 클립보드에 복사합니다. 클라이언트 라이브러리를 구성할 때 필요합니다. 나중에 사용자 인증 정보 페이지로 돌아가 이러한 세부정보를 검색할 수도 있습니다.
    
    ![](https://developers.google.com/static/google-ads/api/images/oauth2-client-id-secret.png?hl=ko)
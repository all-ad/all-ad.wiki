[[구성 요구사항](https://developers.google.com/google-ads/api/docs/get-started/introduction?hl=ko)](https://developers.google.com/google-ads/api/docs/get-started/introduction?hl=ko)을 얻었으면 Google Ads API 호출을 처리할 클라이언트 라이브러리를 설정할 수 있습니다. 각 클라이언트 라이브러리는 다르게 구성되므로 특정 프로그래밍 언어에 링크된 안내를 따르세요.

[[**Java](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#java)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#java)[[.NET](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#.net)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#.net)[[2,399필리핀](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#2,399%ED%95%84%EB%A6%AC%ED%95%80)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#2,399%ED%95%84%EB%A6%AC%ED%95%80)[[Python](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#python)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#python)[[Ruby](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#ruby)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#ruby)[[Perl](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#perl)](https://developers.google.com/google-ads/api/docs/oauth/client-library?hl=ko#perl)**

- [[데스크톱 및 웹 앱 흐름](https://developers.google.com/google-ads/api/docs/client-libs/python/oauth-web?hl=ko)](https://developers.google.com/google-ads/api/docs/client-libs/python/oauth-web?hl=ko)

# 구성 확인

OAuth 설정을 완료하면 클라이언트 라이브러리에 제공된 코드 예 중 하나를 사용하여 Google Ads API를 호출합니다. [**`[GetCampaigns](https://developers.google.com/google-ads/api/docs/get-started/make-first-call?hl=ko)`**](https://developers.google.com/google-ads/api/docs/get-started/make-first-call?hl=ko)와 같은 간단한 예를 선택하여 설정을 확인합니다.

문제가 발생하면 [[문제 해결 가이드](https://developers.google.com/google-ads/api/docs/best-practices/troubleshooting?hl=ko)](https://developers.google.com/google-ads/api/docs/best-practices/troubleshooting?hl=ko)에서 일반적인 문제 디버깅에 관한 팁을 참고하세요.

**OAuth 데스크톱 및 웹 애플리케이션 흐름**

이 가이드에서는 자체 사용자 인증 정보와 [[데스크톱 흐름](https://developers.google.com/identity/protocols/oauth2/native-app?hl=ko)](https://developers.google.com/identity/protocols/oauth2/native-app?hl=ko) 또는 [[웹 흐름](https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko)](https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko)을 사용하여 API 액세스를 위한 OAuth 2.0을 설정하는 방법을 설명합니다. OAuth 2.0 사용자 인증 정보의 허용된 범위를 취소, 삭제 또는 변경해야 하는 경우가 아니라면 이 단계는 한 번만 수행하면 됩니다.

# OAuth 2.0 사용자 인증 정보 만들기

1. 단계에 따라 [[Google Ads API용 Google API 콘솔 프로젝트를 구성](https://developers.google.com/google-ads/api/docs/oauth/cloud-project?hl=ko)](https://developers.google.com/google-ads/api/docs/oauth/cloud-project?hl=ko)합니다.
2. 먼저 **OAuth 클라이언트 다운로드** 아이콘을 클릭한 다음 다음 화면에서 **JSON 다운로드** 버튼을 클릭하여 클라이언트의 JSON 파일을 다운로드합니다.
    
    이제 로컬 파일 **`~/client_secret_XXX.apps.googleusercontent.com.json`**가 생기도록 파일을 홈 디렉터리에 저장합니다 (여기서 XXX는 프로젝트별 값임). 다음 단계에서 이 파일을 사용하여 코드 예시를 실행합니다.
    

# 클라이언트 라이브러리 설정

다음 단계에서는 대화형 코드 예시를 실행하며, 이때 입력을 제공해야 합니다.

1. 터미널에서 [**`[generate_user_credentials](https://github.com/googleads/google-ads-python/blob/HEAD/examples/authentication/generate_user_credentials.py)`**](https://github.com/googleads/google-ads-python/blob/HEAD/examples/authentication/generate_user_credentials.py)코드 예시를 실행합니다. 명령줄 플래그를 사용하여 이전 단계에서 다운로드한 JSON 파일을 전달합니다.
    
    ```
    generate_user_credentials.py \
        --client_secrets_path=${HOME}/client_secret_XXX.apps.googleusercontent.com.json
    
    ```
    
2. 이 코드 예시에서는 앱이 나를 대신하여 Google Ads 계정에 액세스하도록 승인해야 하는 URL을 방문하라는 메시지가 표시됩니다.
    
    ```
    Paste this URL in your browser:
    https://accounts.google.com/o/oauth2/auth?access_type=offline&client_id=****...
    
    ```
    
    시크릿 브라우저 세션 또는 시크릿 창에서 URL로 이동합니다. Google Ads에 액세스하는 데 사용하는 Google 계정으로 로그인합니다. 일반적으로 계정 계층 구조에서 관리해야 하는 모든 계정이 포함된 Google Ads 관리자 계정의 로그인 이메일입니다. OAuth 2.0 동의 화면에서 **계속**을 클릭합니다.
    
    ![](https://developers.google.com/static/google-ads/api/images/oauth2-consent-continue.png?hl=ko)
    
    승인이 완료되었다는 메시지가 표시된 페이지로 이동합니다.
    
    ```
    Your refresh token has been fetched. Check the console output for further instructions.
    
    ```
    
3. 코드 예시를 실행한 콘솔로 돌아갑니다. 코드 예시가 완료되고 새로고침 토큰과 몇 가지 안내가 표시된 후 클라이언트 라이브러리를 구성하는 데 필요한 안내가 표시됩니다.
    
    ```
    Your refresh token is: 1/Yw.........................................
    Add your refresh token to your client library configuration as described here:
    https://developers.google.com/google-ads/api/docs/client-libs/python/configuration
    ```
    

# OAuth [서비스 계정](https://developers.google.com/google-ads/api/docs/oauth/service-accounts?hl=ko) 흐름

이 가이드에서는 [서비스 계정](https://developers.google.com/google-ads/api/docs/oauth/service-accounts?hl=ko)으로 자체 사용자 인증 정보를 사용하여 API 액세스를 위한 OAuth2를 설정하는 방법을 설명합니다. OAuth2 사용자 인증 정보를 취소하거나 삭제하지 않는 한 이 단계는 한 번만 수행하면 됩니다.

# OAuth2 사용자 인증 정보 만들기

**참고:** 이 흐름을 진행하려면 [[Google Workspace](https://workspace.google.com/?hl=ko)](https://workspace.google.com/?hl=ko) 도메인과 도메인의 최고 관리자가 도메인 전체 위임 액세스 권한을 부여한 서비스 계정이 필요합니다.

링크된 안내에 따라 [**서비스 계정 ID 및 *.JSON 파일**](https://developers.google.com/google-ads/api/docs/oauth/service-accounts?hl=ko#service_account_access_setup)을 생성한 후 이 페이지로 돌아옵니다.

# 구성에 비공개 키 JSON 및 명의 도용된 이메일 추가

구성에서 비공개 키 JSON 파일 경로와 명의 도용된 이메일을 설정합니다. **`google-ads.yaml`** 파일, YAML 문자열 또는 **`dict`**을 사용하는 경우 다음을 추가합니다.

```
json_key_file_path:JSON_KEY_FILE_PATH
impersonated_email:IMPERSONATED_EMAIL
```

환경 변수를 사용하는 경우 **`bash`** 구성 또는 환경에 다음을 추가합니다.

```
export GOOGLE_ADS_JSON_KEY_FILE_PATH=JSON_KEY_FILE_PATHexport GOOGLE_ADS_IMPERSONATED_EMAIL=IMPERSONATED_EMAIL
```

**참고:** 구성을 읽을 때 라이브러리는 먼저 OAuth2 데스크톱 또는 웹 앱 흐름의 사용자 인증 정보를 찾고 찾은 경우 이를 사용합니다. 따라서 서비스 계정 인증을 사용하려면 구성에 다른 흐름의 사용자 인증 정보가 *없어야* 합니다.
# 맞춤 전환 변수

[맞춤 전환 변수](https://support.google.com/google-ads/answer/9964350?hl=ko)를 사용하면 클릭 또는 전화 전환과 같이 Google Ads API를 사용하여 가져온 전환에 태그 형식의 추가 정보를 연결할 수 있습니다. 이 정보를 바탕으로 전환에 관한 더 풍부한 데이터를 제공하는 세분화된 보고서를 만들 수 있습니다.

예를 들어 새 파란색 모자 구매 전환을 가져올 때 연결된 두 개의 태그(**`color`** 및 **`status`**, 각각 값은 **`blue`** 및 **`new`**)를 가져올 수도 있습니다. 다음 단계를 따르세요.

1. 필요한 만큼 맞춤 전환 변수를 만듭니다. 각 변수는 하나의 태그에 해당합니다. 따라서 태그 (**`color`** 및 **`status`**)를 두 개 사용하려면 맞춤 변수를 두 개 만들어야 합니다. [**`ConversionCustomVariable`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionCustomVariable?hl=ko)의 필수 입력란은 다음과 같습니다.
    
    **참고:** 필드의 제한사항은 [**`ConversionCustomVariable`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionCustomVariable?hl=ko)를 참고하세요.
    
    - [**`name`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionCustomVariable?hl=ko#name): 변수를 나타냅니다. 이름은 고유해야 합니다.
    - [**`tag`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ConversionCustomVariable?hl=ko#tag): 이 예에서는 태그가 **`color`** 및 **`status`**입니다. 태그는 웹사이트에서 Google Ads로 전환을 전송할 때 [이벤트 스니펫](https://support.google.com/google-ads/answer/9962082?hl=ko#Add&zippy=,conversion-tracking-using-tags-on-your-website)에서 사용됩니다. Google Ads API를 사용하는 경우 다음 단계에 설명된 대로 전환을 가져올 때 맞춤 변수의 리소스 이름을 지정해야 합니다.
2. [**`ClickConversion`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko)와 같은 전환을 가져올 때는 [**`custom_variables`**](https://developers.google.com/google-ads/api/reference/rpc/v19/ClickConversion?hl=ko#custom_variables%5B%5D)를 이전 단계에서 만든 모든 맞춤 변수 목록으로 설정합니다. 각 맞춤 변수의 모든 필드를 설정해야 합니다.
    - [**`conversion_custom_variable`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CustomVariable?hl=ko#conversion_custom_variable): 이전 단계에서 만든 맞춤 변수의 리소스 이름입니다.
    - [**`value`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CustomVariable?hl=ko#conversion_custom_variable): 전환과 연결하려는 태그의 값입니다. 예를 들면 **`blue`** 및 **`new`**입니다.
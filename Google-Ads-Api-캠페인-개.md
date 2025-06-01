[[Google Ads 캠페인](https://support.google.com/google-ads/answer/6304?hl=ko)](https://support.google.com/google-ads/answer/6304?hl=ko)은 예산, 위치 타겟팅, 기타 설정을 공유하는 하나 이상의 광고 그룹 (광고, 키워드, 입찰가)의 집합입니다. 캠페인은 일반적으로 광고주가 제공하는 제품 또는 서비스의 카테고리를 구성하는 데 사용됩니다.

캠페인 수준에서 설정할 수 있는 항목에는 입찰가, 예산, 언어, 위치, Google 네트워크의 배포 등이 있습니다. 대규모 광고주는 일반적으로 서로 다른 위치에 광고를 게재하거나 예산을 달리하여 광고를 게재하기 위해 별도의 광고 캠페인을 만듭니다.

[[클라이언트 라이브러리](https://developers.google.com/google-ads/api/docs/client-libs?hl=ko)](https://developers.google.com/google-ads/api/docs/client-libs?hl=ko)를 사용하는 것이 좋지만 [[REST 엔드포인트로 캠페인을 수정](https://developers.google.com/google-ads/api/rest/reference/rest/v19/customers.campaigns/mutate?hl=ko)](https://developers.google.com/google-ads/api/rest/reference/rest/v19/customers.campaigns/mutate?hl=ko)할 수도 있습니다.

# [캠페인 유형](https://support.google.com/google-ads/answer/2567043?hl=ko)

[캠페인 유형](https://support.google.com/google-ads/answer/2567043?hl=ko)은 Google 광고 네트워크인 Google 검색 네트워크, Google 디스플레이 네트워크, YouTube 네트워크를 중심으로 구분됩니다.

이 네트워크에 Google 사이트, 관련 Google 광고를 게재하는 웹사이트, 기타 게재위치 (예: 모바일 앱) 등 광고가 게재될 수 있는 모든 위치가 포함됩니다.

캠페인별로 캠페인 유형을 선택하여 네트워크를 설정합니다. 이 API는 다음 캠페인 유형을 지원합니다.

- [[디스플레이 네트워크만](https://support.google.com/google-ads/answer/2404190?hl=ko)](https://support.google.com/google-ads/answer/2404190?hl=ko)
- [[검색 네트워크만](https://support.google.com/google-ads/answer/1722047?hl=ko)](https://support.google.com/google-ads/answer/1722047?hl=ko)
- [[검색에서 디스플레이 네트워크 추가](https://support.google.com/google-ads/answer/7193800?hl=ko)](https://support.google.com/google-ads/answer/7193800?hl=ko)

API를 사용하여 다양한 마케팅 목표에 최적화된 캠페인을 만들고 관리할 수 있습니다.

- [[앱 캠페인](https://developers.google.com/google-ads/api/docs/app-campaigns/overview?hl=ko)](https://developers.google.com/google-ads/api/docs/app-campaigns/overview?hl=ko)
- [[통화 전용](https://support.google.com/adspolicy/answer/6130299?hl=ko)](https://support.google.com/adspolicy/answer/6130299?hl=ko)
- [[디맨드젠 캠페인](https://developers.google.com/google-ads/api/docs/demand-gen/overview?hl=ko)](https://developers.google.com/google-ads/api/docs/demand-gen/overview?hl=ko)
- [[실적 최대화 캠페인](https://developers.google.com/google-ads/api/performance-max?hl=ko)](https://developers.google.com/google-ads/api/performance-max?hl=ko)

### Google Ads UI와의 차이점

Google Ads UI의 일부 캠페인 유형(예: [[동영상 캠페인](https://support.google.com/google-ads/answer/6340491?hl=ko)](https://support.google.com/google-ads/answer/6340491?hl=ko))은 API에서 지원되지 않습니다. 동영상 캠페인 측정항목은 API에서 가져올 수 있습니다. 하지만 동영상 캠페인 변형은 API에서 지원되지 않습니다. 이러한 변형에는 일시중지 또는 사용 설정과 같은 간단한 작업과 정렬, 기준 변경, 광고 그룹 추가와 같은 복잡한 작업이 모두 포함됩니다. 하지만 YouTube의 이미지 및 동영상 광고 게재위치에는 [[디맨드젠](https://support.google.com/google-ads/answer/13704860?hl=ko)](https://support.google.com/google-ads/answer/13704860?hl=ko) 및 [[실적 최대화](https://support.google.com/google-ads/answer/13704860?hl=ko)](https://support.google.com/google-ads/answer/13704860?hl=ko)를 사용할 수 있습니다.

### **캠페인 하위유형**

**표준** 및 **모든 기능**과 같은 Google Ads UI의 **캠페인 하위유형**은 UI 사용자가 관련 캠페인 옵션을 찾는 데 도움이 되지만 API의 [**`[Campaign](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko) 객체에는 상응하는 속성이 없습니다.

이 UI 열은 API의 [**`[AdvertisingChannelType](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#advertising_channel_type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#advertising_channel_type) 및 [**`[AdvertisingChannelSubType](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#advertising_channel_sub_type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#advertising_channel_sub_type) 필드와 *유사*하지만 UI에서 이러한 필드와 **캠페인 하위유형** 간에 일대일 매핑은 없습니다.

예를 들어 API를 사용하여 만든 검색 전용 캠페인은 UI 관점에서 항상 **모든 기능** 캠페인입니다.
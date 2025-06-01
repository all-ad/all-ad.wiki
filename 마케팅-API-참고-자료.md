<html>
<body>
<!--StartFragment--><h3><strong>마케팅 API 루트 노드</strong></h3>
<p>Facebook 마케팅 API 루트 노드의 전체 리스트와 각각에 대한 참고 문서 링크입니다. API 아키텍처 백그라운드에서 루트 노드와 각 에지를 호출하는 방법은 <a href="https://developers.facebook.com/docs/graph-api/using-graph-api">그래프 API 사용하기</a>를 참조하세요.</p>
<p>모든 참고 정보에 액세스하려면 Facebook에 로그인해야 합니다.</p>

노드 | 설명
-- | --
/{AD_ACCOUNT_USER_ID} | 광고를 만드는 Facebook 사용자입니다. 각 광고 사용자는 여러 광고 계정에서 역할을 보유할 수 있습니다.
/act_{AD_ACCOUNT_ID} | 광고를 관리하는 비즈니스 기업을 나타냅니다.
/{AD_ID} | 광고에 대한 정보(예: 크리에이티브 요소, 측정 정보)를 포함합니다.
/{AD_CREATIVE_ID} | 이미지, 슬라이드, 컬렉션 또는 동영상 광고의 형식입니다.
/{AD_SET_ID} | 같은 예산, 일정, 입찰, 타게팅을 공유하는 모든 광고를 포함합니다.
/{AD_CAMPAIGN_ID} | 광고 캠페인의 목표를 정의합니다. 하나 이상의 광고 세트를 포함합니다.


<!-- notionvc: 0f79aae6-13eb-4fdc-a310-a34925ed5c6a --><!--EndFragment-->
</body>
</html>### **마케팅 API 루트 노드**

Facebook 마케팅 API 루트 노드의 전체 리스트와 각각에 대한 참고 문서 링크입니다. API 아키텍처 백그라운드에서 루트 노드와 각 에지를 호출하는 방법은 [[그래프 API 사용하기](https://developers.facebook.com/docs/graph-api/using-graph-api)](https://developers.facebook.com/docs/graph-api/using-graph-api)를 참조하세요.

모든 참고 정보에 액세스하려면 Facebook에 로그인해야 합니다.

| **노드** | **설명** |
| --- | --- |
| [`[/{AD_ACCOUNT_USER_ID}](https://developers.facebook.com/docs/marketing-api/reference/ad-account-user)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account-user) | 광고를 만드는 Facebook 사용자입니다. 각 광고 사용자는 여러 광고 계정에서 역할을 보유할 수 있습니다. |
| [`[/act_{AD_ACCOUNT_ID}](https://developers.facebook.com/docs/marketing-api/reference/ad-account)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account) | 광고를 관리하는 비즈니스 기업을 나타냅니다. |
| [`[/{AD_ID}](https://developers.facebook.com/docs/marketing-api/reference/adgroup)`](https://developers.facebook.com/docs/marketing-api/reference/adgroup) | 광고에 대한 정보(예: 크리에이티브 요소, 측정 정보)를 포함합니다. |
| [`[/{AD_CREATIVE_ID}](https://developers.facebook.com/docs/marketing-api/reference/ad-creative)`](https://developers.facebook.com/docs/marketing-api/reference/ad-creative) | 이미지, 슬라이드, 컬렉션 또는 동영상 광고의 형식입니다. |
| [`[/{AD_SET_ID}](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign) | 같은 예산, 일정, 입찰, 타게팅을 공유하는 모든 광고를 포함합니다. |
| [`[/{AD_CAMPAIGN_ID}](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group) | 광고 캠페인의 목표를 정의합니다. 하나 이상의 광고 세트를 포함합니다. |

## **사용자**

### **에지**

| **에지** | **설명** |
| --- | --- |
| [`[/adaccounts](https://developers.facebook.com/docs/graph-api/reference/user/adaccounts)`](https://developers.facebook.com/docs/graph-api/reference/user/adaccounts) | 이 사용자와 관련된 모든 광고 계정입니다. |
| [`[/accounts](https://developers.facebook.com/docs/graph-api/reference/user/accounts/)`](https://developers.facebook.com/docs/graph-api/reference/user/accounts/) | 사용자가 관리하는 모든 페이지 및 장소입니다. |
| [`[/promotable_events](https://developers.facebook.com/docs/graph-api/reference/user/promotable_events/)`](https://developers.facebook.com/docs/graph-api/reference/user/promotable_events/) | 직접 만든 모든 홍보 이벤트 또는 관리자 역할을 맡은 페이지에 속한 홍보 페이지 이벤트입니다. |

## **[광고 계정](https://developers.facebook.com/docs/reference/ads-api/adaccount)**

마케팅 API의 모든 광고 개체 컬렉션은 [광고 계정](https://developers.facebook.com/docs/reference/ads-api/adaccount)에 속합니다.

### **에지**

광고 계정 노드에서 가장 많이 사용하는 에지입니다. 모든 에지가 나와 있는 전체 리스트는 [[광고 계정 에지 참고 자료](https://developers.facebook.com/docs/marketing-api/reference/ad-account#edges)](https://developers.facebook.com/docs/marketing-api/reference/ad-account#edges)를 참조하세요.

| **에지** | **설명** |
| --- | --- |
| [`[/adcreatives](https://developers.facebook.com/docs/marketing-api/reference/ad-account/adcreatives/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/adcreatives/) | 광고의 외형과 콘텐츠를 정의합니다. |
| [`[/adimages](https://developers.facebook.com/docs/marketing-api/reference/ad-account/adimages/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/adimages/) | 광고 크리에이티브에 사용할 이미지 라이브러리입니다. 독립적으로 업로드하고 관리할 수 있습니다. |
| [`[/ads](https://developers.facebook.com/docs/marketing-api/reference/ad-account/ads/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/ads/) | 광고에 대한 데이터(예: 크리에이티브 요소, 측정 정보)입니다. |
| [`[/adsets](https://developers.facebook.com/docs/marketing-api/reference/ad-account/adsets/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/adsets/) | 같은 예산, 일정, 입찰, 타게팅을 공유하는 모든 광고를 포함합니다. |
| [`[/advideos](https://developers.facebook.com/docs/marketing-api/reference/ad-account/advideos/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/advideos/) | 광고 크리에이티브에 사용할 동영상 라이브러리입니다. 독립적으로 업로드하고 관리할 수 있습니다. |
| [`[/campaigns](https://developers.facebook.com/docs/marketing-api/reference/ad-account/campaigns/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/campaigns/) | 캠페인의 목표를 정의하고 하나 이상의 광고 세트를 포함합니다. |
| [`[/customaudiences](https://developers.facebook.com/docs/marketing-api/reference/ad-account/customaudiences)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/customaudiences) | 이 광고 계정에서 소유/공유되는 맞춤 타겟입니다. |
| [`[/insights](https://developers.facebook.com/docs/marketing-api/reference/ad-account/insights/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/insights/) | 인사이트에 대한 인터페이스입니다. 하위 개체에서 결과의 중복을 제거하고, 분류와 비동기식 보고서를 제공합니다. |
| [`[/users](https://developers.facebook.com/docs/marketing-api/reference/ad-account/users/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-account/users/) | 광고 계정과 관련된 사용자 리스트입니다. |

## **광고**

광고 세트가 있는 개별 광고입니다.

### **에지**

광고 노드에서 가장 많이 사용하는 에지입니다. 모든 에지가 나와 있는 전체 리스트는 [[광고 에지 참고 자료](https://developers.facebook.com/docs/marketing-api/reference/adgroup#edges)](https://developers.facebook.com/docs/marketing-api/reference/adgroup#edges)를 참조하세요.

| **에지** | **설명** |
| --- | --- |
| [`[/adcreatives](https://developers.facebook.com/docs/marketing-api/reference/adgroup/adcreatives/)`](https://developers.facebook.com/docs/marketing-api/reference/adgroup/adcreatives/) | 광고의 외형과 콘텐츠를 정의합니다. |
| [`[/insights](https://developers.facebook.com/docs/marketing-api/reference/adgroup/insights/)`](https://developers.facebook.com/docs/marketing-api/reference/adgroup/insights/) | 광고 성과에 대한 인사이트입니다. |
| [`[/leads](https://developers.facebook.com/docs/marketing-api/reference/adgroup/leads/)`](https://developers.facebook.com/docs/marketing-api/reference/adgroup/leads/) | 잠재 고객용 광고와 관련된 모든 잠재 고객입니다. |
| [`[/previews](https://developers.facebook.com/docs/marketing-api/reference/adgroup/previews/)`](https://developers.facebook.com/docs/marketing-api/reference/adgroup/previews/) | 기존 광고에서 광고 미리 보기를 생성합니다. |

## **광고 세트**

광고 세트는 동일한 일일 또는 총 예산, 일정, 입찰 유형, 입찰 정보와 타게팅 데이터를 공유하는 광고 그룹입니다.

### **에지**

광고 세트 노드에서 가장 많이 사용하는 에지입니다. 모든 에지가 나와 있는 전체 리스트는 [[광고 세트 에지 참고 자료](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign)](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign)를 참조하세요.

| **에지** | **설명** |
| --- | --- |
| [`[/activities](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign/activities/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign/activities/) | 광고 세트에 대한 작업 로그입니다. |
| [`[/adcreatives](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign/adcreatives/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign/adcreatives/) | 광고의 콘텐츠와 외형을 정의합니다. |
| [`[/ads](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign/ads/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign/ads/) | 광고에 필요한 데이터(예: 크리에이티브 요소, 측정 정보)입니다. |
| [`[/insights](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign/insights/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign/insights/) | 광고 성과에 대한 인사이트입니다. |

## **광고 캠페인**

캠페인은 광고 계정 내에서 가장 위에 있는 조직 구조이고 광고주에 대해 단일 목표를 나타냅니다.

### **에지**

광고 캠페인 노드에서 가장 많이 사용하는 에지입니다. 모든 에지가 나와 있는 전체 리스트는 [[광고 캠페인 에지 참고 자료](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group)](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group)를 참조하세요.

| **에지** | **설명** |
| --- | --- |
| [`[/ads](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group/ads)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group/ads) | 광고에 필요한 데이터(예: 크리에이티브 요소, 측정 정보)입니다. |
| [`[/adsets](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group) | 같은 예산, 일정, 입찰, 타게팅을 공유하는 모든 광고를 포함합니다. |
| [`[/insights](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group/insights)`](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group/insights) | 광고 성과에 대한 인사이트입니다. |

## **광고 크리에이티브**

레이아웃을 제공하고 광고 내용이 포함된 형식입니다.

### **에지**

광고 크리에이티브 노드에서 가장 많이 사용하는 에지입니다. 모든 에지가 나와 있는 전체 리스트는 [[광고 크리에이티브 에지 참고 자료](https://developers.facebook.com/docs/marketing-api/reference/v23.0#)](https://developers.facebook.com/docs/marketing-api/reference/v23.0#)를 참조하세요.

| **에지** | **설명** |
| --- | --- |
| [`[/previews](https://developers.facebook.com/docs/marketing-api/reference/ad-creative/previews/)`](https://developers.facebook.com/docs/marketing-api/reference/ad-creative/previews/) | 기존 광고 크리에이티브 개체에서 광고 미리 보기를 생성합니다. |
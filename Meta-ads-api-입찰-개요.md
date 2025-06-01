<html>
<body>
<!--StartFragment--><p><em>입찰</em>은 광고가 대상 타겟에 도달하고 <code>optimization_goal</code>에 대한 결과를 제공하는 데 얼마나 가치가 있는지 나타냅니다. <code>bid_amount</code>는 <code>optimization_goal</code>에 따라 특정한 이벤트를 획득하기 위해 지출하고자 하는 금액이며, <code>bid_strategy</code>는 <code>optimization goal</code>에 따라 특정한 이벤트에 대한 지출을 관리하고자 하는 방법입니다.</p>
<p>Facebook 광고 경매에서 Facebook은 <code>bid strategy</code>, <code>bid_amount</code>, <code>optimization_goal</code>을 달성할 확률을 평가하여 <strong>효과적인 입찰가</strong>를 계산함으로써, 결과당 비용 등과 같이 특정 입찰 제약 내에서 <code>optimization_goal</code>을 달성할 가능성이 클 때만 경매에 낙찰되고 광고가 게재되도록 합니다.</p>
<p>제품 서비스를 단순화하기 위한 노력의 일환으로, 광고주가 도달 목표를 더욱 효과적으로 달성하도록 도움을 드리기 위해 도달 및 노출 최적화를 통합했습니다.</p>
<p>API에서 도달 최적화를 선택하면 광고주의 빈도 관리 설정에 따라 <code>optimization_goal</code>에서 '노출수' 값이 반환됩니다.</p>
<p>입찰 및 최적화의 핵심 개념은 다음과 같습니다.</p>
<ul>
<li><a href="https://developers.facebook.com/docs/marketing-api/bidding/overview/bid-strategy"><strong>입찰 전략</strong></a> - 입찰하고자 하는 방식입니다.</li>
<li><a href="https://developers.facebook.com/docs/marketing-api/bidding/overview#opt"><strong>최적화 목표</strong></a> - Facebook에서 광고를 게재할 때 달성하고자 하는 광고 목표입니다.</li>
<li><a href="https://developers.facebook.com/docs/marketing-api/bidding/overview/budgets"><strong>예산</strong></a></li>
<li><a href="https://developers.facebook.com/docs/marketing-api/pacing"><strong>게재 빈도 및 일정</strong></a> - 시간에 따라 광고 예산이 지출되는 방식입니다.</li>
<li><a href="https://developers.facebook.com/docs/marketing-api/bidding/guides/campaign-budget-optimization"><strong>캠페인 예산 최적화</strong></a> - 캠페인의 광고 세트 전반에 걸쳐 캠페인 예산 분배를 최적화하는 방법입니다.</li>
<li><a href="https://developers.facebook.com/docs/marketing-api/bidding-and-optimization/billing-events"><strong>청구 이벤트</strong></a> - 노출, 클릭, 기타 다양한 행동 등 비용을 지불하는 기준이 되는 이벤트입니다.</li>
</ul>
<h2><strong>입찰가 설정</strong></h2>
<p>입찰가를 선택할 때 다음 사항을 참고하세요.</p>
<ul>
<li>실제 가치에 따라 입찰합니다. 즉, 광고 목표를 충분히 고려한 후 목표를 위해 지불할 의사가 있는 최고 금액을 입찰합니다.</li>
<li>수익과 성장 중 어느 쪽에 중점을 둘지 결정합니다.</li>
</ul>
<p>또한 <code>objective</code>와 <code>billing_event</code>도 설정할 수 있지만, 이들 중 어떤 것도 <code>bid_amount</code>나 효과적인 입찰가에 직접적으로 영향을 미치지는 않습니다. <code>bid_amount</code>를 설정하는 경우 결과당 실제 비용은 일반적으로 <a href="https://developers.facebook.com/docs/marketing-api/bidding/overview/bid-strategy"><strong>입찰 전략</strong></a>에 따라 <code>bid_amount</code> 정도이거나 그보다 낮습니다.</p>
<p>예를 들어 일일 고유 조회 1,000회당 약 10.00달러를 지출하려면 다음과 같이 설정하세요.</p>
<ul>
<li>캠페인 <code>objective</code>: <code>APP_INSTALLS</code></li>
<li>광고 세트 <code>optimization_goal</code>: <code>REACH</code></li>
<li>광고 세트 <code>billing_event</code>: <code>IMPRESSIONS</code></li>
</ul>
<p>그러나 <strong>각 앱 설치</strong>에 10달러를 지출하려면 다음 설정을 사용하세요.</p>
<ul>
<li>캠페인 <code>objective</code>: <code>APP_INSTALLS</code></li>
<li>광고 세트 <code>optimization_goal</code>: <code>APP_INSTALLS</code></li>
<li>광고 세트 <code>billing_event</code>: <code>IMPRESSIONS</code></li>
</ul>
<h2><strong>최적화 목표</strong></h2>
<p><strong>참조 문서</strong></p>
<ul>
<li><a href="https://developers.facebook.com/docs/marketing-api/reference/ad-promoted-object">광고 세트, 홍보된 개체</a></li>
<li><a href="https://developers.facebook.com/docs/marketing-api/bidding/guides/campaign-budget-optimization">캠페인 예산 최적화</a></li>
</ul>
<p>Facebook에서 광고를 게재할 때 달성하고자 하는 광고 목표를 정의하세요. Facebook은 <a href="https://developers.facebook.com/docs/marketing-api/reference/ad-campaign">광고 세트</a>의 <code>optimization_goal</code>을 사용하여 광고 게재 대상을 결정합니다. 예를 들어 ￼<code>APP_INSTALLS</code>의 경우 Facebook은 앱을 설치할 가능성이 높은 사람에게 광고를 게재합니다.</p>
<p><code>optimization_goal</code>은 <code>objective</code>와 연결된 목표로 기본 설정됩니다. 예를 들어 <code>objective</code>가 <code>APP_INSTALLS</code>인 경우 <code>optimization_goal</code>의 기본값은 <code>APP_INSTALLS</code>입니다.</p>
<h3><strong>검증</strong></h3>
<p>이러한 오래된 목표는 <a href="https://developers.facebook.com/docs/graph-api/changelog/version17.0#marketing-api">마케팅 API v17.0</a>이 릴리스된 후로 사용 중단됩니다. 새로운 목표와 해당 랜딩 페이지 유형, 최적화 목표 및 홍보 대상을 확인하려면 <a href="https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group#odax-mapping">결과 중심적 광고 경험 매핑 테이블</a>을 참조하세요.</p>
<p>특정 <a href="https://developers.facebook.com/docs/reference/ads-api/adcampaign">캠페인 <code>objectives</code></a>은 특정 광고 세트의 <code>optimization_goal</code>만 지원합니다.</p>

캠페인 목표 | 기본 optimization_goal | 다른 유효한 optimization_goal
-- | -- | --
APP_INSTALLS, 인스턴트 경험 앱 홍보 | APP_INSTALLS | IMPRESSIONS, POST_ENGAGEMENT
APP_INSTALLS, 모바일 앱 홍보 | APP_INSTALLS | OFFSITE_CONVERSIONS, LINK_CLICKS, REACH 및 VALUE
BRAND_AWARENESS | AD_RECALL_LIFT | REACH
CONVERSIONS | OFFSITE_CONVERSIONS | IMPRESSIONS, LINK_CLICKS, POST_ENGAGEMENT, REACH, VALUE, LANDING_PAGE_VIEWS 및 CONVERSATIONS
EVENT_RESPONSES, 이벤트 홍보 | EVENT_RESPONSES | IMPRESSIONS, REACH
EVENT_RESPONSES, 페이지 게시물 홍보 | EVENT_RESPONSES | IMPRESSIONS, POST_ENGAGEMENT, REACH
LEAD_GENERATION | LEAD_GENERATION | QUALITY_LEAD, LINK_CLICKS 및 QUALITY_CALL
LINK_CLICKS | LINK_CLICKS | IMPRESSIONS, POST_ENGAGEMENT, REACH, LANDING_PAGE_VIEWS
LINK_CLICKS, 인스턴트 경험 앱 홍보 | ENGAGED_USERS | APP_INSTALLS, IMPRESSIONS, POST_ENGAGEMENT, REACH
LINK_CLICKS, 모바일 앱 홍보 | LINK_CLICKS | IMPRESSIONS, REACH, OFFSITE_CONVERSIONS
MESSAGES | CONVERSATIONS | IMPRESSIONS, POST_ENGAGEMENT, LEAD_GENERATION 및 LINK_CLICKS
PAGE_LIKES | PAGE_LIKES | IMPRESSIONS, POST_ENGAGEMENT, REACH
POST_ENGAGEMENT | POST_ENGAGEMENT | IMPRESSIONS, REACH 및 LINK_CLICKS
PRODUCT_CATALOG_SALES | OFFSITE_CONVERSIONS 또는 LINK_CLICKS | IMPRESSIONS, POST_ENGAGEMENT, REACH, CONVERSATIONS 및 VALUE
REACH | REACH | IMPRESSIONS
VIDEO_VIEWS | THRUPLAY |  


<!-- notionvc: 04e0475c-5bc1-4a06-a4c7-1c17e973dc64 --><!--EndFragment-->
</body>
</html>*입찰*은 광고가 대상 타겟에 도달하고 `optimization_goal`에 대한 결과를 제공하는 데 얼마나 가치가 있는지 나타냅니다. `bid_amount`는 `optimization_goal`에 따라 특정한 이벤트를 획득하기 위해 지출하고자 하는 금액이며, `bid_strategy`는 `optimization goal`에 따라 특정한 이벤트에 대한 지출을 관리하고자 하는 방법입니다.

Facebook 광고 경매에서 Facebook은 `bid strategy`, `bid_amount`, `optimization_goal`을 달성할 확률을 평가하여 **효과적인 입찰가**를 계산함으로써, 결과당 비용 등과 같이 특정 입찰 제약 내에서 `optimization_goal`을 달성할 가능성이 클 때만 경매에 낙찰되고 광고가 게재되도록 합니다.

제품 서비스를 단순화하기 위한 노력의 일환으로, 광고주가 도달 목표를 더욱 효과적으로 달성하도록 도움을 드리기 위해 도달 및 노출 최적화를 통합했습니다.

API에서 도달 최적화를 선택하면 광고주의 빈도 관리 설정에 따라 `optimization_goal`에서 '노출수' 값이 반환됩니다.

입찰 및 최적화의 핵심 개념은 다음과 같습니다.

- [**[입찰 전략](https://developers.facebook.com/docs/marketing-api/bidding/overview/bid-strategy)**](https://developers.facebook.com/docs/marketing-api/bidding/overview/bid-strategy) - 입찰하고자 하는 방식입니다.
- [**[최적화 목표](https://developers.facebook.com/docs/marketing-api/bidding/overview#opt)**](https://developers.facebook.com/docs/marketing-api/bidding/overview#opt) - Facebook에서 광고를 게재할 때 달성하고자 하는 광고 목표입니다.
- [**[예산](https://developers.facebook.com/docs/marketing-api/bidding/overview/budgets)**](https://developers.facebook.com/docs/marketing-api/bidding/overview/budgets)
- [**[게재 빈도 및 일정](https://developers.facebook.com/docs/marketing-api/pacing)**](https://developers.facebook.com/docs/marketing-api/pacing) - 시간에 따라 광고 예산이 지출되는 방식입니다.
- [**[캠페인 예산 최적화](https://developers.facebook.com/docs/marketing-api/bidding/guides/campaign-budget-optimization)**](https://developers.facebook.com/docs/marketing-api/bidding/guides/campaign-budget-optimization) - 캠페인의 광고 세트 전반에 걸쳐 캠페인 예산 분배를 최적화하는 방법입니다.
- [**[청구 이벤트](https://developers.facebook.com/docs/marketing-api/bidding-and-optimization/billing-events)**](https://developers.facebook.com/docs/marketing-api/bidding-and-optimization/billing-events) - 노출, 클릭, 기타 다양한 행동 등 비용을 지불하는 기준이 되는 이벤트입니다.

## **입찰가 설정**

입찰가를 선택할 때 다음 사항을 참고하세요.

- 실제 가치에 따라 입찰합니다. 즉, 광고 목표를 충분히 고려한 후 목표를 위해 지불할 의사가 있는 최고 금액을 입찰합니다.
- 수익과 성장 중 어느 쪽에 중점을 둘지 결정합니다.

또한 `objective`와 `billing_event`도 설정할 수 있지만, 이들 중 어떤 것도 `bid_amount`나 효과적인 입찰가에 직접적으로 영향을 미치지는 않습니다. `bid_amount`를 설정하는 경우 결과당 실제 비용은 일반적으로 [**[입찰 전략](https://developers.facebook.com/docs/marketing-api/bidding/overview/bid-strategy)**](https://developers.facebook.com/docs/marketing-api/bidding/overview/bid-strategy)에 따라 `bid_amount` 정도이거나 그보다 낮습니다.

예를 들어 일일 고유 조회 1,000회당 약 10.00달러를 지출하려면 다음과 같이 설정하세요.

- 캠페인 `objective`: `APP_INSTALLS`
- 광고 세트 `optimization_goal`: `REACH`
- 광고 세트 `billing_event`: `IMPRESSIONS`

그러나 **각 앱 설치**에 10달러를 지출하려면 다음 설정을 사용하세요.

- 캠페인 `objective`: `APP_INSTALLS`
- 광고 세트 `optimization_goal`: `APP_INSTALLS`
- 광고 세트 `billing_event`: `IMPRESSIONS`

## **최적화 목표**

**참조 문서**

- [[광고 세트, 홍보된 개체](https://developers.facebook.com/docs/marketing-api/reference/ad-promoted-object)](https://developers.facebook.com/docs/marketing-api/reference/ad-promoted-object)
- [[캠페인 예산 최적화](https://developers.facebook.com/docs/marketing-api/bidding/guides/campaign-budget-optimization)](https://developers.facebook.com/docs/marketing-api/bidding/guides/campaign-budget-optimization)

Facebook에서 광고를 게재할 때 달성하고자 하는 광고 목표를 정의하세요. Facebook은 [[광고 세트](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign)](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign)의 `optimization_goal`을 사용하여 광고 게재 대상을 결정합니다. 예를 들어 ￼`APP_INSTALLS`의 경우 Facebook은 앱을 설치할 가능성이 높은 사람에게 광고를 게재합니다.

`optimization_goal`은 `objective`와 연결된 목표로 기본 설정됩니다. 예를 들어 `objective`가 `APP_INSTALLS`인 경우 `optimization_goal`의 기본값은 `APP_INSTALLS`입니다.

### **검증**

이러한 오래된 목표는 [[마케팅 API v17.0](https://developers.facebook.com/docs/graph-api/changelog/version17.0#marketing-api)](https://developers.facebook.com/docs/graph-api/changelog/version17.0#marketing-api)이 릴리스된 후로 사용 중단됩니다. 새로운 목표와 해당 랜딩 페이지 유형, 최적화 목표 및 홍보 대상을 확인하려면 [[결과 중심적 광고 경험 매핑 테이블](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group#odax-mapping)](https://developers.facebook.com/docs/marketing-api/reference/ad-campaign-group#odax-mapping)을 참조하세요.

특정 [캠페인 `objectives`](https://developers.facebook.com/docs/reference/ads-api/adcampaign)은 특정 광고 세트의 `optimization_goal`만 지원합니다.

| **캠페인 목표** | **기본 optimization_goal** | **다른 유효한 optimization_goal** |
| --- | --- | --- |
| `APP_INSTALLS`, 인스턴트 경험 앱 홍보 | `APP_INSTALLS` | `IMPRESSIONS`, `POST_ENGAGEMENT` |
| `APP_INSTALLS`, 모바일 앱 홍보 | `APP_INSTALLS` | `OFFSITE_CONVERSIONS`, `LINK_CLICKS`, `REACH` 및 `VALUE` |
| `BRAND_AWARENESS` | `AD_RECALL_LIFT` | `REACH` |
| `CONVERSIONS` | `OFFSITE_CONVERSIONS` | `IMPRESSIONS`, `LINK_CLICKS`, `POST_ENGAGEMENT`, `REACH`, `VALUE`, `LANDING_PAGE_VIEWS` 및 `CONVERSATIONS` |
| `EVENT_RESPONSES`, 이벤트 홍보 | `EVENT_RESPONSES` | `IMPRESSIONS`, `REACH` |
| `EVENT_RESPONSES`, 페이지 게시물 홍보 | `EVENT_RESPONSES` | `IMPRESSIONS`, `POST_ENGAGEMENT`, `REACH` |
| `LEAD_GENERATION` | `LEAD_GENERATION` | `QUALITY_LEAD`, `LINK_CLICKS` 및 `QUALITY_CALL` |
| `LINK_CLICKS` | `LINK_CLICKS` | `IMPRESSIONS`, `POST_ENGAGEMENT`, `REACH`, `LANDING_PAGE_VIEWS` |
| `LINK_CLICKS`, 인스턴트 경험 앱 홍보 | `ENGAGED_USERS` | `APP_INSTALLS`, `IMPRESSIONS`, `POST_ENGAGEMENT`, `REACH` |
| `LINK_CLICKS`, 모바일 앱 홍보 | `LINK_CLICKS` | `IMPRESSIONS`, `REACH`, `OFFSITE_CONVERSIONS` |
| `MESSAGES` | `CONVERSATIONS` | `IMPRESSIONS`, `POST_ENGAGEMENT`, `LEAD_GENERATION` 및 `LINK_CLICKS` |
| `PAGE_LIKES` | `PAGE_LIKES` | `IMPRESSIONS`, `POST_ENGAGEMENT`, `REACH` |
| `POST_ENGAGEMENT` | `POST_ENGAGEMENT` | `IMPRESSIONS`, `REACH` 및 `LINK_CLICKS` |
| `PRODUCT_CATALOG_SALES` | `OFFSITE_CONVERSIONS` 또는 `LINK_CLICKS` | `IMPRESSIONS`, `POST_ENGAGEMENT`, `REACH`, `CONVERSATIONS` 및 `VALUE` |
| `REACH` | `REACH` | `IMPRESSIONS` |
| `VIDEO_VIEWS` | `THRUPLAY` |  |
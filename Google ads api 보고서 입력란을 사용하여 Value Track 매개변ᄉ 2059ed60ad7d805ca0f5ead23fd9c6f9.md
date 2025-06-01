# 보고서 입력란을 사용하여 Value Track 매개변수 매핑하기

ValueTrack 매개변수는 광고의 방문 페이지 URL에 추가할 수 있는 [URL 매개변수](https://support.google.com/google-ads/answer/6277564?hl=ko)입니다. 이 매개변수는 광고 클릭의 소스에 대한 정보를 수집하며, 광고 클릭에 대한 자세한 정보를 얻고자 하거나 추적을 처음 시작하는 경우에 사용하는 것이 가장 좋습니다.

[자동 태그 추가](https://support.google.com/google-ads/answer/1752125?hl=ko)를 사용 설정하면 모든 URL에 자동으로 Google 클릭 식별자 (GCLID)가 추가되며, 나중에 이 기능을 사용하여 광고 클릭을 보고서의 행에 매핑할 수 있습니다.

ValueTrack 매개변수의 작동 방식에 대한 개요는 [이 가이드](https://support.google.com/google-ads/answer/2375447?hl=ko)를 참조하세요. ValueTrack 매개변수의 전체 목록은 [ValueTrack 매개변수로 추적 설정하기](https://support.google.com/google-ads/answer/6305348?hl=ko)에서 **사용 가능한 ValueTrack 매개변수** 섹션을 참고하세요.

클릭수에 대한 측정항목을 수집하는 또 다른 옵션은 [Google 애널리틱스](https://www.google.com/analytics/?hl=ko) 및 관련 [API](https://developers.google.com/analytics?hl=ko)를 사용하는 것입니다.

Google Ads API 보고에는 ValueTrack 매개변수에 해당하는 필드를 쿼리할 수 있는 리소스와 보기가 있습니다. 그러나 매핑된 필드의 텍스트 값이 반드시 동일한 것은 아닙니다. 예를 들어 **`{matchType}`**가 **`e`** (일치검색의 줄임말)인 경우 [**`ad_group_criterion.keyword.match_type`**](https://developers.google.com/google-ads/api/fields/v19/ad_group_criterion?hl=ko#ad_group_criterion.keyword.match_type)와 같은 상응하는 보고서 필드에 **`EXACT`**가 표시됩니다. 아래 표에 몇 가지 매핑 예시가 나와 있습니다.

# ValueTrack 매개변수가 보고서 입력란에 매핑되는 방식

| **ValueTrack 매개변수** | **보고서 리소스의 필드** | **설명** |
| --- | --- | --- |
| {adgroupid} | [ad_group.id](https://developers.google.com/google-ads/api/fields/v19/ad_group?hl=ko#ad_group.id) | 광고그룹 ID. (계정 또는 캠페인 수준에서 추적 정보를 설정했고 광고를 게재하는 광고그룹을 확인하려는 경우 이 매개변수를 사용합니다.) |
| {adposition} | 다음 조합에 매핑됩니다.
• [click_view.page_number](https://developers.google.com/google-ads/api/fields/v19/click_view?hl=ko#click_view.page_number)
• [segments.slot](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.slot)
현재는 광고의 위치로 매핑되는 필드 (예: '상단', '측면' 등)는 없습니다. | 페이지에서 광고가 게재된 위치로 '1t2'와 같은 값이 지정됩니다. 즉, 페이지 1, 상단, 게재순위 2를 의미합니다. |
| {advanced_booking_window} | [segments.hotel_booking_window_days](https://developers.google.com/google-ads/api/fields/v19/hotel_performance_view?hl=ko#segments.hotel_booking_window_days) | 광고 클릭이 발생한 날짜와 광고 중인 체크인 날짜 사이의 일수입니다 (예: 6월 5일에 클릭한 광고의 경우 '3'이며 체크인 날짜가 6월 8일인 경우 '3'). |
| {campaignid} | [campaign.id](https://developers.google.com/google-ads/api/fields/v19/campaign?hl=ko#campaign.id) | 캠페인 ID. 계정 수준에서 추적 정보를 설정했고 광고를 게재하는 캠페인을 확인하려는 경우 이 매개변수를 사용합니다. |
| {creative} | [ad_group_ad.ad.id](https://developers.google.com/google-ads/api/fields/v19/ad_group_ad?hl=ko#ad_group_ad.ad.id) | 광고의 고유 ID |
| {device} | [segments.device](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.device) | 클릭이 발생한 기기의 유형입니다. |
| {feeditemid} | [feed_item.id](https://developers.google.com/google-ads/api/fields/v19/feed_item?hl=ko#feed_item.id) | 클릭된 피드 기반 광고 확장의 ID입니다. |
| {extensionid} | [asset.id](https://developers.google.com/google-ads/api/fields/v19/asset?hl=ko#asset.id) | 클릭된 확장 소재 기반 광고 확장의 ID입니다. |
| {hotelcenter_id} | [segments.hotel_center_id](https://developers.google.com/google-ads/api/fields/v19/hotel_performance_view?hl=ko#segments.hotel_center_id) | 클릭 시 광고를 생성한 캠페인에 연결된 Hotel Center 계정의 ID입니다. |
| {hotel_id} | [segments.partner_hotel_id](https://developers.google.com/google-ads/api/fields/v19/hotel_performance_view?hl=ko#segments.partner_hotel_id) | 연결된 계정의 호텔 피드에서 생성된 호텔의 호텔 ID |
| {keyword} | [segments.keyword.ad_group_criterion](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.keyword.ad_group_criterion)
텍스트 쿼리는 기준 리소스 이름을 사용하여 찾을 수 있습니다. | 검색 네트워크의 경우 검색어와 일치하는 계정의 키워드입니다. 디스플레이 네트워크의 경우 콘텐츠와 일치하는 계정의 키워드입니다. |
| {loc_interest_ms} | [click_view.area_of_interest.most_specific](https://developers.google.com/google-ads/api/fields/v19/click_view?hl=ko#click_view.area_of_interest.most_specific) | 광고 게재에 도움이 된 관심분야 위치의 ID. ( [GeoTargetConstantService.SuggestedGeoTargetConstants](https://developers.google.com/google-ads/api/reference/rpc/v19/GeoTargetConstantService?hl=ko)를 사용하여 기준 ID를 조회할 수 있습니다.) |
| {loc_physical_ms} | [click_view.location_of_presence.most_specific](https://developers.google.com/google-ads/api/fields/v19/click_view?hl=ko#click_view.location_of_presence.most_specific) | 클릭이 발생한 지리적 위치의 ID. ( [GeoTargetConstantService.SuggestedGeoTargetConstants](https://developers.google.com/google-ads/api/reference/rpc/v19/GeoTargetConstantService?hl=ko)를 사용하여 기준 ID를 조회할 수 있습니다.) |
| {lpurl} | • [ad_group_ad.ad.final_urls](https://developers.google.com/google-ads/api/fields/v19/ad_group_ad?hl=ko#ad_group_ad.ad.final_urls)
• [ad_group_criterion.final_urls](https://developers.google.com/google-ads/api/fields/v19/ad_group_criterion?hl=ko#ad_group_criterion.final_urls) | 최종 URL. 추적 템플릿 시작 부분에 {lpurl}을 추가하는 경우가 아니면 이스케이프 처리됩니다. {lpurl}이 추적 템플릿의 시작 부분에 있지 않은 경우 **`?`**, **`=`**, **`"`**, **`#`**, **`\t`**, **`'`**, **`[space]`** 문자는 이스케이프 처리됩니다. |
| {matchtype} | • [ad_group_criterion.keyword.match_type](https://developers.google.com/google-ads/api/fields/v19/ad_group_criterion?hl=ko#ad_group_criterion.keyword.match_type)
• [feed_item_target.keyword.match_type](https://developers.google.com/google-ads/api/fields/v19/feed_item_target?hl=ko#feed_item_target.keyword.match_type)
• [shared_criterion.keyword.match_type](https://developers.google.com/google-ads/api/fields/v19/shared_criterion?hl=ko#shared_criterion.keyword.match_type)
• [segments.search_term_match_type](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.search_term_match_type) | 광고를 실행한 키워드의 검색 유형입니다. [검색 유형에 대해 자세히 알아보기](https://support.google.com/google-ads/answer/2497836?hl=ko) |
| {merchant_id} | [segments.product_merchant_id](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.product_merchant_id) | 클릭된 쇼핑 광고를 직접 소유한 Google 판매자 센터 계정의 ID입니다. |
| {placement} | • [ad_group_criterion.placement.url](https://developers.google.com/google-ads/api/fields/v19/ad_group_criterion?hl=ko#ad_group_criterion.placement.url)
• [group_placement_view.display_name](https://developers.google.com/google-ads/api/fields/v19/group_placement_view?hl=ko#group_placement_view.display_name) | 광고가 클릭된 콘텐츠 사이트 (키워드 타겟팅 캠페인의 경우) 또는 광고가 클릭된 사이트에 대해 일치하는 게재위치 타겟팅 기준 (게재위치 타겟팅 캠페인의 경우) |
| {product_channel} | [segments.product_channel](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.product_channel) | 클릭된 제품 목록 광고에 표시된 제품이 판매되는 쇼핑 채널의 유형입니다. |
| {product_country} | [segments.product_country](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.product_country) | 클릭된 광고의 제품이 판매되는 국가. |
| {product_id} | [segments.product_item_id](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.product_item_id) | 판매자 센터 데이터 피드에 표시된, 클릭된 광고에 표시된 제품의 ID입니다. |
| {product_language} | [segments.product_language](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.product_language) | 판매자 센터 데이터 피드에 표시된 제품 정보의 언어입니다. |
| {product_partition_id} | [ad_group_criterion.criterion_id](https://developers.google.com/google-ads/api/fields/v19/ad_group_criterion?hl=ko#ad_group_criterion.criterion_id) | 클릭된 제품 광고가 속한 제품 그룹의 고유 ID. |
| {rate_rule_id} | [segments.hotel_rate_rule_id](https://developers.google.com/google-ads/api/fields/v19/hotel_performance_view?hl=ko#segments.hotel_rate_rule_id) | 클릭된 특별 가격의 식별자입니다. 여행 광고주는 특정 사용자 (예: 충성도 높은 회원), 특정 기기(예: 모바일 사용자 할인), 특정 국가에 [조건부 요금](https://developers.google.com/hotels/hotel-prices/dev-guide/fenced-rates?hl=ko)을 적용할 수 있습니다. |
| {store_code} | [segments.product_store_id](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.product_store_id) | 오프라인 쇼핑 채널을 사용하는 캠페인을 사용하면 오프라인 매장의 고유 ID가 표시됩니다. |
| {targetid} | • [ad_group_criterion.criterion_id](https://developers.google.com/google-ads/api/fields/v19/ad_group_criterion?hl=ko#ad_group_criterion.criterion_id)
• [segments.keyword.ad_group_criterion](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.keyword.ad_group_criterion)
• [segments.webpage](https://developers.google.com/google-ads/api/fields/v19/segments?hl=ko#segments.webpage) | 광고를 트리거한 키워드('kwd'), 동적 검색 광고 ('dsa'), 리마케팅 목록 타겟 ('aud')의 ID입니다. 예를 들어 광고그룹에 리마케팅 목록 (기준 ID '456')을 추가하고 키워드 ID '123'을 타겟팅하면 {targetid}가 'kwd-123:aud-456'으로 대체됩니다. |
| {travel_start_day}{travel_start_month}{travel_start_year} | [segments.hotel_check_in_date](https://developers.google.com/google-ads/api/fields/v19/hotel_performance_view?hl=ko#segments.hotel_check_in_date) | 광고에 표시되는 체크인 날짜의 일/월/연도입니다. |
# 기준 측정항목

Google Ads API에서 각 기준 보고서는 별도의 리소스로 표시됩니다. 특별히 필요한 경우가 아니라면 **`*_view`** 리소스에는 **`resource_name`** 필드만 포함됩니다.

기준별 데이터를 가져와야 하는 경우 Google Ads API 클라이언트는 상응하는 **`ad_group_criterion`** 또는 **`campaign_criterion`** 필드를 지정해야 합니다. 이렇게 하면 Google Ads API 클라이언트가 [**`GoogleAdsService.SearchStream`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko#searchstream) 메서드에 대한 동일한 요청에서 **`ad_group_criterion`** 또는 **`campaign_criterion`** 필드와 **`*_view`** 리소스를 요청할 수 있습니다.

# 샘플 쿼리 요청

```
SELECT
  ad_group_criterion.keyword.text,
  ad_group.name,
  campaign.name,
  metrics.impressions,
  metrics.clicks,
  metrics.ctr,
  metrics.average_cpc
FROM keyword_view
WHERE segments.date DURING LAST_30_DAYS

```

특정 기준 유형의 실적 데이터 (측정항목)를 검색하려면 **`FROM`** 절에서 해당 보기 리소스를 지정합니다. 예를 들어 **`FROM`** 절에서 **`keyword_view`**를 사용하고 **`SELECT`** 절에서 일부 **`metrics`** 필드를 사용하여 키워드 측정항목을 가져옵니다.

기준 보기에서 상위 리소스에서 **`customer`**까지 필드를 선택할 수 있습니다. 예를 들어 **`FROM`** **`keyword_view`**을 선택하면 다음 리소스에서 모두 필드를 요청할 수 있습니다.

- **`ad_group_criterion`**
- **`ad_group`**
- **`campaign`**
- **`customer`**

참조 페이지의 **속성 리소스** 행을 확인하여 특정 리소스에 대해 이러한 방식으로 요청할 수 있는 리소스를 확인할 수 있습니다. 예를 들어 **`keyword_view`**의 경우 [참조 페이지](https://developers.google.com/google-ads/api/fields/v19/keyword_view?hl=ko)에서 리소스를 찾을 수 있습니다.
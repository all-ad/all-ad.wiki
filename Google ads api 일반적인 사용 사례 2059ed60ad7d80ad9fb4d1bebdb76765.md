# 일반적인 사용 사례

이제 일반적인 사용 사례인 지난 30일 동안의 계정 실적을 캠페인별로 기기별로 분류하여 요약하는 방법을 살펴보겠습니다. 이 보고서의 쿼리는 다음과 같습니다.

```
SELECT
  campaign.name,
  campaign.status,
  segments.device,
  metrics.impressions,
  metrics.clicks,
  metrics.ctr,
  metrics.average_cpc,
  metrics.cost_micros
FROM campaign
WHERE segments.date DURING LAST_30_DAYS

```

이 요청을 실행하려면 위의 Google Ads 쿼리 언어 문을 [**`GoogleAdsService.SearchStream`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko#searchstream) 인터페이스에 전달합니다.

**핵심사항:** 이 예에서는 기본 HTTP 요청을 교육 방법으로만 보여줍니다. 자체 앱에서 요청을 제출하려면 [클라이언트 라이브러리](https://developers.google.com/google-ads/api/docs/reporting/example?hl=ko#code_samples) 중 하나를 사용하는 것이 좋습니다.

# HTTP 요청 URL

요청은 다음 URL의 Google Ads API 서버에 대한 HTTP POST로 구성됩니다.

```
https://googleads.googleapis.com/v19/customers/{customer_id}/googleAds:searchStream

```

# 전체 HTTP 요청 샘플

다음은 HTTP POST 요청에 포함된 위의 보고서 정의의 전체 예입니다.

```
POST /v19/customers/{customer_id}/googleAds:searchStream HTTP/1.1
Host: googleads.googleapis.com
User-Agent: curl
Content-Type: application/json
Accept: application/json
Authorization: Bearer [Enter OAuth 2.0 access token here]
developer-token: [Enter developerToken here]

Parameters:
{
  "query" : "SELECT campaign.name, campaign.status, segments.device,
                    metrics.impressions, metrics.clicks, metrics.ctr,
                    metrics.average_cpc, metrics.cost_micros
            FROM campaign
            WHERE segments.date DURING LAST_30_DAYS"
}

```

# 코드 샘플

지난 7일 동안의 측정항목이 포함된 캠페인을 검색하는 코드 샘플의 동영상 둘러보기 동영상의 코드 샘플은 Java로 작성되었지만 프로세스는 모든 언어에서 비슷합니다.
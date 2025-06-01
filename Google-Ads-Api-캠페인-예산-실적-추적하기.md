GAQL 쿼리에서 [**`[campaign_budget](https://developers.google.com/google-ads/api/fields/v19/campaign_budget?hl=ko)`**](https://developers.google.com/google-ads/api/fields/v19/campaign_budget?hl=ko)의 측정항목 필드를 선택하여 캠페인 예산의 실적 통계를 가져올 수 있습니다. 기본적으로 모든 통계는 예산 수준(예산당 1행)에서 집계됩니다. 세그먼트 필드가 사용되면 예산당 행이 두 개 이상 표시될 수 있습니다. 자세한 내용은 [[세분화](https://developers.google.com/google-ads/api/docs/concepts/retrieving-objects?hl=ko#segmentation)](https://developers.google.com/google-ads/api/docs/concepts/retrieving-objects?hl=ko#segmentation)를 참고하세요.

다음 GAQL 쿼리는 ID를 기준으로 필터링하여 단일 예산의 전환 실적을 가져옵니다.

```
SELECT
  segments.conversion_action,
  metrics.value_per_conversion
FROM campaign_budget
WHERE campaign_budget.id =campaign_budget_id
```
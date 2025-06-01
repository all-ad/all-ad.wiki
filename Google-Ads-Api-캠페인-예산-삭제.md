예산을 삭제하기 전에 [**`[reference_count](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko#reference_count)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko#reference_count)을 확인하여 [**`[ENABLED](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignStatusEnum.CampaignStatus?hl=ko#enabled)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignStatusEnum.CampaignStatus?hl=ko#enabled) 또는 [**`[PAUSED](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignStatusEnum.CampaignStatus?hl=ko#paused)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignStatusEnum.CampaignStatus?hl=ko#paused) 캠페인에서 예산을 사용하고 있지 않은지 확인합니다. 이 필드가 0보다 크면 예산을 아직 사용 중인 **`ENABLED`** 또는 **`PAUSED`** 캠페인이 있습니다. **`campaign_budget`**를 기본 리소스로 사용하여 측정항목을 검색하여 이 정보를 검색할 수 있습니다. 다음은 ID를 기준으로 필터링된 예산의 참조 수를 나타내는 GAQL 쿼리입니다.

```
SELECT campaign_budget.reference_count
FROM campaign_budget
WHERE campaign_budget.id =campaign_budget_id
```

[**`[CampaignBudget](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko)가 더 이상 사용되지 않고 삭제할 수 있다고 판단되면 캠페인 예산의 리소스 이름을 사용하여 [**`[remove](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudgetOperation?hl=ko#remove)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudgetOperation?hl=ko#remove) 작업을 전송합니다.

캠페인을 삭제하면 해당 캠페인에서 사용 중인 비공유 예산도 삭제됩니다.
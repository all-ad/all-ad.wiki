다음 예에서는 캠페인의 새 평균 일일 예산을 만듭니다.

**핵심사항:** 캠페인 예산은 기본적으로 [[공유 가능](https://developers.google.com/google-ads/api/docs/campaigns/budgets/share-budgets?hl=ko)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/share-budgets?hl=ko)합니다.

[[**P](https://developers.google.com/google-ads/api/docs/campaigns/budgets/create-budgets?hl=ko#php)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/create-budgets?hl=ko#php)[[ython](https://developers.google.com/google-ads/api/docs/campaigns/budgets/create-budgets?hl=ko#python)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/create-budgets?hl=ko#python)**

```
# Create a budget, which can be shared by multiple campaigns.
campaign_budget_operation = client.get_type("CampaignBudgetOperation")
campaign_budget = campaign_budget_operation.create
campaign_budget.name = f"Interplanetary Budget {uuid.uuid4()}"
campaign_budget.delivery_method = (
    client.enums.BudgetDeliveryMethodEnum.STANDARD
)
campaign_budget.amount_micros = 500000

# Add budget.
try:
    campaign_budget_response = (
        campaign_budget_service.mutate_campaign_budgets(
            customer_id=customer_id, operations=[campaign_budget_operation]
        )
    )
except GoogleAdsException as ex:
    handle_googleads_exception(ex)add_campaigns.py

```

# 캠페인 예산 [추천](https://support.google.com/google-ads/answer/3448398?hl=ko)

Google Ads API는 캠페인 예산을 최적화하는 데 도움이 되는 몇 가지 [추천](https://support.google.com/google-ads/answer/3448398?hl=ko) 유형을 제공합니다.

- [**`[CAMPAIGN_BUDGET](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#campaign_budget_recommendation)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#campaign_budget_recommendation)는 예산이 제한된 캠페인의 새 예산 금액을 제안합니다.
- [**`[MOVE_UNUSED_BUDGET](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#move_unused_budget_recommendation)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#move_unused_budget_recommendation)는 한 캠페인의 초과 예산을 예산이 제한된 다른 캠페인으로 재할당할 수 있는 기회를 강조 표시합니다.
- [**`[MARGINAL_ROI_CAMPAIGN_BUDGET](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#marginal_roi_campaign_budget_recommendation)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#marginal_roi_campaign_budget_recommendation)는 예산 조정으로 ROI가 증가할 것으로 예상되는 캠페인의 새 예산 금액을 제안합니다.
- [**`[FORECASTING_CAMPAIGN_BUDGET](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#forecasting_campaign_budget_recommendation)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Recommendation?hl=ko#forecasting_campaign_budget_recommendation)는 향후 예산 제약이 예상되는 캠페인의 새 예산 금액을 제안합니다.

Google Ads API에서 추천을 사용하는 방법에 관한 추가 추천 유형 및 안내는 [[최적화 점수 및 추천](https://developers.google.com/google-ads/api/docs/recommendations?hl=ko)](https://developers.google.com/google-ads/api/docs/recommendations?hl=ko) 가이드를 참고하세요.
예산은 단일 캠페인에 적용하거나 여러 캠페인 간에 [[공유](https://support.google.com/google-ads/answer/2517512?hl=ko)](https://support.google.com/google-ads/answer/2517512?hl=ko)할 수 있습니다.

# 설정

Google Ads API를 사용하여 새 [**`[CampaignBudget](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko)를 [[만들 때](https://developers.google.com/google-ads/api/docs/campaigns/budgets/create-budgets?hl=ko)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/create-budgets?hl=ko) [**`[explicitly_shared](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko#explicitly_shared)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko#explicitly_shared) 필드의 [**`[BoolValue](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf?hl=ko#bool-value)`**](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf?hl=ko#bool-value)와 공유할 수 있는지 지정할 수 있습니다.

- **`true`** (기본값): 여러 캠페인 간에 공유할 수 있습니다.
- **`false`**: 하나의 캠페인에서만 사용할 수 있습니다.

**핵심사항:** 예산을 만든 후에는 **`explicitly_shared`**를 **`true`**에서 **`false`**로 변경할 수 없습니다. 하지만 예산을 사용하는 캠페인에서 실행 중인 [[실험](https://support.google.com/google-ads/answer/2385204?hl=ko)](https://support.google.com/google-ads/answer/2385204?hl=ko)이 없는 경우에만 **`explicitly_shared`**를 **`false`**에서 **`true`**로 변경할 수 있습니다.

명시적으로 공유된 예산은 Google Ads UI의 계정 **공유 라이브러리**에 표시되지만 공유되지 않은 예산은 연결된 캠페인의 **설정** 내에만 표시됩니다.

새 예산이 생성되는 다음 예에서는 **`explicitly_shared`**이 **`true`**로 설정되어 있으므로 예산이 공유됩니다.

[[**P](https://developers.google.com/google-ads/api/docs/campaigns/budgets/share-budgets?hl=ko#php)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/share-budgets?hl=ko#php)[[ython](https://developers.google.com/google-ads/api/docs/campaigns/budgets/share-budgets?hl=ko#python)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/share-budgets?hl=ko#python)**

```
# Create a budget, which can be shared by multiple campaigns.
campaign_budget_operation = client.get_type("CampaignBudgetOperation")
campaign_budget = campaign_budget_operation.create
campaign_budget.name = f"Interplanetary Budget {uuid.uuid4()}"
campaign_budget.delivery_method = (
    client.enums.BudgetDeliveryMethodEnum.STANDARD
)
campaign_budget.amount_micros = 500000
campaign_budget.explicitly_shared = True

# Add budget.
try:
    campaign_budget_response = (
        campaign_budget_service.mutate_campaign_budgets(
            customer_id=customer_id, operations=[campaign_budget_operation]
        )
    )
    campaign_budget_id = campaign_budget_response.results[0].resource_name
    print(f'Budget "{campaign_budget_id}" was created.')
except GoogleAdsException as ex:
    handle_googleads_exception(ex)use_portfolio_bidding_strategy.py

```

# 캠페인 예산이 공유되는지 확인

[**`[campaign_budget.explicitly_shared](https://developers.google.com/google-ads/api/fields/v19/campaign_budget?hl=ko#campaign_budget.explicitly_shared)`**](https://developers.google.com/google-ads/api/fields/v19/campaign_budget?hl=ko#campaign_budget.explicitly_shared) 필드를 검색하여 예산 설정 값을 검색할 수 있습니다. 다음은 예산 ID를 기준으로 필터를 적용하는 [[GAQL](https://developers.google.com/google-ads/api/docs/query/overview?hl=ko)](https://developers.google.com/google-ads/api/docs/query/overview?hl=ko) 쿼리입니다.

```
SELECT campaign_budget.explicitly_shared
FROM campaign_budget
WHERE campaign_budget.id =campaign_budget_id
```
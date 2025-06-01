캠페인에 예산을 할당하거나, 캠페인에서 예산을 연결 해제하거나, 특정 예산에 할당된 캠페인을 검색할 수 있습니다.

# 캠페인에 예산 할당

[**`[CampaignBudgetService](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudgetService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudgetService?hl=ko)를 사용하여 [**`CampaignBudget`**를 만들거나](https://developers.google.com/google-ads/api/docs/campaigns/budgets/create-budgets?hl=ko) [기존 **`CampaignBudget`**를 식별](https://developers.google.com/google-ads/api/docs/campaigns/budgets/share-budgets?hl=ko)한 후에는 후속 [**`[CampaignService](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignService?hl=ko) 호출에서 **`CampaignBudget`**의 [**`[resource_name](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko#resource_name)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko#resource_name) 필드 값을 사용해야 합니다. 예산 생성 작업은 성공했지만 캠페인 할당은 실패하면 고아 예산 (캠페인과 연결되지 않은 예산)이 생성됩니다. 이러한 예산은 재사용하거나 [[삭제](https://developers.google.com/google-ads/api/docs/campaigns/budgets/remove-budgets?hl=ko)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/remove-budgets?hl=ko)하는 것이 좋습니다.

### 새 캠페인

새 캠페인의 경우 [**`[CampaignOperation.create](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignOperation?hl=ko#create)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/[Campaign](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko)Operation?hl=ko#create)에서 [**`Campaign`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko) 객체의 [**`[campaign_budget](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_budget)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_budget) 필드를 예산 리소스 이름으로 설정합니다(아래 코드 예 참고).

[[**자바](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#%EC%9E%90%EB%B0%94)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#%EC%9E%90%EB%B0%94)[[C#](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#c)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#c)[[PHP](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#php)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#php)[[Python](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#python)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#python)[[Ruby](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#ruby)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#ruby)[[Perl](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#perl)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#perl)**

```
# Create campaign.
campaign_operation = client.get_type("CampaignOperation")
campaign = campaign_operation.create
campaign.name = f"Interplanetary Cruise {uuid.uuid4()}"
campaign.advertising_channel_type = (
    client.enums.AdvertisingChannelTypeEnum.SEARCH
)

# Recommendation: Set the campaign to PAUSED when creating it to prevent
# the ads from immediately serving. Set to ENABLED once you've added
# targeting and the ads are ready to serve.
campaign.status = client.enums.CampaignStatusEnum.PAUSED

# Set the bidding strategy and budget.
campaign.manual_cpc = client.get_type("ManualCpc")
campaign.campaign_budget = campaign_budget_response.results[0].resource_name

# Set the campaign network options.
campaign.network_settings.target_google_search = True
campaign.network_settings.target_search_network = True
campaign.network_settings.target_partner_search_network = False
# Enable Display Expansion on Search campaigns. For more details see:
# https://support.google.com/google-ads/answer/7193800
campaign.network_settings.target_content_network = Trueadd_campaigns.py

```

### 기존 캠페인

기존 캠페인의 예산을 교체하려면 [**`[CampaignOperation.update](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignOperation?hl=ko#update)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/[Campaign](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko)Operation?hl=ko#update)에서 [**`Campaign`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko) 객체의 [**`[campaign_budget](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_budget)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_budget) 필드를 설정하려는 다른 캠페인 필드와 함께 기존 예산의 리소스 이름으로 설정합니다. 캠페인은 한 번에 하나의 예산과만 연결할 수 있으므로 캠페인에 할당된 기존 예산이 **`campaign_budget`** 필드에 지정된 예산으로 대체됩니다.

**경고:** 기존 예산을 업데이트하는 것이 좋습니다. 기존 캠페인에 새 캠페인 예산을 만들면 기존 캠페인에 지출된 모든 비용이 무시됩니다. 또한 30일 이내에 일일 예산을 수정하면 [[초과게재](https://support.google.com/google-ads/answer/2393018?hl=ko)](https://support.google.com/google-ads/answer/2393018?hl=ko)가 발생할 수 있습니다. 예를 들어 예산이 10, 000원이라고 가정해 보겠습니다. 10,000원을 지출합니다. 그런 다음 기존 캠페인에 $11의 새 예산을 만듭니다. 즉, 약 21달러를 지출할 수 있습니다. 권장사항에 따라 기존 캠페인의 예산을 11,000원으로 업데이트하면 지출은 약 11,000원이 됩니다.

# 캠페인에서 예산 연결 해제하기

캠페인은 항상 예산과 연결되어야 합니다. 캠페인과 연결된 예산을 변경하여 캠페인에서 예산을 삭제하고 [[다른 예산으로 대체](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#existing-campaign)](https://developers.google.com/google-ads/api/docs/campaigns/budgets/assign-budgets?hl=ko#existing-campaign)할 수 있습니다. 특정 예산을 사용하는 캠페인을 식별하려면 다음 섹션으로 진행하세요.

# 예산에 할당된 캠페인 검색

동일한 예산을 사용하는 캠페인 목록을 가져오면 예산 활용도를 조정하는 데 도움이 될 수 있습니다. 다음 GAQL 쿼리는 지정된 예산 ID의 모든 캠페인을 반환합니다.

```
SELECT campaign.id
FROM campaign
WHERE campaign_budget.id =campaign_budget_id
```
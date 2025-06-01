**포트폴리오 입찰 전략**은 여러 캠페인 간에 공유할 수 있는 목표 중심의 자동화된 입찰 전략이지만 **표준 입찰 전략**은 공유되지 않으며 단일 캠페인에서만 사용할 수 있습니다. 이 API는 두 유형의 전략 생성을 모두 지원합니다. 포트폴리오 입찰 전략은 계정에서 독립형 객체로 생성되는 반면 표준 전략은 캠페인에서 적절한 필드를 설정하여 관리됩니다.

# 포트폴리오 입찰 전략

캠페인에서 [[포트폴리오 입찰 전략](https://support.google.com/google-ads/answer/6263072?hl=ko)](https://support.google.com/google-ads/answer/6263072?hl=ko)을 사용하려면 다음 두 가지 옵션이 있습니다.

1. 기존 [**`[BiddingStrategy](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko)를 사용합니다.
2. [**`[MutateBiddingStrategies](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyService?hl=ko#mutatebiddingstrategies)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyService?hl=ko#mutatebiddingstrategies)를 사용하여 [**`[name](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#name)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#name) 및 [**`[scheme](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#scheme)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#scheme) 필드가 설정된 새 템플릿을 만듭니다. 예를 들어 **`TARGET_SPEND`** 입찰 전략의 경우 [**`[TargetSpend](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetSpend?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetSpend?hl=ko)로 유형이 지정된 새 객체로 [**`[target_spend](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#target_spend)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/[BiddingStrategy](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko)?hl=ko#target_spend) 필드를 설정합니다.

[**`BiddingStrategy`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko)를 선택한 후 캠페인의 [**`[bidding_strategy](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#bidding_strategy)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#bidding_strategy) 필드를 [**`[resource_name](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#resource_name)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#resource_name)로 설정하여 캠페인을 구성합니다.

다음 예는 새 캠페인의 새 포트폴리오 **`TARGET_SPEND`** 입찰 전략을 만드는 방법을 보여줍니다.

[[**P](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#php)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#php)[[ython](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#python)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#python)**

```
# Create a portfolio bidding strategy.
bidding_strategy_operation = client.get_type("BiddingStrategyOperation")
bidding_strategy = bidding_strategy_operation.create
bidding_strategy.name = f"Enhanced CPC {uuid.uuid4()}"
target_spend = bidding_strategy.target_spend
target_spend.cpc_bid_ceiling_micros = 2000000

# Add portfolio bidding strategy.
try:
    bidding_strategy_response = (
        bidding_strategy_service.mutate_bidding_strategies(
            customer_id=customer_id, operations=[bidding_strategy_operation]
        )
    )
    bidding_strategy_id = bidding_strategy_response.results[0].resource_name
    print(f'Created portfolio bidding strategy "{bidding_strategy_id}".')
except GoogleAdsException as ex:
    handle_googleads_exception(ex)use_portfolio_bidding_strategy.py

```

[[**P](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#php)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#php)[[ython](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#python)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#python)**

```
# Create campaign.
campaign_operation = client.get_type("CampaignOperation")
campaign = campaign_operation.create
campaign.name = f"Interplanetary Cruise {uuid.uuid4()}"
campaign.advertising_channel_type = (
    client.enums.AdvertisingChannelTypeEnum.SEARCH
)

# Recommendation: Set the campaign to PAUSED when creating it to prevent the
# ads from immediately serving. Set to ENABLED once you've added targeting
# and the ads are ready to serve.
campaign.status = client.enums.CampaignStatusEnum.PAUSED

# Set the bidding strategy and budget.
campaign.bidding_strategy = bidding_strategy_id
campaign.manual_cpc.enhanced_cpc_enabled = True
campaign.campaign_budget = campaign_budget_id

# Set the campaign network options.
campaign.network_settings.target_google_search = True
campaign.network_settings.target_search_network = True
campaign.network_settings.target_content_network = False
campaign.network_settings.target_partner_search_network = Falseuse_portfolio_bidding_strategy.py

```

# 공유 예산 링크

기존 포트폴리오 입찰 전략을 공유 예산에 [[연결](https://support.google.com/google-ads/answer/11239164?hl=ko)](https://support.google.com/google-ads/answer/11239164?hl=ko)할 수 있습니다. 두 항목이 연결되면 공유 예산은 입찰 전략에 포함된 캠페인에 항상 연결됩니다.

포트폴리오 입찰 전략과 기존 공유 예산만 연결할 수 있습니다. 둘 중 하나를 만들고 즉시 다른 하나와 연결할 수는 없습니다.

[**`[BiddingStrategy](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko)를 [**`[CampaignBudget](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko)와 연결하려면 두 항목을 업데이트하는 [**`[MutateOperation](https://developers.google.com/google-ads/api/reference/rpc/v19/MutateOperation?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/MutateOperation?hl=ko)를 전송하여 입찰 전략의 [**`[aligned_budget_id](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#aligned_campaign_budget_id)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategy?hl=ko#aligned_campaign_budget_id) 필드를 공유 예산의 ID로, 캠페인 예산의 [**`[aligned_bidding_strategy](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko#aligned_bidding_strategy_id)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBudget?hl=ko#aligned_bidding_strategy_id) 필드를 포트폴리오 입찰 전략의 ID로 설정합니다.

# 표준 입찰 전략

캠페인에서 표준 입찰 전략을 사용하려면 다음과 같이 캠페인을 설정하세요.

- [**`[campaign_bidding_strategy](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_bidding_strategy)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#campaign_bidding_strategy) 유니언 필드를 설정하여 사용할 입찰 스킴을 삽입합니다. 따라서 **`TARGET_CPA`** 입찰 전략의 경우 [**`[TargetCpa](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetCpa?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetCpa?hl=ko) 유형의 새 입찰 스킴 객체로 [**`[target_cpa](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#target_cpa)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#target_cpa) 필드를 설정합니다.
- [**`[bidding_strategy](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#bidding_strategy)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#bidding_strategy) 필드는 설정하지 *마세요*.

**참고:** 기존 캠페인의 [**`[bidding_strategy_type](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#bidding_strategy_type)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/Campaign?hl=ko#bidding_strategy_type) 필드는 사용 중인 입찰 스킴만 반영합니다. 직접 수정할 수 없으며 API로 전송되면 무시됩니다.

이 예에서는 새 캠페인을 만들 때 표준 [**`[MAXIMIZE_CONVERSION_VALUE](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyTypeEnum.BiddingStrategyType?hl=ko#maximize_conversion_value)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/BiddingStrategyTypeEnum.BiddingStrategyType?hl=ko#maximize_conversion_value) 입찰 전략을 설정하는 방법을 보여줍니다.

[[**P](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#php)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#php)[[ython](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#python)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/assign-strategies?hl=ko#python)**

```
def create_performance_max_campaign_operation(
    client,
    customer_id,
    brand_guidelines_enabled,
):
    """Creates a MutateOperation that creates a new Performance Max campaign.

    A temporary ID will be assigned to this campaign so that it can
    be referenced by other objects being created in the same Mutate request.

    Args:
        client: an initialized GoogleAdsClient instance.
        customer_id: a client customer ID.
        brand_guidelines_enabled: a boolean value indicating if the campaign is
          enabled for brand guidelines.

    Returns:
        a MutateOperation that creates a campaign.
    """
    mutate_operation = client.get_type("MutateOperation")
    campaign = mutate_operation.campaign_operation.create
    campaign.name = f"Performance Max campaign #{uuid4()}"
    # Set the campaign status as PAUSED. The campaign is the only entity in
    # the mutate request that should have its status set.
    campaign.status = client.enums.CampaignStatusEnum.PAUSED
    # All Performance Max campaigns have an advertising_channel_type of
    # PERFORMANCE_MAX. The advertising_channel_sub_type should not be set.
    campaign.advertising_channel_type = (
        client.enums.AdvertisingChannelTypeEnum.PERFORMANCE_MAX
    )
    # Bidding strategy must be set directly on the campaign.
    # Setting a portfolio bidding strategy by resource name is not supported.
    # Max Conversion and Maximize Conversion Value are the only strategies
    # supported for Performance Max campaigns.
    # An optional ROAS (Return on Advertising Spend) can be set for
    # maximize_conversion_value. The ROAS value must be specified as a ratio in
    # the API. It is calculated by dividing "total value" by "total spend".
    # For more information on Maximize Conversion Value, see the support
    # article: http://support.google.com/google-ads/answer/7684216.
    # A target_roas of 3.5 corresponds to a 350% return on ad spend.
    campaign.bidding_strategy_type = (
        client.enums.BiddingStrategyTypeEnum.MAXIMIZE_CONVERSION_VALUE
    )
    campaign.maximize_conversion_value.target_roas = 3.5

    # Set the Final URL expansion opt out. This flag is specific to
    # Performance Max campaigns. If opted out (True), only the final URLs in
    # the asset group or URLs specified in the advertiser's Google Merchant
    # Center or business data feeds are targeted.
    # If opted in (False), the entire domain will be targeted. For best
    # results, set this value to false to opt in and allow URL expansions. You
    # can optionally add exclusions to limit traffic to parts of your website.
    campaign.url_expansion_opt_out = False

    # Set if the campaign is enabled for brand guidelines. For more information
    # on brand guidelines, see https://support.google.com/google-ads/answer/14934472.
    campaign.brand_guidelines_enabled = brand_guidelines_enabled

    # Assign the resource name with a temporary ID.
    campaign_service = client.get_service("CampaignService")
    campaign.resource_name = campaign_service.campaign_path(
        customer_id, _PERFORMANCE_MAX_CAMPAIGN_TEMPORARY_ID
    )
    # Set the budget using the given budget resource name.
    campaign.campaign_budget = campaign_service.campaign_budget_path(
        customer_id, _BUDGET_TEMPORARY_ID
    )

    # Optional fields
    campaign.start_date = (datetime.now() + timedelta(1)).strftime("%Y%m%d")
    campaign.end_date = (datetime.now() + timedelta(365)).strftime("%Y%m%d")

    return mutate_operationadd_performance_max_campaign.py

```

# 입찰 전략 전환

캠페인의 입찰 전략을 업데이트하려면 [**`[CampaignOperation.update](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignOperation?hl=ko#update)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignOperation?hl=ko#update)에서 앞의 설명과 같이 **`Campaign`** 필드를 설정합니다.
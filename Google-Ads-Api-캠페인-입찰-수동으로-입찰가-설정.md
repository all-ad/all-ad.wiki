입찰가는 캠페인 계층 구조의 여러 수준(캠페인, 광고그룹, 광고그룹 기준)에서 설정할 수 있습니다. 하위 수준에서 설정된 입찰가가 상위 수준에서 설정된 입찰가를 재정의합니다. 예를 들어 캠페인 내 개별 광고 그룹에 설정된 입찰가가 캠페인 수준 입찰 전략의 입찰가를 재정의합니다.

# 입찰가 업데이트

서로 다른 유형의 여러 입찰가를 동시에 설정할 수 있습니다. 예를 들어 [**`[cpc_bid_micros](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupCriterion?hl=ko#cpc_bid_micros)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupCriterion?hl=ko#cpc_bid_micros) 및 [**`[cpm_bid_micros](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupCriterion?hl=ko#cpm_bid_micros)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupCriterion?hl=ko#cpm_bid_micros)를 모두 설정할 수 있지만 선택한 입찰 전략 유형과 관련된 입찰가만 사용됩니다.

입찰가를 업데이트할 때는 업데이트하려는 입찰가만 포함하면 됩니다. 그러면 Google Ads에서 해당 입찰가를 업데이트하지만 다른 입찰가는 변경, 추가 또는 삭제하지 않습니다.

다음 코드 예에서는 기존 광고 그룹의 CPC 입찰가를 업데이트합니다.

[[**P](https://developers.google.com/google-ads/api/docs/campaigns/bidding/set-bids?hl=ko#php)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/set-bids?hl=ko#php)[[ython](https://developers.google.com/google-ads/api/docs/campaigns/bidding/set-bids?hl=ko#python)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/set-bids?hl=ko#python)**

```
def main(client, customer_id, ad_group_id, cpc_bid_micro_amount):
    ad_group_service = client.get_service("AdGroupService")

    # Create ad group operation.
    ad_group_operation = client.get_type("AdGroupOperation")
    ad_group = ad_group_operation.update
    ad_group.resource_name = ad_group_service.ad_group_path(
        customer_id, ad_group_id
    )
    ad_group.status = client.enums.AdGroupStatusEnum.PAUSED
    ad_group.cpc_bid_micros = cpc_bid_micro_amount
    client.copy_from(
        ad_group_operation.update_mask,
        protobuf_helpers.field_mask(None, ad_group._pb),
    )

    # Update the ad group.
    ad_group_response = ad_group_service.mutate_ad_groups(
        customer_id=customer_id, operations=[ad_group_operation]
    )

    print(f"Updated ad group {ad_group_response.results[0].resource_name}.")update_ad_group.py

```

# 입찰가 삭제

입찰가를 삭제하려면 필드를 **`null`**로 업데이트합니다.

# 디스플레이 네트워크 기준 측정기준

디스플레이 네트워크에 게재되는 광고의 경우 광고 그룹 입찰가를 설정할 수 있는 다양한 측정기준이 있습니다. 여러 측정기준에 여러 입찰가가 설정된 경우 [**`[display_custom_bid_dimension](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroup?hl=ko#display_custom_bid_dimension)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroup?hl=ko#display_custom_bid_dimension) 필드를 사용하여 절대 입찰가에 사용해야 하는 [[측정기준](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetingDimensionEnum.TargetingDimension?hl=ko)](https://developers.google.com/google-ads/api/reference/rpc/v19/TargetingDimensionEnum.TargetingDimension?hl=ko)을 지정할 수 있습니다. 검색 네트워크의 광고는 항상 키워드 입찰가를 사용합니다.

기준이 절대 입찰 측정기준에 있지 않을 때 사용할 [[입찰가 조정](https://support.google.com/partners/answer/2947304?hl=ko)](https://support.google.com/partners/answer/2947304?hl=ko)을 설정할 수도 있습니다. 광고 그룹 기준의 [**`[bid_modifier](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupCriterion?hl=ko#bid_modifier)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupCriterion?hl=ko#bid_modifier) 필드를 사용하여 액세스할 수 있습니다.
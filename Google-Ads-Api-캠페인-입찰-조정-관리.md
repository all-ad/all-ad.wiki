**핵심사항:** '입찰가 수정자'와 '입찰가 조정'은 동일한 의미를 지니며 Google Ads UI 및 API에서 상호 교환적으로 사용됩니다.

캠페인 및 광고 그룹 수준의 [[입찰가 조정](https://support.google.com/google-ads/answer/2732132?hl=ko)](https://support.google.com/google-ads/answer/2732132?hl=ko)을 사용하면 Google Ads 캠페인의 입찰가를 더 효과적으로 관리할 수 있으며, 다양한 유형의 기준에 따라 입찰가를 높이거나 낮출 수 있습니다.

Google Ads API 내에서 캠페인 수준 조정은 [**`[CampaignBidModifierService](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBidModifierService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBidModifierService?hl=ko)를 사용하여 액세스할 수 있고 광고 그룹 수준 조정은 [**`[AdGroupBidModifierService](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupBidModifierService?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupBidModifierService?hl=ko)를 사용하여 액세스할 수 있습니다.

**참고:** 입찰가 조정은 타겟팅과 연결할 수 있습니다. 자세한 내용은 [[타겟팅 가이드](https://developers.google.com/google-ads/api/docs/targeting/overview?hl=ko)](https://developers.google.com/google-ads/api/docs/targeting/overview?hl=ko)를 참고하세요.

# 입찰가 조정 추가, 업데이트, 삭제하기

[**`[CampaignBidModifierOperation](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBidModifierOperation?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBidModifierOperation?hl=ko) 또는 [**`[AdGroupBidModifierOperation](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupBidModifierOperation?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupBidModifierOperation?hl=ko) 작업의 **`create`**, **`update`** 또는 **`remove`** 필드를 사용하여 입찰가 조정을 추가, 수정 또는 삭제합니다.

**참고:** 유효한 **`bid_modifier`** 값 범위는 [**`[CampaignBidModifier](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBidModifier?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignBidModifier?hl=ko) 및 [**`[AdGroupBidModifier](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupBidModifier?hl=ko)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupBidModifier?hl=ko) API 문서를 참고하세요.

이 예에서는 새 광고 그룹 수준 모바일 입찰가 조정을 추가하는 방법을 보여줍니다.

[[**P](https://developers.google.com/google-ads/api/docs/campaigns/bidding/manage-bid-modifiers?hl=ko#php)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/manage-bid-modifiers?hl=ko#php)[[ython](https://developers.google.com/google-ads/api/docs/campaigns/bidding/manage-bid-modifiers?hl=ko#python)](https://developers.google.com/google-ads/api/docs/campaigns/bidding/manage-bid-modifiers?hl=ko#python)**

```
def main(client, customer_id, ad_group_id, bid_modifier_value):
    ad_group_service = client.get_service("AdGroupService")
    ad_group_bm_service = client.get_service("AdGroupBidModifierService")

    # Create ad group bid modifier for mobile devices with the specified ad
    # group ID and bid modifier value.
    ad_group_bid_modifier_operation = client.get_type(
        "AdGroupBidModifierOperation"
    )
    ad_group_bid_modifier = ad_group_bid_modifier_operation.create

    # Set the ad group.
    ad_group_bid_modifier.ad_group = ad_group_service.ad_group_path(
        customer_id, ad_group_id
    )

    # Set the bid modifier.
    ad_group_bid_modifier.bid_modifier = bid_modifier_value

    # Sets the device.
    device_enum = client.enums.DeviceEnum
    ad_group_bid_modifier.device.type_ = device_enum.MOBILE

    # Add the ad group bid modifier.
    ad_group_bm_response = ad_group_bm_service.mutate_ad_group_bid_modifiers(
        customer_id=customer_id,
        operations=[ad_group_bid_modifier_operation],
    )add_ad_group_bid_modifier.py

```

# 입찰가 조정 검색

모든 [**`[campaign_bid_modifier](https://developers.google.com/google-ads/api/fields/v19/campaign_bid_modifier?hl=ko)`**](https://developers.google.com/google-ads/api/fields/v19/campaign_bid_modifier?hl=ko) 값을 찾아 기존 캠페인 수준 입찰가 조정을 검색할 수 있습니다. 광고 그룹 수준에서 [**`[ad_group_bid_modifier](https://developers.google.com/google-ads/api/fields/v19/ad_group_bid_modifier?hl=ko)`**](https://developers.google.com/google-ads/api/fields/v19/ad_group_bid_modifier?hl=ko)를 검색합니다. 다음은 특정 광고 그룹과 관련된 계정의 모든 입찰가 수정자를 가져오는 GAQL 쿼리입니다.

```
SELECT
  campaign.id,
  ad_group.id,
  ad_group_bid_modifier.bid_modifier,
  ad_group_bid_modifier.criterion_id
FROM ad_group_bid_modifier
WHERE ad_group.id =ad_group_id
```

**참고:** 위 예시에서 **`WHERE`** 절을 조정하면 단일 API 호출에서 여러 수준의 입찰가 수정자를 가져올 수 있습니다. 예를 들어 캠페인의 모든 입찰가 조정자를 검색하려면 **`ad_group.id`** 대신 **`campaign.id`**를 필터링합니다. 또는 **`WHERE`** 절을 완전히 생략하여 전체 계정에서 모든 입찰가 수정자를 검색할 수도 있습니다.
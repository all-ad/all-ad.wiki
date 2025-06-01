[[입찰 전략의 상태](https://support.google.com/google-ads/answer/6263057?hl=ko)](https://support.google.com/google-ads/answer/6263057?hl=ko)는 임의의 시점에 입찰 전략의 상태를 나타냅니다. **`ENABLED`** 상태는 문제 없이 활성 상태인 전략을 나타냅니다. 다른 값은 자동 입찰 전략이 여전히 학습 중인지 또는 구성이 잘못되었는지 나타낼 수 있습니다.

상태 코드 및 의미의 전체 목록은 [**`[bidding_strategy_system_status](https://developers.google.com/google-ads/api/fields/v19/campaign?hl=ko#campaign.bidding_strategy_system_status)`**](https://developers.google.com/google-ads/api/fields/v19/campaign?hl=ko#[campaign](https://developers.google.com/google-ads/api/fields/v19/campaign?hl=ko).bidding_strategy_system_status)를 참고하세요.

# 캠페인의 입찰 전략 상태 읽기

API는 표준 및 포트폴리오 입찰 전략의 상태를 모두 노출하지만 현재 [**`campaign`**](https://developers.google.com/google-ads/api/fields/v19/campaign?hl=ko) 리소스에만 노출되므로 포트폴리오 전략의 상태는 이를 사용하는 특정 캠페인을 쿼리하여 확인해야 합니다.

입찰 전략의 상태는 캠페인 속성이며 다음과 유사한 쿼리로 가져올 수 있습니다. 쿼리에 적절한 **`WHERE`** 절을 추가하여 특정 **`bidding_strategy_system_status`** 값을 필터링할 수 있습니다.

```
SELECT
  campaign.name,
  campaign.status,
  campaign.bidding_strategy_system_status
FROM campaign
```
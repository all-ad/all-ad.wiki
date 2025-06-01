# 라벨

라벨을 사용하면 캠페인, 광고 그룹, 광고, 키워드를 분류하고 이러한 카테고리를 사용하여 다양한 방법으로 워크플로를 간소화할 수 있습니다.

이 가이드에서는 다음 작업을 수행하는 데 필요한 단계를 설명합니다.

- [**`LabelService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/LabelService?hl=ko)를 사용하여 프로그래매틱 방식으로 라벨을 만듭니다.
- [**`CampaignLabelService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignLabelService?hl=ko) 요청을 사용하여 캠페인에 라벨을 할당합니다.
- [**`GoogleAdsService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko) 쿼리를 사용하여 라벨별로 보고서 결과를 검색하고 필터링합니다.

이 가이드에서는 캠페인에 중점을 두지만 광고 그룹, 광고, 키워드에도 동일한 접근 방식을 사용할 수 있습니다. API는 관리자 계정에서 하위 계정에 라벨을 할당할 수 있는 [**`CustomerLabelService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CustomerLabelService?hl=ko)도 제공합니다.

# 사용 사례

[라벨](https://support.google.com/google-ads/answer/2475865?hl=ko)을 사용하는 일반적인 시나리오는 다음과 같습니다.

- 계정에 연중 특정 기간에만 사용 설정하는 캠페인이 있으며 이러한 캠페인을 보고서에 쉽게 포함하거나 제외하려고 합니다.
- 광고 그룹에 새 키워드 세트를 추가했으며 이 키워드의 통계를 광고 그룹의 다른 키워드와 비교하려고 합니다.
- Google Ads 계정의 사용자가 각각 캠페인의 하위 집합을 관리하고 있으며 각 사용자의 캠페인 집합을 식별할 방법을 찾고 있습니다.
- 앱에서 특정 객체의 상태를 표시해야 합니다.

# 라벨 만들기

[**`TextLabel`**](https://developers.google.com/google-ads/api/reference/rpc/v19/TextLabel?hl=ko) 객체로 라벨을 만듭니다.

1. **`TextLabel`** 인스턴스를 만듭니다.
2. 이 **`TextLabel`**의 배경 색상을 설정합니다.
3. 설명 필드를 사용하여 이 **`TextLabel`**의 텍스트를 입력합니다.
4. **`TextLabel`**를 **`LabelOperation`**로 래핑하고 [**`LabelService.MutateLabels`**](https://developers.google.com/google-ads/api/reference/rpc/v19/LabelService?hl=ko#mutatelabels)로 전송합니다.

나중에 쿼리할 수 있도록 새 라벨의 ID를 기록해 둡니다. ID는 [**`MutateLabelsResponse`**](https://developers.google.com/google-ads/api/reference/rpc/v19/MutateLabelsResponse?hl=ko)에서 반환된 [**`MutateLabelResults`**](https://developers.google.com/google-ads/api/reference/rpc/v19/MutateLabelResult?hl=ko)의 **`resource_name`** 필드에 삽입됩니다.

[**`LabelService.GetLabel`**](https://developers.google.com/google-ads/api/reference/rpc/v19/LabelService?hl=ko) 요청 또는 [**`GoogleAdsService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko) **`Search`** 또는 **`SearchStream`** 요청을 사용하여 ID를 검색할 수도 있습니다.

# 라벨 할당

캠페인, 고객, 광고 그룹, 기준 또는 광고에 라벨을 할당할 수 있습니다. 적절한 서비스에서 **`Mutate`** 작업을 사용하여 라벨을 할당합니다.

예를 들어 캠페인에 라벨을 할당하려면 하나 이상의 [**`CampaignLabelOperation`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignLabelOperation?hl=ko)를 [**`CampaignLabelService.MutateCampaignLabels`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignLabelService?hl=ko)에 전달합니다. 각 **`CampaignLabelOperation`**에는 다음 필드가 포함된 [**`CampaignLabel`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CampaignLabel?hl=ko) 인스턴스가 포함됩니다.

- **`label`**: 라벨의 ID
- **`campaign`**: 캠페인의 ID

라벨-캠페인 쌍마다 **`CampaignLabel`** 인스턴스를 만듭니다. **`create`** 연산을 사용하여 **`CampaignLabelOperation`**로 래핑하고 **`CampaignService.MutateCampaignLabels`**로 전송합니다.

### 캠페인 라벨 추가

다음은 캠페인 목록에 캠페인 라벨을 추가하는 방법을 보여주는 코드 예입니다.

[**자바](https://developers.google.com/google-ads/api/docs/reporting/labels?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/reporting/labels?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/reporting/labels?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/reporting/labels?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/reporting/labels?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/reporting/labels?hl=ko#perl)**

```
def main(client, customer_id, label_id, campaign_ids):
    """This code example adds a campaign label to a list of campaigns.

    Args:
        client: An initialized GoogleAdsClient instance.
        customer_id: A client customer ID str.
        label_id: The ID of the label to attach to campaigns.
        campaign_ids: A list of campaign IDs to which the label will be added.
    """

    # Get an instance of CampaignLabelService client.
    campaign_label_service = client.get_service("CampaignLabelService")
    campaign_service = client.get_service("CampaignService")
    label_service = client.get_service("LabelService")

    # Build the resource name of the label to be added across the campaigns.
    label_resource_name = label_service.label_path(customer_id, label_id)

    operations = []

    for campaign_id in campaign_ids:
        campaign_resource_name = campaign_service.campaign_path(
            customer_id, campaign_id
        )
        campaign_label_operation = client.get_type("CampaignLabelOperation")

        campaign_label = campaign_label_operation.create
        campaign_label.campaign = campaign_resource_name
        campaign_label.label = label_resource_name
        operations.append(campaign_label_operation)

    response = campaign_label_service.mutate_campaign_labels(
        customer_id=customer_id, operations=operations
    )
    print(f"Added {len(response.results)} campaign labels:")
    for result in response.results:
        print(result.resource_name)add_campaign_labels.py

```

# 라벨을 사용하여 객체 검색

캠페인에 라벨을 할당한 후 [라벨 필드](https://developers.google.com/google-ads/api/fields/v19/label?hl=ko)를 사용하여 ID별로 객체를 검색할 수 있습니다.

적절한 [GAQL](https://developers.google.com/google-ads/api/docs/query/overview?hl=ko) 쿼리를 [**`GoogleAdsService`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko) **`Search`** 또는 **`SearchStream`** 요청에 전달합니다. 예를 들어 다음 쿼리는 세 개의 라벨 ID 중 하나와 연결된 각 캠페인의 ID, 이름, 라벨을 반환합니다.

```
SELECT
  campaign.id,
  campaign.name,
  label.id,
  label.name
FROM campaign_label
WHERElabel.id IN (123456, 789012, 345678)

```

라벨 이름이 아닌 라벨 ID로만 필터링할 수 있습니다. 라벨 이름에서 라벨 ID를 가져오려면 다음 쿼리를 사용하면 됩니다.

```
SELECT
  label.id,
  label.name
FROM label
WHERE label.name = "LABEL_NAME"

```

# 고객에게 적용된 라벨 검색

[관리자 계정의 계정 계층 구조를 가져올 때](https://developers.google.com/google-ads/api/docs/account-management/get-account-hierarchy?hl=ko) [**`CustomerClient`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CustomerClient?hl=ko) 객체에서 [**`applied_labels`**](https://developers.google.com/google-ads/api/reference/rpc/v19/CustomerClient?hl=ko#applied_labels%5B%5D) 필드를 요청하여 하위 고객 계정에 적용된 라벨 목록을 검색할 수 있습니다. 이 필드는 API를 호출하는 고객이 소유한 라벨만 검색합니다.

# 보고서에서 라벨 사용하기

### 라벨 보고

[라벨](https://developers.google.com/google-ads/api/fields/v19/label?hl=ko) 보고서 리소스는 계정에 정의된 라벨에 관한 세부정보를 반환합니다. 세부정보에는 이름, ID, 리소스 이름, 상태, 배경 색상, 설명, 라벨 소유자를 나타내는 [고객](https://developers.google.com/google-ads/api/fields/v19/customer?hl=ko) 리소스가 포함됩니다.

### 측정항목이 포함된 보고서

[광고그룹](https://developers.google.com/google-ads/api/fields/v19/ad_group?hl=ko) 및 [캠페인](https://developers.google.com/google-ads/api/fields/v19/campaign?hl=ko) 보고서 보기에는 **`labels`** 필드가 포함되어 있습니다. 보고 서비스는 라벨 리소스 이름을 **`customers/{customer_id}/labels/{label_id}`** 형식으로 반환합니다. 예를 들어 리소스 이름 **`customers/123456789/labels/012345`**는 ID가 **`123456789`**인 계정에서 ID가 **`012345`**인 라벨을 참조합니다.

### 측정항목이 없는 보고서

다음 보고서 리소스 각각을 사용하여 리소스와 라벨 간의 관계를 찾을 수 있습니다.

- [광고 그룹 광고 라벨](https://developers.google.com/google-ads/api/fields/v19/ad_group_ad_label?hl=ko)
- [광고 그룹 기준 라벨](https://developers.google.com/google-ads/api/fields/v19/ad_group_criterion_label?hl=ko)
- [광고 그룹 라벨](https://developers.google.com/google-ads/api/fields/v19/ad_group_label?hl=ko)
- [캠페인 라벨](https://developers.google.com/google-ads/api/fields/v19/campaign_label?hl=ko)
- [고객 라벨](https://developers.google.com/google-ads/api/fields/v19/customer_label?hl=ko)

숫자 비교 연산자 또는 **`BETWEEN`**, **`IS NULL`**, **`IS NOT NULL`**, **`IN`**, **`NOT IN`** 연산자를 사용하여 **`label.id`** 필드를 비교하여 위의 보고서 결과를 필터링할 수 있습니다.

예를 들어 다음과 같이 특정 라벨 ID가 있는 모든 캠페인을 가져올 수 있습니다.

```
SELECT
  campaign.id,
  campaign.name,
  label.id,
  label.name
FROM campaign_label
WHERE label.id =LABEL_IDORDER BY campaign.id
```
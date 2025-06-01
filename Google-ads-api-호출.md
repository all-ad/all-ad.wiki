클라이언트 라이브러리는 [[PyPI](https://pypi.org/project/google-ads/)](https://pypi.org/project/google-ads/)에 배포되며 다음과 같이 [**`[pip](https://pip.pypa.io/en/stable/installing)`**](https://pip.pypa.io/en/stable/installing) 명령어를 사용하여 설치할 수 있습니다.

```
python -m pip install google-ads==21.3.0
```

GitHub 저장소에서 [**`[google-ads.yaml](https://github.com/googleads/google-ads-python/blob/HEAD/google-ads.yaml)`**](https://github.com/googleads/google-ads-python/blob/HEAD/google-ads.yaml) 파일의 사본을 만들고 사용자 인증 정보를 포함하도록 수정합니다.

```
developer_token: INSERT_DEVELOPER_TOKEN_HERE
login_customer_id: INSERT_LOGIN_CUSTOMER_ID_HERE
json_key_file_path: JSON_KEY_FILE_PATH_HERE

```

**`GoogleAdsClient.load_from_storage`** 메서드를 호출하여 **`GoogleAdsClient`** 인스턴스를 만듭니다. **`google-ads.yaml`**의 경로를 메서드에 문자열로 전달합니다.

```
from google.ads.googleads.client import GoogleAdsClient
client = GoogleAdsClient.load_from_storage("path/to/google-ads.yaml")

```

그런 다음 [**`[GoogleAdsService.SearchStream](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko#searchstream)`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsService?hl=ko#searchstream) 메서드를 사용하여 캠페인 [보고](https://developers.google.com/google-ads/api/docs/reporting/overview?hl=ko)서를 실행하여 계정의 캠페인을 가져옵니다. 이 가이드에서는 [보고](https://developers.google.com/google-ads/api/docs/reporting/overview?hl=ko)에 관한 세부정보를 다루지 않습니다.

```
def main(client, customer_id):
    ga_service = client.get_service("GoogleAdsService")

    query = """
        SELECT
          campaign.id,
          campaign.name
        FROM campaign
        ORDER BY campaign.id"""

    # Issues a search request using streaming.
    stream = ga_service.search_stream(customer_id=customer_id, query=query)

    for batch in stream:
        for row in batch.results:
            print(
                f"Campaign with ID {row.campaign.id} and name "
                f'"{row.campaign.name}" was found.'
            )
```
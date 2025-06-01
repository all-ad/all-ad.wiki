개요
Google Ads API는 대규모 또는 복잡한 Google Ads 계정 및 캠페인을 관리하는 데 사용되는 Google Ads의 프로그래매틱 인터페이스입니다. 고객 수준에서 키워드 수준까지 계정을 관리하는 소프트웨어를 구축할 수 있습니다. 일반적인 사용 사례는 다음과 같습니다.

. 자동 계정 관리
. 맞춤 보고서
. 인벤토리에 기반한 광고 관리
. 스마트 자동 입찰 전략 관리


API 호출 

이 가이드에서는 이전 단계에서 구성된 몇 가지 기본 설정이 필요합니다. 아직 시작하지 않았다면 소개로 시작합니다.

API 호출

클라이언트 라이브러리는 PyPI에 배포되며 다음과 같이 pip 명령어를 사용하여 설치할 수 있습니다.
python -m pip install google-ads==21.3.0

GitHub 저장소에서 google-ads.yaml 파일의 사본을 만들고 사용자 인증 정보를 포함하도록 수정합니다.
developer_token: INSERT_DEVELOPER_TOKEN_HERE
login_customer_id: INSERT_LOGIN_CUSTOMER_ID_HERE
json_key_file_path: JSON_KEY_FILE_PATH_HERE

그런 다음 GoogleAdsService.SearchStream 메서드를 사용하여 캠페인 보고서를 실행하여 계정의 캠페인을 가져옵니다. 이 가이드에서는 보고에 관한 세부정보를 다루지 않습니다.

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


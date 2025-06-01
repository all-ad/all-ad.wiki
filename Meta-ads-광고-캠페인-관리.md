마케팅 API를 통해 광고 캠페인을 관리하는 데는 캠페인 설정 수정, 캠페인 일시 중단 및 다시 시작, 캠페인 삭제와 같은 여러 가지 주요 작업이 필요합니다.

## **광고 캠페인 수정**

기존 광고 캠페인을 업데이트하려면 `/<CAMPAIGN_ID>` 엔드포인트로 `POST` 요청을 보내세요. 캠페인 목표, 예산, 타게팅 속성을 포함한 여러 가지 설정을 변경할 수 있습니다.

**API 요청 예시:**

```
curl -X POST \
  https://graph.facebook.com/v23.0/<CAMPAIGN_ID> \
  -F 'objective=CONVERSIONS' \
  -F 'daily_budget=2000' \
  -F 'status=ACTIVE' \
  -F 'access_token=<ACCESS_TOKEN>'
```

## **광고 캠페인 일시 중단**

캠페인을 일시적으로 중단하면 캠페인을 완전히 삭제하지 않고 전략을 다시 평가하는 데 도움이 될 수 있습니다. 캠페인을 일시 중단하려면 상태를 `PAUSED`로 업데이트하세요.

**API 요청 예시:**

```
curl -X POST \
  https://graph.facebook.com/v23.0/<CAMPAIGN_ID> \
  -F 'status=PAUSED' \
  -F 'access_token=<ACCESS_TOKEN>'
```

캠페인을 다시 시작하려면 상태를 `ACTIVE`로 다시 설정하면 됩니다.

## **광고 캠페인 보관**

캠페인을 일시적으로 중단하려면 삭제하는 대신 보관하세요. 이를 위해서는 상태 매개변수를 `ARCHIVED`로 설정하고 `/<CAMPAIGN_ID>` 엔드포인트로 `POST` 요청을 보냅니다.

**API 요청 예시**

```

curl -X POST \
  https://graph.facebook.com/v23.0/<CAMPAIGN_ID> \
  -F 'status=ARCHIVED \
  -F 'access_token=<ACCESS_TOKEN>'
```

캠페인을 보관하면 게재가 중단되지만 상태를 다시 `ACTIVE`로 변경하면 쉽게 복원할 수 있습니다.

## **광고 캠페인 삭제**

캠페인을 영구적으로 삭제하려면 `/<CAMPAIGN_ID>` 엔드포인트로 `DELETE` 요청을 보내세요.

이 작업은 되돌릴 수 없으므로 캠페인을 삭제할 때는 신중을 기하세요. 의도치 않은 데이터 손실을 피하려면 삭제하기 전에 항상 캠페인 ID를 다시 한 번 확인하세요.

**API 요청 예시**

```
curl -X DELETE \
  https://graph.facebook.com/v23.0/<CAMPAIGN_ID> \
  -F 'access_token=<ACCESS_TOKEN>'
```
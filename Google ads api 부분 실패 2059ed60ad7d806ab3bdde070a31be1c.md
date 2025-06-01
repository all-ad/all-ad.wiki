# 부분 실패

Google Ads API에서는 유효한 작업을 커밋하고 실패한 작업은 오류를 반환하도록 요청할 수 있습니다. 부분 실패라고 하는 이 기능을 사용하면 실패한 작업을 나중에 별도로 처리할 수 있습니다. 이 메서드는 많은 Google Ads API 서비스의 get 이외 메서드에서 사용할 수 있습니다.

**핵심사항:** 일부 서비스는 부분 실패 모드를 지원하지 않습니다. 지정된 메서드가 **`partial_failure`** 필드가 있는 요청을 수락하면 메서드가 이 모드를 지원한다는 의미입니다. 예를 들어 [AdGroupService](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupService?hl=ko)의 [**`MutateAdGroups`**](https://developers.google.com/google-ads/api/reference/rpc/v19/AdGroupService?hl=ko#mutateadgroups) 메서드는 **`partial_failure`**이 포함된 [**`MutateAdGroupsRequest`**](https://developers.google.com/google-ads/api/reference/rpc/v19/MutateAdGroupsRequest?hl=ko)를 허용합니다. 즉, **`MutateAdGroups`** 메서드는 부분 실패를 지원합니다.

# 기술 세부정보

이 기능을 사용하려면 사용하려는 메서드의 **`partialFailure`** 매개변수를 설정합니다. 이는 클라이언트 라이브러리마다 약간 다를 수 있습니다. 예를 들어 **`MutateAdGroups`**를 사용하여 요청을 보낼 때 이 기능을 사용 설정하려면 다음을 실행합니다.

[**자바](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#perl)**

```
mutate_ad_groups(customer_id, operations, partial_failure=True)
```

서비스는 오류가 없었던 작업을 실행합니다. 성공한 작업의 결과와 실패한 작업의 오류를 반환합니다.

# 사용

계정에 광고 그룹을 추가해야 하는데 일부 광고 그룹에 문제가 있다고 가정해 보겠습니다. 유효한 광고 그룹을 만들고 싶지만 실패한 광고 그룹이 오류와 함께 반환됩니다.

### 작업 만들기 및 API 호출

수정 작업을 만들고 평소와 같이 API를 호출합니다.

[**자바](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#perl)**

```
def create_ad_groups(client, customer_id, campaign_id):
    """Creates three Ad Groups, two of which intentionally generate errors.

    Args:
        client: An initialized GoogleAdsClient instance.
        customer_id: A valid customer account ID.
        campaign_id: The ID for a campaign to create Ad Groups under.

    Returns: A MutateAdGroupsResponse message instance.
    """
    ad_group_service = client.get_service("AdGroupService")
    campaign_service = client.get_service("CampaignService")
    resource_name = campaign_service.campaign_path(customer_id, campaign_id)

    invalid_resource_name = campaign_service.campaign_path(customer_id, 0)
    ad_group_operations = []

    # This AdGroup should be created successfully - assuming the campaign in
    # the params exists.
    ad_group_op1 = client.get_type("AdGroupOperation")
    ad_group_op1.create.name = f"Valid AdGroup: {uuid.uuid4()}"
    ad_group_op1.create.campaign = resource_name
    ad_group_operations.append(ad_group_op1)

    # This AdGroup will always fail - campaign ID 0 in resource names is
    # never valid.
    ad_group_op2 = client.get_type("AdGroupOperation")
    ad_group_op2.create.name = f"Broken AdGroup: {uuid.uuid4()}"
    ad_group_op2.create.campaign = invalid_resource_name
    ad_group_operations.append(ad_group_op2)

    # This AdGroup will always fail - duplicate ad group names are not allowed.
    ad_group_op3 = client.get_type("AdGroupOperation")
    ad_group_op3.create.name = ad_group_op1.create.name
    ad_group_op3.create.campaign = resource_name
    ad_group_operations.append(ad_group_op3)

    # Issue a mutate request, setting partial_failure=True.
    request = client.get_type("MutateAdGroupsRequest")
    request.customer_id = customer_id
    request.operations = ad_group_operations
    request.partial_failure = True
    return ad_group_service.mutate_ad_groups(request=request)handle_partial_failure.py

```

### 반환된 응답에 부분 실패 오류가 포함되어 있는지 확인

응답의 부분 실패 오류가 비어 있지 않은지 확인하여 반환된 응답에 부분 실패 오류가 포함되어 있는지 확인할 수 있습니다.

[**자바](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#perl)**

```
def is_partial_failure_error_present(response):
    """Checks whether a response message has a partial failure error.

    In Python the partial_failure_error attr is always present on a response
    message and is represented by a google.rpc.Status message. So we can't
    simply check whether the field is present, we must check that the code is
    non-zero. Error codes are represented by the google.rpc.Code proto Enum:
    https://github.com/googleapis/googleapis/blob/master/google/rpc/code.proto

    Args:
        response:  A MutateAdGroupsResponse message instance.

    Returns: A boolean, whether or not the response message has a partial
        failure error.
    """
    partial_failure = getattr(response, "partial_failure_error", None)
    code = getattr(partial_failure, "code", None)
    return code != 0handle_partial_failure.py

```

### 성공 및 실패한 작업 처리

제출된 작업에 해당하는 결과가 성공하면 메시지에 리소스 이름이 포함됩니다. 이 경우 정보를 인쇄하거나 원하는 다른 목적으로 사용할 수 있습니다.

그러나 결과에 아무것도 포함되어 있지 않으면 해당 작업이 실패했음을 의미합니다. 응답의 **`partial_failure_error`**부터 시작하여 오류 세부정보를 추출할 수 있습니다.

- **`partial_failure_error`** 필드의 유형은 세부정보 목록이 포함된 [**`Status`**](https://developers.google.com/google-ads/api/reference/rpc/google.rpc?hl=ko#google.rpc.Status)입니다.
- **각 세부정보는 제출된 각 작업에 해당합니다**. [**`GoogleAdsFailure`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsFailure?hl=ko)의 인스턴스를 나타냅니다.
- **`GoogleAdsFailure`**에는 [**`GoogleAdsError`**](https://developers.google.com/google-ads/api/reference/rpc/v19/GoogleAdsError?hl=ko) 객체 목록이 포함됩니다. 제출된 각 작업은 최대 하나의 **`GoogleAdsFailure`** 객체를 반환할 수 있으며 각 **`GoogleAdsFailure`**에는 하나 이상의 **`GoogleAdsError`** 오류가 포함됩니다.
- **`GoogleAdsError`**는 오류 메시지, 오류 코드, 기타 모든 관련 세부정보를 알려줍니다.

모든 클라이언트 라이브러리는 이러한 오류 세부정보를 추출하는 유틸리티 함수를 제공하므로 위 단계를 처음부터 수행할 필요가 없습니다. 아래 코드 스니펫에서 예를 확인하세요.

[**자바](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#perl)**

```
def print_results(client, response):
    """Prints partial failure errors and success messages from a response.

    This function shows how to retrieve partial_failure errors from a response
    message (in the case of this example the message will be of type
    MutateAdGroupsResponse) and how to unpack those errors to GoogleAdsFailure
    instances. It also shows that a response with partial failures may still
    contain successful requests, and that those messages should be parsed
    separately. As an example, a GoogleAdsFailure object from this example will
    be structured similar to:

    error_code {
      range_error: TOO_LOW
    }
    message: "Too low."
    trigger {
      string_value: ""
    }
    location {
      field_path_elements {
        field_name: "operations"
        index {
          value: 1
        }
      }
      field_path_elements {
        field_name: "create"
      }
      field_path_elements {
        field_name: "campaign"
      }
    }

    Args:
        client: an initialized GoogleAdsClient.
        response: a MutateAdGroupsResponse instance.
    """
    # Check for existence of any partial failures in the response.
    if is_partial_failure_error_present(response):
        print("Partial failures occurred. Details will be shown below.\n")
        # Prints the details of the partial failure errors.
        partial_failure = getattr(response, "partial_failure_error", None)
        # partial_failure_error.details is a repeated field and iterable
        error_details = getattr(partial_failure, "details", [])

        for error_detail in error_details:
            # Retrieve an instance of the GoogleAdsFailure class from the client
            failure_message = client.get_type("GoogleAdsFailure")
            # Parse the string into a GoogleAdsFailure message instance.
            # To access class-only methods on the message we retrieve its type.
            GoogleAdsFailure = type(failure_message)
            failure_object = GoogleAdsFailure.deserialize(error_detail.value)

            for error in failure_object.errors:
                # Construct and print a string that details which element in
                # the above ad_group_operations list failed (by index number)
                # as well as the error message and error code.
                print(
                    "A partial failure at index "
                    f"{error.location.field_path_elements[0].index} occurred "
                    f"\nError message: {error.message}\nError code: "
                    f"{error.error_code}"
                )
    else:
        print(
            "All operations completed successfully. No partial failure "
            "to show."
        )

    # In the list of results, operations from the ad_group_operation list
    # that failed will be represented as empty messages. This loop detects
    # such empty messages and ignores them, while printing information about
    # successful operations.
    for message in response.results:
        if not message:
            continue

        print(f"Created ad group with resource_name: {message.resource_name}.")handle_partial_failure.py

```

# 코드 예시

각 [클라이언트 라이브러리](https://developers.google.com/google-ads/api/docs/client-libs?hl=ko)의 **`ErrorHandling`** 폴더에는 이 기능을 사용하는 방법을 보여주는 다음 코드 예가 포함되어 있습니다.

[**자바](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#%EC%9E%90%EB%B0%94)[C#](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#c)[PHP](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#php)[Python](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#python)[Ruby](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#ruby)[Perl](https://developers.google.com/google-ads/api/docs/best-practices/partial-failures?hl=ko#perl)**

```
#!/usr/bin/env python
# Copyright 2018 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
"""This shows how to handle responses that may include partial_failure errors.
"""

import argparse
import sys
import uuid

from google.ads.googleads.client import GoogleAdsClient
from google.ads.googleads.errors import GoogleAdsException

def main(client, customer_id, campaign_id):
    """Runs the example code, which demonstrates how to handle partial failures.

    The example creates three Ad Groups, two of which intentionally fail in
    order to generate a partial failure error. It also demonstrates how to
    properly identify a partial error and how to log the error messages.

    Args:
        client:  An initialized GoogleAdsClient instance.
        customer_id: A valid customer account ID.
        campaign_id: The ID for a campaign to create Ad Groups under.
    """
    try:
        ad_group_response = create_ad_groups(client, customer_id, campaign_id)
    except GoogleAdsException as ex:
        print(
            f'Request with ID "{ex.request_id}" failed with status '
            f'"{ex.error.code().name}" and includes the following errors:'
        )
        for error in ex.failure.errors:
            print(f'\tError with message "{error.message}".')
            if error.location:
                for field_path_element in error.location.field_path_elements:
                    print(f"\t\tOn field: {field_path_element.field_name}")
        sys.exit(1)
    else:
        print_results(client, ad_group_response)

def create_ad_groups(client, customer_id, campaign_id):
    """Creates three Ad Groups, two of which intentionally generate errors.

    Args:
        client: An initialized GoogleAdsClient instance.
        customer_id: A valid customer account ID.
        campaign_id: The ID for a campaign to create Ad Groups under.

    Returns: A MutateAdGroupsResponse message instance.
    """
    ad_group_service = client.get_service("AdGroupService")
    campaign_service = client.get_service("CampaignService")
    resource_name = campaign_service.campaign_path(customer_id, campaign_id)

    invalid_resource_name = campaign_service.campaign_path(customer_id, 0)
    ad_group_operations = []

    # This AdGroup should be created successfully - assuming the campaign in
    # the params exists.
    ad_group_op1 = client.get_type("AdGroupOperation")
    ad_group_op1.create.name = f"Valid AdGroup: {uuid.uuid4()}"
    ad_group_op1.create.campaign = resource_name
    ad_group_operations.append(ad_group_op1)

    # This AdGroup will always fail - campaign ID 0 in resource names is
    # never valid.
    ad_group_op2 = client.get_type("AdGroupOperation")
    ad_group_op2.create.name = f"Broken AdGroup: {uuid.uuid4()}"
    ad_group_op2.create.campaign = invalid_resource_name
    ad_group_operations.append(ad_group_op2)

    # This AdGroup will always fail - duplicate ad group names are not allowed.
    ad_group_op3 = client.get_type("AdGroupOperation")
    ad_group_op3.create.name = ad_group_op1.create.name
    ad_group_op3.create.campaign = resource_name
    ad_group_operations.append(ad_group_op3)

    # Issue a mutate request, setting partial_failure=True.
    request = client.get_type("MutateAdGroupsRequest")
    request.customer_id = customer_id
    request.operations = ad_group_operations
    request.partial_failure = True
    return ad_group_service.mutate_ad_groups(request=request)

def is_partial_failure_error_present(response):
    """Checks whether a response message has a partial failure error.

    In Python the partial_failure_error attr is always present on a response
    message and is represented by a google.rpc.Status message. So we can't
    simply check whether the field is present, we must check that the code is
    non-zero. Error codes are represented by the google.rpc.Code proto Enum:
    https://github.com/googleapis/googleapis/blob/master/google/rpc/code.proto

    Args:
        response:  A MutateAdGroupsResponse message instance.

    Returns: A boolean, whether or not the response message has a partial
        failure error.
    """
    partial_failure = getattr(response, "partial_failure_error", None)
    code = getattr(partial_failure, "code", None)
    return code != 0

def print_results(client, response):
    """Prints partial failure errors and success messages from a response.

    This function shows how to retrieve partial_failure errors from a response
    message (in the case of this example the message will be of type
    MutateAdGroupsResponse) and how to unpack those errors to GoogleAdsFailure
    instances. It also shows that a response with partial failures may still
    contain successful requests, and that those messages should be parsed
    separately. As an example, a GoogleAdsFailure object from this example will
    be structured similar to:

    error_code {
      range_error: TOO_LOW
    }
    message: "Too low."
    trigger {
      string_value: ""
    }
    location {
      field_path_elements {
        field_name: "operations"
        index {
          value: 1
        }
      }
      field_path_elements {
        field_name: "create"
      }
      field_path_elements {
        field_name: "campaign"
      }
    }

    Args:
        client: an initialized GoogleAdsClient.
        response: a MutateAdGroupsResponse instance.
    """
    # Check for existence of any partial failures in the response.
    if is_partial_failure_error_present(response):
        print("Partial failures occurred. Details will be shown below.\n")
        # Prints the details of the partial failure errors.
        partial_failure = getattr(response, "partial_failure_error", None)
        # partial_failure_error.details is a repeated field and iterable
        error_details = getattr(partial_failure, "details", [])

        for error_detail in error_details:
            # Retrieve an instance of the GoogleAdsFailure class from the client
            failure_message = client.get_type("GoogleAdsFailure")
            # Parse the string into a GoogleAdsFailure message instance.
            # To access class-only methods on the message we retrieve its type.
            GoogleAdsFailure = type(failure_message)
            failure_object = GoogleAdsFailure.deserialize(error_detail.value)

            for error in failure_object.errors:
                # Construct and print a string that details which element in
                # the above ad_group_operations list failed (by index number)
                # as well as the error message and error code.
                print(
                    "A partial failure at index "
                    f"{error.location.field_path_elements[0].index} occurred "
                    f"\nError message: {error.message}\nError code: "
                    f"{error.error_code}"
                )
    else:
        print(
            "All operations completed successfully. No partial failure "
            "to show."
        )

    # In the list of results, operations from the ad_group_operation list
    # that failed will be represented as empty messages. This loop detects
    # such empty messages and ignores them, while printing information about
    # successful operations.
    for message in response.results:
        if not message:
            continue

        print(f"Created ad group with resource_name: {message.resource_name}.")

if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Adds an ad group for specified customer and campaign id."
    )
    # The following argument(s) should be provided to run the example.
    parser.add_argument(
        "-c",
        "--customer_id",
        type=str,
        required=True,
        help="The Google Ads customer ID.",
    )
    parser.add_argument(
        "-i", "--campaign_id", type=str, required=True, help="The campaign ID."
    )
    args = parser.parse_args()

    # GoogleAdsClient will read the google-ads.yaml configuration file in the
    # home directory if none is specified.
    googleads_client = GoogleAdsClient.load_from_storage(version="v19")

    main(googleads_client, args.customer_id, args.campaign_id)
handle_partial_failure.py

```
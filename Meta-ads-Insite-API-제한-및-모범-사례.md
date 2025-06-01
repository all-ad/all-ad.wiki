<html>
<body>
<!--StartFragment--><p>🖍️2025년 6월 10일부터 전반적인 API 성능 개선을 위해, 분석 데이터를 적용하고 13개월을 초과하는 <code>start_date</code>를 사용하는 쿼리에 대해 더 이상 <code>reach</code>가 반환되지 않습니다.</p>
<p>이전의 도달 분석 데이터 값은 여전히 비동기식 작업을 통해 쿼리할 수 있으나, 이러한 쿼리는 실행 시간이 더 길어지고 안정성을 보장하기 위해 추가적인 사용 제한이 적용될 수 있습니다.</p>
<p>Facebook 인사이트 API는 Facebook 마케팅 캠페인의 성과 데이터를 제공합니다. 시스템 성능 및 안정성을 보호하기 위해 Facebook은 시스템 리소스가 앱 전체에 균등하게 분포될 수 있도록 보호 조치를 취하고 있습니다. 아래 설명된 모든 정책은 변경될 수 있습니다.</p>
<h2><strong>호출당 데이터 제한</strong></h2>
<p>Facebook에서는 쿼리에서 시스템이 처리할 수 있는 수준을 넘어 지나치게 많은 데이터를 가져오지 않도록 호출당 데이터 제한을 적용하고 있습니다. 데이터 제한에는 두 가지 유형이 있습니다.</p>
<ol>
<li>응답에 포함된 행의 숫자 기준</li>
<li>총 수치를 계산하는 데 필요한 데이터 포인트의 숫자 기준(예: 요약 행)</li>
</ol>
<p>이러한 제한은 동기 및 비동기 <code>/insights</code> 호출 모두에 적용되며, 다음과 같은 오류를 반환합니다.</p>
<pre><code>error_code = 100,  CodeException (error subcode: 1487534)
</code></pre>
<h3><strong>모범 사례, 호출당 데이터 제한</strong></h3>
<ul>
<li>기간 또는 광고 ID 수를 쿼리를 제한하세요. 필요한 지표로 쿼리를 제한하거나, 각각 하위 지표를 요청하는 여러 개의 쿼리로 분류할 수 있습니다.</li>
<li><code>action_target_id</code> 또는 <code>product_id</code>와 같은 높은 기수의 분석 데이터나 전체 기간과 같이 범위가 넓은 계정 수준의 쿼리는 피하세요.</li>
<li><code>/insights</code> 에지를 낮은 수준의 광고 개체와 직접 함께 사용하여 해당 수준의 세부 데이터를 가져오면 됩니다. 예를 들어 처음에는 계정 수준 쿼리를 사용해 <code>level</code> 및 <code>filtering</code> 매개변수를 포함한 낮은 수준의 개체 ID 리스트를 가져옵니다. 이 예에서는 노출 일부가 기록된 모든 캠페인을 가져옵니다.</li>
</ul>
<pre><code>curl -G \\
-d 'access_token=&lt;ACCESS_TOKEN&gt;' \\
-d 'level=campaign' \\
-d 'filtering=[{field:&quot;ad.impressions&quot;,operator:&quot;GREATER_THAN&quot;,value:0}]' \\
'&lt;https://graph.facebook.com/v2.7/act_&gt;&lt;ACCOUNT_ID&gt;/insights'
</code></pre>
<ul>
<li>그런 다음 쿼리에 대하여 반환된 각각의 값과 함께 <code>/&lt;campaign_id&gt;/insights</code>를 사용하여 단 하나의 호출에서 이러한 캠페인에 대한 <a href="https://developers.facebook.com/docs/marketing-api/batch-requests/v2.6#adinsights">인사이트 요청을 일괄 처리</a>하면 됩니다.</li>
</ul>
<pre><code>curl \\
-F 'access_token=&lt;ACCESS_TOKEN&gt;' \\
-F 'batch=[ \\
  { \\
    &quot;method&quot;: &quot;GET&quot;, \\
    &quot;relative_url&quot;: &quot;v23.0/&lt;CAMPAIGN_ID_1&gt;/insights?fields=impressions,spend,ad_id,adset_id&amp;level=ad&quot; \\
  }, \\
  { \\
    &quot;method&quot;: &quot;GET&quot;, \\
    &quot;relative_url&quot;: &quot;v23.0/&lt;CAMPAIGN_ID_2&gt;/insights?fields=impressions,spend,ad_id,adset_id&amp;level=ad&quot; \\
  }, \\
  { \\
    &quot;method&quot;: &quot;GET&quot;, \\
    &quot;relative_url&quot;: &quot;v23.0/&lt;CAMPAIGN_ID_3&gt;/insights?fields=impressions,spend,ad_id,adset_id&amp;level=ad&quot; \\
  } \\
]' \\
'&lt;https://graph.facebook.com&gt;'
</code></pre>
<ul>
<li><code>filtering</code> 매개변수는 데이터를 포함한 광고 개체의 인사이트를 가져올 때만 사용하세요. <code>filtering</code>에 지정된 필드 값은 DOT 표기를 사용하여 개체에 포함된 필드를 나타냅니다. <code>STARTS_WITH</code>와 <code>CONTAIN</code>을 포함한 필터링은 요약 데이터를 변경하지 않습니다. 이 경우에는 <code>IN</code> 연산자를 사용하세요. <code>filtering</code> 요청 예시 참조:</li>
</ul>
<pre><code>curl -G \\
-d 'access_token=&lt;ACCESS_TOKEN&gt;' \\
-d 'level=ad' \\
-d 'filtering=[{field:&quot;ad.impressions&quot;,operator:&quot;GREATER_THAN&quot;,value:0},]' \\
'&lt;https://graph.facebook.com/v23.0/act_&gt;&lt;ACCOUNT_ID&gt;/insights'
</code></pre>
<ul>
<li>가능하면 <code>date_preset</code>을 사용합니다. 맞춤 기간은 Facebook 시스템에서 효율이 떨어집니다.</li>
<li>대량의 데이터를 쿼리할 때는 복수의 동기 및 비동기식 호출에 <a href="https://developers.facebook.com/docs/marketing-api/batch-requests/v2.6#adinsights">일괄 요청</a>을 사용하면 시간 초과를 방지할 수 있습니다.</li>
<li>동기식 호출의 시간이 초과되면 동기식 호출을 먼저 시도한 다음 비동기식 호출을 사용합니다.</li>
<li>인사이트는 15분마다 새로 고침되며, 보고된 후 28일이 지나면 변경되지 않습니다.</li>
</ul>
<h2><strong>인사이트 호출 로드 제한</strong></h2>
<p>v3.3 릴리스로부터 90일이 지나서 모든 전체 공개 버전에 적용되면 필요한 API 호출량을 더욱 잘 반영할 수 있도록 광고 계정 수준 사용 제한을 변경합니다. Facebook은 마케팅 API 액세스 티어와 앱을 소유한 비즈니스에 대한 사용 제한 할당량을 계산합니다. <a href="https://developers.facebook.com/docs/marketing-api/access">액세스 및 인증</a>을 참조하세요. 이 변경 사항은 모든 광고 인사이트 API 엔드포인트(<code>GET {adaccount_ID}/insights</code>, <code>GET {campaign_ID}/insights</code>, <code>GET {adset_ID}/insights</code>, <code>GET {ad_ID}/insights</code>, <code>POST {adaccount_ID}/insights</code>, <code>POST {campaign_ID}/insights</code>, <code>POST {adset_ID}/insights</code>, <code>POST {ad_ID}/insights</code>)에 적용됩니다.</p>
<p>로드 제한은 최적의 보고 경험을 제공하기 위해 사용합니다. Facebook에서는 API 호출의 속도는 물론 호출에 필요한 리소스도 측정합니다. 앱별로 1초당 고정된 로드 제한이 허용됩니다. 그 제한을 초과하면 요청이 실패합니다.</p>
<p>모든 API 응답에서 <code>x-fb-ads-insights-throttle</code> HTTP 헤더를 확인하여 앱이 얼마나 제한에 가까운지 알아보고, 특정 쿼리의 로드 부담이 얼마나 되는지 추산할 수 있습니다. 인사이트 호출은 <code>x-ad-account-usage</code> HTTP 헤더에 표시된 기본 광고 계정 제한에도 좌우됩니다. 더 자세한 내용은 <a href="https://developers.facebook.com/docs/marketing-api/best-practices/#adsoverview">마케팅 API, 모범 사례</a>에서 확인할 수 있습니다.</p>
<p>앱이 제한에 도달하면 호출에서 <code>error_code = 4, CodedException</code>이 포함된 오류 응답을 받습니다. 제한보다 한참 못 미치는 수준을 유지하는 것이 좋습니다. 앱이 허용된 제한에 도달하면 쿼리와 속도에 따라 요청의 특정 비율만 처리됩니다.</p>
<p>Facebook에서는 동기 및 비동기 <code>/insights</code> 호출을 보내는 각각의 앱을 합쳐 사용 제한을 적용합니다. 두 가지 주요 매개변수 제한으로는 앱 및 광고 계정별 제한이 있습니다.</p>
<p>다음은 앱에서 발생한 수치를 제한의 백분율로 표시하여 알려주는 HTTP 헤더의 예시입니다.</p>
<pre><code>X-FB-Ads-Insights-Throttle: { &quot;app_id_util_pct&quot;: 100, &quot;acc_id_util_pct&quot;: 10, &quot;ads_api_access_tier&quot;: &quot;standard_access&quot; }
</code></pre>
<p>헤더 'x-fb-ads-insights-throttle'은 다음과 같은 정보를 포함한 JSON 값입니다.</p>
<ul>
<li><code>app_id_util_pct</code> - 할당된 용량에서 연결된 app_id가 사용한 비율입니다.</li>
<li><code>acc_id_util_pct</code> - 할당된 용량에서 연결된 광고account_id가 사용한 비율입니다.</li>
<li><code>ads_api_access_tier</code> - 티어를 사용하면 앱이 마케팅 API에 액세스할 수 있습니다. <code>standard_access</code>는 더욱 낮은 사용 제한을 지원합니다.</li>
</ul>
<h3><strong>글로벌 사용 제한</strong></h3>
<p>전 세계적으로 <code>/insights</code> 엔드포인트에 대한 부하가 상승하는 기간에는 백엔드를 보호하기 위해 시스템에서 요청을 제한할 수 있습니다. 이는 매우 복잡한 쿼리(큰 시간 범위, 복잡한 지표 및/또는 많은 수의 광고 개체 ID)가 동시에 지나치게 많이 수신되는 경우에 드물게 발생할 수 있습니다. 이 제한은 다음과 같은 오류로 표시됩니다.</p>
<pre><code>error_code = 4,  CodeException (error subcode: 1504022), error_title: Too many API requests
</code></pre>
<p>이와 같은 기간에는 호출을 줄이고 잠시 기다렸다가 다시 쿼리하는 것이 좋습니다.</p>
<h3><strong>사용 제한 및 모범 사례</strong></h3>
<ul>
<li>한꺼번에 여러 쿼리를 전송하면 사용 제한이 트러거될 가능성이 높습니다. 작업의 대기 시간을 사용해 속도를 조절해서 <code>/insights</code> 쿼리를 널리 분산시켜보세요.</li>
<li>호출을 관리하려면 HTTP 응답 헤더의 사용 정보를 사용하면 됩니다. 앱 또는 광고 계정의 사용률이 100%에 근접할 때 <code>/insights</code> 쿼리 속도를 늦추거나 일시 중지하기 위한 백오프 메커니즘을 추가하세요.</li>
<li>광고 인사이트 데이터는 광고 계정의 표준 시간대에 따라 보고합니다. 매일 연결된 광고 계정의 인사이트 데이터를 가져오려면 계정의 표준 시간대를 사용해 시간을 설정하는 것이 좋습니다. 이렇게 하면 하루 종일 쿼리 속도를 조절하는 데 도움이 됩니다.</li>
<li>마케팅 API에 액세스할 수 있도록 하는 <code>ads_api_access_tier</code>를 확인합니다. 기본적으로 앱은 <code>development_access</code> 티어에 있고 <code>standard_access</code>는 더 낮은 사용 제한을 지원합니다. 사용 제한을 높이고 표준 티어로 올라가려면 <a href="https://developers.facebook.com/docs/marketing-api/overview/authorization#layer-2--access-levels--permissions--and-features">광고 관리 표준 액세스</a> 기능에 대한 '고급 액세스 권한'을 신청할 수 있습니다.</li>
</ul>
<h2><strong>인사이트 API 비동기 작업</strong></h2>
<p>여러 개체에 대한 통계를 가져오고 필터링 및 정렬을 적용하세요. 더욱 단순해진 워크플로로 비동기 작업을 수행할 수 있습니다.</p>
<h3><strong>1. <code>&lt;AD_OBJECT&gt;/insights</code> 엔드포인트에 <code>POST</code> 요청을 보냅니다. 이는 <a href="https://developers.facebook.com/docs/marketing-api/reference/ad-report-run">광고 보고서 실행</a>의 <code>id</code>에 응답합니다.</strong></h3>
<pre><code>{
  &quot;report_run_id&quot;: 6023920149050,
}
</code></pre>
<p><code>report_run_id</code>를 장기적으로 사용하기 위해 저장하지 마세요. 30일 후에 만료됩니다.</p>
<h3><strong>2. 광고 보고서 실행에는 <code>async_status</code>와 같은 이러한 비동기 작업에 관한 정보가 포함되어 있습니다. <code>async_status</code>가 <code>Job Completed</code>이고 <code>async_percent_completion</code>이 <code>100</code>이 될 때까지 이 필드를 폴링하세요.</strong></h3>
<pre><code>{
  &quot;id&quot;: &quot;6044775548468&quot;,
  &quot;account_id&quot;: &quot;1010035716096012&quot;,
  &quot;time_ref&quot;: 1459788928,
  &quot;time_completed&quot;: 1459788990,
  &quot;async_status&quot;: &quot;Job Completed&quot;,
  &quot;async_percent_completion&quot;: 100
}
</code></pre>
<h3><strong>3. 그런 다음 <code>&lt;AD_REPORT_RUN_ID&gt;/insights</code> 에지를 쿼리하여 최종 결과를 가져오면 됩니다.</strong></h3>
<pre><code>{
  &quot;data&quot;: [
    {
      &quot;impressions&quot;: &quot;9708&quot;,
      &quot;date_start&quot;: &quot;2009-03-28&quot;,
      &quot;date_stop&quot;: &quot;2016-04-04&quot;
    },
    {
      &quot;impressions&quot;: &quot;18841&quot;,
      &quot;date_start&quot;: &quot;2009-03-28&quot;,
      &quot;date_stop&quot;: &quot;2016-04-04&quot;
    }
  ],
  &quot;paging&quot;: {
    &quot;cursors&quot;: {
      &quot;before&quot;: &quot;MAZDZD&quot;,
      &quot;after&quot;: &quot;MQZDZD&quot;
    }
  }
}
</code></pre>
<p>이 작업은 계정에 대한 모든 통계를 가져오며 비동기 작업 ID를 반환합니다.</p>
<pre><code>curl \\
  -F 'level=campaign' \\
  -F 'access_token=&lt;ACCESS_TOKEN&gt;' \\
  &lt;https://graph.facebook.com/v23.0/&gt;&lt;CAMPAIGN_ID&gt;/insights
curl -G \\
  -d 'access_token=&lt;ACCESS_TOKEN&gt;' \\
  &lt;https://graph.facebook.com/v23.0/1000002&gt;
curl -G \\
  -d 'access_token=&lt;ACCESS_TOKEN&gt;' \\
  &lt;https://graph.facebook.com/v23.0/1000003/insights&gt;
</code></pre>
<h3><strong>비동기 작업 상태</strong></h3>

상태 | 설명
-- | --
Job Not Started | 아직 작업이 시작되지 않았습니다.
Job Started | 작업이 시작되었지만 아직 실행되지 않습니다.
Job Running | 작업이 실행되기 시작했습니다.
Job Completed | 작업이 성공적으로 완료되었습니다.
Job Failed | 작업이 실패했습니다. 쿼리를 검토하고 다시 시도하세요.
Job Skipped | 작업이 만료되어 건너뛰었습니다. 작업을 다시 제출하고 다시 시도하세요.


<!-- notionvc: 2bf1705a-30df-46e0-b24e-8f2791ca983c --><!--EndFragment-->
</body>
</html>🖍️2025년 6월 10일부터 전반적인 API 성능 개선을 위해, 분석 데이터를 적용하고 13개월을 초과하는 `start_date`를 사용하는 쿼리에 대해 더 이상 `reach`가 반환되지 않습니다. 

이전의 도달 분석 데이터 값은 여전히 비동기식 작업을 통해 쿼리할 수 있으나, 이러한 쿼리는 실행 시간이 더 길어지고 안정성을 보장하기 위해 추가적인 사용 제한이 적용될 수 있습니다.

Facebook 인사이트 API는 Facebook 마케팅 캠페인의 성과 데이터를 제공합니다. 시스템 성능 및 안정성을 보호하기 위해 Facebook은 시스템 리소스가 앱 전체에 균등하게 분포될 수 있도록 보호 조치를 취하고 있습니다. 아래 설명된 모든 정책은 변경될 수 있습니다.

## **호출당 데이터 제한**

Facebook에서는 쿼리에서 시스템이 처리할 수 있는 수준을 넘어 지나치게 많은 데이터를 가져오지 않도록 호출당 데이터 제한을 적용하고 있습니다. 데이터 제한에는 두 가지 유형이 있습니다.

1. 응답에 포함된 행의 숫자 기준
2. 총 수치를 계산하는 데 필요한 데이터 포인트의 숫자 기준(예: 요약 행)

이러한 제한은 동기 및 비동기 `/insights` 호출 모두에 적용되며, 다음과 같은 오류를 반환합니다.

```
error_code = 100,  CodeException (error subcode: 1487534)
```

### **모범 사례, 호출당 데이터 제한**

- 기간 또는 광고 ID 수를 쿼리를 제한하세요. 필요한 지표로 쿼리를 제한하거나, 각각 하위 지표를 요청하는 여러 개의 쿼리로 분류할 수 있습니다.
- `action_target_id` 또는 `product_id`와 같은 높은 기수의 분석 데이터나 전체 기간과 같이 범위가 넓은 계정 수준의 쿼리는 피하세요.
- `/insights` 에지를 낮은 수준의 광고 개체와 직접 함께 사용하여 해당 수준의 세부 데이터를 가져오면 됩니다. 예를 들어 처음에는 계정 수준 쿼리를 사용해 `level` 및 `filtering` 매개변수를 포함한 낮은 수준의 개체 ID 리스트를 가져옵니다. 이 예에서는 노출 일부가 기록된 모든 캠페인을 가져옵니다.

```
curl -G \
-d 'access_token=<ACCESS_TOKEN>' \
-d 'level=campaign' \
-d 'filtering=[{field:"ad.impressions",operator:"GREATER_THAN",value:0}]' \
'https://graph.facebook.com/v2.7/act_<ACCOUNT_ID>/insights'
```

- 그런 다음 쿼리에 대하여 반환된 각각의 값과 함께 `/<campaign_id>/insights`를 사용하여 단 하나의 호출에서 이러한 캠페인에 대한 [[인사이트 요청을 일괄 처리](https://developers.facebook.com/docs/marketing-api/batch-requests/v2.6#adinsights)](https://developers.facebook.com/docs/marketing-api/batch-requests/v2.6#adinsights)하면 됩니다.

```
curl \
-F 'access_token=<ACCESS_TOKEN>' \
-F 'batch=[ \
  { \
    "method": "GET", \
    "relative_url": "v23.0/<CAMPAIGN_ID_1>/insights?fields=impressions,spend,ad_id,adset_id&level=ad" \
  }, \
  { \
    "method": "GET", \
    "relative_url": "v23.0/<CAMPAIGN_ID_2>/insights?fields=impressions,spend,ad_id,adset_id&level=ad" \
  }, \
  { \
    "method": "GET", \
    "relative_url": "v23.0/<CAMPAIGN_ID_3>/insights?fields=impressions,spend,ad_id,adset_id&level=ad" \
  } \
]' \
'https://graph.facebook.com'
```

- `filtering` 매개변수는 데이터를 포함한 광고 개체의 인사이트를 가져올 때만 사용하세요. `filtering`에 지정된 필드 값은 DOT 표기를 사용하여 개체에 포함된 필드를 나타냅니다. `STARTS_WITH`와 `CONTAIN`을 포함한 필터링은 요약 데이터를 변경하지 않습니다. 이 경우에는 `IN` 연산자를 사용하세요. `filtering` 요청 예시 참조:

```
curl -G \
-d 'access_token=<ACCESS_TOKEN>' \
-d 'level=ad' \
-d 'filtering=[{field:"ad.impressions",operator:"GREATER_THAN",value:0},]' \
'https://graph.facebook.com/v23.0/act_<ACCOUNT_ID>/insights'
```

- 가능하면 `date_preset`을 사용합니다. 맞춤 기간은 Facebook 시스템에서 효율이 떨어집니다.
- 대량의 데이터를 쿼리할 때는 복수의 동기 및 비동기식 호출에 [[일괄 요청](https://developers.facebook.com/docs/marketing-api/batch-requests/v2.6#adinsights)](https://developers.facebook.com/docs/marketing-api/batch-requests/v2.6#adinsights)을 사용하면 시간 초과를 방지할 수 있습니다.
- 동기식 호출의 시간이 초과되면 동기식 호출을 먼저 시도한 다음 비동기식 호출을 사용합니다.
- 인사이트는 15분마다 새로 고침되며, 보고된 후 28일이 지나면 변경되지 않습니다.

## **인사이트 호출 로드 제한**

v3.3 릴리스로부터 90일이 지나서 모든 전체 공개 버전에 적용되면 필요한 API 호출량을 더욱 잘 반영할 수 있도록 광고 계정 수준 사용 제한을 변경합니다. Facebook은 마케팅 API 액세스 티어와 앱을 소유한 비즈니스에 대한 사용 제한 할당량을 계산합니다. [[액세스 및 인증](https://developers.facebook.com/docs/marketing-api/access)](https://developers.facebook.com/docs/marketing-api/access)을 참조하세요. 이 변경 사항은 모든 광고 인사이트 API 엔드포인트(`GET {adaccount_ID}/insights`, `GET {campaign_ID}/insights`, `GET {adset_ID}/insights`, `GET {ad_ID}/insights`, `POST {adaccount_ID}/insights`, `POST {campaign_ID}/insights`, `POST {adset_ID}/insights`, `POST {ad_ID}/insights`)에 적용됩니다.

로드 제한은 최적의 보고 경험을 제공하기 위해 사용합니다. Facebook에서는 API 호출의 속도는 물론 호출에 필요한 리소스도 측정합니다. 앱별로 1초당 고정된 로드 제한이 허용됩니다. 그 제한을 초과하면 요청이 실패합니다.

모든 API 응답에서 `x-fb-ads-insights-throttle` HTTP 헤더를 확인하여 앱이 얼마나 제한에 가까운지 알아보고, 특정 쿼리의 로드 부담이 얼마나 되는지 추산할 수 있습니다. 인사이트 호출은 `x-ad-account-usage` HTTP 헤더에 표시된 기본 광고 계정 제한에도 좌우됩니다. 더 자세한 내용은 [[마케팅 API, 모범 사례](https://developers.facebook.com/docs/marketing-api/best-practices/#adsoverview)](https://developers.facebook.com/docs/marketing-api/best-practices/#adsoverview)에서 확인할 수 있습니다.

앱이 제한에 도달하면 호출에서 `error_code = 4, CodedException`이 포함된 오류 응답을 받습니다. 제한보다 한참 못 미치는 수준을 유지하는 것이 좋습니다. 앱이 허용된 제한에 도달하면 쿼리와 속도에 따라 요청의 특정 비율만 처리됩니다.

Facebook에서는 동기 및 비동기 `/insights` 호출을 보내는 각각의 앱을 합쳐 사용 제한을 적용합니다. 두 가지 주요 매개변수 제한으로는 앱 및 광고 계정별 제한이 있습니다.

다음은 앱에서 발생한 수치를 제한의 백분율로 표시하여 알려주는 HTTP 헤더의 예시입니다.

```
X-FB-Ads-Insights-Throttle: { "app_id_util_pct": 100, "acc_id_util_pct": 10, "ads_api_access_tier": "standard_access" }
```

헤더 'x-fb-ads-insights-throttle'은 다음과 같은 정보를 포함한 JSON 값입니다.

- `app_id_util_pct` - 할당된 용량에서 연결된 app_id가 사용한 비율입니다.
- `acc_id_util_pct` - 할당된 용량에서 연결된 광고account_id가 사용한 비율입니다.
- `ads_api_access_tier` - 티어를 사용하면 앱이 마케팅 API에 액세스할 수 있습니다. `standard_access`는 더욱 낮은 사용 제한을 지원합니다.

### **글로벌 사용 제한**

전 세계적으로 `/insights` 엔드포인트에 대한 부하가 상승하는 기간에는 백엔드를 보호하기 위해 시스템에서 요청을 제한할 수 있습니다. 이는 매우 복잡한 쿼리(큰 시간 범위, 복잡한 지표 및/또는 많은 수의 광고 개체 ID)가 동시에 지나치게 많이 수신되는 경우에 드물게 발생할 수 있습니다. 이 제한은 다음과 같은 오류로 표시됩니다.

```
error_code = 4,  CodeException (error subcode: 1504022), error_title: Too many API requests
```

이와 같은 기간에는 호출을 줄이고 잠시 기다렸다가 다시 쿼리하는 것이 좋습니다.

### **사용 제한 및 모범 사례**

- 한꺼번에 여러 쿼리를 전송하면 사용 제한이 트러거될 가능성이 높습니다. 작업의 대기 시간을 사용해 속도를 조절해서 `/insights` 쿼리를 널리 분산시켜보세요.
- 호출을 관리하려면 HTTP 응답 헤더의 사용 정보를 사용하면 됩니다. 앱 또는 광고 계정의 사용률이 100%에 근접할 때 `/insights` 쿼리 속도를 늦추거나 일시 중지하기 위한 백오프 메커니즘을 추가하세요.
- 광고 인사이트 데이터는 광고 계정의 표준 시간대에 따라 보고합니다. 매일 연결된 광고 계정의 인사이트 데이터를 가져오려면 계정의 표준 시간대를 사용해 시간을 설정하는 것이 좋습니다. 이렇게 하면 하루 종일 쿼리 속도를 조절하는 데 도움이 됩니다.
- 마케팅 API에 액세스할 수 있도록 하는 `ads_api_access_tier`를 확인합니다. 기본적으로 앱은 `development_access` 티어에 있고 `standard_access`는 더 낮은 사용 제한을 지원합니다. 사용 제한을 높이고 표준 티어로 올라가려면 [[광고 관리 표준 액세스](https://developers.facebook.com/docs/marketing-api/overview/authorization#layer-2--access-levels--permissions--and-features)](https://developers.facebook.com/docs/marketing-api/overview/authorization#layer-2--access-levels--permissions--and-features) 기능에 대한 '고급 액세스 권한'을 신청할 수 있습니다.

## **인사이트 API 비동기 작업**

여러 개체에 대한 통계를 가져오고 필터링 및 정렬을 적용하세요. 더욱 단순해진 워크플로로 비동기 작업을 수행할 수 있습니다.

### **1. `<AD_OBJECT>/insights` 엔드포인트에 `POST` 요청을 보냅니다. 이는 [[광고 보고서 실행](https://developers.facebook.com/docs/marketing-api/reference/ad-report-run)](https://developers.facebook.com/docs/marketing-api/reference/ad-report-run)의 `id`에 응답합니다.**

```
{
  "report_run_id": 6023920149050,
}
```

`report_run_id`를 장기적으로 사용하기 위해 저장하지 마세요. 30일 후에 만료됩니다.

### **2. 광고 보고서 실행에는 `async_status`와 같은 이러한 비동기 작업에 관한 정보가 포함되어 있습니다. `async_status`가 `Job Completed`이고 `async_percent_completion`이 `100`이 될 때까지 이 필드를 폴링하세요.**

```
{
  "id": "6044775548468",
  "account_id": "1010035716096012",
  "time_ref": 1459788928,
  "time_completed": 1459788990,
  "async_status": "Job Completed",
  "async_percent_completion": 100
}
```

### **3. 그런 다음 `<AD_REPORT_RUN_ID>/insights` 에지를 쿼리하여 최종 결과를 가져오면 됩니다.**

```
{
  "data": [
    {
      "impressions": "9708",
      "date_start": "2009-03-28",
      "date_stop": "2016-04-04"
    },
    {
      "impressions": "18841",
      "date_start": "2009-03-28",
      "date_stop": "2016-04-04"
    }
  ],
  "paging": {
    "cursors": {
      "before": "MAZDZD",
      "after": "MQZDZD"
    }
  }
}
```

이 작업은 계정에 대한 모든 통계를 가져오며 비동기 작업 ID를 반환합니다.

```
curl \
  -F 'level=campaign' \
  -F 'access_token=<ACCESS_TOKEN>' \
  https://graph.facebook.com/v23.0/<CAMPAIGN_ID>/insights
curl -G \
  -d 'access_token=<ACCESS_TOKEN>' \
  https://graph.facebook.com/v23.0/1000002
curl -G \
  -d 'access_token=<ACCESS_TOKEN>' \
  https://graph.facebook.com/v23.0/1000003/insights
```

### **비동기 작업 상태**

| **상태** | **설명** |
| --- | --- |
| `Job Not Started` | 아직 작업이 시작되지 않았습니다. |
| `Job Started` | 작업이 시작되었지만 아직 실행되지 않습니다. |
| `Job Running` | 작업이 실행되기 시작했습니다. |
| `Job Completed` | 작업이 성공적으로 완료되었습니다. |
| `Job Failed` | 작업이 실패했습니다. 쿼리를 검토하고 다시 시도하세요. |
| `Job Skipped` | 작업이 만료되어 건너뛰었습니다. 작업을 다시 제출하고 다시 시도하세요. |

## **보고서 내보내기**

Facebook에서는 `<AD_REPORT_RUN_ID>`를 현지화하고 사람이 읽을 수 있는 형식으로 내보내기 위해 편리한 엔드포인트를 제공합니다.

참고: 이 엔드포인트는 Facebook에서 버전을 관리하는 그래프 API의 일부가 아니며, 따라서 핵심 변경 사항 정책을 따르지 않습니다. 결과의 형식은 예기치 않게 변경될 수 있으므로 스크립트와 프로그램은 여기에 의존하지 말아야 합니다.

```
  curl -G \
  -d 'report_run_id=<AD_REPORT_RUN_ID>' \
  -d 'name=myreport' \
  -d 'format=xls' \
'https://www.facebook.com/ads/ads_insights/export_report/'

```

| **이름** | **설명** |
| --- | --- |
| `name`*문자열* | 다운로드된 파일 이름입니다. |
| `format`*enum{csv,xls}* | 파일 유형입니다. |
| `report_run_id`*정수* | 실행할 보고서의 ID입니다. |
| `access_token`*문자열* | 로그인한 사용자가 부여한 권한입니다. 다른 사용자를 위해 보고서를 내보내려면 이 값을 제공하세요. |
# 보고

실적 데이터 보고는 Google Ads API 애플리케이션의 필수적인 부분입니다. 이 API의 유연한 보고 옵션을 사용하면 모든 [리소스](https://developers.google.com/google-ads/api/reference/rpc/v19/overview?hl=ko#resources)의 실적 데이터를 가져올 수 있습니다. 여기에는 전체 캠페인부터 광고를 트리거한 키워드 집합까지 모든 항목이 포함됩니다.

이 가이드에서는 Google Ads API에 쿼리를 생성하고 제출하여 데이터를 가져오는 데 필요한 단계를 설명합니다. 보고에 관한 자세한 내용은 [보고서 참조 문서](https://developers.google.com/google-ads/api/fields/v19/overview?hl=ko)를 참고하세요. 이 문서에서는 **`GoogleAdsService.SearchStream`** 또는 **`GoogleAdsService.Search`**를 사용하여 Google Ads API에서 쿼리할 수 있는 리소스를 설명합니다.

사용 사례에 가장 적합한 이 가이드의 섹션으로 이동하세요.

- [빠른 예시 사용해 보기](https://developers.google.com/google-ads/api/docs/reporting/example?hl=ko)
- [기준 실적 측정항목 검색](https://developers.google.com/google-ads/api/docs/reporting/criteria-metrics?hl=ko)
- [분류에 대해 알아보기](https://developers.google.com/google-ads/api/docs/reporting/segmentation?hl=ko)
- [0 측정항목을 처리하는 방법 알아보기](https://developers.google.com/google-ads/api/docs/reporting/zero-metrics?hl=ko)
- [라벨을 사용하여 데이터를 보고하는 방법 알아보기](https://developers.google.com/google-ads/api/docs/reporting/labels?hl=ko)
- [보고 데이터 스트리밍에 대해 알아보기](https://developers.google.com/google-ads/api/docs/reporting/streaming?hl=ko)
- [데이터 페이징에 대해 알아보기](https://developers.google.com/google-ads/api/docs/reporting/paging?hl=ko)
- [UI 보고서를 API 사용량에 매핑하는 방법 알아보기](https://developers.google.com/google-ads/api/docs/reporting/uireports?hl=ko)
- [Google Ads 쿼리 언어의 문법 알아보기](https://developers.google.com/google-ads/api/docs/query/overview?hl=ko)
- [효율적인 데이터 관리 알아보기](https://developers.google.com/google-ads/api/docs/productionize/manage-data-efficiently?hl=ko)

[**일반적인 사용 사례**](%E1%84%8B%E1%85%B5%E1%86%AF%E1%84%87%E1%85%A1%E1%86%AB%E1%84%8C%E1%85%A5%E1%86%A8%E1%84%8B%E1%85%B5%E1%86%AB%20%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AD%E1%86%BC%20%E1%84%89%E1%85%A1%E1%84%85%E1%85%A8%202059ed60ad7d80ad9fb4d1bebdb76765.md)

[**기준 측정항목**](%E1%84%80%E1%85%B5%E1%84%8C%E1%85%AE%E1%86%AB%20%E1%84%8E%E1%85%B3%E1%86%A8%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%92%E1%85%A1%E1%86%BC%E1%84%86%E1%85%A9%E1%86%A8%202059ed60ad7d802b9c71f9a53192b5ae.md)

[**세분화**](%E1%84%89%E1%85%A6%E1%84%87%E1%85%AE%E1%86%AB%E1%84%92%E1%85%AA%202059ed60ad7d80799f89e3d347ec091c.md)

[**0(Zero) 측정항목**](0(Zero)%20%E1%84%8E%E1%85%B3%E1%86%A8%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%92%E1%85%A1%E1%86%BC%E1%84%86%E1%85%A9%E1%86%A8%202059ed60ad7d80dc83c3f0e1d3c38b31.md)

[**라벨**](%E1%84%85%E1%85%A1%E1%84%87%E1%85%A6%E1%86%AF%202059ed60ad7d804fa8b7f8ff94e048e6.md)

[**Google Ads Service를 사용한 스트리밍 보고**](Google%20Ads%20Service%E1%84%85%E1%85%B3%E1%86%AF%20%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AD%E1%86%BC%E1%84%92%E1%85%A1%E1%86%AB%20%E1%84%89%E1%85%B3%E1%84%90%E1%85%B3%E1%84%85%E1%85%B5%E1%84%86%E1%85%B5%E1%86%BC%20%E1%84%87%E1%85%A9%E1%84%80%E1%85%A9%202059ed60ad7d80f58ee1c88bdb609f10.md)

[**결과 페이징**](%E1%84%80%E1%85%A7%E1%86%AF%E1%84%80%E1%85%AA%20%E1%84%91%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%8C%E1%85%B5%E1%86%BC%202059ed60ad7d802196a4cc7530dd2804.md)

[**UI 보고서** ](UI%20%E1%84%87%E1%85%A9%E1%84%80%E1%85%A9%E1%84%89%E1%85%A5%202059ed60ad7d80bc810ec7761cc586a5.md)

[**보고서 입력란을 사용하여 Value Track 매개변수 매핑하기**](%E1%84%87%E1%85%A9%E1%84%80%E1%85%A9%E1%84%89%E1%85%A5%20%E1%84%8B%E1%85%B5%E1%86%B8%E1%84%85%E1%85%A7%E1%86%A8%E1%84%85%E1%85%A1%E1%86%AB%E1%84%8B%E1%85%B3%E1%86%AF%20%E1%84%89%E1%85%A1%E1%84%8B%E1%85%AD%E1%86%BC%E1%84%92%E1%85%A1%E1%84%8B%E1%85%A7%20Value%20Track%20%E1%84%86%E1%85%A2%E1%84%80%E1%85%A2%E1%84%87%E1%85%A7%E1%86%AB%E1%84%89%202059ed60ad7d805ca0f5ead23fd9c6f9.md)
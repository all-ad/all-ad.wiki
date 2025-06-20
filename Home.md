# All-AD 통합 광고 관리 플랫폼 정책서

## 1. 프로젝트 개요

### 1.1 비전 및 미션

All-AD는 분산된 광고 플랫폼 환경에서 광고주들이 겪는 복잡성을 해결하기 위한 통합 광고 관리 솔루션입니다. 단일 대시보드에서 모든 광고 캠페인을 관리하고 분석할 수 있는 원스톱 플랫폼을 제공하여, 광고 운영의 효율성을 극대화하고 데이터 기반의 의사결정을 지원합니다.

### 1.2 핵심 가치 제안

광고주들은 더 이상 여러 플랫폼을 오가며 데이터를 수집하고 분석할 필요가 없습니다. All-AD는 모든 광고 데이터를 한 곳에서 통합 관리하여 시간과 비용을 절감하고, 통합된 인사이트를 통해 더 나은 광고 성과를 달성할 수 있도록 지원합니다.

## 2. 시장 분석 및 타겟 고객

### 2.1 목표 시장

디지털 광고 시장은 지속적으로 성장하고 있으며, 광고 플랫폼의 다양화로 인해 통합 관리 솔루션에 대한 수요가 증가하고 있습니다. 특히 중소기업부터 대기업까지 멀티 플랫폼 광고를 운영하는 모든 규모의 광고주가 우리의 잠재 고객입니다.

### 2.2 타겟 사용자 세그먼트

**Primary Target**: 다수의 광고 플랫폼을 동시에 운영하는 중견기업의 마케팅 담당자들입니다. 이들은 효율적인 광고 관리와 통합 리포팅을 필요로 합니다.

**Secondary Target**: 광고 대행사와 퍼포먼스 마케팅 에이전시입니다. 다수의 클라이언트를 관리하며 효율적인 캠페인 운영과 리포팅 자동화를 원합니다.

**Tertiary Target**: 데이터 기반 의사결정을 중시하는 스타트업과 이커머스 기업들입니다.

## 3. 핵심 기능 및 서비스

### 3.1 통합 대시보드

모든 광고 플랫폼의 핵심 지표를 실시간으로 모니터링할 수 있는 중앙 집중식 대시보드를 제공합니다. 사용자는 커스터마이징 가능한 위젯을 통해 필요한 정보를 한눈에 확인할 수 있습니다.

### 3.2 멀티 플랫폼 연동

다양한 광고 플랫폼과의 유연한 연동을 지원합니다. SDK 연동, Open API 연동, DB to DB 연동 등 각 플랫폼의 특성에 맞는 최적의 연동 방식을 제공하여 데이터의 정확성과 실시간성을 보장합니다.

### 3.3 통합 리포팅 및 분석

여러 플랫폼의 데이터를 통합하여 의미 있는 인사이트를 도출합니다. Apache ECharts를 활용한 고급 시각화 기능으로 복잡한 데이터를 직관적으로 이해할 수 있도록 지원합니다.

### 3.4 자동화 기능

반복적인 광고 운영 작업을 자동화하여 운영 효율성을 높입니다. 규칙 기반 자동화와 AI 기반 최적화 기능을 통해 광고 성과를 지속적으로 개선합니다.

## 4. 차별화 전략

### 4.1 기술적 우위

Next.js 15의 최신 기능을 활용한 빠른 성능과 우수한 사용자 경험을 제공합니다. 서버 컴포넌트와 Server Actions를 통해 실시간 데이터 처리와 빠른 응답 속도를 보장합니다.

### 4.2 유연한 확장성

모듈화된 아키텍처를 통해 새로운 광고 플랫폼 연동을 쉽게 추가할 수 있습니다. 의존성 주입과 제어 역전 패턴을 적용하여 유지보수성과 확장성을 극대화했습니다.

### 4.3 사용자 중심 설계

Hero UI를 기반으로 한 일관된 디자인 시스템으로 직관적이고 사용하기 쉬운 인터페이스를 제공합니다. 사용자의 워크플로우를 최적화하여 학습 곡선을 최소화했습니다.

## 5. 수익 모델

### 5.1 구독 기반 SaaS 모델

월간 또는 연간 구독 방식의 티어별 요금제를 제공합니다. 연동 플랫폼 수, 관리 계정 수, 데이터 처리량에 따라 차등화된 요금 체계를 적용합니다.

### 5.2 요금제 구조

**Starter Plan**: 소규모 광고주를 위한 기본 플랜으로, 최대 3개 플랫폼 연동과 기본 리포팅 기능을 제공합니다.

**Professional Plan**: 중견 기업을 위한 플랜으로, 무제한 플랫폼 연동과 고급 분석 기능, 자동화 기능을 포함합니다.

**Enterprise Plan**: 대기업과 에이전시를 위한 맞춤형 솔루션으로, 전담 지원과 커스터마이징 기능을 제공합니다.

## 6. 개발 로드맵

### Phase 1: MVP 개발 (3개월)
- 핵심 광고 플랫폼 3개 연동 (Google Ads, Facebook Ads, Naver 광고)
- 기본 대시보드 및 리포팅 기능 구현
- 사용자 인증 및 권한 관리 시스템 구축

### Phase 2: 기능 확장 (3개월)
- 추가 광고 플랫폼 연동 (카카오, 인스타그램, 유튜브 등)
- 고급 분석 및 시각화 기능 추가
- 자동화 규칙 엔진 개발

### Phase 3: 고도화 (6개월)
- AI 기반 인사이트 및 추천 기능
- 멀티 테넌시 지원
- API 개방 및 써드파티 연동

## 7. 리스크 관리

### 7.1 기술적 리스크

광고 플랫폼 API의 변경이나 제한에 대응하기 위한 유연한 아키텍처 설계가 필요합니다. 정기적인 모니터링과 빠른 업데이트 체계를 구축하여 서비스 중단을 최소화합니다.

### 7.2 보안 및 규정 준수

광고 데이터의 민감성을 고려하여 엄격한 보안 정책을 적용합니다. GDPR, 개인정보보호법 등 관련 규정을 준수하며, 정기적인 보안 감사를 실시합니다.

### 7.3 시장 경쟁

기존 경쟁사와의 차별화를 위해 지속적인 혁신과 사용자 피드백 반영이 필요합니다. 빠른 제품 개선 사이클과 우수한 고객 지원으로 경쟁 우위를 확보합니다.

## 8. 성공 지표 (KPI)

### 8.1 비즈니스 지표
- 월간 활성 사용자 수 (MAU)
- 유료 전환율
- 고객 이탈률 (Churn Rate)
- 월간 반복 수익 (MRR)

### 8.2 제품 지표
- 플랫폼 연동 성공률
- 대시보드 로딩 속도
- 데이터 처리 정확도
- 사용자 만족도 (NPS)

## 9. 결론

All-AD는 단순한 광고 관리 도구를 넘어, 광고주의 비즈니스 성장을 지원하는 전략적 파트너로 자리매김할 것입니다. 기술적 우수성과 사용자 중심의 설계를 바탕으로, 디지털 광고 생태계의 복잡성을 해결하고 모든 규모의 광고주가 데이터 기반의 스마트한 광고 운영을 할 수 있도록 지원하겠습니다.




# test id

## amazon dev id
**앱 생성중 아직 앱아이디 안나옴**

[amazon dev link](https://developer.amazon.com/apps-and-games/console/apps/list.html)

**id**
```
allofadvertisements@gmail.com
```
**pw**
```
dkdldhqkrtm1!
```
2차 인증 필요함 연락주면 코드 dream

**client id**
```
amzn1.application-oa2-client.5d6593ce847e4b4ba62c0549b8b63f38
```
**client sec**
```
amzn1.oa2-cs.v1.8779616df0e9f9203cc85e83551e6e2733a49451b2d11e3c3fb7fa588b42cbe4
```
**profile id**
```
amzn1.application.63fe982779ae465b9ba6883751db50cd
```


## tiktok dev Id

[개발자 페이지 링크]( https://business-api.tiktok.com/portal/apps)

**login id**
```
allofadvertisements@gmail.com
```
**pw**
```
dkdldhqkrtm1!
```

## Google ADS
- [ADS 주소](https://ads.google.com)

#### UI 기준
**Client ID**: 
```
1047362900010-d8heiq7g4sq3rm3qjr6uqagsri8cuep5.apps.googleusercontent.com
```
**Client Secret**
```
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
```
**Developer Token**: 
```
h0lsJQWr8PuCrme3dGeTgw
```

### 추가

google ads login
id : allofadvertisements@gmail.com
pw : dkdldhqkrtm1!

selcet
810-530-8586 test_account

API Token
h0lsJQWr8PuCrme3dGeTgw

Client id
1047362900010-d8heiq7g4sq3rm3qjr6uqagsri8cuep5.apps.googleusercontent.com

Client id pw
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

Google Ads Manager Api 
AIzaSyAKfZiBO7FRFMkZRG5-3ZesU2KNpvqvK8I



Google id/pw
id : allofadvertisements@gmail.com
pw : dkdldhqkrtm1!


Google Ads
Account id
261-609-8766

API Token
h0lsJQWr8PuCrme3dGeTgw

Client id
1067883615474-b47iu77vq|93u1ug46r8mf0tb2mqdgto.apps.googleusercontent.com

Client id pw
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

Google Ads Manager Api 
AIzaSyAKfZiBO7FRFMkZRG5-3ZesU2KNpvqvK8I


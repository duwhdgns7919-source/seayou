🌊 Sea_you (바다와 당신을 잇다)

"사용자 맞춤형 해수욕장 정보 제공 및 지역 커뮤니티 플랫폼"

🛠 Tech Stack

Frontend
Language: HTML5, CSS3, JavaScript

Framework: JSP

Backend
Framework: Spring Boot

Language: Java

Database & Search
Database: Oracle

Search Engine: Elasticsearch, Kibana (데이터 분석 및 모니터링)

🏗️ 시스템 아키텍처

Web Tier: JSP 기반의 사용자 인터페이스

Application Tier: Spring Boot 비즈니스 로직 처리

Data Tier: Oracle DB를 통한 정형 데이터 저장 및 Elasticsearch를 이용한 로그/검색 최적화

✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 🏖️ **해수욕장 정보 조회** | 사용자 요청 기반 해수욕장 상세 정보 제공 |
| 🔍 **통합 검색** | Elasticsearch를 활용한 빠르고 효율적인 검색 기능 |
| 📊 **데이터 모니터링** | Kibana를 통한 서비스 데이터 시각화 및 관리 |
| 💬 **커뮤니티** | 사용자 간의 여행 경험 공유 및 정보 소통 |

🔍 기술적 도전 (Troubleshooting)

1️⃣ Elasticsearch를 활용한 검색 성능 향상
문제: 데이터 양이 늘어나면서 Oracle의 기본적인 검색 기능만으로는 속도가 저하되는 이슈 발생

해결: 검색 엔진으로 Elasticsearch를 도입하여 대량의 텍스트 데이터에 대한 검색 성능을 대폭 개선하고, Kibana를 연동해 데이터 시각화 환경 구축

2️⃣ JSP와 Spring Boot 간의 세션/데이터 처리
문제: JSP 환경에서 Spring Boot 컨트롤러와 데이터를 주고받을 때 세션 관리의 복잡성

해결: DTO를 적절히 활용하여 데이터 전송 계층을 명확히 분리하고, Spring Security 등을 이용한 안정적인 인증 처리

## 🌊 Sea_you (바다와 당신을 잇다)

### "사용자 맞춤형 해수욕장 정보 제공 및 지역 커뮤니티 플랫폼"



## 📅 프로젝트 개요

* **개발 기간:** 2026.01.21 ~ 2026.02.06 (약 2주)
  
* **참여 인원:** 4명

## 🗓 프로젝트 일정
<img width="576" height="324" alt="image" src="https://github.com/user-attachments/assets/4e7e3845-3c6d-4c13-b190-acb4f74f5da6" />

*기획부터 설계, 구현 및 마무리까지의 2주간의 프로젝트 로드맵*



## 🛠 개발 환경 (Development Environment)

### Frontend
* **Language:** HTML5, CSS3, JavaScript
* **Framework:** JSP

### Backend
* **Framework:** Spring Boot
* **Language:** Java

### Database & Search
* **Database:** Oracle
* **Search Engine:** Elasticsearch, Kibana (데이터 분석 및 모니터링)

  

## 🏗️ 시스템 아키텍처

* **Web Tier:** JSP 기반의 사용자 인터페이스
  
* **Application Tier:** Spring Boot 비즈니스 로직 처리
  
* **Data Tier:** Oracle DB(정형 데이터 저장) 및 Elasticsearch(로그/검색 최적화)

  

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 🏖️ **해수욕장 정보 조회** | 사용자 요청 기반 해수욕장 상세 정보 제공 |
| 🔍 **통합 검색** | Elasticsearch를 활용한 빠르고 효율적인 검색 기능 |
| 📊 **데이터 모니터링** | Kibana를 통한 서비스 데이터 시각화 및 관리 |
| 💬 **커뮤니티** | 사용자 간의 여행 경험 공유 및 정보 소통 |



## 💬 커뮤니티 및 사용자 소통 인터페이스

* **자유게시판:** 사용자 간 여행 경험 공유, 사진 업로드 및 댓글 기능을 통해 정보 교류 활성화
* **실시간 소통(채팅):** 사용자들이 실시간으로 정보를 교환할 수 있는 채팅 환경 구축
<img width="1024" height="432" alt="image" src="https://github.com/user-attachments/assets/9c39fdb4-a043-425e-8de2-b190e181c0cd" />

<img width="884" height="385" alt="image" src="https://github.com/user-attachments/assets/30132948-dc9f-4454-be42-328af92e1750" />

*자유게시판(위)을 통한 정보 공유 및 실시간 채팅(아래) 인터페이스 구현*



## 🔍 기술적 도전 (Troubleshooting)

### 1️⃣ Elasticsearch를 활용한 검색 성능 향상
- **문제:** 데이터 양 증가에 따라 Oracle의 LIKE 검색 속도 저하 (2초 이상 소요)
- **해결:** Elasticsearch 도입으로 검색 성능 0.2초 이내 단축 및 역색인 구조 최적화
- **결과:**
<img width="1024" height="528" alt="image" src="https://github.com/user-attachments/assets/acd0b603-54b5-4dc6-8ec8-9c37e7fae666" />

  *사용자 맞춤형 해수욕장 검색 결과 UI*

### 2️⃣ 데이터 시각화 및 서비스 모니터링 구축
- **해결:** Kibana를 활용하여 실시간 검색 로그 분석 및 데이터 시각화 대시보드 구현
- **성과:** 인기 검색어, 사용자 활동 패턴 분석을 통한 서비스 개선 포인트 도출
<img width="1591" height="809" alt="image" src="https://github.com/user-attachments/assets/ce296af1-df5d-4a20-a3c0-bcaee05bee01" />


  *사용자 활동 데이터 기반 실시간 시각화 대시보드*

### 3️⃣ JSP와 Spring Boot 간의 세션/데이터 처리 문제
- **문제:** JSP 환경과 Spring Boot 컨트롤러 간 데이터 전송 시 세션 관리의 복잡성
- **해결:** DTO를 통한 데이터 계층 분리 및 Spring Security로 인증 로직 안정화

  

## 💡 프로젝트 회고

- 검색 엔진 도입을 통해 대용량 데이터 처리 효율성을 직접 체감하였습니다.

- 서비스의 기획부터 개발, 그리고 데이터 시각화까지 전 과정을 경험하며 데이터 분석의 중요성을 배웠습니다.

---

## 📄 상세 프로젝트 문서 및 발표 자료
프로젝트의 전체 기획 의도, 상세 아키텍처 다이어그램, ERD, 그리고 개발 과정에서의 상세 이슈 해결 내용이 담긴 포트폴리오를 확인하실 수 있습니다.

- [🔗 **Sea_you 프로젝트 상세 포트폴리오 (PDF) 바로가기**](https://drive.google.com/file/d/1sv3vScOdze2FDEYlELEDiPhlCGzxXGgQ/view?usp=sharing)

---

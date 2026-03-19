# 라이브 커머스 기반 중고 거래 플랫폼 Flea:On

**서비스명** : `Flea:On`  
**서비스 소개** : `라이브 커머스 중고 거래 플랫폼`  
**전체 일정** : `2024.07.08 ~ 2024.08.16(총 40일)`  
기획 & 설계 : 2024.07.08 ~ 2024.07.21(총 14일)  
개발 : 2024.07.22 ~ 2024.08.16(총 26일)


## 🛒 프로젝트 소개
![Flea:On Main](./README_ASSETS/fleaon_main.png)


> **"이사, 육아 등으로 발생한 대량의 중고 물품, 사진 한 장씩 찍어 올리기 지치지 않으셨나요?"**  


기존 중고 거래 플랫폼은 판매자의 **게시글 작성 및 가격 조율의 번거로움**, 구매자의 **품질 확인 및 사기 불안감**이라는 명확한 한계가 존재합니다. Flea:On은 이를 **라이브 방송**과 **AI 자동화**를 통해 해결하고자 합니다.



## 🛒 주요 기능

| 구분 | 기능 명세 |
| :--- | :--- |
| **📡 라이브 커머스** | 실시간 스트리밍 기반 다량 물품 판매, 실시간 댓글 소통 및 즉시 구매·예약 시스템 |
| **🤖 AI 숏폼 & 자동 요약** | 방송 종료 후 녹화 데이터를 활용한 AI 상품 요약 및 쇼츠 콘텐츠 자동 생성·스크랩 |
| **💬 챗봇 어시스턴트** | 버튼 기반 거래 시간 조율 및 추가 구매 처리로 사용자 채팅 피로도 및 소통 비용 최소화 |
| **📅 스마트 거래 관리** | 역할별 거래 일정 시각화(캘린더), 네이버 쇼핑 API 연동을 통한 상품 카테고리 자동 분류 |

<details>
<summary><b>상세 페이지별 기능 명세 펼쳐보기</b></summary>
<br>

#### 1. 메인 & 프로필 서비스
- **라이브 큐레이션:** 현재 진행 중인 라이브 및 방송 예정 상품 목록 실시간 조회
- **사용자 커스터마이징:** 소셜 로그인(Google, Kakao), 직거래 기반 거주 지역 설정
- **게이미피케이션 & 이력:** 거래 횟수에 따른 등급 시스템(애기손~큰손), 스크랩 및 거래 내역 관리

#### 2. 실시간 라이브 & 쇼츠 미디어
- **방송 인터랙션:** WebRTC 기반 실시간 소통, 구매/예약하기 버튼을 통한 우선권 부여
- **콘텐츠 순환:** 방송 종료 시 쇼츠로 자동 전환, 무한 스크롤 및 타임라인 댓글 연동 탐색

#### 3. 상품 등록 및 거래 최적화
- **일괄 등록 시스템:** 방송 정보(시간/장소) 설정 및 다량의 상품 정보 일괄 등록 지원
- **데이터 자동화:** 네이버 쇼핑 API 기반 카테고리 자동 입력, 판매 상태 실시간 연동 및 동기화

#### 4. 지능형 채팅 시스템
- **비대면 조율:** 챗봇 도우미를 통한 원클릭 거래 상태 변경(승인/거절) 및 일정 확정
- **연속성 유지:** 기존 채팅방 내 추가 구매 로직 지원으로 불필요한 채팅방 생성 방지
- **환경 관리:** 비속어 및 필터링 시스템을 통한 클린 채팅 환경 조성
</details>

## 🛒 프로젝트 산출물

<details>
<summary><b>1. 플로우 차트</b></summary>
<br>

> 🔗 **[Figma 바로가기](https://www.figma.com/board/iyzqp6PACaJFuZyy3NhXCV/%ED%94%8C%EB%A1%9C%EC%9A%B0-%EC%B0%A8%ED%8A%B8?node-id=0-1&t=YSSYMsRnEiiUKCWl-1)**


| 판매자 라이브 및 방송 관리 |
| :--- |
| ![판매자라이브](./README_ASSETS/플로우_판매자라이브.png) |

<br>


| 구매자 라이브 흐름 | 예약 및 거래 관리 |
| :---: | :---: |
| ![구매자라이브](./README_ASSETS/플로우_구매자라이브.png) | ![예약자거래](./README_ASSETS/플로우_예약자거래.png) |
| ![판매자거래](./README_ASSETS/플로우_판매자거래.png) | ![구매자거래](./README_ASSETS/플로우_구매자거래.png) |

<br>


| 회원가입 및 프로필 |
| :---: |
| ![회원가입](./README_ASSETS/플로우_회원가입.png) |

</details>

<details>
<summary><b>2. 사이트맵</b></summary>
<br>

> 🔗 **[Figma 바로가기](https://www.figma.com/board/Qd3Z0QqPRWpHFFHuvxOYb6/%EC%82%AC%EC%9D%B4%ED%8A%B8%EB%A7%B5?node-id=0-1&t=hdWCgZr4dAJ8g7jc-1)**

<img src="./README_ASSETS/사이트맵.png" width="100%">

</details>



<details>
<summary><b>3. 화면 정의서 및 실제 서비스 화면</b></summary>
<br>

> 🔗 **[Figma 바로가기](https://www.figma.com/design/BgbZDFWZuNyZHxzpBGGUuK/%ED%99%94%EB%A9%B4%EC%A0%95%EC%9D%98%EC%84%9C?node-id=0-1&t=LaMP6YG1lHKQ1K5k-1)**

**◽ Figma 화면 정의서**
![Figma](./README_ASSETS/화면정의서.png)

**◽ 실제 서비스 화면**
| | | | |
| :---: | :---: | :---: | :---: |
| ![인트로](./README_ASSETS/인트로화면.png)<br><b>인트로 화면</b> | ![로그인](./README_ASSETS/소셜회원.png)<br><b>로그인 화면</b> | ![닉네임](./README_ASSETS/추가정보입력닉네임.png)<br><b>닉네임 입력</b> | ![지역](./README_ASSETS/추가정보입력지역.png)<br><b>지역 입력</b> |
| ![라이브목록](./README_ASSETS/현재%20진행중인%20라이브%20목록.png)<br><b>라이브 목록</b> | ![쇼츠목록](./README_ASSETS/쇼츠.jpg)<br><b>쇼츠 목록</b> | ![방송예정](./README_ASSETS/방송예정목록.jpg)<br><b>라이브 예정 상품</b> | ![마이페이지](./README_ASSETS/마이페이지.JPG)<br><b>프로필 페이지</b> |
| ![라이브](./README_ASSETS/라이브.png)<br><b>라이브</b> | ![구매하기](./README_ASSETS/라이브%20구매.png)<br><b>구매하기</b> | ![라이브물건](./README_ASSETS/라이브물건목록.png)<br><b>방송 상품 목록</b> | ![쇼츠](./README_ASSETS/쇼츠.png)<br><b>쇼츠</b> |
| ![정보수정](./README_ASSETS/회원정보수정.jpg)<br><b>회원정보수정</b> | ![지역수정](./README_ASSETS/지역수정.jpg)<br><b>지역수정 화면</b> | ![캘린더](./README_ASSETS/캘린더일정.png)<br><b>캘린더 일정</b> | ![예정정보](./README_ASSETS/라이브정보.png)<br><b>라이브 예정 정보</b> |
| ![방송생성1](./README_ASSETS/라이브생성모달1.png)<br><b>방송 생성 1</b> | ![방송생성2](./README_ASSETS/라이브생성모달2.png)<br><b>방송 생성 2</b> | ![카테고리](./README_ASSETS/카테고리분류.jpg)<br><b>카테고리 분류</b> | ![쇼츠보기](./README_ASSETS/쇼츠.jpg)<br><b>쇼츠 보기</b> |
| ![쇼츠요약](./README_ASSETS/쇼츠ai요약.png)<br><b>쇼츠 AI 요약</b> | ![쇼츠판매](./README_ASSETS/쇼츠구매하기.jpg)<br><b>쇼츠 구매 내역</b> | ![거래상세](./README_ASSETS/거래상세.jpg)<br><b>거래 상세 보기</b> | ![채팅](./README_ASSETS/채팅.png)<br><b>채팅 화면</b> |
| ![거래파기](./README_ASSETS/거래파기.jpg)<br><b>거래 파기 화면</b> | ![시간변경](./README_ASSETS/거래시간변경요청.jpg)<br><b>거래 시간 변경 요청</b> | | |

</details>


<details>
<summary><b>4. 데이터베이스 ERD</b></summary>
<br>

![ERD](./README_ASSETS/ERD.png)

</details>


<details>
<summary><b>5. API 명세서</b></summary>
<br>

> 🔗 **[Notion 바로가기](https://frill-binder-672.notion.site/API-155bfdb8ba308138b66dd2986e288d32)**

|  |  |
| :---: | :---: |
| ![api1](./README_ASSETS/API1.PNG) | ![api2](./README_ASSETS/API2.PNG) |
| ![api3](./README_ASSETS/API3.PNG) | ![api4](./README_ASSETS/API4.PNG) |
| ![api5](./README_ASSETS/API5.PNG) | |

</details>

<details>
<summary><b>6. 기능 명세서</b></summary>
<br>

> 🔗 **[Notion 바로가기](https://www.notion.so/1518e7b0237c8273b0b9815c4cf85c31)**


</details>





## 🛠 기술 스택

###  Frontend
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/><img src="https://img.shields.io/badge/ReduxToolkit-764ABC?style=flat-square&logo=redux&logoColor=white"/><img src="https://img.shields.io/badge/Material%20UI-0081CB?style=flat-square&logo=mui&logoColor=white"/><img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white"/>

###  Backend & Security
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/><img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"/><img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/><img src="https://img.shields.io/badge/OAuth%202.0-000000?style=flat-square&logoColor=white"/>

### Database & Cache
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/><img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>

### Infra & DevOps
<img src="https://img.shields.io/badge/Amazon%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white"/><img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/><img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/><img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white"/><img src="https://img.shields.io/badge/Certbot-000000?style=flat-square&logo=letsencrypt&logoColor=white"/>

### External Services
<img src="https://img.shields.io/badge/Firebase%20Cloud%20Messaging-FFCA28?style=flat-square&logo=firebase&logoColor=black"/><img src="https://img.shields.io/badge/OpenVidu-000000?style=flat-square&logo=webrtc&logoColor=white"/><img src="https://img.shields.io/badge/Clova%20AI-03C75A?style=flat-square&logo=naver&logoColor=white"/>

### Collaboration & Tools
<img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white"/><img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white"/><img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white"/><img src="https://img.shields.io/badge/Mattermost-0058CC?style=flat-square&logo=mattermost&logoColor=white"/>

## 🛠 아키텍처 설계도

![architecture](./README_ASSETS/아키텍처.png)

## 👥 팀원 소개

<div align="center">


| **박민지** | **김용원** | **라송연** |
| :---: | :---: | :---: |
| 팀장 / BE | 인프라 / BE | BE |
| **구고운** | **윤채영** | **김해인** |
| FE | FE | FE |

</div>

![0](https://github.com/user-attachments/assets/de64e956-2f62-4d42-8932-3216b354091c)

<br>

## 📄 목차

- [📚 개발일지](#-개발일지)

- [👥 팀 문화](#-팀-문화)

- [🛠 기술 스택 선정](#-기술-스택-선정)

<br>

## 📚 개발일지

> 우리는 매일 개발일지를 작성하며 개인의 지식이 팀의 지식이 되도록 노력했어요!

### <img src="https://i.ibb.co/pL8Ddpj/image.png" width=20> 백엔드 개발일지

#### 게임 로직 & 소켓

| 날짜 | 제목                      | 링크                                                                                      |
|----|-------------------------|-----------------------------------------------------------------------------------------|
| 24. 11. 4. | Nest에서 Socket.io 설정하기 | [보러가기](https://www.notion.so/s0n9/BE-Socket-io-445b9a32770549798bcabef3e1b3aa8f?pvs=4)  |
| 24. 11. 5. | 게임방 생성, 입장, 채팅 구현       | [보러가기](https://www.notion.so/s0n9/4d49152af73e43ef8b3629b149ea85f4?pvs=4)               |
| 24. 11. 6. | 다중 서버 관련 게임방 진행 논의    | [보러가기](https://s0n9.notion.site/24f22bf51ee544119269be8d5e1e4003?pvs=4) |
| 24. 11. 11. | exitRoom 전송, host 전이    | [보러가기](https://www.notion.so/s0n9/exitRoom-host-13bc2492516b808cb13bf9529767d120?pvs=4) |
| 24. 11. 13. | 게임방 옵션 설정부터 게임 진행       | [보러가기](https://www.notion.so/s0n9/13dc2492516b802fbff1d9d5534a2eb8?pvs=4)               |
| 24. 11. 14. | 퀴즈 진행 마무리 및 ioredis-mock 통한 테스트        | [보러가기](https://s0n9.notion.site/ioredis-mock-dfe9be8ff56044e98c694206cc3c3017?pvs=4)               |
| 24. 11. 25. | 서바이벌 모드 구현              | [보러가기](https://www.notion.so/s0n9/b1717e90741f459eb4c37592b85005e6?pvs=4)               |
| 24. 11. 25. | 재접속 구현                  | [보러가기](https://www.notion.so/s0n9/149c2492516b800c8315cfc71fba8b64?pvs=4)               |
| 24. 12. 3. | 서바이벌 디버깅              | [보러가기](https://s0n9.notion.site/9312d2cee9b14360bd949a2b4c41c55d?pvs=4)               |

#### Redis & DB

| 날짜 | 제목                  | 링크                                                                              |
|----|---------------------|---------------------------------------------------------------------------------|
| 24. 11. 7. | MySQL 세팅            | [보러가기](https://www.notion.so/s0n9/MySQL-137c2492516b80d0b8c6ef23c60f30a3?pvs=4) |
| 24. 11. 7. | 퀴즈셋을 위한 ERD, API 명세 만들기            | [보러가기](https://s0n9.notion.site/ERD-API-649390a849f74008ae383826c4304dc5?pvs=4) |
| 24. 11. 11. | Redis 자료구조 설계       | [보러가기](https://www.notion.so/s0n9/Redis-340cdc14d7a34608bccbe0718aa304d5?pvs=4) |
| 24. 11. 12. | 기존 세션 로직 Redis로 바꾸기 | [보러가기](https://www.notion.so/s0n9/Redis-5895bd740f784efba285718648cf9f76?pvs=4) |
| 24. 11. 18. | 실제 퀴즈셋 연동  | [보러가기](https://www.notion.so/s0n9/redis-45494bc06b47418fa0861751a8d4a892?pvs=4) |
| 24. 11. 19. | redis 구독부분 리팩토링, 예외처리  | [보러가기](https://www.notion.so/s0n9/621c15b70b594ff0ade0c205db0b0dc8) |
| 24. 11. 20. | redis 방정리 구현        | [보러가기](https://www.notion.so/s0n9/redis-62dac92313544fa2919ae858cceb98ed?pvs=4) |

#### 인프라 & 배포

| 날짜 | 제목                | 링크                                                                              |
|----|-------------------|---------------------------------------------------------------------------------|
| 24. 11. 4. | 클라우드 환경 구축        | [보러가기](https://www.notion.so/s0n9/134c2492516b80fd841ac9cf7a181758?pvs=4)       |
| 24. 11. 4. | 자동배포 구현, nginx 설정 | [보러가기](https://www.notion.so/s0n9/nginx-54ecf246ded74011bc7d290c68ef8690?pvs=4) |
| 24. 11. 8. | 클라우드 마이크로 서버 세팅   | [보러가기](https://www.notion.so/s0n9/9ef592ef9c034f1883f467914011346e?pvs=4)       |
| 24. 11. 11. | 클라우드 비용 계획 논의   | [보러가기](https://s0n9.notion.site/feadd39d5f85403ba3af043a6af0007d?pvs=4)       |
| 24. 11. 13. | 클라우드 유료 서버 세팅   | [보러가기](https://s0n9.notion.site/ac8c1f7159094c17919b61fd6c7dd097?pvs=4)       |
| 24. 11. 13 | 모니터링 세팅 계획          | [보러가기](https://www.notion.so/s0n9/eae887ac8c3849649ad9d0d1120130a5?pvs=4)       |
| 24. 11. 25. | 핀포인트 도입           | [보러가기](https://www.notion.so/s0n9/5a1e14f717e84d5a9957a261b5550eb6?pvs=4)       |
| 24. 11. 26. | 로그기반 모니터링 구현        | [보러가기](https://www.notion.so/s0n9/e06f9bceb4cb40838bfa58127f1586e9)       |

#### API & 성능 최적화

| 날짜 | 제목              | 링크                                                                            |
|----|-----------------|-------------------------------------------------------------------------------|
| 24. 11. 11. | 퀴즈 API 개발(엔티티구현, 조회) | [보러가기](https://s0n9.notion.site/API-53d4bb60e6af47f39b37d21f484591ec?pvs=4) |
| 24. 11. 13. | 퀴즈 API 개발(생성, 수정, 삭제) | [보러가기](https://s0n9.notion.site/API-db-test-code-66de19cbe45d430ab143538c63ed1ec4?pvs=4) |
| 24. 11. 18. | 퀴즈셋 관련 API 리팩토링 | [보러가기](https://www.notion.so/s0n9/API-35c3582ab9914b39810ab73eeabd875f?pvs=4) |
| 24. 11. 20. | 커서 페이징으로 변경     | [보러가기](https://www.notion.so/s0n9/cd0d016dc67d44579b53f5d121ece7a2?pvs=4)     |
| 24. 11. 19. | 소켓 서버를 멀티 프로세스로 돌리기까지   | [보러가기](https://s0n9.notion.site/4ae9b06113ac4f62bdf3afa31e0140ab?pvs=4) |
| 24. 11. 21. | 멀티 프로세스 버그 수정   | [보러가기](https://www.notion.so/s0n9/fix-3716a919cc2548e2aa763425af2feef8?pvs=4) |
| 24. 11. 25. | Socket.io 부하테스트하기까지 험난한 과정   | [보러가기](https://s0n9.notion.site/Socket-io-7dec035ba92b44498c71c6ee7b372d11?pvs=4)     |
| 24. 12. 02. | 멀티 프로세스 추가 부하테스트   | [보러가기](https://s0n9.notion.site/ffd4a3b200034d15a0146874bcccd06b?pvs=4)     |
| 24. 12. 03. | 부하테스트를 통한 성능 개선  | [보러가기](https://www.notion.so/s0n9/1b3254ba0155499ba472714e5cb017e8?pvs=4)     |
| 24. 12. 20. | Full Text Search를 이용한 퀴즈검색 50% 성능개선  | [보러가기](https://github.com/boostcampwm-2024/web10-QuizGround/wiki/Full-Text-Search%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-%ED%80%B4%EC%A6%88%EA%B2%80%EC%83%89-50%25-%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0)     |

### <img src="https://i.ibb.co/31t2ky0/image.png" width=20> 프론트엔드 개발일지

#### UI/UX

| 날짜 | 제목           | 링크                                                                           |
|----|--------------|------------------------------------------------------------------------------|
| 24. 11. 4. | 메인 페이지 개발    | [보러가기](https://www.notion.so/s0n9/b52d0b5e167f4fc8bd23e0e51665814f?pvs=4)    |
| 24. 11. 5.  | 게임 대기방 레이아웃  | [보러가기](https://www.notion.so/s0n9/aa6d88a549294e699fc65645184adcf5?pvs=4)    |
| 24. 11. 12. | 게임 진행방 관련 UI | [보러가기](https://www.notion.so/s0n9/UI-88bc496f39ba4c7b9558e56aa541c685?pvs=4) |
| 24. 11. 19. | 로그인/회원가입 페이지 | [보러가기](https://www.notion.so/s0n9/da8aef0de0114ba9bd5d3afd0d04b067?pvs=4)    |
| 24. 11. 26. | 채팅스크롤 스로틀링   | [보러가기](https://www.notion.so/s0n9/facd5bfec52043129977921bf6d8bc9b?pvs=4)    |
| 24. 11. 27. | 전체 디자인 작업    | [보러가기](https://www.notion.so/s0n9/d4c61c639d654cdaa358abc1af8f09b9?pvs=4)    |

#### 성능 최적화

| 날짜 | 제목              | 링크                                                                                    |
|----|-----------------|---------------------------------------------------------------------------------------|
| 24. 11. 26. | playerStore 최적화 | [보러가기](https://www.notion.so/s0n9/playerStore-87e421da48784a24912c62f520572047?pvs=4) |
| 24. 11. 26. | 채팅 리렌더링 최적화     | [보러가기](https://www.notion.so/s0n9/80f519fe02d347518cfa715a2ac9a02e?pvs=4)             |

#### 게임 로직 & 실시간 통신

| 날짜 | 제목              | 링크                                                                                   |
|----|-----------------|--------------------------------------------------------------------------------------|
| 24. 11. 6.  | 게임 상태 관리 구현     | [보러가기](https://www.notion.so/s0n9/socket-5f5b83e620fa4cab9239cd6fd65a2126?pvs=4)     |
| 24. 11. 6. | 캐릭터 렌더링         | [보러가기](https://www.notion.so/s0n9/io-zustand-294bf9d66b1d4758a10e17b0ab1b6192?pvs=4) |
| 24. 11. 7. | 채팅 기능 개선        | [보러가기](https://www.notion.so/s0n9/eb16503a39f44a35b9e268c8fdc882c6?pvs=4)            |
| 24. 11. 18. | 서버-클라이언트 시간 동기화 | [보러가기](https://www.notion.so/s0n9/868b4ad23e664b70afd71c0635d09f62?pvs=4)            |

#### 테스트 & 최적화

| 날짜 | 제목             | 링크                                                                           |
|----|----------------|------------------------------------------------------------------------------|
| 24. 11. 13. | 소켓 모킹 테스트      | [보러가기](https://www.notion.so/s0n9/ebb056e29db04f499fbeb14eb1a91fea?pvs=4)    |
| 24. 11. 14. | 무한 QA 테스트      | [보러가기](https://www.notion.so/s0n9/QA-bf4aa60814f248788fa1b53d6700f2fb?pvs=4) |
| 24. 11. 25. | 프론트엔드 폴더 구조 개선 | [보러가기](https://www.notion.so/s0n9/569bd011dad84f03979c109f41bf5437?pvs=4)    | |

<br>

## 👥 팀 문화

> 우리는 이런 문화로 협업했어요!

### 협업 방식

- **데일리 스크럼**: 매일 오전 10시에 스트레칭 , tmi 공유, 할 일 분배

- **데일리 회고**: 매일 오후 6시 20분에 하루 동안의 작업과 느낀 점 공유하며 개선점 파악 / [보러가기](https://www.notion.so/s0n9/e6fc70895b2a433db2b14a9d2faef5fe?pvs=25)

- **페어 프로그래밍**: 복잡한 로직, 핵심 비즈니스 로직은 페어로 작업 진행

- **게더 타운**: 필요할 시 즉시 소통할 수 있도록 하여 실제 사무실에 있는 느낌을 주고 재택근무 단점 최소화

- **코드 리뷰**: PR merge 전 최소 3명의 리뷰 필수로 하여 코드 리뷰 진행

- **기술 공유**: 주 1회 팀 내 기술 문서 작성 및 리뷰 진행

### 팀원 소개

|                                                   김상혁                                                    |                                                   김준기                                                   |                                                   송건석                                                   |                                                   유동훈                                                   |                                                   박준우                                                   |
|:--------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|
| <img src="https://avatars.githubusercontent.com/u/123712285?v=4" width="120" height="120" alt="김상혁 프로필"> | <img src="https://avatars.githubusercontent.com/u/54887575?v=4" width="120" height="120" alt="김준기 프로필"> | <img src="https://avatars.githubusercontent.com/u/12987674?v=4" width="120" height="120" alt="송건석 프로필"> | <img src="https://avatars.githubusercontent.com/u/50190387?v=4" width="120" height="120" alt="유동훈 프로필"> | <img src="https://avatars.githubusercontent.com/u/97427744?v=4" width="120" height="120" alt="박준우 프로필"> |
|                                                    BE                                                    |                                                   FE                                                    |                                                   BE                                                    |                                                   BE                                                    |                                                   FE                                                    |
|                                [@NewCodes7](https://github.com/NewCodes7)                                |                                  [@ijun17](https://github.com/ijun17)                                   |                             [@songbuild00](https://github.com/songbuild00)                              |                            [@DongHoonYu96](https://github.com/DongHoonYu96)                             |                                [@always97](https://github.com/always97)     

#### 김상혁 (BE)

- "기계와 사람 모두 이해하는 코드를 작성합니다"

#### 송건석 (BE)

- "사용자 경험을 위해서는 안정성이 무엇보다 중요합니다"

#### 유동훈 (BE)

- "문서화와 테스트는 개발의 시작이자 끝입니다"

#### 김준기 (FE)

- "사용자 관점에서 생각하고 디테일에 집중합니다"

#### 박준우 (FE)

- "좋은 코드는 팀원 모두가 이해할 수 있는 코드입니다"

<br>

## 🛠 기술 스택 선정

> 우리는 이러한 생각으로 기술을 선택했어요!

### Common

| 기술                                                                 | 핵심 선정 이유                                     | 상세 내용                                                                               |
|--------------------------------------------------------------------|----------------------------------------------|-------------------------------------------------------------------------------------|
| <img src="https://socket.io/images/logo.svg" width="20"> Socket.IO | • 자동 재연결 지원<br>• room, namespace 등의 편의 기능 지원 | [보러가기](https://www.notion.so/s0n9/Socket-io-b9c27d05cc7f49edaf15c8105cb057eb?pvs=4) |

### Frontend

| 기술                                                                                                       | 핵심 선정 이유                     | 상세 내용                                                                                 |
|----------------------------------------------------------------------------------------------------------|------------------------------|---------------------------------------------------------------------------------------|
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="20"> React | • 동적인 사용자 인터페이스와 빠른 상태 변화 대응 | [보러가기](https://www.notion.so/s0n9/React-00cb85de21694d398a6d65a27f2f9610?pvs=4)       |
| <img src="https://vitejs.dev/logo.svg" width="20"> Vite                                                  | • 빠른 개발 환경<br>• 효율적인 빌드 시스템  | [보러가기](https://www.notion.so/s0n9/Vite-a88ad137db8944ed93c3cfa87c664a4d?pvs=4)        |
| 🐻 Zustand                                                                                               | • 가벼운 상태관리<br>• 직관적인 API     | [보러가기](https://www.notion.so/s0n9/Zustand-9c049099398e46b7aa87979ee1979b70?pvs=4)     |
| 🎨 TailwindCSS                                                                                           | • 빠른 UI 개발<br>• 작은 번들 사이즈    | [보러가기](https://www.notion.so/s0n9/Tailwind-6dd9fccbff3945c2aa5bb7c4b782fd33?pvs=4)    |
| <img src="https://mswjs.io/icon.svg" width="20"> MSW                                                     | • 독립적인 개발 환경<br>• API 모킹     | [보러가기](https://www.notion.so/s0n9/msw-9145d2f734a54c40981e9e48bd5d07b5?pvs=4)         |
| 🔄 TanStack-query                                                                                           | • 서버 상태 관리<br>• 효율적인 캐싱      | [보러가기](https://www.notion.so/s0n9/react-query-151c2492516b8003bdf7d62911646fa6?pvs=4) |

### Backend

| 기술                                                                                                             | 핵심 선정 이유                           | 상세 내용                                                                             |
|----------------------------------------------------------------------------------------------------------------|------------------------------------|-----------------------------------------------------------------------------------|
| <img src="https://nestjs.com/img/logo-small.svg" width="20"> NestJS                                            | • 공통 개발환경에서 비슷한 코드생산 <br>• 모듈화된 아키텍처 | [보러가기](https://www.notion.so/s0n9/Nest-js-5589dea76e5c4cc89a42f78040d17309?pvs=4) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" width="20"> Redis       | • 다중 was 동기화 용도 <br>• 게임 서비스에서 빠른응답 | [보러가기](https://www.notion.so/s0n9/Redis-f835b112bd3448948a776f07baf8e941?pvs=4)   |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" width="20"> MySQL       | • 사용경험 존재 <br>• 6주라는 짧은 개발기간 | [보러가기](https://www.notion.so/s0n9/MySQL-6a7f204dc24a4a0a934fa393229aa509?pvs=4)   |
| <img src="https://raw.githubusercontent.com/typeorm/typeorm/master/resources/logo_big.png" width="20"> TypeORM | • 사용 경험 존재 <br>• NestJS와 높은 호환성    | [보러가기](https://www.notion.so/s0n9/TypeORM-151c2492516b800b9703f8d6cfbfceda?pvs=4) |

### DevOps & Tools

| 기술                                                                                                       | 핵심 선정 이유                   | 상세 내용                                                                                          |
|----------------------------------------------------------------------------------------------------------|----------------------------|------------------------------------------------------------------------------------------------|
| <img src="https://www.ncloud.com/public/img/logo-m.png" width="20"> NCP                                  | • 안정적인 국내 서비스<br>• 크레딧 지원  | [보러가기](https://www.notion.so/s0n9/Naver-Cloud-Platform-11764743d3d440d0b819c38042f0a9d8?pvs=4) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" width="20"> Nginx | • 효율적인 로드밸런싱<br>• 동시접속 처리  | [보러가기](https://www.notion.so/s0n9/NginX-73ec34b93694427e8d888e52581ce454?pvs=4)                |
| <img src="https://github.com/actions.png" width="20"> GitHub Actions                                     | • 자동화된 CI/CD<br>• 낮은 러닝 커브 | [보러가기](https://www.notion.so/s0n9/GitHub-Actions-151c2492516b8071b39af91bcf4a954e?pvs=4)       |
                            
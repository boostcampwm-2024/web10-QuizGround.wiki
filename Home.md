<div align="center">
  <h1>QuizGround</h1>
</div>

![0](https://github.com/user-attachments/assets/de64e956-2f62-4d42-8932-3216b354091c)

<br>

## 📚 개발일지

### 🔥 백엔드

#### 퀴즈 진행 관련
- [241111] 실시간 퀴즈 게임 상태 관리 구현 (링크)
  - 게임 상태 머신 설계
  - Redis Pub/Sub을 활용한 실시간 상태 동기화
- [241119] 퀴즈 답안 처리 및 점수 시스템 구현 (링크)
  - 동시성 제어를 통한 답안 처리
  - 실시간 리더보드 구현

#### Redis 아키텍처
- [241108] Redis 데이터 모델링과 세션 관리 (링크)
  - 게임 상태 데이터 구조 설계
  - Redis TTL을 활용한 메모리 관리
- [241115] Redis Cluster 구성과 성능 최적화 (링크)
  - Pipeline을 통한 성능 개선
  - Cluster 모드 도입과 부하 분산

#### 배포 및 인프라
- [241105] NestJS 멀티 프로세스 아키텍처 구현 (링크)
  - Node.js Cluster 모드 도입
  - PM2를 활용한 프로세스 관리
- [241122] 무중단 배포 파이프라인 구축 (링크)
  - GitHub Actions 자동화
  - Blue-Green 배포 전략

### 🎨 프론트엔드
(프론트엔드 개발일지도 같은 구조로 추가)

## 👥 팀 문화

### 협업 방식
- **데일리 스크럼**: 매일 오전 10시, 진행 상황과 블로커 공유
- **페어 프로그래밍**: 복잡한 로직은 페어로 작업하여 코드 품질 향상
- **코드 리뷰**: PR 전 최소 2명의 리뷰 필수
- **기술 공유**: 주 1회 팀 내 기술 공유 세션 진행

### 팀원 소개
#### 김상혁 (BE)
- "문제의 본질을 파악하고 근본적인 해결책을 찾으려 노력합니다."
- 주요 기여: Redis 아키텍처 설계, 성능 최적화

(다른 팀원들도 같은 형식으로 추가)

## 🛠 기술 스택 선정 이유

### Backend
- **NestJS**
  - TypeScript 지원으로 타입 안정성 확보
  - 모듈화된 아키텍처로 유지보수성 향상
  - 풍부한 웹소켓 지원

- **Redis**
  - 실시간 게임 상태 관리에 최적화된 인메모리 DB
  - Pub/Sub 기능으로 실시간 이벤트 처리
  - 클러스터 모드로 확장성 확보

(다른 기술 스택도 같은 형식으로 추가)

---
마크다운 파일로 작성되어 있으며, 깔끔하고 체계적인 구조를 가지고 있습니다. 각 항목은 필요에 따라 확장 가능하며, 실제 내용은 노션 링크로 연결됩니다.

## 🤗 시크릿주주 팀 소개

|김상혁|김준기|송건석|유동훈|박준우|
|:---:|:---:|:---:|:---:|:---:|
|<img src="https://avatars.githubusercontent.com/u/123712285?v=4" width="120" height="120" alt="김상혁 프로필">|<img src="https://avatars.githubusercontent.com/u/54887575?v=4" width="120" height="120" alt="김준기 프로필">|<img src="https://avatars.githubusercontent.com/u/12987674?v=4" width="120" height="120" alt="송건석 프로필">|<img src="https://avatars.githubusercontent.com/u/50190387?v=4" width="120" height="120" alt="유동훈 프로필">|<img src="https://avatars.githubusercontent.com/u/97427744?v=4" width="120" height="120" alt="박준우 프로필">|
|BE|FE|BE|BE|FE|
|[@NewCodes7](https://github.com/NewCodes7)|[@ijun17](https://github.com/ijun17)|[@songbuild00](https://github.com/songbuild00)|[@DongHoonYu96](https://github.com/DongHoonYu96)|[@always97](https://github.com/always97)
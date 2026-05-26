# Jungwook Park — AI Agent Engineer

저는 커뮤니케이션 중심으로 실용적인 AI 에이전트 시스템을 설계하고 구축합니다.

- 연락처: qkrqud94@gmail.com
- 포트폴리오: https://yurip94.github.io/index.html

### 프로젝트

#### [Pommit]

- 2026.01 ~ 현재

GitHub commit과 활동 이력을 기반으로 개발자 포트폴리오를 생성하는 AI 에이전트 시스템입니다. 회사의 요구 역량과 사용자의 실제 역량을 각각 분석한 뒤, 둘 사이의 연결점을 포트폴리오 형태로 재구성합니다.

LangGraph · Portfolio Generation · Skill Extraction · Workflow Design

Company Analysis Pipeline: repo, tech blog, JD 기반 요구 역량 분석
User Analysis Pipeline: raw, outline, commit, episode 기반 역량 추출
Agent I/O 계약 설계와 병렬/순차 오케스트레이션 구조 정의
채용공고 스크래핑, 기술 블로그 파싱, 구조화 산출물 생성 기능 구현

---

#### [upstage_workflow_pjt]

- 2026.02

보험금 지급거절 통지서를 받은 사용자가 재심의를 준비할 수 있도록 돕는 AI 워크플로우입니다. 온보딩, 증거 수집, 데이터 분석의 세 단계로 나누어 복잡한 판단 흐름을 사용자 친화적으로 재구성했습니다.

RAG · Re-ranking · HyDE · Evidence Pack

약관 조항 RAG 검색과 판례·분쟁 사례 기반 유사 근거 탐색
top-10 검색 후 재랭킹을 적용한 근거 비교 구조 구현
HyDE 기반 4가지 쿼리 변형 모드 설계
성공 확률 LOW/MEDIUM/HIGH 분류와 증거 팩 생성 흐름 구성

---

#### [Envoy AI Gateway]

-2026.01~2026.02

여러 서비스의 LLM 호출을 단일 Gateway로 통합하고, Redis 기반 단기 대화 메모리를 도입한 인프라 프로젝트입니다. v0.5 버전업과 함께 ExtProc·Body Mutation을 통해, 앱 코드 변경 없이 인프라 수준에서 대화 연속성을 확보했습니다.

Envoy AI Gateway · Redis · Kubernetes · ExtProc · Body Mutation

Redis 기반 세션 메모리로 단기 컨텍스트 연속성 구현
ExtProc 기반 Body Mutation으로 LLM 요청에 히스토리 실시간 주입
Fail-Open / Strict Timeout / Circuit Breaker 운영 안정성 전략 도입
CRD 버전 혼동·아키텍처 이해 부족·Silent Failure 트러블슈팅 경험



### 이력/경험
- Softon Entertainment — 게임 기획 / 캐릭터, 전투 밸런스 
- 세텍 - 사운드 엔지니어
- 모델 및 배우 활동 - [![Naver](https://img.shields.io/badge/Naver-03C75A?style=flat&logo=naver&logoColor=white)](https://search.naver.com/search.naver?where=nexearch&sm=tab_etc&mra=bjky&pkid=1&os=1972608&qvt=0&query=%EB%B0%B0%EC%9A%B0%20%EB%B0%95%EC%A0%95%EC%9A%B1)

### 학력/교육
- 한양 사이버 대학교 — 컴퓨터공학과 / 1학년 재학중
- UPSTAGE AI Agent Service deploy - SESAC (Seoul Software ACademy)
- Microsoft AI Engineer 과정 수강중
- KGA 게임 기획 아카데미 / 2021년 12월 ~ 2022 6월

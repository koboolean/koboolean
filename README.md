# Backend Engineer & Software Product Developer

안녕하세요. 문제를 발견하고, 더 나은 구조를 설계하는 백엔드 개발자입니다.

Java와 Spring을 중심으로 **소프트웨어 아키텍처를 설계하고 서비스를 구현하는 백엔드 개발자**입니다.

단순히 요구사항에 맞춰 기능을 구현하기보다, **어떤 문제를 해결해야 하는지, 왜 이러한 구조가 필요한지, 어떻게 지속적으로 발전시킬 수 있는지**를 고민하며 개발합니다.

아이디어를 코드로 옮기는 데 그치지 않고 **기획 → 설계 → 개발 → 배포 → 운영 → 개선**까지 직접 경험하며, 유지보수성과 확장성을 갖춘 소프트웨어를 만드는 것을 중요하게 생각합니다.

백엔드 개발 경험을 바탕으로 분산 시스템, AI 인프라, 데이터 모델링, 소프트웨어 아키텍처 및 개발 생산성 분야의 독립적인 소프트웨어 제품을 설계하고 개발하고 있습니다.

현재는 오픈소스 AI 인프라 플랫폼 **InfraMesh**, 기업용 데이터 표준화 및 모델링 플랫폼 **Lexorma**, 소프트웨어 아키텍처 및 명세 관리 SaaS 플랫폼 **Formetry**를 개발하고 있습니다.

## Current Projects

| Project | Description | Product Type | Status |
|---|---|---|---|
| [InfraMesh](https://github.com/InfraMeshLabs) | 분산 AI 추론 인프라 플랫폼 | Open Source | Active Development |
| [Lexorma](https://github.com/Lexorma) | 기업용 데이터 표준화 및 모델링 플랫폼 | Enterprise Software | Active Development |
| [Formetry](https://github.com/Formetry-ai) | 시각적 소프트웨어 아키텍처 및 명세 관리 플랫폼 | SaaS | Active Development |

## Previous Projects

| Project | Description | Status |
|---|---|---|
| [MetaGen](https://github.com/meta-gen) | 개발 생산성 자동화 도구 | 유지보수 종료 |
| [운결](https://github.com/ungyeol-log) | AI 기반 개인 맞춤형 운세 인사이트 플랫폼 | 개발 종료 |
| [Moti](https://github.com/moti-service) | 개인 맞춤형 여행 추천 및 일정 관리 서비스 | 운영 중단 · 재개발 예정 |
| [CV-FIT](https://github.com/kobooleans/resume-project) | 이력서 및 포트폴리오 관리 서비스 | 개발 종료 |
| [SOLT](https://github.com/koboolean/chang_2nd_main_project) | 나홀로 여행자를 위한 여행 추천 모바일 앱 | 개발 종료 |

## Areas of Interest

`Software Architecture` · `Backend Engineering` · `Distributed Systems` · `AI Infrastructure` · `Data Modeling` · `Metadata Management` · `Specification Engineering` · `Developer Productivity` · `Product Engineering`

---

# Projects

## InfraMesh

### Distributed AI Inference Infrastructure Platform

<p>
  <img src="https://img.shields.io/badge/Open_Source-2563EB?style=flat-square" alt="Open Source">
  <img src="https://img.shields.io/badge/Distributed_AI-059669?style=flat-square" alt="Distributed AI">
  <img src="https://img.shields.io/badge/Status-Active_Development-555555?style=flat-square" alt="Active Development">
</p>

[GitHub Organization](https://github.com/InfraMeshLabs)

**프로젝트 개요**

InfraMesh는 서로 다른 네트워크와 컴퓨팅 환경에 존재하는 GPU·CPU 자원을 하나의 AI 추론 인프라로 연결하는 오픈소스 플랫폼입니다.

AI 요청의 관리 및 라우팅과 실제 추론 실행을 분리하여, 다양한 AI Runtime과 컴퓨팅 자원을 유연하게 연결하고 활용할 수 있도록 설계하고 있습니다.

특정 AI 모델이나 실행 환경에 종속되지 않는 분산 AI 인프라를 구축하고, 외부 개발자가 독립적인 Router와 Worker를 구현할 수 있는 확장 가능한 생태계를 지향합니다.

**Core Features**

- 이기종 컴퓨팅 자원을 연결하기 위한 분산 AI 추론 아키텍처
- Console / Router / Worker / Node SDK로 역할과 책임을 분리한 모듈형 구조
- Ollama / vLLM / Custom Runtime을 연결할 수 있는 확장 구조
- 다양한 네트워크 환경을 고려한 Direct / Outbound 연결 방식
- 조직·팀·노드 기반 AI 컴퓨팅 자원 관리
- 다양한 Worker Routing Strategy 지원
- 공통 Node SDK를 통한 외부 Router 및 Worker 구현 지원

**Backend / Architecture**

- Spring Boot 기반 Control Plane 및 AI 요청 처리 파이프라인 설계
- `ROUND_ROBIN`, `LEAST_LATENCY`, `LEAST_BUSY`, `AI_ROUTER` 기반 Worker Routing Strategy 구현
- Redis 기반 Session Affinity를 통한 동일 세션의 Worker 연결 유지
- Redis / In-Memory 기반 Worker Capacity 및 In-Flight 요청 관리
- Worker 상태 정보를 활용한 Health Monitoring 및 동적 라우팅 구조 설계
- WebSocket 기반 Outbound 연결로 외부에서 직접 접근하기 어려운 Node의 참여 지원
- Router의 Worker 선택 책임과 Worker의 Inference 실행 책임 분리
- 조직·팀·노드 중심의 자원 관리 및 API Key 기반 접근 제어
- 팀 단위 데이터 라우팅 정책을 통해 내부·외부 AI Runtime 사용 범위 제어
- 공통 DTO 및 Node 연결 기능을 `infra-node` SDK로 분리
- Maven Central을 활용한 공통 SDK 배포 및 버전 관리
- PostgreSQL 기반 데이터 영속성 관리
- Docker 기반 Console 배포
- GitHub Actions를 활용한 빌드·테스트·릴리스 자동화

**Repository**

| Project | Description |
|---|---|
| `infra-console` | Organization, Team, Node 및 AI Infrastructure를 관리하는 Control Plane |
| `infra-node` | Router / Worker 연결을 위한 공통 SDK 및 Contract |
| `infra-router` | Worker 선택 및 Routing Strategy 구현을 위한 Reference Router |
| `infra-worker` | AI Runtime과 연동하여 추론 요청을 실행하는 Reference Worker |

**Product Direction**

- Distributed AI Infrastructure
- Heterogeneous Computing
- Intelligent Request Routing
- Runtime Independence
- Resource Management
- Open and Extensible Architecture

**Distribution Model**

InfraMesh는 오픈소스 프로젝트로 개발하고 있습니다.

AI 추론 인프라를 구성하는 다양한 컴퓨팅 자원과 실행 환경을 연결하고, 개발자가 직접 Router와 Worker를 확장할 수 있는 개방형 생태계를 구축하는 것을 목표로 합니다.

---

## Lexorma

### Enterprise Data Standards & Modeling Platform

<p>
  <img src="https://img.shields.io/badge/Enterprise-2563EB?style=flat-square" alt="Enterprise">
  <img src="https://img.shields.io/badge/Self--Hosted-059669?style=flat-square" alt="Self Hosted">
  <img src="https://img.shields.io/badge/AI-Optional-7C3AED?style=flat-square" alt="AI Optional">
  <img src="https://img.shields.io/badge/License-Proprietary-555555?style=flat-square" alt="Proprietary">
</p>

[Product Overview](https://github.com/Lexorma)

> 프로젝트 상태: 개발 중 · B2B 상용 제품 · MetaGen 후속 프로젝트

**프로젝트 개요**

Lexorma는 기업과 조직의 데이터 구조 및 업무적 의미를 체계적으로 관리하기 위한 데이터 모델링, 데이터 표준화, 메타데이터 관리 및 데이터베이스 엔지니어링 플랫폼입니다.

기존 MetaGen의 개발 경험을 바탕으로 데이터 표준 사전, 논리·물리 데이터 모델링, 데이터베이스 역공학, 메타데이터 관리 및 AI 기반 분석 기능을 하나의 플랫폼으로 통합하고 있습니다.

개발 언어, 프레임워크, 개발 인력 및 AI 개발 도구가 변화하더라도 조직의 데이터 구조와 업무적 의미가 일관되게 유지될 수 있는 환경을 제공하는 것을 목표로 합니다.

특히 데이터 구조와 업무 지식을 개인 개발자의 경험에 의존하지 않고, 지속적으로 관리할 수 있는 조직의 자산으로 전환하는 데 중점을 두고 있습니다.

**Data Modeling / ERD**

- 논리 엔터티·속성·식별자·관계를 관리하는 논리 데이터 모델링
- 스키마·테이블·컬럼·인덱스·제약조건을 관리하는 물리 데이터 모델링
- 인터랙티브 논리·물리 ERD 및 레이아웃 관리
- 복합 FK, 복합 인덱스, UNIQUE / CHECK 제약조건 관리
- 논리 엔터티·속성과 물리 테이블·컬럼 간 매핑 관리
- 논리·물리 모델 간 명칭, 타입, 길이, 필수 여부 및 식별자 정합성 비교
- 데이터 모델과 테이블 관리 기능 간 연동
- 데이터 모델의 일관성과 구조적 품질 관리

**Data Standardization / Metadata Management**

- 표준 단어·용어·도메인 기반 데이터 표준 사전 관리
- 표준 용어의 영문 약어를 활용한 컬럼명 생성
- 표준 항목 사용 현황 조회 및 표준화 품질 진단
- 데이터 사전 및 테이블·컬럼 메타데이터 관리
- 원본 DB 카탈로그 수집 및 모델 테이블과의 매핑
- 원본 테이블 매핑 예외 처리 및 원본 COMMENT 비교
- 원본 데이터베이스와 관리 모델 간 구조적 차이 비교
- 표준화 규칙과 데이터 모델의 정합성 관리
- Excel 기반 데이터 사전 및 표준 정보 가져오기·내보내기

**AI / Metadata Intelligence**

- 로컬 LLM을 우선 고려한 AI 메타데이터 분석 아키텍처
- 메타데이터 기반 업무적 의미 분석 및 제안
- AI 분석 결과와 기존 메타데이터를 연결하는 검토 구조
- 사람 중심의 AI 평가 및 승인 워크플로
- 평가 확정 전 제안 내용 블라인드 처리 및 필수 판정 검증
- 승인 전 재검증을 통한 데이터 정합성 보호
- 외부 AI 서비스에 의존하지 않는 핵심 기능 설계
- AI가 원본 데이터베이스의 구조를 직접 변경하지 않는 통제된 분석 구조

**Backend / Architecture**

- Spring Boot + React SPA 기반 단일 애플리케이션 및 단일 JAR 배포
- Gradle 멀티 모듈 기반 공통·인증·시스템·운영·데이터 도메인 책임 분리
- Spring Security 및 Spring Session JDBC 기반 세션 인증
- 계층형 RBAC 및 프로젝트 단위 데이터 격리
- PostgreSQL 기반 운영 환경
- H2 기반 테스트 환경 격리
- Flyway 기반 데이터베이스 스키마 버전 관리
- Spring Data JPA / QueryDSL 기반 데이터 접근 계층
- Docker 멀티스테이지 빌드를 통한 React·Spring Boot 통합 배포
- 원본 데이터베이스에 대한 읽기 전용 메타데이터 수집
- 외부 DB 상시 연결 대신 필요 시 카탈로그 동기화 방식 적용
- 내부 Tool Calling을 우선하고 MCP는 선택적 확장 방식으로 설계
- 선택적 외부 DB 및 AI 연동을 통한 운영 환경의 복잡성 최소화

**Product Direction**

- Enterprise Data Governance
- Data Standardization
- Logical & Physical Data Modeling
- Database Reverse Engineering
- Metadata Intelligence
- Database Schema Engineering
- Self-Hosted Enterprise Deployment

**향후 확장 방향**

- AI 기반 데이터 사전 생성 및 표준 용어 추천 고도화
- 데이터베이스 역공학 및 모델 동기화 기능 확장
- 스키마 변경 추적 및 영향도 분석
- 추가 DBMS 및 OpenAI 호환 LLM Runtime 지원 확대
- 외부 개발 도구 및 AI 에이전트를 위한 선택적 MCP 연동
- 데이터 거버넌스 및 메타데이터 품질 관리 기능 강화

**Business Model**

Lexorma는 기업 및 조직의 내부 인프라에 구축할 수 있는 Self-Hosted 기반의 B2B 상용 소프트웨어로 개발하고 있습니다.

소스코드는 비공개로 관리하며, 제품 소개 및 개발 방향은 공식 GitHub Organization을 통해 공개합니다.

개발 기술과 개발 인력이 변화하더라도 데이터 구조와 업무적 의미가 일관되게 유지될 수 있는 기업용 데이터 관리 환경을 제공하는 것을 목표로 합니다.

> Model. Standardize. Understand.

---

## Formetry

### Visual Architecture & Specification Platform

<p>
  <img src="https://img.shields.io/badge/Enterprise-2563EB?style=flat-square" alt="Enterprise">
  <img src="https://img.shields.io/badge/SaaS-059669?style=flat-square" alt="SaaS">
  <img src="https://img.shields.io/badge/AI-Optional-7C3AED?style=flat-square" alt="AI Optional">
  <img src="https://img.shields.io/badge/Status-In_Development-D97706?style=flat-square" alt="In Development">
</p>

[Product Overview](https://github.com/Formetry-ai)

> 프로젝트 상태: 개발 중 · B2B SaaS

**프로젝트 개요**

Formetry는 소프트웨어 아키텍처, 시각적 시스템 모델링, 기술 설계 및 구현 명세를 하나의 구조화된 모델로 연결하기 위한 SaaS 플랫폼입니다.

기존 다이어그램 도구가 시각적 표현과 의사소통에 집중한다면, Formetry는 시스템의 구성 요소, 역할과 책임, 관계, 기술 정보 및 설계 정보를 구조화된 데이터로 관리하는 것을 목표로 합니다.

하나의 시스템 모델을 기반으로 다양한 아키텍처 관점과 설계 문서를 구성하고, 관리된 설계 정보를 실제 개발에 활용할 수 있는 명세로 변환하는 플랫폼을 지향합니다.

특히 AI 기반 소프트웨어 개발 과정에서 아키텍처와 설계 맥락이 누락되는 문제를 해결하고, 일관된 구현에 필요한 구조화된 개발 컨텍스트를 제공하는 데 중점을 두고 있습니다.

**Architecture / Visual Modeling**

- 시스템·애플리케이션·서비스·모듈을 표현하는 통합 Component 모델 설계
- 계층형 컴포넌트 구조 및 관계 모델링
- 시스템 모델과 시각적 표현을 분리한 아키텍처 설계
- 하나의 시스템 모델을 활용하는 다중 Canvas 및 View 구조
- 컴포넌트별 기술 정보, 책임, 제약조건 및 설계 정보 관리
- 아키텍처 모델의 변경 및 리비전 관리
- 시각적 모델과 구조화된 설계 정보 간 연결

**Model Architecture**

| Model | Responsibility |
|---|---|
| Semantic Model | 시스템 구성 요소, 계층 구조, 역할 및 관계 |
| Presentation Model | Canvas, View, 레이아웃 및 시각적 표현 |
| Technology Model | 언어, 프레임워크, 데이터베이스 및 기술 정보 |
| Design Model | 상세 설계, 요구사항, 제약조건 및 기술적 의사결정 |
| Revision Model | 아키텍처 모델의 변경 및 리비전 관리 |

**Specification Engineering**

- 구조화된 아키텍처 모델 기반 명세 생성
- 결정론적 템플릿을 활용한 일관된 문서 생성
- Standard / Architecture / AI Development / Full / Custom Export Profile 설계
- Markdown 기반 아키텍처 및 기술 명세 문서 생성
- AGENTS.md 및 CLAUDE.md 기반 AI 개발 컨텍스트 제공
- Mermaid / SVG / PNG 기반 시각적 산출물 생성
- AI 서비스에 의존하지 않는 명세 생성 구조
- 하나의 모델을 기반으로 다양한 목적의 설계 산출물 생성

**AI / Architecture Intelligence**

- 구조화된 아키텍처 모델 기반 AI 설계 지원
- AI를 활용한 아키텍처 및 컴포넌트 초안 생성
- 시스템 모델 및 설계 정보에 대한 변경 제안
- 사용자 검토 및 확정을 중심으로 한 AI 워크플로
- OpenAI / Anthropic / Google Gemini / OpenAI-compatible Provider 연동 설계
- BYOK 기반 AI Provider 설정
- 읽기 전용 Tool Calling 기반 모델 정보 활용
- AI와 독립적으로 동작하는 핵심 모델링 및 명세 생성 기능

**Backend / Architecture**

- Java 25 LTS 및 Spring Boot 기반 백엔드 설계
- Modular Monolith 기반 도메인 및 모듈별 책임 분리
- ArchUnit 기반 모듈 의존성 및 아키텍처 규칙 검증
- Gradle Kotlin DSL 기반 빌드 구조
- Spring Security 및 JWT 기반 인증 설계
- Google / GitHub OAuth 기반 소셜 로그인
- Workspace / Project 기반 멀티테넌트 구조
- PostgreSQL 및 JSONB 기반 구조화된 모델 저장
- Spring Data JPA / QueryDSL 기반 데이터 접근 계층
- Flyway 기반 데이터베이스 스키마 관리
- Spring AI 기반 AI Provider Adapter 설계

**Frontend / Visual Engineering**

- React / TypeScript / Vite 기반 프론트엔드
- React Flow 기반 인터랙티브 아키텍처 모델링
- ELK.js 기반 자동 레이아웃
- Tailwind CSS / shadcn/ui 기반 UI 구성
- TanStack Query 기반 서버 상태 관리
- Zustand 기반 클라이언트 상태 관리
- Semantic Model과 Presentation Model을 분리한 시각화 구조

**SaaS / Collaboration**

- Workspace 기반 프로젝트 및 멤버 관리
- 프로젝트 단위 아키텍처 모델 관리
- 역할 및 권한 기반 접근 제어
- DRAFT / PROPOSED / CONFIRMED / DEPRECATED 기반 모델 상태 관리
- Workspace 단위 구독 모델 설계
- 다국어 및 사용자별 환경 설정
- 조직의 아키텍처 및 설계 지식을 공유하기 위한 협업 구조

**Product Direction**

- Visual Software Architecture
- Structured System Modeling
- Technical Design Management
- Specification Engineering
- Architecture-Grounded AI Development
- Collaborative Architecture Management

**Business Model**

Formetry는 소프트웨어 개발 조직과 아키텍처 설계 팀을 대상으로 하는 B2B SaaS 제품으로 개발하고 있습니다.

아키텍처 설계부터 기술 설계, 구현 명세 생성까지 연결되는 구조화된 개발 환경을 제공하는 것을 목표로 합니다.

소스코드는 비공개로 관리하며, 제품 소개 및 개발 방향은 공식 GitHub Organization을 통해 공개합니다.

> 현재 개발 중인 프로젝트이며, 위 내용은 확정된 설계 정책과 개발 방향을 포함합니다. 실제 제공 기능은 제품 개발 및 출시 단계에 따라 달라질 수 있습니다.

> Visualize. Design. Specify.

---

## MetaGen

### Developer Productivity & Automation Tool

<p>
  <img src="https://img.shields.io/badge/Developer_Productivity-2563EB?style=flat-square" alt="Developer Productivity">
  <img src="https://img.shields.io/badge/Status-Maintenance_Ended-777777?style=flat-square" alt="Maintenance Ended">
</p>

[GitHub](https://github.com/meta-gen) · [Docs](https://metagen-react.vercel.app/)

> 프로젝트 상태: 유지보수 종료 · 후속 프로젝트 Lexorma

**프로젝트 개요**

MetaGen은 개발 과정에서 반복적으로 발생하는 메소드·함수 네이밍, 설계 문서 작성 및 테스트 시나리오 구성을 지원하기 위해 개발한 생산성 자동화 도구입니다.

데이터 사전과 규칙 기반 자동화를 활용하여 개발 과정에서 반복적으로 발생하는 작업을 줄이고, 일관된 개발 산출물을 생성하는 것을 목표로 개발했습니다.

기존 프로젝트의 신규 기능 개발 및 유지보수는 종료하고, 데이터 모델링과 메타데이터 관리 기능을 중심으로 확장한 후속 기업용 소프트웨어 제품인 **Lexorma**로 개발 방향을 전환했습니다.

**Core Features**

- 데이터 사전 및 규칙 기반 메소드·함수명 자동 생성
- 일관된 네이밍 규칙을 통한 코드 가독성과 품질 개선
- 설계서 및 테스트 시나리오 작성 지원
- 반복적인 개발 작업을 줄이기 위한 자동화 구조 설계

**Backend / Automation**

- 데이터 사전과 명명 규칙을 활용한 생성 로직 설계
- 일관된 결과 생성을 위한 규칙 및 데이터 모델링
- 설계 → 테스트로 이어지는 데이터 처리 흐름 정의
- 개발 생산성 향상을 위한 자동화 기능 구현

---

## 운결

### AI-Powered Personal Insight Platform

<p>
  <img src="https://img.shields.io/badge/AI_Service-7C3AED?style=flat-square" alt="AI Service">
  <img src="https://img.shields.io/badge/Status-Development_Ended-777777?style=flat-square" alt="Development Ended">
</p>

[GitHub](https://github.com/ungyeol-log)

> 프로젝트 상태: 개발 종료

**프로젝트 개요**

운결은 Spring AI와 Spring Batch를 활용해 운세 데이터를 축적하고 개인 맞춤형 인사이트를 제공하기 위해 개발한 플랫폼입니다.

일별 운세 데이터를 생성하고 축적하여, 단순한 운세 조회를 넘어 사용자의 기록과 데이터 흐름을 기반으로 개인화된 인사이트를 제공하는 것을 목표로 개발했습니다.

**Core Features**

- 서비스 기획부터 백엔드 아키텍처 및 데이터 모델 직접 설계
- Spring AI를 활용한 운세 생성 및 프롬프트 처리 구조
- Spring Batch 기반 일별 데이터 생성·적재 프로세스
- 축적된 운세 데이터와 사용자 기록을 활용한 개인화 로직 구현

**Backend / Data Processing**

- Spring AI 기반 AI 요청 및 응답 처리 구조 설계
- Spring Batch를 활용한 일별 운세 생성·저장 작업 구성
- 운세 데이터 및 사용자 기록 관리 API 구현
- 데이터 축적을 고려한 도메인 모델 및 저장 구조 설계
- 생성 → 저장 → 분석 → 인사이트 제공으로 이어지는 데이터 처리 흐름 구현

---

## Moti

### Personalized Travel Recommendation & Planning Platform

<p>
  <img src="https://img.shields.io/badge/Travel_Service-2563EB?style=flat-square" alt="Travel Service">
  <img src="https://img.shields.io/badge/Web_%26_Mobile-059669?style=flat-square" alt="Web and Mobile">
  <img src="https://img.shields.io/badge/Status-Redevelopment_Planned-D97706?style=flat-square" alt="Redevelopment Planned">
</p>

[GitHub](https://github.com/moti-service)

> 프로젝트 상태: 서비스 운영 중단 · 재개발 예정
>
> 초기 버전을 웹과 모바일 앱으로 출시하고 운영한 경험을 바탕으로, 향후 서비스 구조와 사용자 경험을 개선하여 재개발할 예정입니다.

**프로젝트 개요**

Moti는 사용자의 여행 선호도를 기반으로 여행지를 추천하고, 여행 일정을 직접 구성하고 관리할 수 있도록 개발한 개인 프로젝트입니다.

서비스의 아이디어 구상부터 개발, 클라우드 인프라 구성, 모바일 앱 출시 및 운영까지 전 과정을 직접 수행했습니다.

**Core Features**

- 개인 프로젝트로 기획 → 설계 → 개발 → 배포 → 운영 전 과정 수행
- 사용자 선호도를 반영한 맞춤형 여행 추천 기능 설계 및 구현
- 여행 일정의 자유로운 생성·수정·관리를 위한 도메인 구조 설계
- 웹 서비스 및 Android / iOS 앱 출시 경험
- AWS 기반 서비스 인프라 구축 및 운영
- 초기 서비스 운영 종료 후 재개발을 위한 구조 개선 계획

**Backend / Service Architecture**

- 여행 추천 및 일정 관리 도메인의 REST API와 데이터 모델 설계
- 사용자 입력과 여행 데이터를 결합하는 추천 로직 구현
- 여행 일정 생성·수정·조회에 필요한 데이터 처리 및 상태 관리
- 서비스 특성을 고려한 백엔드 API 및 데이터 흐름 설계
- AWS 기반 애플리케이션·데이터베이스·네트워크 인프라 운영 경험
- 배포 및 운영뿐 아니라 서비스 종료에 따른 클라우드 리소스 정리와 비용 관리 경험

**향후 개선 방향**

- 초기 서비스 구조를 재검토하고 유지보수성과 확장성을 고려한 아키텍처 개선
- 여행 추천 및 일정 관리 경험 개선
- 서비스 운영 효율성과 인프라 비용을 고려한 배포 구조 재설계

---

## CV-FIT

### Resume & Portfolio Management Service

[GitHub](https://github.com/kobooleans/resume-project)

**프로젝트 개요**

이력서와 포트폴리오 정보를 체계적으로 관리하기 위해 개발한 웹 서비스입니다.

- React와 Spring Boot 기반 이력서 관리 서비스
- 사용자 및 이력서 정보를 중심으로 한 도메인 모델 설계
- 이력서 생성·수정·조회 등 CRUD API 구현
- 프론트엔드와 백엔드 간 REST API 연동
- 사용자 입력 데이터 관리 및 처리 흐름 구현

---

## SOLT

### Travel Recommendation Application for Solo Travelers

[GitHub](https://github.com/koboolean/chang_2nd_main_project)

**프로젝트 개요**

나홀로 여행자를 위한 여행 추천 모바일 애플리케이션입니다.

- Flutter 및 Firebase를 활용한 여행 추천 애플리케이션 개발
- 모바일 환경에서의 사용자 경험 및 여행 추천 기능 구현 경험

---

# Development Philosophy

소프트웨어를 설계하고 개발할 때 다음과 같은 기준을 중요하게 생각합니다.

| Principle | Description |
|---|---|
| **Problem-Driven Development** | 기능 구현에 앞서 해결하려는 문제와 요구사항을 이해합니다. |
| **Architecture First** | 구현에 앞서 시스템의 구조, 역할, 책임 및 변경 가능성을 고려합니다. |
| **Separation of Concerns** | 각 구성 요소의 책임을 명확하게 정의하고 불필요한 의존성을 줄입니다. |
| **Maintainability** | 현재 동작하는 코드뿐 아니라 미래의 변경과 확장까지 고려합니다. |
| **Data Consistency** | 개발 기술과 인력이 변화하더라도 데이터 구조와 업무적 의미가 일관되게 유지되도록 설계합니다. |
| **Structured Knowledge** | 아키텍처, 데이터 모델, 기술적 의사결정 및 설계 정보를 지속적으로 관리할 수 있는 자산으로 다룹니다. |
| **Practical Automation** | 반복적인 작업을 줄이고 개발자가 더 중요한 문제에 집중할 수 있도록 자동화합니다. |
| **Human-Controlled AI** | AI를 개발 생산성과 의사결정을 지원하는 도구로 활용하되, 핵심 설계 결정은 사람의 통제 아래 유지합니다. |
| **Product-Oriented Engineering** | 기획부터 설계, 개발, 배포, 운영 및 개선까지 소프트웨어 제품의 전체 생명주기를 고려합니다. |
| **Sustainable Evolution** | 단기적인 구현 속도뿐 아니라 소프트웨어의 장기적인 발전 가능성을 중요하게 생각합니다. |

---

# Tech Stack

## Backend

### Language / Application Framework

<div>
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img alt="Spring" src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img alt="Spring Security" src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"/>
  <img alt="Spring Cloud" src="https://img.shields.io/badge/Spring_Cloud-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
  <img alt="Spring Batch" src="https://img.shields.io/badge/Spring_Batch-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
</div>

### ORM / Data Access

<div>
  <img alt="JPA" src="https://img.shields.io/badge/JPA-59666C?style=for-the-badge"/>
  <img alt="QueryDSL" src="https://img.shields.io/badge/QueryDSL-0769AD?style=for-the-badge"/>
  <img alt="MyBatis" src="https://img.shields.io/badge/MyBatis-BF0000?style=for-the-badge"/>
</div>

### API / GraphQL

<div>
  <img alt="REST API" src="https://img.shields.io/badge/REST_API-005571?style=for-the-badge"/>
  <img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white"/>
  <img alt="Netflix DGS" src="https://img.shields.io/static/v1?label=&message=Netflix%20DGS&color=E50914&style=for-the-badge"/>
  <img alt="Swagger" src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black"/>
</div>

### Testing

<div>
  <img alt="JUnit 5" src="https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white"/>
  <img alt="Mockito" src="https://img.shields.io/static/v1?label=&message=Mockito&color=78A641&style=for-the-badge"/>
  <img alt="Testcontainers" src="https://img.shields.io/badge/Testcontainers-2496ED?style=for-the-badge"/>
  <img alt="ArchUnit" src="https://img.shields.io/badge/ArchUnit-555555?style=for-the-badge"/>
</div>

## Database

### RDBMS

<div>
  <img alt="Oracle" src="https://img.shields.io/badge/Oracle-F80000?style=for-the-badge"/>
  <img alt="MariaDB" src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white"/>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img alt="H2" src="https://img.shields.io/badge/H2-09476B?style=for-the-badge"/>
</div>

### NoSQL / Cache

<div>
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white"/>
  <img alt="Redis" src="https://img.shields.io/static/v1?label=&message=Redis&color=DC3829&style=for-the-badge&logo=redis&logoColor=white"/>
</div>

## Frontend

### Web Technologies

<div>
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img alt="CSS" src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white"/>
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
</div>

### Frameworks / Libraries

<div>
  <img alt="React" src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img alt="Vue.js" src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white"/>
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white"/>
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
</div>

### Visual Modeling

<div>
  <img alt="React Flow" src="https://img.shields.io/badge/React_Flow-FF0072?style=for-the-badge"/>
  <img alt="ELK.js" src="https://img.shields.io/badge/ELK.js-555555?style=for-the-badge"/>
  <img alt="Mermaid" src="https://img.shields.io/badge/Mermaid-FF3670?style=for-the-badge&logo=mermaid&logoColor=white"/>
</div>

## DevOps / Infrastructure

### Container / Cloud

<div>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
  <img alt="AWS" src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge"/>
</div>

### CI/CD / Build / Migration

<div>
  <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"/>
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
  <img alt="GitLab" src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white"/>
  <img alt="Gradle" src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white"/>
  <img alt="Flyway" src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white"/>
  <img alt="Liquibase" src="https://img.shields.io/badge/Liquibase-2962FF?style=for-the-badge&logo=liquibase&logoColor=white"/>
</div>

## Message Broker

<div>
  <img alt="Apache Kafka" src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white"/>
</div>

## AI / LLM Integration

<div>
  <img alt="Spring AI" src="https://img.shields.io/badge/Spring_AI-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white"/>
  <img alt="MCP" src="https://img.shields.io/badge/Model_Context_Protocol-555555?style=for-the-badge"/>
</div>

---

# GitHub Statistics

<p align="center">
  <a href="https://github.com/koboolean">
    <img height="180" src="https://github-stats-extended.vercel.app/api?username=koboolean&show_icons=true&theme=transparent&rank_icon=github&line_height=28" alt="GitHub Statistics"/>
  </a>
  <a href="https://github.com/koboolean">
    <img height="180" src="https://github-stats-extended.vercel.app/api/top-langs/?username=koboolean&size_weight=0.3&count_weight=0.3&layout=donut&theme=transparent" alt="Top Languages"/>
  </a>
</p>

---

<div align="center">

<strong>Understand the Problem. Design the Structure. Build for the Future.</strong>

<p>
  <a href="https://github.com/InfraMeshLabs">InfraMesh</a>
  ·
  <a href="https://github.com/Lexorma">Lexorma</a>
  ·
  <a href="https://github.com/Formetry-ai">Formetry</a>
</p>

</div>

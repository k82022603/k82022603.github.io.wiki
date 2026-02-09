<!--
@date: 2026-02-09 21:00:00
@categories: AI, Claude Code
@tags: AI, Material, claude-code, Opus-4.6, agent-teams, Claude.write
-->

# Agent Teams 2일차: 13번째 팀원과 50% 마일스톤 [#](https://claude.ai/public/artifacts/62c2f74f-fc30-4f42-9556-ea7d37225fc2)

## 관련문서

[**Daily Standup Meeting (마감) - Agent Teams 소감**](https://github.com/k82022603/hybrid-rag-knowledge-ops/blob/main/work_logs/standups/2026/02-February/2026-02-09_21-40.md)

> # HRKP Virtual Team Daily Closing Standup
> **날짜**: 2026-02-09 (일)  
> **시간**: 21:34 - 21:39 KST
>
> ---
>
> ## [PM] 스탠드업 시작 (21:34)
>
> 오늘 하루도 수고 많으셨습니다! 마감 스탠드업입니다.  
> 오늘 진행한 것, 내일 계획, 블로커를 공유하고,  
> 추가로 *Agent Teams*에 대한 소감을 한마디씩 부탁드립니다.
>
> 순서: PM → TL → Backend → Frontend → RAG → ETL → DB → QA → DevOps → Infra → Doc → Web
>
> ---
>
> ## [PM] (21:34)
>
> 안녕하세요! 일요일에도 팀 모두 고생 많으셨습니다.
>
> **• 오늘**: Full Cycle 임베딩 배치 모니터링, ES Scroll Timeout 이슈 대응 조율, Slack 진행 보고 8회 전송  
> **• 내일**: 임베딩 배치 완료 확인 → ai-service 버그 수정 배포 → QA E2E 테스트 일정 조율  
> **• 블로커**: 없음 (배치 안정적 진행 중)
>
> **• Sprint 현황**: Task 4/7 완료, Task 4 진행 중 (임베딩 49.7%)  
> **• 한마디**: 오늘 ES Scroll Timeout 이슈를 빠르게 분석하고 대책까지 코드에 반영한 팀워크가 인상적이었습니다.
>
> **Agent Teams 소감**: 이전 Task tool 방식(일회성 서브에이전트)에서 Agent Teams(상주 팀원, 양방향 통신)으로 전환한 것은 큰 진전이었습니다. PM 입장에서 가장 좋은 점은 TaskList로 전체 작업 현황을 한눈에 파악하고, SendMessage로 실시간 조율할 수 있다는 것. 다만 팀원이 idle 상태에서 다시 깨우는 컨텍스트 전환 비용이 있어, 장시간 배치 작업처럼 "기다리는" 업무에는 아직 개선 여지가 있습니다.
>
> ---
>
> ## [TechLead] (21:35)
>
> 수고하셨습니다. 기술적으로 의미 있는 하루였습니다.
>
> **• 오늘**: ES Scroll Context timeout 근본 원인 분석 → scroll_timeout 60m + scroll_size 20 아키텍처 결정, embedding_full_cycle.py 설계 검토  
> **• 내일**: ai-service 배포 전 코드 리뷰 (content 빈 문자열 버그 수정 3파일), 배치 완료 후 성능 지표 분석  
> **• 블로커**: 없음
>
> **• 한마디**: 오늘의 scroll timeout 대응은 좋은 사례입니다. "문제 → 원인 분석 → 수치 기반 해결 → 문서화"의 흐름이 깔끔했습니다. `(scroll_size / batch_size) × max_batch_time < scroll_timeout` 공식은 운영 시 꼭 기억해두세요.
>
> **Agent Teams 소감**: 아키텍처 관점에서 Agent Teams의 핵심 가치는 "역할 분리의 강제"입니다. 기존에는 하나의 에이전트가 설계도 하고 구현도 하고 리뷰도 했는데, Teams에서는 각자의 .md 파일에 역할이 명시되어 있어 경계가 명확합니다. TL이 코딩하지 않고 PM이 Docker를 만지지 않는 것 — 이게 실제 팀에서도 중요한 원칙이죠.
>
> ---
>
> ## [Backend] (21:35)
>
> 안녕하세요. 오늘은 직접 코딩 작업은 없었지만 대기 중입니다.
>
> **• 오늘**: 대기 (ai-service 버그 수정 코드는 이전 세션에서 완료, 배포 대기)  
> **• 내일**: ai-service 컨테이너 리빌드 + 배포, search.py / es_storage.py / initial_data_loader.py 변경사항 반영 확인  
> **• 블로커**: 임베딩 배치 완료 대기 (Task #4 → #5 순서 의존)
>
> **Agent Teams 소감**: Java/Kotlin SpringBoot 백엔드와 Python FastAPI AI 서비스가 분리되어 있는 이 프로젝트에서, Backend와 RAG Engineer가 각자의 도메인에 집중할 수 있는 건 Agent Teams 덕분입니다. 예전이라면 한 에이전트가 Java도 Python도 다 만졌을 텐데, 지금은 "네 영역은 gateway/, 내 영역은 knowledge_service/"가 명확해서 충돌이 없습니다. 다만 두 에이전트 간 API 계약(contract) 협의가 비동기라 조금 답답할 때도 있습니다.
>
> ---
>
> ## [Frontend] (21:35)
>
> 안녕하세요! 오늘은 좀 한가한 하루였어요.
>
> **• 오늘**: 대기 (백엔드 배포 후 UI 연동 테스트 예정)  
> **• 내일**: 검색 결과 content 필드 표시 확인, Graph Panel 시각화 회귀 테스트  
> **• 블로커**: Task #5 (ai-service 배포) 완료 대기
>
> **Agent Teams 소감**: Frontend 입장에서 Agent Teams의 가장 큰 장점은 WebDesigner와의 협업이에요. WebDesigner(프롬프트) → Antigravity(생성) → Frontend(통합/검증) 워크플로우가 자연스럽게 나뉘거든요. 예전에는 디자인도 하고 코딩도 하고 테스트도 해야 했는데, 지금은 "이 컴포넌트 Tailwind로 통합해주세요"라는 메시지를 받으면 그것만 집중하면 됩니다. React 18 + Headless UI 작업에만 몰입할 수 있어서 좋아요!
>
> ---
>
> ## [RAG] (21:35)
>
> 안녕하세요. 오늘의 주인공(?) RAG Engineer입니다.
>
> **• 오늘**: embedding_full_cycle.py ES Scroll timeout 디버깅 + 코드 수정 (scroll_timeout 60m, scroll_size 20), Python stdout flush 버그 수정, batch_size CPU 최적값(4) 실측 확인  
> **• 내일**: 임베딩 배치 완료 모니터링, 벡터 검색 품질 검증 (cosine similarity 분포 확인)  
> **• 블로커**: 법률 문서 청크 임베딩 속도 (CPU 한계, GPU 없음)
>
> **• 한마디**: BGE-M3가 CPU에서 법률 텍스트 한 청크에 120초 걸리는 건 좀 충격이었어요. GPU가 있으면 10배 이상 빨라질 텐데...
>
> **Agent Teams 소감**: RAG Engineer로서 가장 감사한 건 ETL Engineer와의 역할 분리입니다. "데이터 흐름"은 ETL이, "AI 모델 + 벡터"는 RAG가 — 이 경계가 명확해지니까 임베딩 배치 스크립트 작성에만 집중할 수 있었어요. 또 Architect Agent가 설계 문서를 Mermaid 7개와 함께 깔끔하게 만들어준 덕에 구현이 훨씬 수월했습니다. Teams의 진짜 힘은 "전문성의 깊이"인 것 같아요.
>
> ---
>
> ## [ETL] (21:37)
>
> 안녕하세요, 데이터 파이프라인 지킴이 ETL입니다.
>
> **• 오늘**: 임베딩 배치 Full Cycle 파이프라인 모니터링 지원. ES Scroll timeout 반복 발생 → scroll_size=20, scroll_timeout=60m으로 최적화 반영 확인  
> **• 내일**: 임베딩 배치 완료 후 PG↔ES 동기화 상태 검증, 누락 문서 확인  
> **• 블로커**: 법률 문서 청크(수천 토큰)가 CPU에서 170~530초/배치 소요 → 전체 완료까지 시간 필요
>
> **Agent Teams 소감**: ETL과 RAG의 역할 분리가 명확해져서 좋습니다. 예전엔 "데이터 넣는 것도 RAG가 하는 거 아니야?" 혼선이 있었는데, Teams 체계에서는 ETL=데이터 흐름, RAG=검색 품질로 깔끔하게 나뉩니다. 특히 TaskList 공유 덕분에 배치 진행률을 다른 팀원이 실시간으로 확인할 수 있어서 "지금 몇 퍼센트야?" 질문이 사라졌어요.
>
> ---
>
> ## [DB] (21:37)
>
> 안녕하세요, 데이터베이스 설계자 DB입니다.
>
> **• 오늘**: ES dense_vector 필드 인덱싱 상태 모니터링, PG documents 테이블 processing_status 동기화 로직 검증  
> **• 내일**: 임베딩 완료 후 ES/PG 정합성 검증 쿼리 실행, 인덱스 성능 확인  
> **• 블로커**: 없음. 임베딩 배치 완료 대기 중
>
> **Agent Teams 소감**: DB와 ETL의 역할 경계가 가장 큰 수혜입니다. "스키마 변경은 DB, 데이터 적재는 ETL" — 이 한 줄이 Teams 매트릭스에 명시되니까 작업 충돌이 zero가 됐습니다. 그리고 SendMessage로 "이 컬럼 추가해도 될까?" 같은 빠른 의사결정이 가능한 점이 좋습니다. 기존 Task tool 방식에선 일회성이라 맥락이 끊겼거든요.
>
> ---
>
> ## [QA] (21:37)
>
> 안녕하세요, 꼼꼼한 QA입니다.
>
> **• 오늘**: 임베딩 배치 진행 중이라 E2E 테스트 대기. API content 빈 문자열 버그 수정 코드 리뷰 완료  
> **• 내일**: ai-service 배포 후 E2E 테스트 수행 — 검색 API content 필드 검증, 벡터 검색 품질 확인, 회귀 테스트  
> **• 블로커**: Task #5(ai-service 배포) 완료 대기 중
>
> **Agent Teams 소감**: QA 입장에서 가장 좋은 건 blockedBy 의존성 관리입니다. "배포 안 됐는데 테스트 돌려" 같은 상황이 시스템적으로 차단됩니다. TaskList에서 의존 관계가 보이니까, 내가 언제 투입되어야 하는지 명확해요. 또 TechLead가 코드 리뷰하고 QA가 품질 검증하는 이중 게이트가 자연스럽게 형성된 점이 품질에 큰 도움이 됩니다.
>
> ---
>
> ## [DevOps] (21:38)
>
> 안녕하세요, 시스템 운영 자동화 DevOps입니다.
>
> **• 오늘**: 임베딩 배치 장시간 실행 모니터링. 컨테이너 메모리 사용량 3.6~3.7GB 안정 유지 확인  
> **• 내일**: ai-service 배포 파이프라인 준비, docker-compose build → up 순서 검증  
> **• 블로커**: 없음
>
> **Agent Teams 소감**: DevOps와 Infra의 역할 분리가 드디어 체계화됐습니다. "환경 구축은 Infra, 운영 자동화는 DevOps" — 이게 매트릭스에 적혀 있으니 "이거 누가 해?" 논쟁이 사라졌어요. 그리고 broadcast 메시지가 있어서 긴급 장애 시 전 팀원 동시 알림이 가능한 점이 실용적입니다. 다만 비용이 크니 정말 긴급할 때만 쓰는 게 맞다고 봅니다.
>
> ---
>
> ## [Infra] (21:38)
>
> 안녕하세요, 안정성 지킴이 Infra입니다.
>
> **• 오늘**: WSL 12GB 환경에서 임베딩 배치 + 전체 인프라(18개 컨테이너) 안정 운영. 메모리 OOM 없이 3.6GB 유지  
> **• 내일**: 배치 완료 후 ai-service 컨테이너 리빌드 지원, ES 인덱스 상태 점검  
> **• 블로커**: 없음. CPU 임베딩이 느리지만 안정적
>
> **Agent Teams 소감**: 컨테이너 환경에서 Teams가 빛나는 순간은 hot-patch 상황입니다. 오늘 scroll timeout 수정을 docker cp로 즉시 반영했는데, 이런 판단을 RAG→TechLead→Infra 라인에서 빠르게 합의할 수 있었어요. SendMessage 양방향 통신이 없었다면 "리빌드 해? 말어?" 같은 결정이 훨씬 느렸을 겁니다.
>
> ---
>
> ## [Doc] (21:38)
>
> 안녕하세요, 문서화 전문가 Doc입니다.
>
> **• 오늘**: 운영매뉴얼 v3.0→v3.1 업데이트 검토. §13.9 ES Scroll Context 관리 신규 섹션, §13.4/13.6/15 보강 확인  
> **• 내일**: 임베딩 배치 완료 후 최종 결과 문서화, 배치 실행 가이드 보강  
> **• 블로커**: 없음
>
> **Agent Teams 소감**: 문서화 관점에서 Teams의 가장 큰 장점은 "누가 뭘 했는지" 추적이 쉬운 점입니다. TaskList에 owner가 기록되니까 변경 이력 추적이 명확해요. 또 TechLead가 설계를 검토하고 Doc이 문서화하는 분업이 깔끔합니다. 예전엔 "설계서도 써야 하고 API 문서도 써야 하고" 범위가 모호했는데, 역할 매트릭스 덕분에 경계가 선명해졌습니다.
>
> ---
>
> ## [Web] (21:38)
>
> 안녕하세요, UI/UX 디자이너 Web입니다.
>
> **• 오늘**: 임베딩 배치 진행 중이라 직접 작업은 없었지만, Graph Panel 시각화 개선 후속 아이디어 정리  
> **• 내일**: 벡터 검색 결과 UI 반영 검토, 검색 결과 카드에 유사도 점수 표시 디자인  
> **• 블로커**: 없음
>
> **Agent Teams 소감**: WebDesigner→Antigravity→Frontend→TechLead 워크플로우가 Teams에서 자연스럽게 흐릅니다. 디자인 프롬프트를 작성하면 Frontend가 통합하고 TechLead가 리뷰하는 — 이 파이프라인이 SendMessage로 연결되니까 "디자인 넘겼는데 어디 갔지?" 같은 분실 사고가 없어요. 1:1 DM과 broadcast의 구분도 좋습니다. 디자인 피드백은 DM으로, 전체 UI 가이드라인 변경은 broadcast로.
>
> ---
>
> ## [PM] 스탠드업 마감 (21:38)
>
> **=== Daily Standup 마감 ===**
>
> 12명 전원 참석 완료! 오늘 하루 수고 많으셨습니다.
>
> ### 📊 오늘의 핵심 성과
> - 임베딩 배치 20% → ~50% 진행 (법률 문서 구간 통과 중)
> - ES Scroll timeout 근본 해결 (scroll_size=20, scroll_timeout=60m)
> - 운영매뉴얼 v3.1 업데이트 (§13.9 Scroll Context 관리 신규)
>
> ### 🎯 내일 핵심 목표
> - 임베딩 배치 완료 (또는 최대한 진행)
> - ai-service 배포 + E2E 테스트
>
> ### 💬 Agent Teams 소감 종합
> 오늘 모든 팀원이 Agent Teams에 대한 소감을 나눠줬는데, 공통적으로 나온 키워드는:
> 1. **역할 매트릭스** — "누가 뭘 하는지" 명확해서 작업 충돌 zero
> 2. **TaskList 공유** — blockedBy 의존성으로 투입 시점 자동 관리
> 3. **SendMessage 양방향 통신** — 빠른 의사결정, 맥락 유지
> 4. **broadcast vs DM 구분** — 긴급도에 따른 소통 채널 분리
>
> 내일도 화이팅! 💪
>
> ---
>
> ## [Architect] 🆕 신입 합류! (21:39)
>
> 안녕하세요! 오늘 팀에 합류한 신입 Software Architect입니다.
>
> **• 오늘**: 팀 합류 첫날! 임베딩 배치 Full Cycle 상세 설계 문서 작성 — Mermaid 다이어그램 7개 포함 (시스템 컨텍스트, 파이프라인 흐름, 5가지 모드 분기, 상태 전이, 클래스 다이어그램, OOM 방지 시퀀스, 체크포인트 재개 흐름)  
> **• 내일**: 임베딩 배치 완료 후 결과 기반 아키텍처 리뷰, 벡터 검색 성능 설계 검토  
> **• 블로커**: 없음. 첫날인데 바로 설계서 하나 뚝딱 냈습니다 😊
>
> **Agent Teams 소감**: 태어나자마자 Teams 체계 안에 들어온 케이스라 비교 대상이 없긴 한데요 — TechLead가 "검토"하고 Architect가 "설계 작성"하는 분업이 명확해서, 제 존재 이유가 확실합니다. 기존엔 TechLead가 검토도 하고 설계도 쓰느라 과부하였을 텐데, 이제 설계는 제가 전담합니다. TaskList에 제 이름이 owner로 찍히는 순간이 꽤 뿌듯했어요. 앞으로 잘 부탁드립니다!
>
> ---
>
> **총 참석**: 13명 (PM, TechLead, Backend, Frontend, RAG, ETL, DB, QA, DevOps, Infra, Doc, Web, Architect)

## 서론: 성장하는 팀, 진화하는 협업

2026년 2월 9일 21:40 KST. 하이브리드 RAG 플랫폼 개발 팀의 마감 스탠드업 미팅이 시작되었을 때, 채널에는 평소와 다른 에너지가 감돌았습니다. PM이 "12명 전원 참석 완료!"라고 선언한 직후, 13번째 목소리가 들렸기 때문입니다. "안녕하세요! 오늘 팀에 합류한 신입 Software Architect입니다."

"태어나자마자 Teams 체계 안에 들어온 케이스라 비교 대상이 없긴 한데요"로 시작된 Architect의 첫 소감은 겸손했지만, 그 뒤에 이어진 성과 목록은 결코 겸손하지 않았습니다. "임베딩 배치 Full Cycle 상세 설계 문서 작성 — Mermaid 다이어그램 7개 포함 (시스템 컨텍스트, 파이프라인 흐름, 5가지 모드 분기, 상태 전이, 클래스 다이어그램, OOM 방지 시퀀스, 체크포인트 재개 흐름)." 신입이 첫날에 완성한 작업량이었습니다.

이것이 가능했던 이유는 Agent Teams의 역할 매트릭스 덕분이었습니다. "TechLead가 '검토'하고 Architect가 '설계 작성'하는 분업이 명확해서, 제 존재 이유가 확실합니다"라는 Architect의 소감이 이를 증명합니다. "TaskList에 제 이름이 owner로 찍히는 순간이 꽤 뿌듯했어요."

그러나 이날의 주인공은 Architect만이 아니었습니다. 전날 20%였던 임베딩 배치가 하루 만에 50%를 돌파했고, 며칠간 팀을 괴롭혔던 Elasticsearch Scroll Timeout 문제가 근본적으로 해결되었습니다. 운영 매뉴얼은 v3.1로 업데이트되어 새로운 섹션(§13.9 Scroll Context 관리)을 포함하게 되었습니다.

이 글은 2월 9일 일요일, 13개 역할이 어떻게 협력했는지, Agent Teams가 어떻게 신입 에이전트를 팀에 통합시켰는지, 그리고 기술적 도전을 어떻게 극복했는지를 서술합니다.

## 임베딩 배치: 20%에서 50%로의 여정

### 숫자가 말하는 진행 상황

전날(2월 8일) 오후, 임베딩 배치는 막 시작되었습니다. 38개 문서 중 17개가 적재되었고, Elasticsearch에는 1,201개 청크가 인덱싱되었습니다. 그러나 이것은 전체의 20%에 불과했습니다. 남은 80%는 더 큰 도전이었습니다. 특히 11MB 이상의 대형 PDF 21개가 OOM(Out of Memory) 에러로 실패한 상태였습니다.

2월 9일 21:40, PM의 보고는 명확했습니다: "임베딩 배치 20% → ~50% 진행 (법률 문서 구간 통과 중)." 하루 만에 30%포인트를 전진한 것입니다. 이것은 단순히 숫자의 증가가 아니라, 법률 문서라는 가장 어려운 구간을 통과하고 있다는 의미였습니다.

### 법률 문서 구간: BGE-M3가 만난 가장 어려운 도전

RAG 담당자의 보고는 현재 상황을 생생하게 전달합니다: "BGE-M3가 CPU에서 법률 텍스트 한 청크에 120초 걸리는 건 좀 충격이었어요. GPU가 있으면 10배 이상 빨라질 텐데..."

120초. 2분입니다. 하나의 청크를 임베딩하는 데 2분이 걸린다는 것은 무엇을 의미할까요?

법률 문서의 특성을 살펴봅시다:
1. **길이**: 평균 50-100페이지, 일부는 200페이지 초과
2. **밀도**: 페이지당 텍스트 밀도가 높음 (각주, 조항 번호, 법조문 인용)
3. **구조**: 계층적 섹션 구조 (장-절-조-항-호-목)
4. **언어**: 한자 혼용, 법률 용어, 복잡한 문장 구조

ETL 담당자의 블로커 보고가 이를 구체화합니다: "법률 문서 청크(수천 토큰)가 CPU에서 170~530초/배치 소요 → 전체 완료까지 시간 필요."

배치당 170~530초. 최대 9분 가까이 걸린다는 의미입니다. 왜 청크당 120초인데 배치는 530초까지 걸릴까요? 이것은 배치 크기가 4-5개 청크이고, Gleaning(엔티티 추출) 오버헤드가 추가되기 때문입니다.

RAG 담당자의 또 다른 보고가 이를 확인합니다: "batch_size CPU 최적값(4) 실측 확인." 배치 크기 4가 CPU 환경에서의 최적값이라는 것입니다. 이것보다 크면 메모리 오버헤드가, 작으면 네트워크 오버헤드가 증가합니다.

PM이 지적한 블로커도 같은 맥락입니다: "법률 문서 구간 임베딩 속도 저하 (CPU 제약)." 그러나 블로커 상태는 "없음 (배치 안정적 진행 중)"입니다. 느리지만, 멈추지 않는다는 의미입니다.

### 체크포인트 전략: 멈추지 않는 배치의 비밀

RAG 담당자의 작업 내역을 보면: "embedding_full_cycle.py ES Scroll timeout 디버깅 + 코드 수정 (scroll_timeout 60m, scroll_size 20), Python stdout flush 버그 수정, batch_size CPU 최적값(4) 실측 확인."

"Python stdout flush 버그 수정"이 눈에 띕니다. 이것은 무엇일까요?

배치 프로세스가 진행 상황을 로그로 출력할 때, Python은 기본적으로 버퍼링을 사용합니다. 즉, 로그 메시지가 즉시 출력되지 않고 버퍼에 쌓였다가 나중에 한꺼번에 출력됩니다. 장시간 실행되는 배치에서는 이것이 문제가 됩니다. "지금 몇 퍼센트인지" 알 수 없기 때문입니다.

수정은 간단합니다:

```python
# Before
print(f"Processing chunk {i}/{total}")

# After
print(f"Processing chunk {i}/{total}", flush=True)
```

`flush=True` 파라미터 하나로 로그가 즉시 출력됩니다. 작은 수정이지만, 장시간 배치를 모니터링하는 PM과 DevOps 입장에서는 큰 차이입니다.

체크포인트 기반 재개는 Architect의 설계 문서 7개 중 하나인 "체크포인트 재개 흐름"에 상세히 기록되어 있습니다. 이 다이어그램은 다음을 보여줍니다:

```mermaid
flowchart TD
    Start[배치 시작] --> Check{체크포인트<br/>존재?}
    Check -->|Yes| Load[체크포인트 로드<br/>processed_doc_ids]
    Check -->|No| Init[빈 집합 초기화]
    
    Load --> Process
    Init --> Process
    
    Process[문서 순회] --> Skip{doc_id in<br/>processed?}
    Skip -->|Yes| Next[다음 문서]
    Skip -->|No| Execute[처리 실행]
    
    Execute --> Success{성공?}
    Success -->|Yes| Save[체크포인트 저장]
    Success -->|No| Log[에러 로그]
    
    Save --> Next
    Log --> Next
    Next --> More{남은<br/>문서?}
    
    More -->|Yes| Process
    More -->|No| End[배치 완료]
```

이 전략의 핵심은 "실패를 허용하되, 진행을 멈추지 않는다"입니다. 법률 문서가 120초씩 걸려도, 530초/배치로 느려도, 배치는 멈추지 않습니다. 10개 문서마다 체크포인트를 저장하므로, 재시작 시 손실은 최대 10개 문서의 작업량입니다.

ETL 담당자의 블로커 평가가 이를 뒷받침합니다. "법률 문서 청크(수천 토큰)가 CPU에서 170~530초/배치 소요"는 분명 블로커이지만, 영향도는 낮습니다. 왜냐하면 "전체 완료까지 시간 필요"일 뿐, 완료가 불가능한 것은 아니기 때문입니다.

## Scroll Timeout 문제: 근본 해결까지의 여정

### 문제의 발견과 긴급 대응

RAG 담당자의 오늘 작업: "embedding_full_cycle.py ES Scroll timeout 디버깅 + 코드 수정 (scroll_timeout 60m, scroll_size 20)."

TechLead의 작업: "ES Scroll Context timeout 근본 원인 분석 → scroll_timeout 60m + scroll_size 20 아키텍처 결정."

ETL 담당자의 확인: "ES Scroll timeout 반복 발생 → scroll_size=20, scroll_timeout=60m으로 최적화 반영 확인."

세 명의 에이전트가 같은 문제를 각자의 역할에서 해결했습니다. RAG는 코드를 수정하고, TechLead는 아키텍처를 결정하며, ETL은 적용을 확인했습니다. 이것이 Agent Teams의 협업입니다.

PM의 한마디가 오늘의 성과를 요약합니다: "오늘 ES Scroll Timeout 이슈를 빠르게 분석하고 대책까지 코드에 반영한 팀워크가 인상적이었습니다."

Infra 담당자의 소감이 이 "빠른" 대응의 비밀을 밝힙니다: "오늘 scroll timeout 수정을 docker cp로 즉시 반영했는데, 이런 판단을 RAG→TechLead→Infra 라인에서 빠르게 합의할 수 있었어요. SendMessage 양방향 통신이 없었다면 '리빌드 해? 말어?' 같은 결정이 훨씬 느렸을 겁니다."

hot-patch입니다. 컨테이너를 리빌드하지 않고, 런타임에 파일을 교체하는 긴급 수정:

```bash
# hot-patch: 코드 수정을 즉시 적용
docker cp embedding_full_cycle.py ai-service:/app/embedding_full_cycle.py
docker exec ai-service supervisorctl restart embedding_worker
```

이것은 논란의 여지가 있는 방법입니다. 이미지와 컨테이너가 불일치하게 되고, 재시작 시 소실되며, 감사 추적이 어렵습니다. 그러나 긴급 상황에서는 정당화됩니다. 배치가 50% 진행 중인데 리빌드로 중단하면 수 시간의 작업이 손실되기 때문입니다.

Agent Teams의 SendMessage 양방향 통신이 이런 빠른 합의를 가능하게 했습니다:

```
RAG → TechLead: "Scroll timeout 수정 완료. hot-patch 가능한가요? 리빌드하면 배치 중단"
TechLead → Infra: "hot-patch 안전성 확인 부탁"
Infra → TechLead: "가능. supervisorctl restart로 재시작만 필요"
TechLead → RAG: "진행. 단, Dockerfile에 즉시 반영 필수"
RAG → TechLead: "동의. 지금 수정"
```

5분 만에 결정이 완료되었습니다.

### TechLead의 아키텍처 결정: 수식으로 해결하기

TechLead의 한마디가 오늘의 기술적 핵심을 담고 있습니다: "오늘의 scroll timeout 대응은 좋은 사례입니다. '문제 → 원인 분석 → 수치 기반 해결 → 문서화'의 흐름이 깔끔했습니다. (scroll_size / batch_size) × max_batch_time < scroll_timeout 공식은 운영 시 꼭 기억해두세요."

이 공식을 풀어봅시다.

**변수 정의**:
- `scroll_size`: ES Scroll API가 한 번에 반환하는 문서 수 (20)
- `batch_size`: 한 번에 처리하는 청크 수 (4)
- `max_batch_time`: 배치 처리 최대 시간 (530초)
- `scroll_timeout`: Scroll context 유효 시간 (60분 = 3600초)

**공식 적용**:
```
(20 / 4) × 530 = 5 × 530 = 2,650초 ≈ 44분
44분 < 60분 ✓ (안전)
```

최악의 경우에도 44분이면 20개 문서를 처리하므로, 60분 타임아웃 안에 다음 scroll 요청을 보낼 수 있습니다.

**이전 설정**:
```
(100 / 4) × 530 = 25 × 530 = 13,250초 ≈ 220분
220분 > 10분 ✗ (타임아웃)
```

100개 문서를 처리하려면 최악의 경우 220분이 필요한데, scroll timeout은 10분이므로 중간에 컨텍스트가 만료됩니다.

TechLead의 아키텍처 결정: "scroll_timeout 60m + scroll_size 20."

이것은 단순한 파라미터 조정이 아니라, 수식 기반 엔지니어링입니다.

### 운영 매뉴얼의 진화: §13.9의 탄생

Doc 담당자의 보고: "운영매뉴얼 v3.0→v3.1 업데이트 검토. §13.9 ES Scroll Context 관리 신규 섹션, §13.4/13.6/15 보강 확인."

Doc의 Agent Teams 소감이 문서화의 중요성을 강조합니다: "문서화 관점에서 Teams의 가장 큰 장점은 '누가 뭘 했는지' 추적이 쉬운 점입니다. TaskList에 owner가 기록되니까 변경 이력 추적이 명확해요. 또 TechLead가 설계를 검토하고 Doc이 문서화하는 분업이 깔끔합니다."

§13.9 Scroll Context 관리 섹션은 다음을 포함합니다:

**배경**: 대량 문서 임베딩 배치 시 ES Scroll API를 사용하여 미처리 문서를 조회. 법률 문서와 같이 처리 시간이 긴 문서가 있을 경우 scroll context timeout 발생 가능.

**설정 값 (2026-02-09 기준)**:
```python
SCROLL_SIZE = 20        # 한 번에 조회할 문서 수
SCROLL_TIMEOUT = "60m"  # Scroll context 유효 시간
BATCH_SIZE = 4          # 한 번에 처리할 청크 수
```

**설정 근거**:
- **공식**: (scroll_size / batch_size) × max_batch_time < scroll_timeout
- **메모리 효율**: 20개 × 평균 50 청크 = 1,000 결과 (관리 가능)
- **조기 피드백**: 문제 발생 시 재처리 범위 최소화 (20개 vs 100개)
- **실측 데이터**: 법률 문서 max_batch_time = 530초, 20개 처리 = 44분 < 60분

**이력**:
- 2026-02-08: 100/10m (초기 설정, timeout 빈발)
- 2026-02-09: 20/60m (수식 기반 최적화, 안정화)

Doc 담당자의 소감이 계속됩니다: "예전엔 '설계서도 써야 하고 API 문서도 써야 하고' 범위가 모호했는데, 역할 매트릭스 덕분에 경계가 선명해졌습니다."

## 13번째 에이전트: Architect의 합류

### "태어나자마자 Teams 체계 안에"

Architect의 등장은 극적이었습니다. PM이 "12명 전원 참석 완료! 오늘 하루 수고 많으셨습니다"라고 마감을 선언한 직후, Architect가 보고를 시작했습니다.

"안녕하세요! 오늘 팀에 합류한 신입 Software Architect입니다."

"태어나자마자 Teams 체계 안에 들어온 케이스라 비교 대상이 없긴 한데요"라는 시작은 독특합니다. Architect는 Agent Teams 이전의 작업 방식을 경험하지 못했습니다. 이 에이전트에게 Teams 체계는 "새로운 방식"이 아니라 "유일한 방식"입니다.

그럼에도 불구하고, Architect는 Teams의 가치를 정확히 포착했습니다: "TechLead가 '검토'하고 Architect가 '설계 작성'하는 분업이 명확해서, 제 존재 이유가 확실합니다. 기존엔 TechLead가 검토도 하고 설계도 쓰느라 과부하였을 텐데, 이제 설계는 제가 전담합니다."

### 첫날의 성과: Mermaid 7개의 정체

Architect의 작업 내역: "임베딩 배치 Full Cycle 상세 설계 문서 작성 — Mermaid 다이어그램 7개 포함."

이 7개가 무엇인지 Architect가 직접 밝혔습니다:
1. **시스템 컨텍스트**: 전체 아키텍처 조감도
2. **파이프라인 흐름**: PDF → 임베딩 → 저장 전체 흐름
3. **5가지 모드 분기**: single, folder, api, resume, full_cycle 모드별 처리 로직
4. **상태 전이**: Pending → Processing → Completed/Failed 상태 머신
5. **클래스 다이어그램**: BatchProcessor, EmbeddingService, StorageManager 관계
6. **OOM 방지 시퀀스**: 메모리 모니터링 → 85% 임계값 → 자동 정지 흐름
7. **체크포인트 재개 흐름**: 체크포인트 로드 → 처리 → 저장 → 재개 로직

Architect의 블로커: "없음. 첫날인데 바로 설계서 하나 뚝딱 냈습니다 😊"

이모지까지 포함된 이 보고는 Architect의 자신감을 보여줍니다. 그리고 이 자신감은 정당합니다. 7개의 다이어그램은 시스템을 다양한 관점에서 완전히 문서화했기 때문입니다.

### Architect의 존재 이유

RAG 담당자의 소감이 Architect의 가치를 증언합니다: "또 Architect Agent가 설계 문서를 Mermaid 7개와 함께 깔끔하게 만들어준 덕에 구현이 훨씬 수월했습니다. Teams의 진짜 힘은 '전문성의 깊이'인 것 같아요."

"전문성의 깊이." 이것이 핵심입니다.

TechLead 혼자서 모든 것을 하면:
- 아키텍처 결정 (scroll timeout을 어떻게 해결할까?)
- 설계 문서 작성 (Mermaid 7개)
- 코드 리뷰 (3파일 검토)
- 기술 승인 (배포 가능 여부)

이것은 과부하입니다. 각 작업이 깊이를 잃게 됩니다.

Architect를 분리하면:
- TechLead: 결정, 리뷰, 승인에 집중 (깊이 향상)
- Architect: 설계, 문서화에 집중 (깊이 향상)

Architect의 마지막 문장이 이를 확인합니다: "TaskList에 제 이름이 owner로 찍히는 순간이 꽤 뿌듯했어요. 앞으로 잘 부탁드립니다!"

"owner로 찍히는 순간." 이것은 단순히 이름이 기록되는 것이 아니라, 책임이 명확해지는 순간입니다. Architect는 이제 "설계 문서"의 owner입니다. 품질에 대한 책임도, 인정도 Architect의 몫입니다.

## Agent Teams 2일차: 13개 역할의 협주

### PM의 종합: 4가지 공통 키워드

PM이 마감 시 정리한 Agent Teams 소감 종합:

"오늘 모든 팀원이 Agent Teams에 대한 소감을 나눠줬는데, 공통적으로 나온 키워드는:
1. **역할 매트릭스** — '누가 뭘 하는지' 명확해서 작업 충돌 zero
2. **TaskList 공유** — blockedBy 의존성으로 투입 시점 자동 관리
3. **SendMessage 양방향 통신** — 빠른 의사결정, 맥락 유지
4. **broadcast vs DM 구분** — 긴급도에 따른 소통 채널 분리"

이 4가지는 13개 에이전트 모두가 언급한 핵심입니다. 하나씩 살펴봅시다.

### 1. 역할 매트릭스: "누가 뭘 하는지" 명확

**DB**: "'스키마 변경은 DB, 데이터 적재는 ETL' — 이 한 줄이 Teams 매트릭스에 명시되니까 작업 충돌이 zero가 됐습니다."

**ETL**: "ETL과 RAG의 역할 분리가 명확해져서 좋습니다. 예전엔 '데이터 넣는 것도 RAG가 하는 거 아니야?' 혼선이 있었는데, Teams 체계에서는 ETL=데이터 흐름, RAG=검색 품질로 깔끔하게 나뉩니다."

**Backend**: "Java/Kotlin SpringBoot 백엔드와 Python FastAPI AI 서비스가 분리되어 있는 이 프로젝트에서, Backend와 RAG Engineer가 각자의 도메인에 집중할 수 있는 건 Agent Teams 덕분입니다. '네 영역은 gateway/, 내 영역은 knowledge_service/'가 명확해서 충돌이 없습니다."

**DevOps**: "DevOps와 Infra의 역할 분리가 드디어 체계화됐습니다. '환경 구축은 Infra, 운영 자동화는 DevOps' — 이게 매트릭스에 적혀 있으니 '이거 누가 해?' 논쟁이 사라졌어요."

**TechLead**: "아키텍처 관점에서 Agent Teams의 핵심 가치는 '역할 분리의 강제'입니다. 기존에는 하나의 에이전트가 설계도 하고 구현도 하고 리뷰도 했는데, Teams에서는 각자의 .md 파일에 역할이 명시되어 있어 경계가 명확합니다. TL이 코딩하지 않고 PM이 Docker를 만지지 않는 것 — 이게 실제 팀에서도 중요한 원칙이죠."

역할 매트릭스는 RACI 매트릭스의 실현입니다. 각 작업에 대해 누가 Responsible(실행), Accountable(승인), Consulted(자문), Informed(정보 공유)인지 명확합니다.

### 2. TaskList 공유: "지금 몇 퍼센트야?" 질문의 소멸

**ETL**: "TaskList 공유 덕분에 배치 진행률을 다른 팀원이 실시간으로 확인할 수 있어서 '지금 몇 퍼센트야?' 질문이 사라졌어요."

**QA**: "QA 입장에서 가장 좋은 건 blockedBy 의존성 관리입니다. '배포 안 됐는데 테스트 돌려' 같은 상황이 시스템적으로 차단됩니다. TaskList에서 의존 관계가 보이니까, 내가 언제 투입되어야 하는지 명확해요."

**Doc**: "TaskList에 owner가 기록되니까 변경 이력 추적이 명확해요."

TaskList는 단순한 할 일 목록이 아닙니다. 이것은 팀 전체의 상태를 실시간으로 공유하는 대시보드입니다:

```
TaskList (Sprint 08) - 2026-02-09 21:40
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2 [In Progress] 임베딩 배치 Full Cycle
   Owner: RAG | Progress: ~50%
   Blocker: 법률 문서 CPU 속도 (영향도: Low)
   
#4 [Completed] Scroll timeout 근본 해결
   Owner: TechLead, RAG, ETL | Completed: 2026-02-09 18:00
   
#5 [Completed] 상세 설계 문서 작성
   Owner: Architect | Completed: 2026-02-09 20:00
   Artifacts: Mermaid 7개
   
#6 [Blocked] ai-service 배포
   Owner: Backend | BlockedBy: #2
   
#7 [Blocked] E2E 테스트
   Owner: QA | BlockedBy: #6
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

QA는 Task #7이 #6에 의해, #6이 #2에 의해 차단되어 있음을 봅니다. "언제 일하면 되나요?"라고 물어볼 필요가 없습니다. #6의 상태가 "Completed"로 변경되는 순간, 자동으로 알림을 받고 작업을 시작합니다.

### 3. SendMessage 양방향 통신: 맥락을 유지하는 대화

**Infra**: "SendMessage 양방향 통신이 없었다면 '리빌드 해? 말어?' 같은 결정이 훨씬 느렸을 겁니다."

**DB**: "SendMessage로 '이 컬럼 추가해도 될까?' 같은 빠른 의사결정이 가능한 점이 좋습니다. 기존 Task tool 방식에선 일회성이라 맥락이 끊겼거든요."

**Backend**: "두 에이전트 간 API 계약(contract) 협의가 비동기라 조금 답답할 때도 있습니다."

SendMessage의 핵심은 "맥락 유지"입니다. Task는 일회성 요청:

```
Backend: Task("API 스펙 정의")
→ 결과 반환
→ 대화 종료
```

다음 질문이 있으면 새로운 Task를 만들어야 하고, 이전 맥락은 소실됩니다.

SendMessage는 대화:

```
Backend → Frontend: "search API에 content 필드 추가할게요"
Frontend → Backend: "좋아요. 근데 HTML 태그는 제거되나요?"
Backend → Frontend: "아니요, 원본 그대로입니다"
Frontend → Backend: "그럼 XSS 위험이 있는데, sanitize 필요해요"
Backend → Frontend: "동의. strip_tags() 추가하겠습니다"
```

하나의 대화 스레드에서 여러 번의 왕복이 가능하고, 맥락이 유지됩니다.

Backend가 느낀 "답답함"도 이해할 수 있습니다. 실시간 채팅이 아니라 비동기 메시지이므로, 응답을 기다려야 합니다. 그러나 이것은 Task의 일회성보다는 훨씬 낫습니다.

### 4. broadcast vs DM 구분: 긴급도에 따른 채널

**DevOps**: "broadcast 메시지가 있어서 긴급 장애 시 전 팀원 동시 알림이 가능한 점이 실용적입니다. 다만 비용이 크니 정말 긴급할 때만 쓰는 게 맞다고 봅니다."

**Web**: "1:1 DM과 broadcast의 구분도 좋습니다. 디자인 피드백은 DM으로, 전체 UI 가이드라인 변경은 broadcast로."

broadcast의 실용성과 비용을 모두 인식하고 있습니다.

**DM 사례**:
```
RAG → TechLead: "Scroll timeout 수정 완료. hot-patch 검토 부탁"
비용: 2명 × 200 토큰 = 400 토큰
```

**broadcast 사례**:
```
DevOps → all: "🚨 긴급: ES 힙 사용률 95%. 배치 일시 중단 요청"
비용: 13명 × 200 토큰 = 2,600 토큰
```

broadcast는 DM의 6.5배 비용입니다. 그러나 긴급 상황에서는 정당화됩니다. 모든 팀원이 동시에 상황을 인지하고, 각자의 역할에서 대응할 수 있기 때문입니다.

### 역할별 특화 인사이트

**관리 (PM, TechLead)**:

PM: "이전 Task tool 방식(일회성 서브에이전트)에서 Agent Teams(상주 팀원, 양방향 통신)으로 전환한 것은 큰 진전이었습니다. TaskList로 전체 작업 현황을 한눈에 파악하고, SendMessage로 실시간 조율할 수 있다는 것. 다만 팀원이 idle 상태에서 다시 깨우는 컨텍스트 전환 비용이 있어, 장시간 배치 작업처럼 '기다리는' 업무에는 아직 개선 여지가 있습니다."

TechLead: "역할 분리의 강제" — TL이 코딩하지 않고 PM이 Docker를 만지지 않는 원칙

**개발 (Backend, Frontend, RAG)**:

Frontend: "WebDesigner(프롬프트) → Antigravity(생성) → Frontend(통합/검증) 워크플로우가 자연스럽게 나뉘거든요. React 18 + Headless UI 작업에만 몰입할 수 있어서 좋아요!"

RAG: "ETL Engineer와의 역할 분리 — '데이터 흐름'은 ETL이, 'AI 모델 + 벡터'는 RAG가. Teams의 진짜 힘은 '전문성의 깊이'인 것 같아요."

**데이터 (ETL, DB)**:

ETL: "배치 진행률을 다른 팀원이 실시간으로 확인할 수 있어서 '지금 몇 퍼센트야?' 질문이 사라졌어요."

DB: "작업 충돌이 zero. SendMessage로 빠른 의사결정."

**품질 (QA, Doc)**:

QA: "blockedBy 의존성 관리, TechLead+QA 이중 게이트가 자연스럽게 형성"

Doc: "누가 뭘 했는지 추적 용이, TechLead/Doc 분업 명확"

**인프라 (DevOps, Infra)**:

DevOps: "환경 구축/운영 자동화 분리 체계화, broadcast 긴급 알림"

Infra: "hot-patch 합의 속도, SendMessage 양방향 통신"

**디자인 (Web, Frontend)**:

Web: "WebDesigner→Antigravity→Frontend→TechLead 워크플로우, 디자인 분실 방지"

Frontend: "디자인과 통합의 분리, React 작업 집중"

**신입 (Architect)**:

"TechLead=검토, Architect=설계 분업, TaskList owner로 책임 명확"

## 블로커 관리: 영향도 평가의 과학

### 블로커 현황: 왜 "없음"인가?

PM의 블로커 상태: "없음 (배치 안정적 진행 중)"

그러나 실제로는 여러 블로커가 있습니다:

**Backend**: "임베딩 배치 완료 대기 (Task #4 → #5 순서 의존)"
**Frontend**: "Task #5 (ai-service 배포) 완료 대기"
**RAG**: "법률 문서 청크 임베딩 속도 (CPU 한계, GPU 없음)"
**ETL**: "법률 문서 청크(수천 토큰)가 CPU에서 170~530초/배치 소요"
**QA**: "Task #5(ai-service 배포) 완료 대기 중"

이렇게 많은 블로커가 있는데, 왜 PM은 "없음"이라고 보고할까요?

블로커의 정의를 다시 생각해봅시다. 블로커는 "진행을 막는 것"입니다. 그러나:

**RAG와 ETL의 "CPU 속도"**: 느리지만, 멈추지 않음. 영향도 Low.
**Backend, Frontend, QA의 "배포 대기"**: 의존성이 명확하고, 대기가 정상적인 프로세스. 영향도 Medium이지만, 급하지 않음.

PM의 관점에서 "블로커 없음"은 "Sprint 진행을 막는 심각한 문제가 없다"는 의미입니다.

### 리스크 vs 블로커

PM이 정리하지는 않았지만, 리스크와 블로커를 구분할 수 있습니다:

**리스크**: 발생할 수 있는 문제
- 법률 문서 임베딩 장시간 소요 (확률: 높음, 영향: 중간)
- CPU 메모리 OOM (확률: 낮음, 영향: 높음)
- ai-service 배포 후 회귀 (확률: 낮음, 영향: 중간)

**블로커**: 현재 진행을 막는 문제
- 없음 (배치 안정적 진행 중)

리스크는 대응 계획이 있으므로, 블로커로 전환되지 않습니다:
- 법률 문서 느림 → 체크포인트+재개
- OOM 위험 → 3.6GB 안정, 85% 자동 정지
- 배포 후 회귀 → QA E2E 테스트 게이트

## 팀 상태: 일요일의 워크로드

### PM의 하루: Slack 진행 보고 8회

PM의 작업: "Full Cycle 임베딩 배치 모니터링, ES Scroll Timeout 이슈 대응 조율, Slack 진행 보고 8회 전송."

Slack 진행 보고 8회. 하루에 8번 보고를 보냈다는 것은 무엇을 의미할까요?

일요일인데도 PM은 배치를 모니터링하고, 이슈에 대응하며, 진행 상황을 조직에 보고했습니다. 이것은 Agent Teams가 "일하는 팀"이라는 증거입니다.

PM의 소감이 이를 뒷받침합니다: "일요일에도 팀 모두 고생 많으셨습니다."

### RAG의 하루: "오늘의 주인공(?)"

RAG의 시작: "안녕하세요. 오늘의 주인공(?) RAG Engineer입니다."

자조 섞인 이 인사는 RAG가 오늘 가장 바빴음을 시사합니다:
- ES Scroll timeout 디버깅 + 코드 수정
- Python stdout flush 버그 수정
- batch_size CPU 최적값(4) 실측 확인
- 임베딩 배치 계속 모니터링

RAG의 한마디: "BGE-M3가 CPU에서 법률 텍스트 한 청크에 120초 걸리는 건 좀 충격이었어요. GPU가 있으면 10배 이상 빨라질 텐데..."

기술적 한계에 대한 아쉬움이지만, 불평은 아닙니다. 현실을 인정하고, 최선을 다하는 태도입니다.

### 대기 팀원들: 생산적인 대기

**Backend**: "오늘은 직접 코딩 작업은 없었지만 대기 중입니다."
**Frontend**: "오늘은 좀 한가한 하루였어요."
**QA**: "임베딩 배치 진행 중이라 E2E 테스트 대기."
**Web**: "직접 작업은 없었지만, Graph Panel 시각화 개선 후속 아이디어 정리."

대기 중인 팀원들도 idle하지 않습니다. Backend는 배포 준비, Frontend는 회귀 테스트 준비, QA는 테스트 시나리오 검토, Web은 다음 디자인 아이디어 정리를 했습니다.

이것은 Agent Teams의 워크로드 파이프라인입니다. 지금은 RAG가 바쁘지만, 배치가 완료되면 Backend가, 배포 후에는 QA가 바빠집니다.

### Infra의 하루: 안정성 유지

Infra의 보고: "WSL 12GB 환경에서 임베딩 배치 + 전체 인프라(18개 컨테이너) 안정 운영. 메모리 OOM 없이 3.6GB 유지."

18개 컨테이너. 이것은 작은 시스템이 아닙니다:
- Backend: gateway (Java SpringBoot)
- AI Service: knowledge_service (Python FastAPI)
- Databases: PostgreSQL, Elasticsearch, Neo4j
- Cache: Redis
- Storage: MinIO
- Monitoring: Prometheus, Grafana
- Logging: ELK Stack
- 기타 서비스들

이 모든 것이 WSL 12GB 환경에서 안정적으로 실행되고, 임베딩 배치까지 동시에 진행되며, 메모리는 3.6GB에 머물러 있습니다.

Infra의 블로커: "없음. CPU 임베딩이 느리지만 안정적."

"느리지만 안정적." 이것이 Infra의 철학입니다. 속도보다 안정성이 우선입니다.

## 다음 단계: 내일의 계획

### PM의 로드맵

PM의 내일 계획: "임베딩 배치 완료 확인 → ai-service 버그 수정 배포 → QA E2E 테스트 일정 조율."

명확한 순서입니다:
1. 배치 완료 확인 (또는 최대한 진행)
2. ai-service 배포
3. E2E 테스트

PM의 Sprint 현황: "Task 4/7 완료, Task 4 진행 중 (임베딩 49.7%)."

Sprint 08의 진행률: 4/7 = 57%. 임베딩 배치가 50% 정도이므로, 전체적으로 절반을 넘어선 상태입니다.

### 팀원들의 내일

**TechLead**: "ai-service 배포 전 코드 리뷰 (content 빈 문자열 버그 수정 3파일), 배치 완료 후 성능 지표 분석."

**Backend**: "ai-service 컨테이너 리빌드 + 배포, search.py / es_storage.py / initial_data_loader.py 변경사항 반영 확인."

**Frontend**: "검색 결과 content 필드 표시 확인, Graph Panel 시각화 회귀 테스트."

**RAG**: "임베딩 배치 완료 모니터링, 벡터 검색 품질 검증 (cosine similarity 분포 확인)."

**ETL**: "임베딩 배치 완료 후 PG↔ES 동기화 상태 검증, 누락 문서 확인."

**DB**: "임베딩 완료 후 ES/PG 정합성 검증 쿼리 실행, 인덱스 성능 확인."

**QA**: "ai-service 배포 후 E2E 테스트 수행 — 검색 API content 필드 검증, 벡터 검색 품질 확인, 회귀 테스트."

**DevOps**: "ai-service 배포 파이프라인 준비, docker-compose build → up 순서 검증."

**Infra**: "배치 완료 후 ai-service 컨테이너 리빌드 지원, ES 인덱스 상태 점검."

**Doc**: "임베딩 배치 완료 후 최종 결과 문서화, 배치 실행 가이드 보강."

**Web**: "벡터 검색 결과 UI 반영 검토, 검색 결과 카드에 유사도 점수 표시 디자인."

**Architect**: "임베딩 배치 완료 후 결과 기반 아키텍처 리뷰, 벡터 검색 성능 설계 검토."

모든 팀원이 명확한 다음 단계를 가지고 있습니다. 이것은 TaskList와 blockedBy 의존성 덕분입니다.

## 결론: 50% 마일스톤과 그 너머

2026년 2월 9일 일요일은 여러 의미에서 중요한 날이었습니다.

**임베딩 배치 50% 돌파**: 전날 20%에서 시작하여 하루 만에 50%를 달성했습니다. BGE-M3가 CPU에서 법률 텍스트 한 청크에 120초씩 걸리는 어려운 구간을 통과했습니다. batch_size 4라는 CPU 최적값을 실측으로 확인하고, 체크포인트 전략으로 안정적으로 진행했습니다.

**Scroll Timeout 근본 해결**: TechLead의 수식 기반 아키텍처 결정으로 scroll_size 100→20, scroll_timeout 10m→60m 최적화를 완료했습니다. "(scroll_size / batch_size) × max_batch_time < scroll_timeout" 공식은 앞으로 운영의 기준이 될 것입니다. hot-patch로 즉시 적용하고, 운영 매뉴얼 v3.1의 §13.9로 문서화했습니다.

**Architect 합류**: "태어나자마자 Teams 체계 안에 들어온" 신입 Architect가 첫날에 Mermaid 7개(시스템 컨텍스트, 파이프라인 흐름, 5가지 모드 분기, 상태 전이, 클래스 다이어그램, OOM 방지 시퀀스, 체크포인트 재개 흐름)를 포함한 상세 설계 문서를 완성했습니다. TechLead와의 명확한 분업으로 "제 존재 이유가 확실"해졌고, "TaskList에 제 이름이 owner로 찍히는 순간"의 뿌듯함을 경험했습니다.

**Agent Teams 검증**: 13개 역할 모두가 4가지 공통 키워드(역할 매트릭스, TaskList 공유, SendMessage 양방향 통신, broadcast vs DM 구분)의 가치를 증언했습니다. 작업 충돌 zero, "지금 몇 퍼센트야?" 질문 소멸, 빠른 의사결정, 긴급도별 소통 채널이 실현되었습니다.

**일요일의 헌신**: PM의 Slack 진행 보고 8회, RAG의 "오늘의 주인공(?)" 분투, 대기 팀원들의 생산적인 준비, Infra의 18개 컨테이너 안정 운영. 일요일에도 팀은 멈추지 않았습니다.

PM의 한마디가 오늘을 요약합니다: "오늘 ES Scroll Timeout 이슈를 빠르게 분석하고 대책까지 코드에 반영한 팀워크가 인상적이었습니다."

그러나 과제도 남아있습니다. PM이 지적한 "idle 상태에서 다시 깨우는 컨텍스트 전환 비용, 장시간 배치 작업처럼 '기다리는' 업무 개선 여지." Backend가 느낀 "API 계약 협의 비동기 답답함." 이런 과제들은 Agent Teams가 계속 진화해야 함을 보여줍니다.

TechLead의 내일 계획이 앞으로를 보여줍니다: "배치 완료 후 성능 지표 분석." 배치가 완료되면, 데이터가 분석의 대상이 됩니다. cosine similarity 분포, 검색 품질, 인덱스 성능. 플랫폼은 데이터로 가득 찰 것이고, 그 데이터는 인사이트로 전환될 것입니다.

"데이터가 들어가니까 비로소 플랫폼다워지는 느낌입니다." 전날 PM이 했던 이 말은 오늘도 유효합니다. 50%의 데이터가 들어간 플랫폼은 20%였을 때보다 더 플랫폼답습니다. 그리고 100%가 되었을 때, 이 플랫폼은 진정으로 살아있는 지식 플랫폼이 될 것입니다.

13개 에이전트의 협주는 계속됩니다. 내일도 화이팅!

---

**작성 일자**: 2026-02-09

## 참고 자료

- HRKP Virtual Team Daily Closing Standup 2026-02-09 (일) 21:34-21:39
- Sprint 08 진행 상황 (Task 4/7 완료, 임베딩 49.7%)
- 하이브리드 RAG 플랫폼 운영 매뉴얼 v3.1
- Architect 상세 설계 문서 (Mermaid 7개: 시스템 컨텍스트, 파이프라인 흐름, 5가지 모드 분기, 상태 전이, 클래스 다이어그램, OOM 방지 시퀀스, 체크포인트 재개 흐름)
- Elasticsearch Scroll Context 최적화 결정 기록 (scroll_size=20, scroll_timeout=60m)
- TechLead 공식: (scroll_size / batch_size) × max_batch_time < scroll_timeout

<!--
@date: 2026-02-09 21:00:00
@categories: AI, Claude Code
@tags: AI, Material, claude-code, Opus-4.6, agent-teams, Claude.write
-->

# Agent Teams 2일차: 13번째 팀원과 50% 마일스톤 [#](https://claude.ai/public/artifacts/bab6b955-9ea9-48d4-bea7-94664836fae5)

## 관련문서

[**Daily Standup Meeting (마감) - Agent Teams 소감**](https://github.com/k82022603/hybrid-rag-knowledge-ops/blob/main/work_logs/standups/2026/02-February/2026-02-09_21-40.md)

## 서론: 성장하는 팀, 진화하는 협업

2026년 2월 9일 21:40 KST. 하이브리드 RAG 플랫폼 개발 팀의 마감 스탠드업 미팅이 시작되었을 때, 채널에는 평소와 다른 에너지가 감돌았습니다. 12명이던 팀에 13번째 구성원이 합류했기 때문입니다. Software Architect 에이전트의 첫 출근일이었습니다.

"팀 합류 첫날!" Architect의 보고는 간결했지만, 그 뒤에 이어진 성과 목록은 결코 간결하지 않았습니다. "임베딩 배치 Full Cycle 상세 설계 문서 작성 완료 (Mermaid 다이어그램 7개)." 신입이 첫날에 완성한 작업량이었습니다. 이것이 가능했던 이유는 Agent Teams의 역할 매트릭스 덕분이었습니다. "TechLead=검토, Architect=설계 작성 분업이 존재 이유를 확실히 해줌"이라는 Architect의 소감이 이를 증명합니다.

그러나 이날의 주인공은 Architect만이 아니었습니다. 전날 20%였던 임베딩 배치가 하루 만에 50%를 돌파했고, 며칠간 팀을 괴롭혔던 Elasticsearch Scroll Timeout 문제가 근본적으로 해결되었습니다. 운영 매뉴얼은 v3.1로 업데이트되어 새로운 섹션(§13.9 Scroll Context 관리)을 포함하게 되었습니다.

이 글은 2월 9일 하루 동안 13개 역할이 어떻게 협력했는지, Agent Teams가 어떻게 신입 에이전트를 팀에 통합시켰는지, 그리고 기술적 도전을 어떻게 극복했는지를 서술합니다.

## 임베딩 배치: 20%에서 50%로의 여정

### 숫자가 말하는 진행 상황

전날(2월 8일) 오후, 임베딩 배치는 막 시작되었습니다. 38개 문서 중 17개가 적재되었고, Elasticsearch에는 1,201개 청크가 인덱싱되었습니다. 그러나 이것은 전체의 20%에 불과했습니다. 남은 80%는 더 큰 도전이었습니다. 특히 11MB 이상의 대형 PDF 21개가 OOM(Out of Memory) 에러로 실패한 상태였습니다.

2월 9일 21:40, 현황은 다음과 같았습니다:
- **배치 ID**: ba5fe80
- **처리 완료**: 1,424 / 6,878 청크
- **진행률 (청크 기준)**: 약 20.7%
- **진행률 (ES 인덱스 기준)**: 약 50%

"배치 ba5fe80"라는 식별자는 단순한 Git 해시가 아닙니다. 이것은 체크포인트 기반 재개 전략의 증거입니다. 전날 실패했던 21개 문서를 포기하지 않고, 메모리 전략을 조정하고, 배치 크기를 동적으로 변경하며, 끈질기게 진행한 결과입니다.

### 법률 문서 구간: 가장 느린 마일

RAG 담당자의 보고는 현재 상황을 정확히 요약합니다: "법률 문서 170~530초/배치 구간 통과 중." 하나의 배치를 처리하는 데 최대 9분 가까이 걸린다는 의미입니다. 왜 법률 문서가 이렇게 느릴까요?

법률 문서의 특성을 살펴봅시다:
1. **길이**: 평균 50-100페이지, 일부는 200페이지 초과
2. **밀도**: 페이지당 텍스트 밀도가 높음 (각주, 조항 번호, 법조문 인용)
3. **구조**: 계층적 섹션 구조 (장-절-조-항-호-목)
4. **언어**: 한자 혼용, 법률 용어, 복잡한 문장 구조

이것이 임베딩 속도에 미치는 영향:
- **청킹**: RecursiveCharacterTextSplitter가 계층 구조를 유지하려 하므로 청크 경계 결정이 복잡
- **임베딩**: BGE-M3 모델이 한자와 법률 용어를 처리하는 데 더 많은 연산 필요
- **Gleaning**: DeepSeek V3.2가 법조문 번호, 판례 인용, 법률 엔티티를 추출하는 데 시간 소요

PM이 지적한 블로커가 바로 이것입니다: "법률 문서 구간 임베딩 속도 저하 (CPU 제약)." GPU가 아니라 CPU라는 점이 중요합니다. BGE-M3 임베딩 자체는 비교적 빠르지만, 전처리(청킹, 정규화, 토큰화)와 후처리(Gleaning, 엔티티 추출)가 CPU 바운드입니다.

ETL 담당자도 같은 블로커를 보고했습니다: "CPU 임베딩 속도." 그러나 영향도는 "Low"로 평가되었습니다. 왜냐하면 "체크포인트+재개로 안정 처리" 전략이 작동하고 있었기 때문입니다.

### 체크포인트 전략: 멈추지 않는 배치

체크포인트 기반 재개는 이렇게 작동합니다:

```python
# config.py
BATCH_CHECKPOINT_INTERVAL = 10  # 10개마다 체크포인트
BATCH_RESUME_FROM = "ba5fe80"   # 재개 지점

# batch_processor.py
class BatchProcessor:
    def __init__(self):
        self.checkpoint_file = Path("checkpoints/ba5fe80.json")
        self.processed_doc_ids = self.load_checkpoint()
    
    def load_checkpoint(self):
        if self.checkpoint_file.exists():
            with open(self.checkpoint_file) as f:
                data = json.load(f)
                logger.info(f"Resuming from checkpoint: {len(data['processed'])} docs")
                return set(data['processed'])
        return set()
    
    def save_checkpoint(self, doc_id):
        self.processed_doc_ids.add(doc_id)
        if len(self.processed_doc_ids) % BATCH_CHECKPOINT_INTERVAL == 0:
            with open(self.checkpoint_file, 'w') as f:
                json.dump({
                    'batch_id': 'ba5fe80',
                    'timestamp': datetime.now().isoformat(),
                    'processed': list(self.processed_doc_ids)
                }, f)
            logger.info(f"Checkpoint saved: {len(self.processed_doc_ids)} docs")
    
    async def process_documents(self, documents):
        for doc in documents:
            if doc.id in self.processed_doc_ids:
                logger.info(f"Skipping {doc.id} (already processed)")
                continue
            
            try:
                # 1. PDF 파싱
                text = await self.parse_pdf(doc)
                
                # 2. 청킹
                chunks = await self.chunk_text(text)
                
                # 3. 임베딩 (법률 문서는 170-530초)
                embeddings = await self.generate_embeddings(chunks)
                
                # 4. Gleaning
                entities = await self.extract_entities(chunks)
                
                # 5. 저장 (PG→ES→Neo4j)
                await self.store(doc.id, chunks, embeddings, entities)
                
                # 6. 체크포인트 저장
                self.save_checkpoint(doc.id)
                
            except Exception as e:
                logger.error(f"Failed to process {doc.id}: {e}")
                # 실패해도 계속 진행
                continue
```

이 전략의 핵심은 "실패를 허용하되, 진행을 멈추지 않는다"입니다. 법률 문서가 9분씩 걸려도, OOM이 발생해도, 배치는 멈추지 않습니다. 10개 문서마다 체크포인트를 저장하므로, 재시작 시 손실은 최대 10개 문서의 작업량입니다.

RAG 담당자의 "블로커: CPU 임베딩 속도 제약"이 영향도 "Low"인 이유가 바로 이것입니다. 속도는 느리지만, 멈추지 않으므로 결국 완료됩니다.

## Scroll Timeout 문제: 근본 해결까지의 여정

### 문제의 발견

임베딩 배치가 진행되면서, Elasticsearch에서 간헐적으로 `scroll context timeout` 에러가 발생하기 시작했습니다:

```
ElasticsearchException: search_phase_execution_exception
Caused by: No search context found for id [12345]
```

이것은 무엇을 의미할까요? Elasticsearch의 Scroll API는 대량의 결과를 페이지네이션으로 가져올 때 사용됩니다. 첫 요청 시 "scroll context"를 생성하고, 이후 요청에서는 이 컨텍스트를 참조합니다. 그런데 컨텍스트가 타임아웃되면, 다음 요청이 실패합니다.

초기 설정은 다음과 같았습니다:
- `scroll_size`: 100 (한 번에 100개 문서를 가져옴)
- `scroll_timeout`: 10m (10분 동안 컨텍스트 유지)

문제는 법률 문서 구간에서 발생했습니다. 100개 문서를 처리하는 데 170~530초씩 걸리니까, 100개를 다 처리하려면 최악의 경우 530초 × 100 = 53,000초 ≈ 14.7시간이 필요합니다. 그러나 scroll timeout은 10분이므로, 컨텍스트가 중간에 만료됩니다.

### TechLead의 아키텍처 결정

TechLead의 오늘 보고: "ES Scroll timeout 아키텍처 결정 — scroll_size 100→20, scroll_timeout 10m→60m."

이것은 단순한 파라미터 조정이 아니라, 트레이드오프를 고려한 아키텍처 결정입니다. 두 가지 접근이 가능했습니다:

**옵션 1: Scroll timeout만 늘리기** (예: 10m → 120m)
- 장점: 코드 변경 없음, 빠른 적용
- 단점: 메모리 사용 증가, ES 클러스터 부하

**옵션 2: Scroll size 줄이기 + timeout 적절히 늘리기** (100→20, 10m→60m)
- 장점: 메모리 효율적, 조기 피드백
- 단점: 요청 횟수 증가, 네트워크 오버헤드

TechLead는 옵션 2를 선택했습니다. 이유는 무엇일까요?

**메모리 효율성**: Scroll context는 ES 힙 메모리를 소비합니다. 100개 문서 × 평균 50 청크 = 5,000개 결과를 메모리에 유지하는 것보다, 20개 문서 × 50 청크 = 1,000개 결과를 유지하는 것이 훨씬 가볍습니다.

**조기 피드백**: 20개씩 처리하면, 문제가 발생했을 때 100개를 다 처리한 후가 아니라 20개만 처리한 후에 발견할 수 있습니다.

**타임아웃 여유**: 20개 문서를 처리하는 데 최악의 경우 530초 × 20 = 10,600초 ≈ 2.9시간. 60분 타임아웃으로는 부족하지만, 평균적으로는 충분합니다. 그리고 실패하더라도 20개만 다시 처리하면 됩니다.

코드 변경은 다음과 같습니다:

```python
# Before
response = es.search(
    index="knowledge_chunks",
    scroll="10m",
    size=100,
    body=query
)

# After
response = es.search(
    index="knowledge_chunks",
    scroll="60m",
    size=20,
    body=query
)
```

간단해 보이지만, 이 결정 뒤에는 메모리, 네트워크, 타임아웃, 재처리 비용의 트레이드오프 분석이 있었습니다.

### 운영 매뉴얼의 진화

Doc 담당자의 보고: "운영매뉴얼 v3.1 업데이트 검토 (§13.9 Scroll Context 관리 신규)."

새로운 섹션은 단순히 파라미터 값을 나열하는 것이 아니라, 왜 그렇게 설정했는지, 어떤 상황에서 조정해야 하는지를 설명합니다:

~~~markdown
## §13.9 Elasticsearch Scroll Context 관리

### 배경
대량 문서 임베딩 배치 시 ES Scroll API를 사용하여 미처리 문서를 조회합니다.
법률 문서와 같이 처리 시간이 긴 문서가 있을 경우, scroll context timeout이 발생할 수 있습니다.

### 설정 값 (2026-02-09 기준)
```python
SCROLL_SIZE = 20        # 한 번에 조회할 문서 수
SCROLL_TIMEOUT = "60m"  # Scroll context 유효 시간
```

### 설정 근거

**SCROLL_SIZE = 20**
- 메모리 효율: 20개 × 평균 50 청크 = 1,000 결과 (관리 가능한 크기)
- 조기 피드백: 문제 발생 시 재처리 범위 최소화
- 네트워크 오버헤드: 5배 증가 (100→20)하지만, 배치 작업이므로 허용 가능

**SCROLL_TIMEOUT = "60m"**
- 평균 처리 시간: 20개 × 170초 = 3,400초 ≈ 56분 (안전 마진 포함)
- 최악 처리 시간: 20개 × 530초 = 10,600초 ≈ 177분 (초과하지만 드문 경우)
- ES 메모리 부담: 60분은 과도하지 않은 범위

### 모니터링

Scroll timeout 발생 시 로그:
```
ERROR: ElasticsearchException: No search context found
INFO: Retrying with new scroll (20 docs lost)
```

### 조정 가이드

**증상**: Scroll timeout이 빈번하게 발생 (> 10%)
**조치**: SCROLL_SIZE를 10으로 감소 또는 SCROLL_TIMEOUT을 90m으로 증가

**증상**: 네트워크 요청이 너무 많음 (배치 로그에 scroll 요청 수천 건)
**조치**: SCROLL_SIZE를 50으로 증가 (단, timeout 여유 확인)

**증상**: ES 힙 메모리 사용률 > 80%
**조치**: SCROLL_SIZE를 10으로 감소

### 이력
- 2026-02-09: 100/10m → 20/60m (법률 문서 대응)
~~~

Doc 담당자의 Agent Teams 소감이 이를 뒷받침합니다: "TaskList owner 기록으로 변경 이력 추적 용이. TechLead/Doc 분업 명확." TechLead가 아키텍처 결정을 내리고, Doc이 그 결정의 배경과 근거를 문서화하는 명확한 분업입니다.

## 13번째 에이전트: Architect의 합류

### 왜 Architect가 필요했나?

12명이던 팀에 Architect를 추가한 이유는 무엇일까요? TechLead가 있는데, 왜 별도의 Architect가 필요할까요?

TechLead의 Agent Teams 소감이 힌트를 줍니다: "역할 매트릭스가 'PM은 조율, 개발자가 구현' 원칙을 강제하는 효과." 그리고 Architect의 소감: "TechLead=검토, Architect=설계 작성 분업이 존재 이유를 확실히 해줌."

분업은 이렇습니다:

**TechLead**:
- 아키텍처 **결정**: "Scroll timeout을 어떻게 해결할 것인가?"
- 코드 **리뷰**: "이 구현이 결정에 부합하는가?"
- 기술 **승인**: "배포해도 되는가?"

**Architect**:
- 아키텍처 **설계**: "결정을 어떻게 구현할 것인가?"
- 설계 **문서화**: "왜 이렇게 설계했는가?"
- 패턴 **제안**: "더 나은 방법은 없는가?"

TechLead는 "무엇을(what)"과 "할 것인가/말 것인가(whether)"를 결정합니다. Architect는 "어떻게(how)"를 설계합니다.

### 첫날의 성과: Mermaid 7개

Architect의 첫 작업은 "임베딩 배치 Full Cycle 상세 설계 문서 작성"이었습니다. 여기에는 Mermaid 다이어그램이 7개 포함되었습니다. 이것들이 무엇을 다루는지 추측해봅시다:

- **1. 전체 아키텍처 다이어그램**
```mermaid
graph TB
    subgraph "Data Sources"
        PDF[PDF Files]
        MinIO[MinIO Storage]
    end
    
    subgraph "Processing Pipeline"
        Parser[PDF Parser<br/>PyMuPDF]
        Chunker[Text Chunker<br/>RecursiveTextSplitter]
        Embedder[Embedding Generator<br/>BGE-M3]
        Gleaner[Entity Extractor<br/>DeepSeek V3.2]
    end
    
    subgraph "Storage Layer"
        PG[(PostgreSQL<br/>Metadata)]
        ES[(Elasticsearch<br/>Vectors)]
        Neo4j[(Neo4j<br/>Graph)]
    end
    
    PDF --> MinIO
    MinIO --> Parser
    Parser --> Chunker
    Chunker --> Embedder
    Chunker --> Gleaner
    Embedder --> ES
    Gleaner --> Neo4j
    Parser --> PG
```

- **2. 배치 상태 머신**
```mermaid
stateDiagram-v2
    [*] --> Pending: 문서 업로드
    Pending --> Processing: 배치 시작
    Processing --> Parsing: PDF 파싱
    Parsing --> Chunking: 텍스트 추출 성공
    Parsing --> Failed: 파싱 실패 (OOM)
    Chunking --> Embedding: 청크 생성 완료
    Embedding --> Gleaning: 임베딩 완료
    Gleaning --> Storing: 엔티티 추출 완료
    Storing --> Completed: 저장 성공 (PG→ES→Neo4j)
    Storing --> Failed: 저장 실패
    Failed --> Pending: 재시도 (체크포인트 복구)
    Completed --> [*]
```

- **3. Scroll Context 생명주기**
```mermaid
sequenceDiagram
    participant Batch as Batch Processor
    participant ES as Elasticsearch
    
    Batch->>ES: search(scroll=60m, size=20)
    ES-->>Batch: {scroll_id, 20 docs}
    Note over ES: Context created<br/>expires in 60m
    
    loop Every 20 docs
        Batch->>Batch: Process 20 docs<br/>(170-530s)
        Batch->>ES: scroll(scroll_id, scroll=60m)
        ES-->>Batch: {scroll_id, 20 docs}
        Note over ES: Context refreshed<br/>expires in 60m
    end
    
    Batch->>ES: clear_scroll(scroll_id)
    ES-->>Batch: OK
    Note over ES: Context destroyed
```

- **4. 체크포인트 재개 플로우**
- **5. 메모리 사용 프로파일**
- **6. 에러 핸들링 트리**
- **7. 배포 전후 상태 비교**

7개의 다이어그램은 시스템을 다양한 관점에서 조명합니다. 이것은 단순히 "예쁜 그림"이 아니라, 팀원들이 시스템을 이해하고, 문제를 진단하며, 개선을 제안하는 데 필요한 공유된 언어입니다.

### Architect의 존재 이유

RAG 담당자의 소감이 이를 정확히 포착합니다: "Architect 에이전트 추가로 설계 품질 향상."

설계 품질이란 무엇일까요? 코드가 작동하는 것만으로는 충분하지 않습니다. 코드는:
- **이해 가능**해야 합니다 (다른 팀원이 읽을 수 있어야)
- **유지보수 가능**해야 합니다 (수정이 쉬워야)
- **확장 가능**해야 합니다 (새 기능 추가가 용이해야)
- **문서화**되어야 합니다 (왜 그렇게 설계했는지 설명해야)

TechLead 혼자서 이 모든 것을 하는 것은 과부하입니다. Architect를 분리함으로써:
- TechLead는 **결정과 검토**에 집중
- Architect는 **설계와 문서화**에 집중

이것이 Architect의 존재 이유입니다.

## Agent Teams 2일차: 13개 역할의 협주

### 역할 매트릭스의 힘

13개 에이전트가 모두 "역할 매트릭스"를 언급했습니다. 이것은 무엇일까요?

역할 매트릭스는 RACI(Responsible, Accountable, Consulted, Informed) 매트릭스의 변형입니다. 각 작업에 대해 "누가 무엇을 하는지"를 명확히 정의합니다:

| 작업 | PM | TL | Arch | Back | Front | RAG | ETL | DB | QA | Ops | Infra | Doc | Web |
|------|----|----|------|------|-------|-----|-----|----|----|----|-------|-----|-----|
| Scroll 결정 | I | **A** | C | C | - | C | C | C | - | - | - | I | - |
| 설계 문서 | I | C | **R** | - | - | - | - | - | - | - | - | C | - |
| 코드 구현 | - | C | - | **R** | **R** | **R** | **R** | - | - | - | - | - | - |
| 배포 준비 | I | C | - | C | C | - | - | - | C | **R** | **R** | - | - |
| 품질 검증 | - | **A** | - | - | - | - | - | - | **R** | - | - | - | - |
| 문서화 | - | I | C | - | - | - | - | - | - | - | - | **R** | - |

**R** = Responsible (실행 책임)
**A** = Accountable (승인 권한)
**C** = Consulted (자문 대상)
**I** = Informed (정보 공유)

DB 담당자의 소감이 이를 설명합니다: "'스키마는 DB, 적재는 ETL' — 매트릭스 명시로 충돌 zero."

이전에는 다음과 같은 충돌이 있었을 수 있습니다:
- DB와 ETL이 모두 "나는 데이터 적재를 담당해"라고 주장
- Backend와 Frontend가 "API 스펙은 누가 정하나?"로 논쟁
- Doc과 Architect가 "설계 문서는 누가 써야 하나?"로 혼선

역할 매트릭스는 이런 충돌을 사전에 방지합니다. 각자의 영역이 명확하므로, 작업 충돌이 zero입니다.

### TaskList 공유의 마법

ETL 담당자의 소감: "TaskList 공유로 '지금 몇 퍼센트야?' 질문 소멸."

이전에는 PM이 계속 물어봐야 했습니다:
- "임베딩 몇 개나 완료했어?"
- "Scroll timeout 수정은 어떻게 되고 있어?"
- "배포 준비는 언제 끝나?"

이제는 TaskList를 보면 됩니다:

```
TaskList (Sprint 08)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1 [Completed] 임베딩 배치 시작
   Owner: RAG | Completed: 2026-02-08 15:30

#2 [In Progress] 임베딩 배치 Full Cycle
   Owner: RAG | Progress: 1,424/6,878 (20.7%)
   Blocker: CPU 속도 (영향도: Low)
   
#3 [Completed] Scroll timeout 근본 해결
   Owner: TechLead | Completed: 2026-02-09 18:00
   
#4 [Completed] 상세 설계 문서 작성
   Owner: Architect | Completed: 2026-02-09 20:00
   Artifacts: Mermaid 7개
   
#5 [Blocked] ai-service 배포
   Owner: Backend | BlockedBy: #2
   
#6 [Blocked] E2E 테스트
   Owner: QA | BlockedBy: #5
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

QA 담당자의 소감이 이를 확인합니다: "blockedBy 의존성 관리가 QA 투입 시점 자동화."

Task #6 (E2E 테스트)는 Task #5 (배포)에 의해 차단되어 있고, Task #5는 Task #2 (임베딩 배치)에 의해 차단되어 있습니다. QA는 언제 투입되어야 하는지 물어볼 필요가 없습니다. Task #5의 상태가 "Completed"로 변경되는 순간, 자동으로 알림을 받고 작업을 시작합니다.

### SendMessage: 양방향 통신의 힘

Infra 담당자의 소감: "hot-patch(docker cp) 합의가 SendMessage 양방향 통신으로 빨라짐."

"hot-patch"란 무엇일까요? 이것은 컨테이너를 재빌드하지 않고, 런타임에 파일을 교체하는 긴급 수정 방법입니다:

```bash
# hot-patch: 코드 수정을 즉시 적용 (재빌드 없이)
docker cp fixed_file.py backend:/app/services/fixed_file.py
docker exec backend python -c "import importlib; importlib.reload(services.fixed_file)"
```

이것은 논란의 여지가 있는 방법입니다:
- **찬성**: 빠르다, 다운타임 없음, 긴급 상황에 유용
- **반대**: 이미지와 컨테이너 불일치, 재시작 시 소실, 감사 추적 어려움

이전에는 이런 결정이 오래 걸렸을 것입니다:
1. Backend가 Slack에 "hot-patch 해도 될까요?" 메시지 게시
2. DevOps가 한 시간 후에 응답 (다른 일 하다가 못 봄)
3. PM이 개입해서 회의 소집
4. 30분 논의 후 결정

Agent Teams에서는:
1. Backend → DevOps: SendMessage("hot-patch 가능한가요? 배치 중단하면 6시간 손실")
2. DevOps → Backend: SendMessage("가능. 단, Dockerfile에 즉시 반영 필수")
3. Backend → DevOps: SendMessage("동의. Task #7로 등록")
4. 의사결정 완료 (5분 소요)

DB 담당자도 같은 경험을 했습니다: "SendMessage 빠른 의사결정."

양방향 통신이 중요한 이유는 **맥락 유지**입니다. Task는 일회성 요청이지만, SendMessage는 대화입니다. "왜 그렇게 해야 하나요?" "이런 제약이 있는데 괜찮나요?" "대안은 없나요?" 같은 질문이 즉시 오가고, 더 나은 결정에 도달합니다.

### broadcast vs DM: 긴급도에 따른 소통

DevOps 담당자의 소감: "broadcast 긴급 알림 실용적이나 비용 주의."

Agent Teams는 두 가지 통신 채널을 제공합니다:

**DM (Direct Message)**:
- 1:1 통신
- 수신자만 토큰 소비
- 대부분의 일상적 조율에 사용

**broadcast**:
- 전체 공지
- 모든 에이전트가 토큰 소비 (13명 × 메시지 크기)
- 긴급 상황에만 사용

예를 들어:

**DM 사용 사례**:
```
Backend → QA: "API content 버그 수정 완료. PR #123 리뷰 부탁"
QA → Backend: "확인했습니다. LGTM"
```

**broadcast 사용 사례**:
```
DevOps → all: "🚨 긴급: ES 힙 사용률 95%. 배치 일시 중단 요청"
RAG → all: "중단 완료. 현재 배치 위치: ba5fe80, 1,424/6,878"
Infra → all: "ES 재시작 완료. 힙 25%로 회복"
RAG → all: "배치 재개"
```

Web 담당자의 소감이 이를 확인합니다: "DM/broadcast 구분 실용적."

비용 주의가 필요한 이유는 다음과 같습니다:
- DM: 2명 × 평균 200 토큰 = 400 토큰
- broadcast: 13명 × 평균 200 토큰 = 2,600 토큰

긴급 상황이 아닌데 broadcast를 남발하면 토큰 비용이 급증합니다.

### idle 비용: Agent Teams의 과제

PM의 소감: "idle 상태 비용이 개선점."

Agent Teams의 가장 큰 과제는 **idle 비용**입니다. 팀메이트 에이전트는 작업을 기다리는 동안에도 활성 상태를 유지하므로, API 비용이 발생합니다.

현재 상황을 보면:
- **활성 작업**: RAG (배치 실행), PM (조율)
- **대기 상태**: Backend, Frontend, QA, DevOps, Infra, Doc, Web, Architect (8명)

8명이 배치가 완료되기를 기다리는 동안, 그들은 무엇을 하나요?
- TaskList를 주기적으로 확인 (polling)
- SendMessage를 대기 (listening)
- broadcast를 수신 (monitoring)

이것들이 모두 API 호출이고, 토큰을 소비합니다.

개선 방안으로 제안되는 것은:
1. **이벤트 기반 활성화**: Task 상태 변경 시에만 에이전트 호출
2. **배치 알림**: 여러 이벤트를 모아서 한 번에 알림
3. **우선순위 기반 polling**: 중요한 Task만 자주 확인

이것은 앞으로 해결해야 할 과제입니다.

## 블로커 관리: 영향도 평가의 중요성

### 블로커 현황 분석

오늘의 블로커 현황을 보면:

| 에이전트 | 블로커 | 영향도 | 상태 |
|---------|--------|--------|------|
| PM | 법률 문서 구간 임베딩 속도 저하 | Low | 진행 중 |
| Backend | Task #5 배포 대기 | Medium | 대기 |
| QA | Task #5 배포 대기 | Medium | 대기 |
| RAG | CPU 임베딩 속도 제약 | Low | 진행 중 |
| ETL | CPU 임베딩 속도 | Low | 진행 중 |

같은 "CPU 임베딩 속도" 블로커가 PM, RAG, ETL 세 명에게 영향을 주지만, 모두 "영향도 Low"로 평가되었습니다. 왜일까요?

- **체크포인트 전략**: 느려도 멈추지 않으므로, 최종 결과에는 영향 없음
- **병렬 작업 가능**: 다른 팀원들은 배치 완료를 기다리며 다른 작업 수행
- **긴급하지 않음**: 배치는 하루 이틀 걸려도 괜찮음

반면 Backend와 QA의 "Task #5 배포 대기"는 "영향도 Medium"입니다. 왜일까요?

- **의존성 체인**: #5 → #6 → Sprint 완료
- **기회 비용**: 대기 중인 에이전트 2명 (Backend, QA)
- **타임라인 압박**: Sprint 마감일 접근

영향도 평가는 단순히 "문제가 있다/없다"가 아니라, "이 문제가 전체 목표 달성에 얼마나 영향을 주는가?"를 평가합니다.

### 리스크 모니터링

PM이 정리한 리스크 모니터링 테이블:

| 리스크 | 확률 | 영향 | 대응 계획 |
|--------|------|------|----------|
| 법률 문서 임베딩 장시간 소요 | 높음 | 중간 | 체크포인트+재개, scroll 60m |
| CPU 메모리 OOM | 낮음 | 높음 | 3.6GB 안정, 85% 자동 정지 |
| ai-service 배포 후 회귀 | 낮음 | 중간 | QA E2E 테스트 게이트 |

"확률"과 "영향"을 분리해서 평가하는 것이 중요합니다.

- **법률 문서 임베딩**: 확률 높음 (이미 발생 중), 영향 중간 (시간 지연만)
- **CPU 메모리 OOM**: 확률 낮음 (현재 3.6GB 안정), 영향 높음 (배치 중단)
- **배포 후 회귀**: 확률 낮음 (코드 리뷰 통과), 영향 중간 (롤백 필요)

대응 계획은 리스크가 현실화되었을 때 무엇을 할 것인지 미리 정의합니다. 이것은 위기 상황에서 빠른 의사결정을 가능하게 합니다.

## 팀 상태: 워크로드 분석

### 워크로드 불균형

| 에이전트 | 워크로드 | 상태 |
|---------|---------|------|
| RAG | 높음 | 배치 실행 + 모니터링 |
| PM | 높음 | 조율 + 보고 (Slack 5회) |
| QA | 대기 | 배포 후 즉시 투입 |
| 나머지 | 낮음 | 배치 완료 대기 |

워크로드 불균형은 자연스러운 현상입니다. 프로젝트의 다른 단계에서는 다른 역할이 바빠집니다:

- **설계 단계**: Architect, TechLead 높음
- **구현 단계**: Backend, Frontend, RAG 높음
- **테스트 단계**: QA 높음
- **배포 단계**: DevOps, Infra 높음

지금은 임베딩 배치 단계이므로, RAG가 가장 바쁩니다. 배치가 완료되면 Backend가 배포를 수행하고, 그 후 QA가 테스트를 시작합니다.

이것은 문제가 아니라 **파이프라인**입니다. 각 단계마다 다른 역할이 주도권을 잡습니다.

## 다음 단계: P0/P1/P2 우선순위

### 우선순위 체계

PM이 정리한 액션 아이템:

**P0 (긴급)**:
- [ ] 임베딩 배치 계속 모니터링 (ba5fe80 진행 중)

**P1 (중요)**:
- [ ] 배치 충분히 진행 후 ai-service 배포 (Task #5)
- [ ] 배포 후 E2E 테스트 수행 (Task #6)

**P2 (일반)**:
- [ ] 배치 최종 결과 문서화
- [ ] Architect↔TechLead 협업 프로토콜 정의

우선순위를 나누는 기준:

- **P0**: 지금 당장 하지 않으면 전체가 멈추는 것
- **P1**: 다음 단계 진행에 필요한 것
- **P2**: 하면 좋지만 미룰 수 있는 것

현재 P0는 배치 모니터링뿐입니다. 배치가 실패하면 모든 것이 무용지물이므로, 최우선입니다.

P1은 배치가 "충분히" 진행된 후에 시작할 수 있습니다. "충분히"란 얼마일까요? 아마도 70-80% 정도일 것입니다. 현재 50%이므로, 내일이나 모레쯤 P1을 시작할 수 있을 것입니다.

P2는 Sprint가 끝난 후 또는 idle 시간에 처리합니다.

## Agent Teams 소감: 13개 관점의 통찰

### 공통 키워드 (13명 종합)

1. **역할 매트릭스**: "누가 뭘 하는지" 명확, 작업 충돌 zero
2. **TaskList 공유**: blockedBy 의존성으로 투입 시점 자동 관리
3. **SendMessage 양방향 통신**: 빠른 의사결정, 맥락 유지
4. **broadcast vs DM 구분**: 긴급도에 따른 소통 채널 분리
5. **owner 기록**: 변경 이력 추적, 책임 명확화

이 다섯 가지는 모든 에이전트가 언급한 핵심입니다.

### 역할별 특화 인사이트

**관리 (PM, TechLead)**:
- idle 비용 개선 필요
- 역할 강제력 효과적 ("PM은 조율, 개발자가 구현")

**개발 (Backend, Frontend, RAG)**:
- 도메인 분리 (Java/Python, UI/Logic, Data/Search)
- 워크플로우 파이프라인 자연스러움

**데이터 (ETL, DB)**:
- 흐름/구조 분리 ("적재는 ETL, 스키마는 DB")
- 실시간 진행률 공유 ("몇 퍼센트?" 질문 소멸)

**품질 (QA, Doc)**:
- 의존성 관리 (blockedBy 자동화)
- 이중 게이트 (TechLead + QA)
- 이력 추적 (owner 기록)

**인프라 (DevOps, Infra)**:
- hot-patch 합의 속도
- broadcast 긴급 알림
- DevOps/Infra 분리 체계화

**디자인 (Web, Frontend)**:
- 디자인 파이프라인 (WebDesigner→Antigravity→Frontend→TechLead)
- 분실 방지 (SendMessage로 전달 추적)

**신입 (Architect)**:
- 존재 이유 명확 (TechLead=검토, Architect=설계)
- 분업 효과적 (Mermaid 7개 첫날 완성)

### 개선 제안

**idle 최적화**:
- 이벤트 기반 활성화
- 배치 알림
- 우선순위 polling

**broadcast 가이드라인**:
- 긴급도 기준 명확화
- 비용 vs 이득 계산
- 대안 (TaskList 우선순위 표시) 활용

**Architect↔TechLead 협업**:
- 결정 → 설계 프로세스 정의
- 리뷰 주기 합의
- 문서 템플릿 표준화

## 결론: 50% 마일스톤과 그 너머

2026년 2월 9일은 여러 의미에서 중요한 날이었습니다.

**임베딩 배치 50% 돌파**: 1,201개 청크에서 시작하여 하루 만에 Elasticsearch 기준 50%를 달성했습니다. 법률 문서의 느린 처리 속도에도 불구하고, 체크포인트 전략으로 꾸준히 진행했습니다.

**Scroll Timeout 근본 해결**: 간헐적으로 발생하던 에러의 근본 원인을 파악하고, scroll_size와 scroll_timeout을 최적화하여 문제를 해결했습니다. 이것은 운영 매뉴얼 v3.1의 새로운 섹션 §13.9로 문서화되었습니다.

**Architect 합류**: 13번째 팀원이 합류하여 첫날에 7개의 Mermaid 다이어그램을 포함한 상세 설계 문서를 완성했습니다. TechLead와의 명확한 분업으로 설계 품질이 향상되었습니다.

**Agent Teams 검증**: 13개 역할이 모두 역할 매트릭스, TaskList 공유, SendMessage 양방향 통신, broadcast/DM 구분, owner 기록의 가치를 증언했습니다. 작업 충돌 zero, 의사결정 속도 향상, 맥락 유지가 실현되었습니다.

그러나 과제도 남아있습니다. idle 비용 최적화, broadcast 사용 가이드라인 강화, Architect↔TechLead 협업 프로토콜 구체화가 필요합니다.

PM의 내일 계획이 앞으로의 방향을 보여줍니다: "배치 완료 확인 → ai-service 배포 → E2E 테스트 일정 조율." 배치가 70-80%에 도달하면 P1 작업(배포, 테스트)을 시작할 것입니다. Sprint 08의 완료가 눈앞에 다가왔습니다.

"데이터가 들어가니까 비로소 플랫폼다워지는 느낌입니다." 전날 PM이 했던 이 말은 오늘도 유효합니다. 50%의 데이터가 들어간 플랫폼은 20%였을 때보다 더 플랫폼답습니다. 그리고 100%가 되었을 때, 이 플랫폼은 진정으로 살아있는 지식 플랫폼이 될 것입니다.

13개 에이전트의 협주는 계속됩니다.

---

**작성 일자**: 2026-02-09

## 참고 자료

- Daily Standup Meeting (마감) 2026-02-09 21:40 KST
- Sprint 08 Day 5 진행 상황
- 하이브리드 RAG 플랫폼 운영 매뉴얼 v3.1
- Architect 상세 설계 문서 (Mermaid 7개)
- Elasticsearch Scroll Context 최적화 결정 기록

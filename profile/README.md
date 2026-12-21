# Gyeongju Guide Agent — 경주 문화유산 지식그래프 & GraphRAG

[![Neo4j](https://img.shields.io/badge/Neo4j-803_Nodes_%C2%B7_1%2C850_Rels-008CC1?style=flat-square&logo=neo4j&logoColor=white)](#ontology--knowledge-graph)
[![Accuracy](https://img.shields.io/badge/eval--v1b_(209Q)-98.6%25_WF_%7C_99.0%25_Agent-2563EB?style=flat-square)](#verified-performance)
[![Cross Judge](https://img.shields.io/badge/Multi--Model_Judge-3_LLM_Families_Verified-059669?style=flat-square)](#verified-performance)
[![Hidden Eval](https://img.shields.io/badge/Unseen_Hidden_5Q-4_Correct_%7C_1_Partial-7C3AED?style=flat-square)](#verified-performance)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](#tech-stack)

> **"유산 하나에서 출발해 인물 · 장소 · 주체 · 시대를 따라 이야기를 잇는 하이브리드 GraphRAG"**

경주시 국가유산 **358건**(정형 14개 필드 + 비정형 설명문 356건)을 도메인 온톨로지로 구조화하고, **Neo4j 지식그래프**와 **BGE-M3 문단 벡터**를 결합한 하이브리드 질의응답 시스템입니다.  
고정 파이프라인(**Workflow v4**)과 자율 검색 에이전트(**Agentic v5**)를 동일 DB 위에 구축하고, **3개 모델 계열(OpenAI · Anthropic · Google Antigravity)** 교차 심판으로 검증했습니다.

---

## Problem & Architecture

일반 Vector RAG는 문화유산 도메인에서 필수적인 **다중 홉 관계 추론(왕실 계보·사찰 연결)**, **전수 집계**, **좌표 기반 공간 거리 계산**, **별칭/이명 해석**에 취약합니다.  
프롬프트 튜닝보다 **스키마 정합성과 결정론적 데이터 파이프라인**을 우선 설계해 근본적인 정확도를 확보했습니다.

![System Architecture & Tech Stack](https://raw.githubusercontent.com/Gyeongju-Guide-Agent/.github/main/profile/assets/arch_tech_stack.png)

- **단일 도구 한계 극복**: Local 벡터 단독(`63.3%`) · Cypher 단독(`77.6%`) → **하이브리드 결합 시 `94.8%`** (`+31.5%p` / `+17.2%p`)
- **100% 재현 가능한 구축 파이프라인**: LLM 추출 원본 JSON 불변 보존 + 결정론적 규칙 정제로 재실행 시 동일한 그래프 해시 보장

---

## Ontology & Knowledge Graph

> *관계를 따라 건너갈 개체만 노드로 세우고, 필터·집계 전용 값은 속성(Property)으로 보관한다.*

![Neo4j Knowledge Graph Schema](https://raw.githubusercontent.com/Gyeongju-Guide-Agent/.github/main/profile/assets/schema_meta_graph.png)

- **규모**: **803 Nodes** (`Heritage` 358 · `Figure/King` 301 · `Org` 86 · `District` 47 · `Area` 7 · `Tomb` 4) · **1,850 Relationships** (17종) · 제약 6 · 인덱스 9 (`POINT` · `RANGE` · `TEXT`) + 설명문 문단 벡터 **527개**
- **3대 핵심 설계**:
  1. **과밀 허브 차단**: 시대·종목·분류 등은 속성화하여 불필요한 Super-node 및 Cypher 복잡도 제거
  2. **`:Org` 단일 키 + 다중 라벨**: 사찰·소유주체·소장처 겸임 기관(불국사, 국립경주박물관 등)을 단일 노드로 통합
  3. **현재 위치 vs 원위치 이원화**: `LOCATED_IN`과 `ORIGINALLY_AT`을 분리해 박물관 소장품의 공간 편중 해소

---

## Dual Query Architecture

동일한 Neo4j 그래프와 `Text2Cypher` · `BGE-M3` 모듈을 공유하되, 목적에 따라 두 가지 실행 구조를 운영합니다.

| 구분 | Workflow v4 (`v5.1` · 프로덕션/제출) | Agentic v5 (확장 · 실시간 SSE 시연) |
|---|---|---|
| **실행 흐름** | `Text2Cypher(EXPLAIN·3회 재시도)` + `벡터→2-hop 확장` 1회 고정 병렬 | 첫 단계 고정 병렬(구조+국소) → 근거 부족 시에만 `Evidence Eval → ReAct Loop`(GDS Leiden 전역 검색 포함) |
| **강점** | 빠른 응답(**평균 3.2s**, LLM **2.0회/질문**) · 높은 안정성 | **출처 ID 대조 검증 100%** · 서술형 전역 이해 도움 우수(**교차 심판 승률 71%**) |
| **UI / API** | Jupyter 공식 파이프라인 · FastAPI 스트리밍 비교 탭 지원 | FastAPI SSE 실시간 단계 시각화 · Workflow vs Agent 나란히 비교 UI |

---

## Verified Performance

동일 조건 공정 비교(Tier-A) 및 자기 관대화 편향을 차단한 **3개 모델 계열 독립 교차 심판** 결과입니다.

| 평가 항목 | 결과 | 비고 |
|---|---|---|
| **종합 벤치마크 (`eval-v1b`, 209문항 · 7유형)** | **Workflow v4 `98.6%`** · **Agent v5 `99.0%`** | Agent v5 근거 재현율 **100%** · 출처 검증 **100%** |
| **Agent 고도화 (`v3 → v5`)** | 다중 홉 **`79% → 100%` (`+21%p`)** | `v4 → v5` 평균 지연 **`-23.3%`** (`5.02s → 3.85s`), LLM 호출 **`-24.9%`** |
| **서술형 전역 30문항 (이해 도움)** | **Agent v5 승률 `71%`** (`95% CI 57~84%`) | `gpt-6-sol` 교차 심판, Workflow 대비 통계적 유의 우위 |
| **Anthropic Claude 격리 재평가 (440답)** | **WF `0.945`** · **Agent `0.927`** | 수동 검수 일치 **`κ = 0.973 ~ 0.977`** |
| **Google Antigravity 전수 교차 검증 (268문항)** | `v1b` **`99.5%`** · 미학습 `v2b` **`93.1%`** | 심판 모델 간 일치율 **100% (238/238)** · 위치 편향 **0.0%p** |
| **비공개 숨은 질문 평가 (5문항, 무수정)** | **4 정답 · 1 부분정답** | 전 문항 Cypher 첫 시도 무오류 실행 |

![Ablation & Question-Type Matrix](https://raw.githubusercontent.com/Gyeongju-Guide-Agent/.github/main/profile/assets/eval_ablation_matrix.png)

![Version Progression & Claude Isolated Re-evaluation](https://raw.githubusercontent.com/Gyeongju-Guide-Agent/.github/main/profile/assets/eval_version_progression.png)

---

## Tech Stack

`Python 3.12` · `Neo4j (Docker / GDS Leiden)` · `BAAI/bge-m3` · `LangGraph` · `FastAPI (SSE)` · `OpenAI API` · `Pydantic`

---

## Repositories & Team

- **[`gyeongju-heritage-graphrag`](https://github.com/Gyeongju-Guide-Agent/gyeongju-heritage-graphrag)** *(Private)* — 원천 데이터 외부 비공개 원칙에 따라 소스 및 평가 로그 레포지토리는 비공개로 운영됩니다.
- **Team (2조)**: 구준휘 · 오현석 · 송요산 · 류제무 · 정지원

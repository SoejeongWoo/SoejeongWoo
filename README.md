<div align="center">

# Hi there👋

<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-theta-black-78.vercel.app/api?username=SoejeongWoo&show_icons=true&theme=midnight-purple&hide_border=true&bg_color=0d1117&v=3" /><img src="https://github-readme-stats-theta-black-78.vercel.app/api?username=SoejeongWoo&show_icons=true&theme=default&hide_border=true&v=3" width="45%"/></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-theta-black-78.vercel.app/api/top-langs/?username=SoejeongWoo&layout=compact&theme=midnight-purple&hide_border=true&bg_color=0d1117&v=3" /><img src="https://github-readme-stats-theta-black-78.vercel.app/api/top-langs/?username=SoejeongWoo&layout=compact&theme=default&hide_border=true&v=3" width="45%"/></picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=SoejeongWoo&theme=midnight-purple&hide_border=true&background=0d1117" />
  <img src="https://streak-stats.demolab.com/?user=SoejeongWoo&theme=default&hide_border=true"/>
</picture>

</div>

## I'm Seojeong Woo

### NLP · RAG · Knowledge Graph · LLM Apps

> **기능을 더하기 전에 구조부터 고민하는 개발자입니다.**

LLM 응답이 부정확할 때 프롬프트만 고치기보다 **데이터 구조와 컨텍스트 주입 방식**을 먼저 봅니다.
같은 평가 세트로 여러 방법을 비교하고, 틀린 결과의 원인을 찾아 고치는 과정을 중요하게 생각합니다.
기술을 다른 직군과 사용자가 이해할 수 있는 말로 전달하는 일도 좋아합니다.

📫 tiande5@naver.com

---

## 🚀 What I Do

| Area | Experience |
| --- | --- |
| 💬 **NLP / Intent Classification** | 한국어 문장 임베딩 모델 비교, 재학습 없는 의도 분류, 확신 기준값 기반 3단계 판단 |
| 🔎 **Retrieval / RAG** | 임베딩 vs BM25 비교, PDF 구절 검색, OpenAI 임베딩 + Pinecone 벡터 적재 |
| 🕸️ **Knowledge Graph / GraphRAG** | 문서 수준 관계 추출(DocRE) 논문 재구현, Neo4j 멀티홉 탐색 기반 질의응답 |
| 🛡️ **Safety / Reliability** | 개인정보 검출 및 차단, 근거 없으면 "모름" 응답, 자동 테스트 + CI |
| 📱 **Mobile / LLM Apps** | Flutter + Firebase 앱, Gemini API 연동 개인 맞춤 AI 코치 |

---

# ⭐ Featured Projects

## 01. [사내 포털 '물어보기' NLP](https://github.com/SoejeongWoo/itlab-ax-ops-portal-ask-nlp) · `2026.11`

### Korean Intent Classification & Passage Search · 멋쟁이사자처럼 기업 프로젝트

**Problem**
사내 규정 질문에 바로 답해야 하는데, 학습 데이터가 적어 모델을 다시 학습하기 어렵고 개인정보가 담긴 질문도 막아야 했습니다.

**Architecture**

```text
질문
  ↓
개인정보 검사 (주민번호·전화·이메일·계좌)    ← my part
  ↓
예시 질문 임베딩과 비교해 의도 순위 매기기   ← my part
  ↓
판단: 바로 답 / 후보 제시 / 답 없음          ← my part
  ↓
PDF 근거 구절 검색 (쪽 번호 포함)            ← my part
```

**My Contribution** (5인 팀 중 NLP 단독 담당)

* 한국어 문장 모델 3종 + BM25·하이브리드를 같은 평가 세트로 비교해 `ko-sroberta-multitask` 선정
* 확신 기준값(0.6) · 답 없음 기준값(0.5) · 1·2위 점수 차이(0.10)로 3단계 판단 구조 설계
* 헷갈리는 의도 쌍(연차↔병가, 출장↔경비 등)을 분석해 예시 질문만 보강하는 오답 개선
* 질문 원문을 남기지 않는 개인정보 차단, 백엔드 API 기반 재색인, 오프라인 Docker 이미지

**Result**

| Metric | Result |
| --- | ---: |
| 1위 정답률 (재학습 없이 예시 보강) | 94% → **97%** |
| 바로 답 정답률 | 94% → **98%** |
| 모델 비교 (ko-sroberta vs e5) | **93.8%** vs 84.4% |
| 문서 구절 검색 Top-3 | **98%** (59/60) |
| 개인정보 차단 / 정상 질문 오탐 | **3/3** / **0/279** |
| 응답 속도 | 최대 **129ms**, 1,095건 중 1초 초과 0 |

**Focus:** `Sentence Embedding` `Intent Classification` `FastAPI` `Docker` `CI`

---

## 02. [Trace: DocRE 기반 GraphRAG](https://github.com/SoejeongWoo/Information_Extraction) · `2026.07`

### Document-level Relation Extraction → Knowledge Graph → GraphRAG · 4인 팀

**Problem**
문서 속 관계는 여러 문장에 흩어져 있어 문장 단위 추출로는 놓칩니다. 추출한 지식으로 멀티홉 질문에 근거와 함께 답해야 했습니다.

**Architecture**

```text
DocRED 문서
    ↓
ATLOP baseline → GREP 재구현 (ACL Findings 2025)   ← my part
    ↓
(head, relation, tail) 트리플
    ↓
Neo4j 지식 그래프  /  Pinecone 벡터 적재            ← my part (Pinecone)
    ↓
질문 의도·엔티티 추출 → 최대 2-hop BFS 탐색          ← my part
    ↓
근거 사실만으로 답변 (부족하면 "모름")              ← my part
```

**My Contribution**

* GREP 논문의 4개 모듈을 기존 파이프라인 수정 없이 추가 모듈로 재구현, **논문 수식 오류 2건**(Eq.9 attention 대상, Eq.16 KL 부호) 발견·수정
* Attention 기반 토큰 pruning이 근거 문장을 지우는지 검증하는 분석 스크립트 (Mann-Whitney U 검정, 10/25/50% 시뮬레이션)
* GraphRAG 워크벤치 'Trace' 첫 버전 단독 구현: 허브 노드(연결 40개 초과) 제외, hop당 사실 80개 제한으로 무관한 사실이 경로를 밀어내는 문제 방지
* 트리플 → OpenAI 임베딩(1536차원) → Pinecone 적재 스크립트, 팀 GPU 학습용 Colab 번들

**Result**

| Experiment | Metric | Result |
| --- | --- | ---: |
| GREP 재구현 vs ATLOP baseline | F1 / Ign F1 | **+1.8%p / +1.5%p** |

**Focus:** `DocRE` `Paper Reproduction` `Neo4j` `GraphRAG` `Pinecone`

---

## 03. [오늘의 식단](https://github.com/SoejeongWoo/healthmealproject) · `2025.10 – 12`

### Personalized Diet Coach with Gemini API · 개인 프로젝트

**Problem**
일반적인 LLM 응답으로는 사람마다 다른 식단 목표와 선호를 반영한 조언을 하기 어려웠습니다.

**My Contribution**

* UI · 상태관리(Provider) · DB · 외부 API 4개 레이어 앱 구조 단독 설계
* Firestore를 레시피 / 사용자 / AI 프로필 / AI 대화 컬렉션으로 나누고, 프로필·대화 기록을 프롬프트 컨텍스트로 주입
* 레시피 CRUD, 이미지 업로드(Storage), 메뉴명·재료 검색, 정렬·필터, 찜 목록
* 클라이언트 필터링 검색을 서버 쿼리로 바꿔 검색 응답 **1분 21초 → 30초**

**Focus:** `Flutter` `Firebase` `Gemini API` `Prompt Context`

---

## 💡 Highlights

**논문을 그대로 옮기지 않기**

* GREP 재구현 중 수식대로면 attention이 자기 자신만 보거나, 정답 문장에서 멀어지도록 학습되는 부분을 찾아 본문 설명에 맞게 고쳤습니다. 논문에 없는 설계 결정은 근거와 함께 문서로 남겼습니다.

**재학습 없이 오답 고치기**

* 데이터가 적어 재학습이 어려운 상황에서, 오답이 나는 의도 쌍의 점수를 분석해 예시 질문만 보강했습니다. 답이 없어야 할 질문에 엉뚱한 답을 주는 경우는 0으로 유지했습니다.

**모델보다 데이터 구조 먼저**

* AI 코치 답변이 개인에게 맞지 않을 때, 프롬프트를 고치기 전에 사용자 프로필과 대화 기록을 따로 저장하고 주입하는 구조로 바꿨습니다.

---

## 🛠 Tech Stacks

### AI / ML
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

### Backend / Data
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

### Lang / Frameworks
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

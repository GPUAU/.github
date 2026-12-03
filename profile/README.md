<div align="center">

<h1>GPUAU</h1>

<p><b>글로벌 GPU 시장가격 자동 수집·비교 대시보드와 가격 질의·원가 검토 에이전트</b></p>

<p>
<a href="https://github.com/GPUAU/FE">FE</a> &nbsp;|&nbsp;
<a href="https://github.com/GPUAU/BE">BE</a> &nbsp;|&nbsp;
<a href="https://github.com/GPUAU/AI">AI</a>
</p>

</div>

<br/>

---

## ✍ 프로젝트 개요

- **프로젝트명**: GPUAU (GPU 사업 원가 검토 및 프라이싱 에이전트 플랫폼)
- **프로젝트 형태**: 기업 연계 프로젝트 (SKT AI Factory 사업기획)
- **목표**: 글로벌 GPU 클라우드 가격을 자동으로 모아 같은 기준으로 비교하고, 근거가 붙은 답으로 판매가 검토를 돕는다
- **주요 사용자**: 사업기획 담당자, 프라이싱 담당자, 원가 검토 담당자

---

## 💡 서비스 개요

GPU 판매 가격을 정하려면 글로벌 사업자들이 같은 GPU를 얼마에 파는지 알아야 한다. 지금은 담당자가 사업자 가격 페이지를 하나씩 열어 손으로 조사한다. GPUAU는 이 조사를 자동으로 하고, 같은 기준으로 맞춘 가격을 대시보드와 질의 에이전트로 보여 준다. 여기에 우리 쪽 원가를 더해 제안가가 시장에서 어디쯤인지까지 확인하게 한다.

### 누가 쓰나

| 사용자 | 하는 일 | GPUAU에서 쓰는 곳 |
| --- | --- | --- |
| 사업기획 담당자 | GPU 세대·사업자·계약기간별 가격을 비교하고 추이를 본다. 궁금한 가격을 바로 묻는다 | 가격 대시보드, 계약 할인 비교, 가격 추이, Pricing Copilot |
| 프라이싱 담당자 | 시장 비교와 추이를 근거로 판매 가격 범위를 정한다 | 원가·제안가 계산, IRR, 장기계약 시뮬레이션 |
| 원가 검토 담당자 (확장) | 여러 부서가 낸 원가 문서를 모아 시간당 원가를 확정한다 | 청구서 업로드 → 원가 검토 에이전트 |

### 고충과 해결

| 사용자의 고충 | GPUAU의 해결 |
| --- | --- |
| **가격이 흩어져 있고 기준이 다르다.** 사업자마다 페이지 형식이 다르고, GPU 1장 기준인지 8장 묶음 인스턴스 기준인지, 분 단가인지 시간 단가인지, 통화도 다르다 | 7개 사업자(AWS·Azure·Oracle·Nebius·Verda·Scaleway·Hyperstack)를 공식 가격 API 위주로 **매일 자동 수집**한다. 모든 값을 **GPU 1장·시간 USD/KRW**로 환산하고(인스턴스 ÷ GPU 수, 분 단가 × 60, EUR은 수출입은행 교차환율), 값마다 **수집 시각과 출처 링크**를 남긴다 |
| **계약 조건마다 값이 다르다.** 온디맨드·스팟·1년·3년 약정 가격이 따로 논다 | 같은 상품의 온디맨드·스팟·약정 가격과 **할인율을 한 화면에 나란히** 보여 준다(`#discounts`) |
| **한 시점 값만 남아 추이를 못 본다** | 매일 수집을 쌓고, 과거는 Internet Archive 저장본·공식 스팟 이력 API·SkyPilot 카탈로그 이력으로 채웠다. **가격이 바뀐 시점과 폭**을 시간 순 차트로 보여 준다(`#trend`) |
| **조사 결과를 찾아 정리하는 데 시간이 든다** | Pricing Copilot에 "지금 H100 온디맨드 최저가 사업자는?"처럼 물으면 수집 데이터로 SQL을 만들어 답하고, **근거 값의 출처와 수집 시각**을 붙인다(`#agent`) |
| **수집이 조용히 깨질 수 있다.** 페이지 구조가 바뀌어도 아무도 모른다 | 급등락(`price_spike`), 수집 실패(`collection_failed`), 값 누락(`missing`), 구성 변경(`config_changed`), 환율 실패·지연(`fx_failed`·`fx_stale`)을 **알림으로 남긴다** |
| **공개 가격은 실제 거래가와 다를 수 있다** | 화면에 **공개 가격 기준**임을 밝히고, 가격 비공개(문의 필요·로그인 필요) 상태도 따로 기록한다 |
| **(확장) 시장 가격만으로는 판매가를 못 정한다** | 우리 원가로 시간당 원가·목표 판매가를 계산하고, IRR과 몬테카를로 12개월 가격 범위로 제안가를 검토한다. 과제 범위 밖인 P&L·IRR 연계를 먼저 시도한 부분이다 |
| **(확장) 원가 문서가 부서마다 다르고 틀리기 쉽다** | 원가 검토 에이전트가 문서를 읽어 기준표를 채우고, 1회성 비용의 월 비용화·분기/월 혼동·부서 간 수치 충돌을 찾아 담당자에게 묻는다 |

### AI가 사용자에게 준 가치

| 가치 | 무엇이 달라졌나 | 근거 |
| --- | --- | --- |
| **SQL 없이 묻고 바로 답을 받는다** | 담당자가 표를 뒤지는 대신 자연어로 묻는다. 사업자별 최저가·범위·중앙값을 정리해 준다 | 47문항 평가(2026-12-03): 통과 40/47, 질문 경로 판단 45/47, SQL 결과 28/31, 답변 기준 44/47 |
| **답을 믿고 쓸 수 있다** | 모든 숫자에 출처와 수집 시각이 붙어 원래 가격 페이지로 확인할 수 있다. 화면(BE)과 챗봇 숫자가 같다 | 출처 첨부 37/37. BE 대조 검사에서 query-agent 최저가 5/5 일치, 뷰와 BE 목록 7개 모델 모두 오퍼·가격 일치 |
| **반복 질문은 더 빠르고 싸다** | 정답으로 확인된 질문은 SQL 템플릿을 다시 써 응답이 빨라진다 | 템플릿 적중 문항 평균 토큰 −42%, SQL 경로 평균 지연 16.3초 → 13.8초 |
| **원가 문서 검토를 덜어 준다** | 청구서 한 장만 올려도 원가 기준표가 채워지고, 틀린 값은 확인 카드로 보인다 | 평가셋 21개: 정상 문서 칸 정확도 100%, 오류 탐지 12/13, 헛경보 0 |
| **내부 데이터가 밖으로 새지 않는다** | 외부 LLM에는 거래처명·금액을 가린 사본만 보낸다. 가격 질의 에이전트는 내부 원가 질문을 막는다 | 마스킹 누출 0 |

AI가 틀리는 경우도 있다. 조용한 오류 1건(분기 청구서를 연간으로 오판), SQL 질문 응답 약 19~21초, "원가 얘기 말고 시장가로…" 같은 질문의 민감어 오탐이 남아 있다. 자세한 내용은 [평가](#-평가셋과-자동-채점)와 [알려진 문제](#-알려진-문제와-한계)를 참고한다.

### 정답 가격표 검증

| 항목 | 결과 |
| --- | --- |
| 수집값이 정답 표와 맞은 비율 | (측정값 입력 예정) |
| 시간당 단가 환산이 맞은 비율 | (측정값 입력 예정) |
| Agent 답이 데이터와 맞은 비율 | BE 대조 5/5 일치, 47문항 SQL 결과 28/31 |

---

## 📌 주요 기능

| 기능 | 설명 | 담당 저장소 |
|---|---|---|
| **GPU 공개 가격 수집** | 7개 사업자(AWS·Azure·Oracle·Nebius·Verda·Scaleway·Hyperstack) 가격과 환율을 매일 수집해 USD/KRW·GPU 1장·1시간 기준으로 환산하고 출처 원문을 남긴다 | AI (`collector`, `airflow`) |
| **가격 비교 대시보드** | 같은 리전·구성·계약 조건끼리 대표가 비교, 사업자 비교, 약정 할인율, 가격 이력·변화 추적 | FE · BE |
| **Pricing Copilot (가격 질의 에이전트)** | "미국 H100 온디맨드 최저가"처럼 물으면 질문을 SQL로 바꿔 조회하고, 출처·수집 시각과 함께 답한다. 후속 질문으로 조건을 이어 간다 | AI (`query-agent`) · FE |
| **원가 검토 에이전트** | 8개 부서 문서·청구서를 읽어 원가 기준표를 채우고, 충돌·왜곡을 확인 카드로 묻는다. 외부 LLM에는 가린 사본만 보낸다 | AI (`cost-agent`) · FE |
| **원가·판매가 계산** | 확정된 값으로 시간당 원가와 목표 판매가(KRW/USD)를 단일 공식으로 계산한다 | BE |
| **사업성·시뮬레이션** | 현금흐름·IRR·목표 판매가, 가동률별 민감도·히트맵, 몬테카를로 12개월 가격 범위 | BE · FE |
| **결재용 보고서** | 계산 과정·출처·리스크가 실린 보고서(HTML·PDF·엑셀). 내보내기 전에 숫자가 계산 결과와 맞는지 코드가 다시 확인한다 | AI (`cost-agent`) |

---

## 🧑‍💻 팀원 소개

<table>
<tr>
<td align="center" width="20%">
<a href="https://github.com/asdasd571"><img src="https://github.com/asdasd571.png" width="120" alt="김낙근"/></a><br/>
<b>김낙근</b><br/>
<a href="https://github.com/asdasd571">@asdasd571</a><br/>
<b>인프라</b><br/>
<sub>개발·배포 환경 구축 및<br/>서비스 운영 환경 관리</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/a40427216-tech"><img src="https://github.com/a40427216-tech.png" width="120" alt="김진형"/></a><br/>
<b>김진형</b><br/>
<a href="https://github.com/a40427216-tech">@a40427216-tech</a><br/>
<b>프론트엔드</b><br/>
<sub>가격 비교 대시보드 및<br/>Agent 질의 화면 구현</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/zinzin1011"><img src="https://github.com/zinzin1011.png" width="120" alt="박세진"/></a><br/>
<b>박세진</b><br/>
<a href="https://github.com/zinzin1011">@zinzin1011</a><br/>
<b>PM</b><br/>
<sub>요구사항 정리,<br/>일정·진행 상황 관리</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/jcpark360"><img src="https://github.com/jcpark360.png" width="120" alt="박종찬"/></a><br/>
<b>박종찬</b><br/>
<a href="https://github.com/jcpark360">@jcpark360</a><br/>
<b>백엔드 · AI</b><br/>
<sub>가격 조회 API 및<br/>질의 Agent 구현</sub>
</td>
<td align="center" width="20%">
<a href="https://github.com/JDalGi"><img src="https://github.com/JDalGi.png" width="120" alt="정문기"/></a><br/>
<b>정문기</b><br/>
<a href="https://github.com/JDalGi">@JDalGi</a><br/>
<b>데이터 · AI</b><br/>
<sub>GPU 가격 수집·정제·환산 및<br/>데이터 정확도 검증</sub>
</td>
</tr>
</table>

> 사진이나 아이디를 누르면 팀원의 GitHub로 이동합니다.

---

## ⚙ 기술 스택

<table>
<thead><tr><th>분류</th><th>기술 스택</th></tr></thead>
<tbody>
<tr><td>프론트엔드</td><td>
<img src="https://img.shields.io/badge/Vue_3-4FC08D?style=flat&logo=vuedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white"/>
</td></tr>
<tr><td>백엔드</td><td>
<img src="https://img.shields.io/badge/Java_17-007396?style=flat&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring_Boot_3.3-6DB33F?style=flat&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Gradle-02303A?style=flat&logo=gradle&logoColor=white"/>
</td></tr>
<tr><td>AI</td><td>
<img src="https://img.shields.io/badge/Python_3.11+-3776AB?style=flat&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/MCP-000000?style=flat"/>
</td></tr>
<tr><td>데이터</td><td>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/pgvector-4169E1?style=flat"/>
<img src="https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white"/>
</td></tr>
<tr><td>인프라</td><td>
<img src="https://img.shields.io/badge/AWS_EKS-FF9900?style=flat&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon_RDS-527FFF?style=flat&logo=amazonrds&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white"/>
</td></tr>
</tbody>
</table>

---

## 🏗 시스템 아키텍처

```mermaid
flowchart LR
  user([사용자]) --> FE

  subgraph FE_[GPUAU/FE]
    FE[nginx<br/>Vue 앱 · 기존 화면]
  end

  subgraph BE_[GPUAU/BE]
    BE[Spring Boot<br/>시장 데이터 · 원가 공식 · 시뮬레이션]
  end

  subgraph AI_[GPUAU/AI]
    CA[cost-agent<br/>원가 검토 에이전트]
    QA[query-agent<br/>가격 질의 에이전트]
    AF[airflow] --> COL[collector]
  end

  FE -->|/api/v1| BE
  FE -->|/agent| CA
  FE -->|/query · SSE| QA
  CA -->|원가 계산 API| BE
  CA -.->|가린 사본만| LLM[[OpenAI 호환 LLM]]
  QA -.-> LLM
  COL -->|공개 가격 · 환율| DB[(PostgreSQL<br/>RDS)]
  BE --> DB
  QA -->|읽기 전용 뷰| DB
  SRC[사업자 가격 페이지·API] --> COL
  EXIM[한국수출입은행 API] --> COL
```

- 모든 서비스는 컨테이너 이미지로 만들어 AWS EKS(`u1-3` 네임스페이스)에 배포한다. `main`에 머지하면 GitHub Actions가 ECR에 이미지를 올리고 매니페스트를 적용한다.
- cost-agent는 DB를 직접 보지 않고 BE API만 부른다. query-agent는 LLM이 만든 SQL을 검증한 뒤 조회용 뷰에만 실행한다.

---

## 🧭 설계 원칙과 산출물

**GPUAU**는 데이터센터 GPU 서비스의 원가 산정과 시간당 목표 판매가 검토를 지원하는 사내 B2B 플랫폼이다. 구매·인프라운영·시설운영·재무회계·관리회계·영업·자금·사업기획 8개 부서가 제출한 PDF·엑셀 문서를 읽어 원가 기준표를 채우고, 부서 간 수치 충돌과 원가 왜곡(1회성 비용의 월 비용화, 분기·월 혼동, 부가세 포함 등)을 찾아 담당자에게 묻는다. 확정된 값은 BE의 단일 원가 공식으로 계산해 시간당 원가와 목표 판매가를 내고, 결재용 검토 보고서를 만든다.

이 판단에 필요한 **시장 기준**도 함께 제공한다. AWS·Azure·Oracle·Nebius 등 7개 사업자의 GPU 공개 가격을 매일 수집해 출처와 함께 쌓고, 조건이 같은 가격끼리 비교하는 대시보드와 자연어로 가격을 묻는 질의 에이전트(Pricing Copilot)를 만들었다. 원가·후보 판매가·IRR·몬테카를로 시뮬레이션으로 제안가가 시장에서 어디쯤인지 확인할 수 있다.

핵심 설계 원칙은 **"AI가 틀리지 않는다"가 아니라 "틀릴 때는 반드시 사람에게 보인다"** 이다. 주 지표는 **조용한 오류(silent error) 0건**이다. 원가가 1% 넘게 틀렸는데 경고나 확인 요청 없이 통과하면 조용한 오류로 센다. 이를 위해 규칙 기반 교차 확인, 해석 확인 카드, 외부 LLM 전송 전 민감정보 마스킹, 보고서 출력 전 자동 검증을 묶었다.

- **저장소**: [`GPUAU/AI`](https://github.com/GPUAU/AI) (원가 검토 에이전트·질의 에이전트·가격 수집) · [`GPUAU/BE`](https://github.com/GPUAU/BE) (원가 공식·시장 데이터·환율 API) · [`GPUAU/FE`](https://github.com/GPUAU/FE) (가격 비교·원가 검토 화면)
- **입력 문서**: 8개 부서 문서 묶음 (장비 견적, GPU 구성·공급 용량, 월 시설비, 감가상각, 사내비, 가동률, 환율, 목표 마진). 청구서 한 장만 올려도 된다
- **산출물**: 원가 기준표(칸마다 출처 문서·쪽·행), 오류·충돌 확인 카드, 시간당 원가·목표 판매가(KRW/USD), 결재용 검토 보고서(HTML·PDF·엑셀)
- **현재 평가 결과**: 평가셋 21개 기준 정상 문서 칸 정확도 100%, 오류 탐지 12/13, 헛경보 0, 마스킹 누출 0. 조용한 오류 1건(분기 청구서를 연간으로 오판)을 찾아 수정 대상으로 등록 — 자세한 내용은 [평가](#-평가셋과-자동-채점) 참고

---

## 🎯 원가 검토가 필요한 이유

GPU 클라우드·데이터센터 사업의 원가 검토에서는 견적서, 시설비 청구서, 감가상각 가정, 가동률 계획, 환율 기준을 담당자가 손으로 모으고 맞춰 봐야 한다. 이 자료는 여러 부서가 서로 다른 양식으로 낸다. 이 과정에서 같은 위험이 되풀이된다.

1. **총액은 맞는데 원가가 틀리는 오류**: 1회성 설치비를 매월 비용으로 넣거나 분기 청구서를 월 청구서로 읽으면, 청구서 총액은 맞아도 연간 원가가 0.55~3배까지 어긋난다
2. **부서 간 수치 불일치**: 구매팀 견적의 장비 수량·취득비가 인프라·재무팀 문서와 다르거나, 표와 본문 설명이 다르다
3. **보안 제약**: 거래처명·계약 금액 같은 내부 원가 데이터를 외부 LLM에 그대로 보낼 수 없다

이 프로젝트는 문서에서 원가 값을 뽑아 기준표를 채우고 애매하거나 충돌하는 값은 담당자의 확인을 거치게 하며 외부 LLM에는 가린 사본만 보낸다. 이렇게 해서 안전하고 다시 확인할 수 있는 원가 검토 흐름을 만든다.

---

## 🧩 구성

| 구분 | 저장소 | 역할 | 기술 |
|---|---|---|---|
| **AI** | [`GPUAU/AI`](https://github.com/GPUAU/AI) | `cost-agent`: 문서 읽기(pdfplumber, 서버 안 OCR), 청구서 줄 분류·기준표 추출, 충돌·교차 확인, 마스킹, 세션(LangGraph), 승인 검토·보고서·자동 검증 · `query-agent`: 자연어 질문 → 템플릿 RAG + SQL 검증 → 시장 데이터 조회 · `collector`·`airflow`: 사업자 공개 가격·환율 수집 | Python 3.11(cost-agent)·3.12(그 외), FastAPI, LangGraph, MCP, pdfplumber, RapidOCR(PP-OCRv5, onnxruntime CPU), OpenAI 호환 API, LangSmith(선택, 가린 데이터만), pgvector, pglast, Apache Airflow 3 |
| **BE** | [`GPUAU/BE`](https://github.com/GPUAU/BE) | 원가·판매가 단일 계산 공식(`/api/v1/cost-simulations`), 시장 공개가격·카탈로그·이력, 환율(한국수출입은행), IRR·몬테카를로 시뮬레이션 API | Java 17, Spring Boot 3.3, PostgreSQL, Gradle |
| **FE** | [`GPUAU/FE`](https://github.com/GPUAU/FE) | 가격 대시보드·비교, Pricing Copilot, 문서 업로드·확인 카드·기준표 검토, 보고서 미리보기, 시뮬레이션 | Vue 3 + Vite(기존 HTML·JavaScript 화면에서 이전 중), Chart.js, nginx |
| **배포** | 각 저장소 | GitHub Actions → ECR 이미지 → Kubernetes(EKS), Prometheus 지표 | Docker, Kubernetes |

### 검토 대상 부서 문서 (1묶음 기준)

| 번호 | 제출 부서 | 문서 | 뽑는 값 |
|---|---|---|---|
| 01 | 구매팀 | 장비 도입 견적 명세 | 취득비(공급가액), 통화 |
| 02 | 인프라운영팀 | GPU 구성 및 공급 용량 명세 | GPU 모델, GPU 수, 연간 공급 가능 시간(교차 확인) |
| 03 | 시설운영팀 | 월 시설비 명세 및 모의 수납 영수증 | 전력·냉각, 상면 임차, 전용 회선 (청구서 파이프라인으로 분류·총액 대조) |
| 04 | 재무회계팀 | 장비 취득비 및 감가상각 명세 | 취득비, 내용연수, 연간 감가상각비(교차 확인) |
| 05 | 관리회계팀 | 사내 인건비 및 판관비 배부 명세 | 연간 사내 인건비·판관비 |
| 06 | 영업팀 | 유료 사용시간 및 가동률 계획 | 유료 판매 시간 → 유료 가동률 |
| 07 | 자금팀 | 가격 검토용 환율 기준 | 계획 환율(KRW/USD) |
| 08 | 사업기획팀 | 목표 마진 및 판매가 검토안 | 마진 방식, 목표 마진, 검산 시간당 원가(대조용) |

3년·5년 약정 할인율은 문서에서 뽑지 않고 진행 중 확인 카드에서 담당자가 정한다.

---

## 📂 파일 구조

각 저장소의 README에 폴더·파일별 상세 구조가 있다.

```text
GPUAU/
├── AI/
│   ├── cost-agent/                     # 원가 검토 에이전트
│   │   ├── app/
│   │   │   ├── main.py                 # FastAPI (세션·백그라운드 작업 /v1/agent/jobs)
│   │   │   ├── parsing.py · pdfread.py · ocr.py   # 엑셀·CSV·PDF 읽기, 스캔본 OCR
│   │   │   ├── docs.py                 # 문서 종류 판별, 기준표 칸 추출(규칙 → 못 찾은 칸만 LLM)
│   │   │   ├── mapping/                # 청구서 줄 분류: rules.py(규칙) · llm.py(가린 사본) · fields_llm.py · templates.py
│   │   │   ├── interpret.py            # 단위(천원)·기간(분기·일할)·1회성 해석 제안
│   │   │   ├── validation.py           # 총액 대조, 연간화
│   │   │   ├── sheetmerge.py           # 기준표 합치기, 부서 간 충돌, 교차 확인
│   │   │   ├── privacy.py              # 숫자·회사명·견적번호·사업장 마스킹
│   │   │   └── agent/                  # graph.py(LangGraph) · orchestrator.py · approval.py · verify.py · polish.py · report_html.py
│   │   ├── scripts/                    # 샘플 생성, 부서 묶음·청구서 채점
│   │   ├── samples-*/                  # 샘플 문서와 정답지
│   │   ├── tests/
│   │   └── k8s/ · Dockerfile · pyproject.toml
│   ├── query-agent/                    # 가격 질의 에이전트 (text-to-SQL, MCP, 평가)
│   ├── collector/                      # 공개 가격·환율 수집, ERD 스키마(DDL·seed) 소유
│   ├── airflow/                        # 수집 일정·재시도·Slack 알림
│   ├── docs/                           # ERD, 수집 원천, query-agent 설계·평가
│   └── docker-compose.yml              # 로컬 PostgreSQL 18 + pgvector
├── BE/
│   ├── src/main/java/com/gpumarket/
│   │   ├── domain/                     # catalog · market · exchange · simulation · collection · agent
│   │   └── global/                     # 공통 응답·예외·보안
│   ├── scripts/ · k8s/ · Dockerfile · build.gradle
└── FE/
    ├── web/                            # Vue 3 + Vite 앱 (/app/)
    ├── docker_erd_20261117/app/web/static/   # 기존 화면 (HTML·JS·CSS, Vue로 이전 중)
    ├── tests/                          # node --test
    ├── deploy/nginx/ · k8s/ · Dockerfile
    └── serve.py                        # 로컬 실행
```

---

## ▶ 실행

### 1. 준비

- Python 3.12 (cost-agent는 3.11 이상), [uv](https://docs.astral.sh/uv/)(권장)
- Java 17
- Node.js 20.19 이상
- Docker (로컬 PostgreSQL)

### 2. 저장소 받기

```bash
mkdir GPUAU && cd GPUAU
git clone https://github.com/GPUAU/AI.git
git clone https://github.com/GPUAU/BE.git
git clone https://github.com/GPUAU/FE.git
```

### 3. 로컬 포트 한눈에 보기

| 서비스 | 주소 | 비고 |
|---|---|---|
| PostgreSQL | `127.0.0.1:5435` | `AI/docker-compose.yml`, DB `gpu_erd` |
| BE (Spring) | `http://127.0.0.1:8080` | `SERVER_PORT`로 변경, Swagger `/swagger-ui/index.html` |
| cost-agent | `http://127.0.0.1:8000` | API 문서 `/docs` |
| query-agent | `http://127.0.0.1:8001` | cost-agent와 겹치지 않게 `--port 8001` |
| FE Vue 개발 서버 | `http://127.0.0.1:5173/app/` | `/api/v1` → BE 프록시 |
| FE 기존 화면 | `http://127.0.0.1:18091/` | `serve.py` |

### 4. DB

```bash
cd AI
docker compose up -d
```

빈 DB에는 collector로 스키마를 만들거나(`python -m gpu_collector.erd init`) 팀 공용 덤프를 복원한다. 자세한 방법은 [collector README](https://github.com/GPUAU/AI/tree/main/collector)를 따른다.

### 5. BE

```bash
cd BE
export DATABASE_URL=jdbc:postgresql://127.0.0.1:5435/gpu_erd
export DATABASE_USER=postgres
export DATABASE_PASSWORD=postgres
./gradlew bootRun
```

### 6. 원가 검토 에이전트 (AI/cost-agent)

```bash
cd AI/cost-agent
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,ocr]"
cp .env.example .env
```

`.env` (값은 커밋하지 않는다):

```env
OPENAI_API_KEY=...                # 없으면 규칙 분류·기본 순서로 동작
OPENAI_MODEL=gpt-6.2-astra        # 기본값
OPENAI_BASE_URL=                  # 사내 sLLM(OpenAI 호환)을 쓸 때만
SPRING_URL=http://127.0.0.1:8080  # BE 주소
LLM_MASK=true                     # 외부 LLM에는 가린 사본만 (기본)
SENSITIVE_TERMS=                  # 추가로 가릴 고객·사업자명 (쉼표 구분)
LANGSMITH_TRACING=false           # 켜도 가린 데이터만 추적
```

```bash
uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8000
```

### 7. 가격 질의 에이전트 (AI/query-agent)

```bash
cd AI/query-agent
cp .env.example .env              # OPENAI_API_KEY, OPENAI_MODEL, EMBEDDING_MODEL, QUERY_DATABASE_URL
uv sync --extra dev
uv run python -m app.template_admin init
uv run uvicorn app.main:create_app --factory --port 8001
```

### 8. FE

```bash
# Vue 앱
cd FE/web && npm ci
GPU_SPRING_BASE_URL=http://127.0.0.1:8080 npm run dev

# 기존 화면 (다른 터미널)
cd FE
GPU_SPRING_BASE_URL=http://127.0.0.1:8080 GPU_COST_AGENT_BASE_URL=http://127.0.0.1:8000 GPU_LEGACY_BASE_URL='' python3 serve.py
```

### 9. 평가와 테스트 (AI/cost-agent)

```bash
python -m pytest                          # 단위 테스트
python scripts/verify_bundles.py          # 부서 묶음 A·B 채점
python scripts/score_detailed_samples.py  # 청구서 줄 분류·연간 원가
```

평가셋 21개 채점(`scripts/scorecard.py`)은 아직 `main`에 병합 전이다. 병합 후에는 `--self-test`(규칙만 + 채점기 검증)와 `--llm`(가린 사본만 전송) 모드로 돌리고, 결과가 `eval-records/`에 쌓인다.

---

## 🔄 처리 흐름

1. **문서 읽기**: 엑셀·CSV는 바로, PDF는 pdfplumber로 읽고 글자가 없거나 깨진 쪽만 서버 안 OCR(RapidOCR)로 읽는다. 스캔본이 많으면 백그라운드 작업으로 돌리고 진행률을 보여 준다.
2. **문서 종류 판별 → 값 뽑기**: 견적서·청구서·부서 명세·검산안을 가르고, 규칙으로 기준표 칸을 먼저 찾는다. 못 찾은 칸만 가린 사본으로 LLM에 "몇 번째 줄 몇 번째 칸인지"를 묻는다. 값은 LLM이 말하지 않고 코드가 원본 칸에서 읽는다.
3. **청구서 분류와 총액 대조**: 청구서 줄을 원가·소계·부가세·할인·무시로 나누고, 원가 합계가 청구 총액과 맞는지 원본 숫자로 확인한다. 안 맞으면 최대 2번 다시 분류하고, 그래도 안 맞으면 담당자에게 묻는다.
4. **충돌·교차 확인과 확인 카드**: 같은 칸의 값이 문서마다 다르면 출처를 붙여 묻는다. 어느 한쪽을 고르지 않는다. 감가상각·시설비·가동률·공급 시간·GPU 수를 서로 맞춰 본다. 단위·기간·1회성 해석은 확인 카드로 보여 줄 뿐 자동으로 확정하지 않는다.
5. **원가 계산**: 확정된 값을 BE 단일 공식으로 계산해 연간 원가, 시간당 원가, 목표 판매가(KRW/USD)를 낸다.
6. **시장 비교·승인 검토**: 수집한 시장 공개가격과 제안가를 비교하고, 손익분기 가동률·민감도·업계 구성비로 판정한다.
7. **보고서**: 결재용 보고서를 만들고, 내보내기 전에 숫자·리스크·판정이 계산 결과와 맞는지 코드가 다시 확인한다. 문장 윤문은 숫자·이름을 가린 채 LLM에 한 번 보내고, 검사를 통과하지 못하면 템플릿 문장을 그대로 쓴다.

---

## 📊 평가셋과 자동 채점

> 평가셋 생성·채점 스크립트(`samples-eval/`, `scripts/make_eval_sets.py`, `scripts/scorecard.py`)는 아직 `main`에 병합 전이다.

### 평가셋 21개 (`samples-eval/`, `scripts/make_eval_sets.py`)

한 시나리오에서 모든 숫자를 계산해 8개 부서 문서(PDF)를 만들고, 묶음마다 `case.json`에 정답(기준표 12칸, 시간당 원가)과 기대 반응을 적었다. 오류 묶음에는 실수를 하나만 넣는다.

| 구분 | 수 | 내용 | 보는 것 |
|---|---|---|---|
| 정상 | 5 | H200·H100·B200·B300, 8~64장, 매출 기준·원가 가산, 4~6년 상각 | 원가 정확, 헛경보 0 |
| 오류 | 13 | 부가세 포함 취득비, 합계 덧셈 오류, GPU 수 불일치, 표·문장 불일치, 문서 누락(2), 검산 누락, 천원 단위, 분기 청구, 1회성 비용, 감가상각 계산, 공급 시간, 분기 청구+교차 근거 없음 | 탐지율, 조용한 오류 |
| 처음 보는 양식 | 3 | 한국어 동의어 항목명, 영문 항목명, 줄 순서·제목 변경 | 규칙 사전 밖 표현에서의 정확도 |

### 결과 (2026-12-01, 문서 단계)

| 지표 | 규칙만 | LLM | 합격선 |
|---|---|---|---|
| 칸 정확도 (정상) | 100% | 100% | 95% ✅ |
| 칸 정확도 (처음 보는 양식) | 69.4% | 72.2% | 참고 |
| 오류 탐지 | 12/13 | 12/13 | 90% ✅ |
| 헛경보 (정상·오류) | 0 | 0 | 0 ✅ |
| **조용한 오류** | **1** | **1** | **0 ❌** |
| 마스킹 누출 | 0 | 0 (실제 전송 86건 검사) | 0 ✅ |
| 채점기 검증 (일부러 틀린 결과 6종) | 6/6 | | 전부 |

합격선은 채점 전에 `scripts/scorecard.py`의 `THRESHOLDS`에 고정했다. 채점기 자체도 정상 결과를 일부러 망가뜨렸을 때 점수가 반드시 떨어지는지 확인한다.

---

## ⚠ 알려진 문제와 한계

1. **분기 청구서를 연간으로 오판 (조용한 오류)**: 분기 청구서 본문에 "연간"이라는 말이 있으면 청구서 전체를 연간 청구로 읽어, 시설비가 ¼로 들어가고 시간당 원가가 약 18% 낮게 나온다. 해석 카드는 "×4로 연간화했다"고 표시하지만 실제로는 적용되지 않는다. → 청구 개월 수를 우선하고 연간화 전후 비율을 검사하도록 수정 예정
2. **처음 보는 양식에서 LLM 효과가 작음**: "5년"처럼 단위가 붙은 값 줄과 가동률 계산에 쓰는 유료 시간 입력이 LLM 칸 찾기에 전달되지 않는다. → 전달 범위를 넓힌 뒤 규칙 대비 재채점
3. **1회성 비용을 취득비 '충돌'로 표시**: 더해야 할 값을 비교 대상으로 묻는다
4. **자동 검증 7가지는 대부분 자기 일관성 검사**: 같은 함수로 다시 계산하는 항목이 많아 입력 오류는 잡지 못한다. → 정답 보고서 비교, 렌더링된 숫자 대조로 교체 예정
5. **판단자 LLM 미작동**: 다음 단계를 고르는 판단자가 배포 모델에서 도구 호출을 거부(400)해, 운영에서는 정해진 순서로 동작한다
6. **평가 데이터 한계**: 평가셋도 개발자가 만든 가상 시나리오다. 개발에 참여하지 않은 팀원이 만든 미공개 묶음과 실제 부서 문서로 추가 검증이 필요하다

---

## 💼 활용 관점 (프라이싱·사업기획)

에이전트는 검토 누락을 막고 검산을 자동화하는 역할을 맡는다. 원가 결재를 완전히 자동화하지는 않는다.

- **부서 간 정합성**: 흩어진 부서 수치를 출처가 붙은 하나의 기준표로 모은다
- **원가 왜곡 조기 차단**: 1회성 비용 반복 산입, 기간 오인, 부가세 혼입처럼 손익에 바로 영향을 주는 오류를 결재 전에 담당자에게 보여 준다
- **결재 근거**: 계산 과정·출처·리스크가 실린 보고서로 결재권자가 따라가 확인할 수 있다
- **약정 검토**: 시간당 원가 대비 3년·5년 약정 할인 시 손익분기를 바로 확인한다

---

## 🤝 협업 방식

- **브랜치**: `develop`에서 기능 브랜치(`feature/<기능>#<이슈번호>`, `feat/`·`fix/`·`docs/`·`chore/`)를 만들고 PR로 병합한다. `develop` → `main` 병합 시 배포된다.
- **이슈**: `<이모지> [유형] 제목` (FEAT, FIX, BUG, REFACTOR, SETTING, DEPLOY, DOCS)
- **PR**: 본문에 변경 내용과 검증 결과를 적는다. PR마다 CI(테스트·빌드)가 돈다.
- **비밀값**: 저장소에는 `.env.example`(이름만) 커밋, 실제 값은 로컬 `.env`와 Kubernetes Secret으로만 다룬다.
- **코드 스타일**: BE는 Google Java Style(`./gradlew googleJavaFormat`).

---

## 📚 문서 모음

| 문서 | 위치 |
|---|---|
| ERD 기준 문서 | [`AI/docs/erd.md`](https://github.com/GPUAU/AI/blob/main/docs/erd.md) |
| 수집 원천·이용 조건 | [`AI/docs/collection-sources.md`](https://github.com/GPUAU/AI/blob/main/docs/collection-sources.md) |
| query-agent 설계·평가 | [`AI/docs/query-agent-architecture.md`](https://github.com/GPUAU/AI/blob/main/docs/query-agent-architecture.md), [`query-agent-evaluation.md`](https://github.com/GPUAU/AI/blob/main/docs/query-agent-evaluation.md) |
| cost-agent 설계·실행 | [`AI/cost-agent/README.md`](https://github.com/GPUAU/AI/blob/main/cost-agent/README.md) |
| BE API 상세 | [`BE/README.md`](https://github.com/GPUAU/BE#api-상세) |
| 화면 명세·Vue 이전 계획 | [`FE/ui-spec/`](https://github.com/GPUAU/FE/tree/main/ui-spec), [`FE/docs/VUE_MIGRATION.md`](https://github.com/GPUAU/FE/blob/main/docs/VUE_MIGRATION.md) |

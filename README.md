<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,100:3d59a1&height=180&section=header&text=%EC%8B%AC%ED%98%81%20%C2%B7%20Sim%20Hyeok&fontSize=42&fontColor=ffffff&fontAlignY=36&desc=PM%20%2F%20AI%20Service%20Engineer&descSize=18&descAlignY=56" alt="심혁 · Sim Hyeok — PM / AI Service Engineer" width="100%"/>

**고객 앞에 서 본 사람이 AI 서비스를 만듭니다.**

<a href="https://portfolio-deepsea.vercel.app"><img src="https://img.shields.io/badge/Portfolio-코스%20요리로%20보는%20포트폴리오-D97757?style=for-the-badge&logo=vercel&logoColor=white" alt="포트폴리오 사이트"/></a>
<a href="mailto:simhyeck08@gmail.com"><img src="https://img.shields.io/badge/Email-simhyeck08%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="이메일"/></a>
<a href="https://v-match-one.vercel.app/login"><img src="https://img.shields.io/badge/Live%20Demo-V--Match-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="V-Match 라이브 데모"/></a>

<sub>직무별로 보기 → <a href="https://portfolio-deepsea.vercel.app/?for=pm">PM</a> · <a href="https://portfolio-deepsea.vercel.app/?for=eng">AI Engineer</a> · <a href="https://portfolio-deepsea.vercel.app/?for=plan">AI 서비스 기획</a></sub>

</div>

---

## 👋 About

- 부산대 **경영학**을 전공하고, 5성급 호텔 다이닝룸과 대면 세일즈에서 **고객을 직접 상대**했습니다.
- SSAFY를 거쳐 **SK AX SKALA 4기**에서 AI Agent · RAG · 클라우드를 배웠고, 파이널 프로젝트에서는 **PM + 프론트엔드**를 맡았습니다.
- 원칙은 하나입니다. **측정하고, 한 번에 하나씩 바꾸고, 숫자로 증명한다.**
  틀리면 안 되는 숫자는 코드가 계산하고, LLM은 근거가 있는 말만 하게 만듭니다.

---

## 🍽️ 대표 프로젝트

### 🏆 ZIPY — SK AX 영업 담당을 위한 AI 사내 도구 · *SKALA 4기 파이널 프로젝트*
**경쟁사 HR AI 소식을 모아 주간 보고서·비교표로 보여 주고, 고객 미팅 전 근거가 달린 Sales Pack을 만들어 검토·승인하는 서비스** · 5인 팀, **PM + FE**

- 일정·범위·우선순위를 정리하며 팀을 굴리고, 프론트엔드를 직접 구현했습니다.
- **커밋 229 · 머지된 PR 147 · 프론트엔드 커밋 비중 28.5%**
- 사내 GPU(vLLM)와 외부 API 경로를 기능별로 나누고, 키 없이도 도는 가짜 모드를 둬 시연이 깨지지 않게 했습니다.

`React` `FastAPI` `LangGraph` `vLLM` `Docker` `Kubernetes` `ArgoCD` `Jenkins` · <sub>팀 저장소는 비공개 — 자세한 내용은 [포트폴리오](https://portfolio-deepsea.vercel.app) 참고</sub>

### [⚖️ 건설 하도급 계약 검토 에이전트](https://github.com/XXXXXim/construction-contract-review-agent)
**하도급 계약서를 표준하도급계약서·하도급법과 조항별로 대조해, 수급사업자에게 불리한 조항을 원문 근거와 함께 찾는 LangGraph 파이프라인**

- 계약서를 통째로 LLM에 넣는 baseline 대비, 조항 분할 + BM25 검색 + 숫자 규칙 + 근거 검증으로 **조문 인용 오류 40건 → 0건**.
- 최종 구성 **Recall 1.00 · 근거 조항 정확도 1.00** (2회 반복 측정).
- GitHub Actions로 테스트 자동화.

`LangGraph` `Claude API` `BM25` `pytest` `Docker` `GitHub Actions`

### [🚨 HeartSignal — 정유·석유화학 현장 비상 대응 에이전트](https://github.com/XXXXXim/HeartSignal)
**경보가 발령되면 안전지침 문서를 근거로 전광판 문구·119 신고문·대응 지침을 만드는 RAG 서비스** · 5인 팀, RAG·에이전트·평가 담당

- 근거 문서가 없으면 답하지 않고 사람에게 넘기도록(`handoff`) 막아 **무근거 답변 0%**.
- 평가셋 23문항으로 한 번에 하나씩 바꾸며 측정: 핵심 질문 정확성 **20% → 100%**, 변형 질문 57% → 80%.
- 이미지 **788 → 201MB**로 줄여 Kubernetes에 배포.

`FastAPI` `LangChain` `FAISS` `BM25` `OpenAI` `Docker` `Kubernetes`

### [🤖 Robotics Startup Investment Agent](https://github.com/XXXXXim/robotics-startup-investment-agent)
**DART 감사보고서로 비상장 로보틱스 스타트업 투자 검토 보고서를 쓰는 LangGraph Supervisor 멀티 에이전트**

- Supervisor가 "근거가 충분한가"를 판단해 부족한 관점만 다시 조사시킵니다.
- 재무 계산·스코어카드는 **코드가**, 1~5점 판정과 서술만 LLM이. 반복 상한을 코드로 강제해 종료 보장.

`LangGraph` `OpenAI` `ChromaDB` `OpenDART` `LangSmith` `pytest`

### [🔎 AI·반도체 정책 리포트 RAG](https://github.com/XXXXXim/vectordb-rag)
**Dense → Hybrid(BM25 + RRF) → Rerank로 검색 방식을 바꿔 가며 품질을 수치로 비교한 RAG**

- Reranker로 **Context Precision 0.72 → 0.91**, 근거 청크 적중률 68% → 86% (RAGAS).
- 공백 토큰화 BM25를 한글 bigram으로 바꿔 **P@5 0.65 → 0.80**.

`BGE-M3` `FAISS` `Qdrant` `BM25` `BGE-Reranker` `RAGAS`

### [🤝 V-Match](https://github.com/XXXXXim/v-match) · ▶ [라이브 데모](https://v-match-one.vercel.app/login)
**VC와 스타트업을 양방향으로 연결하는 AI 투자 매칭 플랫폼** · 2인 팀

- FIT 점수는 규칙 기반으로 계산, LLM은 실사 리포트 서술만.
- 매칭 + NDA 동의 전에는 IR 원본이 열리지 않도록 권한 분리, 보안 결함은 **테스트로 먼저 재현한 뒤** 수정.

`Django REST Framework` `Vue 3` `Pinia` `OpenAI` `Anthropic`

<details>
<summary><b>📂 더 보기</b></summary>

- [**ChartSense**](https://github.com/XXXXXim/Chartsense) — 차트 한 장으로 "오를 확률 · 근거 · 과거 승률 · 손절 라인"을 뽑는 LangGraph 멀티에이전트. 확률은 백테스트 통계에서만, look-ahead bias는 테스트로 금지. `LangGraph` `Streamlit` `Docker`
- [**SKALA 4기 학습 포트폴리오**](https://github.com/XXXXXim/skala-portfolio) — 과목 23개 실습: Spring Boot · MSA · ML/DL · sLLM 파인튜닝 · LangChain · Spring AI · EKS · 모델 서빙(KServe·vLLM·MLflow)
- [**ESS 배터리 수명 예측**](https://github.com/XXXXXim/skala-mini2-jiwonhyeck) — 초기 100사이클로 전체 수명 예측 (2인 팀, MAPE 평가)

</details>

---

## 🛠️ 기술 스택

<table>
  <tr><td align="center"><b>언어</b></td><td><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/></td></tr>
  <tr><td align="center"><b>AI · LLM</b></td><td><img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white"/> <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square"/> <img src="https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=claude&logoColor=white"/> <img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square"/> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/></td></tr>
  <tr><td align="center"><b>RAG · 평가</b></td><td><img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square"/> <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square"/> <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square"/> <img src="https://img.shields.io/badge/BM25%20%2B%20Reranker-6E40C9?style=flat-square"/> <img src="https://img.shields.io/badge/RAGAS-2D3748?style=flat-square"/></td></tr>
  <tr><td align="center"><b>백엔드</b></td><td><img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/Django%20REST-092E20?style=flat-square&logo=django&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/></td></tr>
  <tr><td align="center"><b>프론트엔드</b></td><td><img src="https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/Three.js%20(R3F)-000000?style=flat-square&logo=threedotjs&logoColor=white"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/></td></tr>
  <tr><td align="center"><b>DB · 인프라</b></td><td><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/> <img src="https://img.shields.io/badge/AWS%20EKS-FF9900?style=flat-square&logo=amazoneks&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/> <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/></td></tr>
  <tr><td align="center"><b>협업</b></td><td><img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white"/> <img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white"/> <img src="https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white"/></td></tr>
</table>

## 🧭 이력

| 시기 | 내용 |
|---|---|
| 2026.07 ~ 12 | **SK AX SKALA 4기** · AI Agent · RAG · Cloud 과정 (파이널 프로젝트 ZIPY PM + FE) |
| 2026 | **SSAFY** 1학기 수료 · 부산대학교 경영학과 졸업 |
| 이전 | 5성급 호텔 다이닝룸 · NGO 정기후원 대면 세일즈 · 경영대 학생회장 · 공군 병장 만기전역 |

---

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=XXXXXim&show_icons=true&include_all_commits=true&count_private=true&locale=kr&theme=tokyonight&hide_border=true&border_radius=12" height="165" alt="GitHub 통계"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs?username=XXXXXim&layout=compact&hide=jupyter%20notebook,html&locale=kr&theme=tokyonight&hide_border=true&border_radius=12" height="165" alt="자주 쓰는 언어"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=XXXXXim&theme=tokyonight&hide_border=true&locale=ko" alt="연속 기록"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3d59a1,100:1a1b27&height=100&section=footer" width="100%"/>

</div>

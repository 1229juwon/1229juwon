# Hi I'm Juwon 👋

**LLM 시스템을 실제 업무에 붙이는 백엔드 개발자**입니다.
데이터 수집부터 검색·LLM 분석·API 서비스까지, 온프레미스 환경에서 끝까지 직접 만들고 운영합니다.

- 💼 경력 **N년차** · 현재 `[회사명]`에서 `[담당 업무]` <!-- 이력서 기준으로 채우기 -->
- 🎯 관심 분야: LLM 서빙·RAG, 데이터 파이프라인, 백엔드 API
- 📫 연락처: `[이메일]` · `[블로그 / LinkedIn]`

<br>

## 🛠 기술 스택

| 영역 | 기술 |
|---|---|
| Backend | Python, FastAPI, Java, TypeScript / Node.js |
| AI / LLM | vLLM, Qwen, bge-m3 임베딩, bge-reranker, JSON Schema guided decoding, Open WebUI |
| Data | PostgreSQL, pgvector (HNSW), 크롤링·공공데이터 OpenAPI 수집 |
| Infra | Docker Compose, AMD Instinct MI250 (ROCm) GPU 서버 운영 |
| Mobile / Etc | Android (Java, Firebase), VS Code Extension |

<br>

## 🚀 대표 프로젝트

### 🏛️ [G2B Bid Analyzer](https://github.com/1229juwon/g2b-bid-analyzer)
**나라장터 입찰공고를 수집하고 LLM이 제안요청서까지 읽어 참여 여부를 판단하는 온프레미스 AI 시스템**

- 공공데이터포털 API로 공고를 매시간 수집하고, **임베딩 검색 → 리랭커 → LLM 분석** 순서로 회사에 맞는 공고만 걸러냄
- HWP/HWPX/PDF/DOCX/ZIP 첨부에서 제안요청서를 추출해 과업 범위·평가 배점·리스크를 JSON으로 정리
- 외부 API 없이 사내 GPU(MI250 × 4)에서 vLLM으로 서빙하고, 채팅과 배치 작업이 GPU를 함께 쓸 때는 우선순위 스케줄링으로 해결
- `Python` `FastAPI` `vLLM` `pgvector` `Docker`

### 📈 [Stock Status](https://github.com/1229juwon/stock-status)
**VS Code 상태표시줄에서 국내·해외 주식 시세와 보유 수익률을 보여주는 확장 프로그램**

- 국내 주식은 Naver, 해외 주식은 Yahoo 데이터를 쓰고, Yahoo가 막히면 Stooq로 자동 전환
- 마켓플레이스에 배포 (`code --install-extension 1229juwon.stock-status`)
- `TypeScript` `Webpack` `VS Code API`

### 그 밖의 작업
- [Youtube-crawler](https://github.com/1229juwon/Youtube-crawler): YouTube 데이터 수집 (Python)

<br>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=1229juwon&show_icons=true&hide_border=true" height="150"/>
</p>

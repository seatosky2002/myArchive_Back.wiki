Welcome to the myArchive_Back wiki!

# 🗺️ My Memory Map (가제: 내 기억 저장소)

> **"지도는 기록하고, AI는 기억한다."**
> 장소에 얽힌 소중한 추억을 지도 위에 시각화하고, RAG(검색 증강 생성) 기술을 통해 자연어로 과거의 기억을 되찾아주는 지능형 다이어리 서비스입니다.

---

## 1. 🚀 프로젝트 개요 (Overview)
- **목적**: 위치 기반 일기 기록 및 AI를 활용한 시맨틱 추억 검색.
- **핵심 가치**: "그때 거기서 뭐 했지?"라는 질문에 데이터에 기반한 정확하고 친절한 답변 제공.
- **디자인 컨셉**: **Trust Blue** (#007AFF) 중심의 미니멀하고 직관적인 UI.

---

## 2. 🛠 기술 스택 (Tech Stack)

| 구분 | 선택 기술 | 비고 |
| :--- | :--- | :--- |
| **Frontend** | `React 19` | 최신 리액트의 성능 및 기능 활용 |
| **Build Tool** | `Vite 7` | 초고속 HMR 및 최신 번들링 환경 |
| **Styling** | `styled-components 6` | 컴포넌트 기반 CSS-in-JS 스타일링 |
| **Map API** | `Kakao Maps API` | 국내 장소 검색 및 좌표-주소 변환 |
| **Backend** | `FastAPI (Python)` | 고성능 비동기 API 및 AI/ML 로직 처리 |
| **Database** | `PostgreSQL (pgvector)` | 관계형 데이터 + 벡터 유사도 검색 |
| **AI 모델** | `OpenAI API` | `text-embedding-3-small`, `gpt-4o-mini` |

---
## 3. ✨ 주요 기능 (Key Features)

### 📍 지도 기반 기록 시스템
- **Interactive Map**: 전체 화면을 활용한 지도 중심 UI.
- **Memory Pin**: 기록된 장소에 포인트 컬러(Blue) 마커 표시.
- **Entry Form**: 이미지(멀티 업로드), 텍스트 일기, 장소명, 방문 일자 저장.

### 🤖 AI 시맨틱 검색 (RAG Chatbot)
- **Semantic Search**: 단순 키워드가 아닌 문맥 기반 질문 이해 (예: "매운 것 먹었던 곳").
- **Contextual Answer**: 저장된 일기를 바탕으로 AI가 당시의 감정이나 상황을 포함해 답변.
- **Map Interaction**: 검색 결과 클릭 시 해당 장소로 지도가 부드럽게 이동(`panTo`).

---

## 4. 🌊 사용자 여정 (User Flow)

```mermaid
graph TD
    A[소셜 로그인] --> B[메인 지도 페이지]
    B --> C{동작 선택}
    
    C -- "지도 클릭/장소 검색" --> D[추억 기록 모달 오픈]
    D --> E[사진 업로드 및 일기 작성]
    E --> F[저장 시 자동 임베딩 및 DB 적재]
    
    C -- "챗봇 버튼 클릭" --> G[AI 검색창 오픈]
    G --> H[자연어 질문 입력]
    H --> I[pgvector 유사도 검색 실행]
    I --> J[AI 답변 생성 및 관련 마커 강조]
    J --> K[장소 선택 시 지도가 해당 좌표로 이동]
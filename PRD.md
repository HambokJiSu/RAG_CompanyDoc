# 🧠 RAG 기반 사내 문서 QA 시스템 PRD

## 📘 개요 (Overview)

본 프로젝트는 사내 문서(예: 인사규정, 보안정책, 업무프로세스)에 대한 질의응답을 자동화하는 **RAG(Retrieval-Augmented Generation)** 기반 챗봇 백엔드 시스템을 구축하는 것을 목표로 한다.

직원들은 시스템을 통해 회사의 규정, 보안 절차, 업무 흐름 등에 대한 질문을 자연어로 질의할 수 있으며,  
시스템은 관련 문서를 검색하여 정확하고 근거 있는 답변을 제공한다.

---

## 🎯 목표 (Objectives)

| 구분 | 설명 |
|------|------|
| 🎯 주요 목적 | 내부 문서 기반의 신뢰성 있는 QA 챗봇 구현 |
| 💡 기대 효과 | 문서 검색 시간 단축, 규정 관련 질의 자동화 |
| 🧱 구현 범위 | Backend (API 서버 및 RAG 로직) |
| 🔒 데이터 범위 | 사내 문서 (PDF, DOCX, TXT 등) |

---

## ⚙️ 기술 스택 (Tech Stack)

| 구분 | 기술 |
|------|------|
| 🧩 Backend Framework | **Python + FastAPI** |
| 🧠 LLM API | **OpenAI GPT, Google Gemini** |
| 🔍 Embedding Model | **text-embedding-3-large** |
| 🗃️ Vector DB | **FAISS (Local Vector Store)** |
| ✂️ Chunking Tool | **LangChain TextSplitter** |
| 💾 Storage | **JSON 기반 로컬 스토리지** |

---

## 📄 예시 문서 세트 (Sample Documents)

| 문서명 | 설명 | 주요 내용 |
|--------|------|-----------|
| `인사규정.pdf` | 인사/근태/휴가 규정 | 근무시간, 연차, 병가, 평가 |
| `보안정책.docx` | 정보보안 관리 정책 | VPN, 비밀번호, 데이터 보호 |
| `업무프로세스.txt` | 표준 업무 절차 | 계획 → 실행 → 검토 단계 |

### 문서 예시 (요약)

#### 📘 인사규정.pdf
- 근무시간: 09:00 ~ 18:00  
- 연차휴가: 연 15일, 사전 승인 필요  
- 병가: 3일 이상 진단서 제출  
- 평가: 상·하반기 2회, 상사 평가

#### 🧾 보안정책.docx
- VPN 필수, 개인 단위 계정 사용  
- 비밀번호는 90일마다 변경  
- 외부 저장장치 사용 시 보안팀 승인 필요  
- 기밀 데이터 외부 이메일 전송 금지  

#### 📗 업무프로세스.txt
- 프로젝트는 계획 → 실행 → 검토 3단계  
- 계획서는 부서장 승인 후 공용 폴더에 저장  
- 주간 보고서 제출 (매주 금요일)  
- DMS 등록 필수, 이력 관리 자동화  

---

## 🧩 시스템 아키텍처 (Architecture)
    A[사용자 질의] --> B[FastAPI 서버]
    B --> C[FAISS Vector DB]
    B --> D[LLM API (GPT/Gemini)]
    C --> B
    D --> B
    B --> E[응답 생성 및 반환]

## 🔧 기능 명세 (Feature Requirements)
1️⃣ 문서 임베딩 구축 (build_index.py)
- PDF, DOCX, TXT 문서를 로드하여 텍스트 추출
- LangChain을 이용한 Chunk 분리
- text-embedding-3-large 모델로 벡터화
- FAISS에 인덱스 생성 및 저장 (data/embeddings/index.faiss)
- 문서 메타데이터(JSON) 저장

2️⃣ 질의응답 API (main.py)
- 사용자의 질문을 입력받아 벡터 검색 수행
- 검색된 문서 조각을 LLM에 전달 (context 포함)
- LLM이 근거 기반 답변 생성
- JSON 형태로 응답 반환

✅ 예시 응답 구조
<pre>
{
  "question": "병가 사용할 때 진단서 필요한가요?",
  "answer": "병가는 3일 이상 사용 시 진단서를 제출해야 합니다.",
  "source": "인사규정.pdf 5쪽"
}
</pre>

3️⃣ 문서 검색 로직 (RAG Retrieval)
| 단계 | 내용 |
| - | ------ |
| ① | 사용자의 질문을 Embedding 처리 |
| ② | FAISS Vector DB에서 유사 Chunk 검색 |
| ③ | 검색된 문단을 Context로 LLM 호출 |
| ④ | LLM이 답변 생성 및 출처 포함 반환 |

## 🧠 주요 모듈 구조 (Directory Structure)
<pre>
project_root/
├── data/
│ ├── docs/ # 원본 문서 (PDF, DOCX, TXT)
│ └── embeddings/ # FAISS 인덱스 및 메타데이터
├── services/
│ ├── embedding.py # 임베딩 및 인덱스 생성
│ ├── retriever.py # 벡터 검색 로직
│ └── llm_client.py # GPT / Gemini 호출 모듈
├── utils/
│ ├── text_splitter.py # LangChain chunk 분리
│ ├── pdf_parser.py # PDF 텍스트 추출
│ └── docx_parser.py # DOCX 텍스트 추출
├── build_index.py # 초기 인덱스 빌드 스크립트
├── main.py # FastAPI 서버 (RAG 질의 처리)
└── requirements.txt
</pre>

## 🧾 API 설계 (API Spec)
#### POST /query
- 설명: 사용자 질문을 받아 관련 문서를 검색하고 LLM 답변 반환

| 항목 | 내용 |
| - | ------ |
| URL | /query |
| Method | POST |
| Request Body | { "question": "휴가 신청 절차 알려줘" } |
| Response | { "answer": "...", "source": "..." } |

## ⚡ 예시 질의 시나리오
|질문|기대 응답|
|-|-|
|"병가 사용할 때 진단서 필요한가요?"|"3일 이상 병가 시 진단서 제출해야 합니다."|
|"외부에서 접속하려면 어떻게 하나요?"|"VPN을 통해 접속해야 하며, 개인 계정 사용이 원칙입니다."|
|"업무계획서는 어디에 저장해야 하나요?"|"승인된 계획서는 공용 폴더(Project/Plans)에 저장해야 합니다."|
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 프로젝트 개요

영수증(JPG, PNG, PDF)을 업로드하면 **Upstage Vision LLM**이 자동 파싱하여 지출 데이터를 구조화하는 경량 웹 앱.  
**1일 스프린트** 기준으로 설계된 MVP이며, DB 없이 JSON 파일로 데이터를 관리한다.

---

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| 프론트엔드 | React 18 + Vite 5 + TailwindCSS 3 + Axios |
| 백엔드 | Python FastAPI 0.111+ |
| AI/OCR | LangChain 0.2+ + Upstage `document-digitization-vision` |
| 이미지 처리 | Pillow / pdf2image (Base64 변환용) |
| 데이터 저장 | `backend/data/expenses.json` (JSON 배열, append 방식) |
| 배포 | Vercel (프론트 정적 빌드 + 백엔드 서버리스) |

---

## 디렉토리 구조

```
receipt-tracker/
├── frontend/
│   ├── src/
│   │   ├── pages/          # Dashboard, UploadPage, ExpenseDetail
│   │   ├── components/     # Badge, Modal, Toast, ProgressBar
│   │   └── api/            # Axios 인스턴스 (baseURL 설정)
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── main.py             # FastAPI 앱 진입점
│   ├── routers/            # API 엔드포인트별 라우터
│   ├── services/           # LangChain + Upstage OCR 로직 (교체 용이)
│   ├── data/
│   │   └── expenses.json   # 지출 데이터 누적 저장소
│   └── requirements.txt
├── vercel.json             # 라우팅: /api/* → backend, /* → frontend/dist
└── images/                 # 테스트용 영수증 이미지 (샘플 데이터)
```

---

## 개발 명령어

### 백엔드 (FastAPI)

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 프론트엔드 (React + Vite)

```bash
cd frontend
npm install
npm run dev       # 개발 서버 (기본 http://localhost:5173)
npm run build     # Vercel 배포용 정적 빌드
npm run preview   # 빌드 결과 미리보기
```

---

## 환경변수

| 변수명 | 위치 | 설명 |
|--------|------|------|
| `UPSTAGE_API_KEY` | 백엔드 `.env` / Vercel | Upstage API 인증 키 |
| `VITE_API_BASE_URL` | 프론트엔드 `.env` / Vercel | 백엔드 API 기본 URL |
| `DATA_FILE_PATH` | 백엔드 `.env` / Vercel | expenses.json 저장 경로 |

> **주의**: `UPSTAGE_API_KEY`는 소스코드에 절대 포함하지 않는다.

---

## 핵심 아키텍처 흐름

### OCR 파싱 파이프라인

```
파일 업로드 (multipart/form-data)
  → Pillow / pdf2image로 전처리 (Base64 인코딩)
  → LangChain Chain 실행
      ├── ChatUpstage (document-digitization-vision) 호출
      │     System Prompt: "JSON 형식으로만 응답"
      │     User Input: Base64 이미지 + 추출 지시문
      └── OutputParser → 구조화 JSON
  → expenses.json에 UUID + 타임스탬프와 함께 append
  → 파싱 결과 반환 (200)
```

### API 엔드포인트 목록

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/api/upload` | 영수증 업로드 + OCR 파싱 |
| GET | `/api/expenses` | 지출 목록 조회 (`?from=&to=` 필터) |
| DELETE | `/api/expenses/{id}` | 지출 항목 삭제 |
| PUT | `/api/expenses/{id}` | 지출 항목 수정 |
| GET | `/api/summary` | 합계 통계 (`?month=YYYY-MM`) |

### 데이터 JSON 스키마

```json
{
  "id": "uuid-v4",
  "created_at": "ISO8601 UTC",
  "store_name": "string",
  "receipt_date": "YYYY-MM-DD",
  "receipt_time": "HH:MM",
  "category": "string",
  "items": [{ "name": "", "quantity": 0, "unit_price": 0, "total_price": 0 }],
  "subtotal": 0,
  "discount": 0,
  "tax": 0,
  "total_amount": 0,
  "payment_method": "string",
  "raw_image_path": "string"
}
```

---

## UI 구조 및 디자인 규칙

### 페이지 / 라우트

| 경로 | 페이지 | 핵심 컴포넌트 |
|------|--------|--------------|
| `/` | 메인 대시보드 | SummaryCard, FilterBar, ExpenseList |
| `/upload` | 업로드 | DropZone, ProgressBar, ParsePreview |
| `/expense/:id` | 상세/수정 | ReceiptImage, EditForm |

### 컬러 팔레트 (TailwindCSS)

- **Primary**: `indigo-600` (#4F46E5) — CTA 버튼, 포커스 링
- **배경**: `gray-50`, **카드/모달**: `white`, **테두리**: `gray-200`
- **Success**: `green-500` / **Error**: `red-500` / **Warning**: `amber-500` / **Info**: `blue-500`

---

## Vercel 배포

```json
// vercel.json
{
  "builds": [
    { "src": "frontend/package.json", "use": "@vercel/static-build" },
    { "src": "backend/main.py", "use": "@vercel/python" }
  ],
  "routes": [
    { "src": "/api/(.*)", "dest": "backend/main.py" },
    { "src": "/(.*)", "dest": "frontend/dist/$1" }
  ]
}
```

> **데이터 영속성 주의**: Vercel 서버리스는 파일 시스템이 요청마다 초기화될 수 있다.  
> MVP 기본 채택: `localStorage` 병행 저장으로 클라이언트 영속성 유지.  
> 안정적 운영이 필요하면 Railway/Render(파일 유지) 또는 Vercel KV(Redis)로 전환.

---

## 파일 업로드 제약

- 지원 형식: JPG, PNG, PDF
- 최대 크기: 10MB
- 서버 측 형식·크기 재검증 필수 (클라이언트 검증만으로 충분하지 않음)

---

## LangChain 서비스 레이어

OCR 로직은 `backend/services/`에 분리되어 있어 LLM 모델 교체 시 라우터를 건드리지 않아도 된다.  
`ChatUpstage`의 `model` 파라미터: `document-digitization-vision`

---

## 테스트용 샘플 이미지

`images/` 디렉토리에 이마트, 스타벅스, CU, 롯데마트, 롯데리아, IKEA, 유니클로, CGV, 메가박스, 병원, 택시 영수증 샘플 및 GS25 PDF 영수증이 포함되어 있다.

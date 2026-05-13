# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소에서 작업할 때 참고하는 안내 문서입니다.

## 프로젝트 개요

영수증 지출 관리 앱 — **Upstage Vision LLM**으로 영수증 이미지/PDF를 OCR 파싱하여 구조화된 지출 데이터로 저장하는 경량 웹 애플리케이션. DB 없이 JSON 파일로만 운영한다.

**현재 상태**: 구현 전 단계. PRD에 따라 코드 전체를 새로 작성해야 한다.

## 목표 아키텍처

```
frontend/    ← React (Vite 또는 CRA), TailwindCSS, Pretendard 폰트
backend/     ← Python FastAPI, LangChain, Upstage Vision LLM
  data/
    expenses.json   ← 누적 append 저장 JSON 배열 (DB 미사용)
  uploads/          ← 영수증 이미지 임시 저장
```

### 핵심 설계 결정 사항
- 영수증 이미지는 Base64로 인코딩하여 Upstage Vision LLM에 전달
- LangChain Chain + OutputParser가 OCR과 데이터 구조화를 한 번에 처리
- LangChain 로직은 `backend/services/` 레이어에 분리하여 교체 용이하게 구성
- Vercel 서버리스는 Cold Start 시 파일 시스템이 초기화되므로, 프론트엔드는 `localStorage`에도 병행 저장
- 배포: Vercel (프론트엔드 + 백엔드 서버리스 함수)

## 환경변수

```
UPSTAGE_API_KEY=...   # Upstage Vision LLM (document-digitization-vision 모델)
GROQ_API_KEY=...      # 사용 가능하나 1차 스펙에는 미포함
```

로컬에서는 `.env` 파일로 관리하고, 프로덕션에서는 Vercel 환경변수로 설정한다. 소스코드에 커밋하지 않는다.

## API 명세 (구현 대상)

| 메서드 | 경로 | 설명 |
|--------|------|------|
| POST | `/api/upload` | `multipart/form-data` 파일 업로드 → OCR 파싱 → JSON 반환 |
| GET | `/api/expenses` | 전체 목록 조회; `?from=YYYY-MM-DD&to=YYYY-MM-DD` 필터 지원 |
| DELETE | `/api/expenses/{id}` | UUID로 항목 삭제 |
| PUT | `/api/expenses/{id}` | UUID로 항목 수정 |
| GET | `/api/summary` | 합계 및 카테고리별 통계; `?month=YYYY-MM` 지원 |

## 데이터 스키마

```json
{
  "id": "uuid-v4",
  "created_at": "ISO 8601 UTC",
  "store_name": "문자열 (필수)",
  "receipt_date": "YYYY-MM-DD (필수)",
  "receipt_time": "HH:MM (선택)",
  "category": "식료품|외식|교통|쇼핑|의료|기타",
  "items": [{ "name": "", "quantity": 0, "unit_price": 0, "total_price": 0 }],
  "subtotal": 0,
  "discount": 0,
  "tax": 0,
  "total_amount": 0,
  "payment_method": "문자열 (선택)",
  "raw_image_path": "uploads/..."
}
```

## 페이지 및 주요 컴포넌트

| 경로 | 컴포넌트 |
|------|---------|
| `/` | `SummaryCard`, `FilterBar`, `ExpenseList`, `ExpenseCard` |
| `/upload` | `DropZone`, `ProgressBar`, `ParsePreview` |
| `/expense/:id` | `ReceiptImage`, `EditForm`, 삭제 버튼 |

**공통**: `Badge`(카테고리 색상 코딩), `Modal`(삭제 확인 다이얼로그), `Toast`(3초 자동 소멸, `fixed bottom-4 right-4`), `ProgressBar`

## 디자인 시스템 (TailwindCSS)

- **Primary**: CTA 버튼·링크에 `indigo-600` (#4F46E5); hover 시 `indigo-700`
- **배경**: 페이지 `gray-50`; 카드·모달 `white`; 테두리 `gray-200`
- **의미 색상**: `green-500` 성공 · `amber-500` 경고 · `red-500` 오류 · `blue-500` 정보
- **폰트**: `'Pretendard', 'Noto Sans KR', -apple-system, sans-serif`
- **레이아웃**: `max-w-4xl mx-auto px-4`; sticky 헤더 `h-16`
- **그리드**: `grid-cols-1` → `sm:grid-cols-2` → `lg:grid-cols-3`

## 오류 처리 규칙

- 네트워크 오류 / 5xx → 빨간 Toast + 재시도 버튼
- 4xx → 노란 Toast + 사용자 친화적 메시지
- 파일 형식·크기 오류 → 빨간 인라인 메시지, 업로드 즉시 차단
- 요청 진행 중 버튼 비활성화 (`opacity-50 cursor-not-allowed`)
- 파일 업로드: 최대 10MB, JPG/PNG/PDF만 허용 (클라이언트·서버 양측 검증)

## 테스트 영수증

`images/` 디렉토리에 한국어·영어 샘플 영수증 16장 보유 — 이마트, 스타벅스, GS25 등.

## 구현 제외 범위

- 사용자 인증 / 로그인
- 다중 사용자 동시 접속 지원
- 한국어·영어 외 영수증 지원
- ML 기반 카테고리 자동 학습
- 모바일 네이티브 앱

### PRD 문서 동시에 업데이트
* Source Code가 변경되거나 라이브러리 버전이 변경되면 반드시 @PRD_영수증_지출관리앱.md 같이 업데이트 합니다.
* 기능구현이 완료되면 @PRD_영수증_지출관리앱.md 문서에 있는 수락 기준과 완료 기준의 Check Box에 완료된 사항들도 모두 체크표시 하세요.
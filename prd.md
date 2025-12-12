# HRD코리아 랜딩페이지 PRD

## 1. 프로젝트 개요

### 1.1 프로젝트명

HRD코리아 랜딩페이지

### 1.2 프로젝트 목적

기업 대상 의무교육을 소개하고, 문의를 직접 수집하여 영업 기회를 창출하는 랜딩페이지 구축

### 1.3 프로젝트 범위

- 랜딩페이지 단일 페이지 구축
- 관리자 페이지를 통한 콘텐츠 및 메뉴 관리
- 문의 폼을 통한 리드 수집
- 회원가입/로그인 기능 제외

---

## 2. 목표 및 배경

### 2.1 비즈니스 목표

- 기업 의무교육에 대한 정보 제공
- 문의를 통한 잠재 고객 확보
- 영업 팀의 영업 기회 창출

### 2.2 사용자 페르소나

**주요 타겟:**

- 기업의 인사/교육 담당자
- 안전보건 관리자
- 법정 의무교육이 필요한 기업의 의사결정권자

**사용자 니즈:**

- 의무교육에 대한 명확한 정보 확인
- 간편한 문의 제출
- 교육 기관의 신뢰성 확인

---

## 3. 기능 요구사항

### 3.1 핵심 기능

#### 3.1.1 랜딩페이지 표시

- 섹션 기반의 모듈형 레이아웃
- 섹션 순서 자유 배치
- 반응형 디자인 지원

#### 3.1.2 메뉴 커스터마이징

- 관리자가 메뉴 항목 추가/삭제/순서 변경 가능
- 메뉴 클릭 시 해당 섹션으로 스크롤 이동
- 앵커 링크 방식

#### 3.1.3 섹션 타입

**1. 사진 섹션 (Image Section)**

- 단일 또는 다중 이미지 표시
- 이미지 캡션/설명 텍스트
- 이미지 배경/전체 너비 옵션
- 이미지 클릭 시 확대 또는 링크 연결 가능

**2. 카드 섹션 (Card Section)**

- 카드 그리드 레이아웃
- 카드별 제목, 설명, 이미지, 링크
- 카드 개수 및 열 수 설정 가능
- 카드 클릭 시 상세 페이지 또는 외부 링크

**3. 슬라이드 섹션 (Slider Section)**

- 이미지/콘텐츠 자동/수동 슬라이드
- 인디케이터 및 네비게이션 화살표
- 슬라이드 속도 및 전환 효과 설정
- 각 슬라이드별 제목, 설명, CTA 버튼

**4. 교육생 후기 섹션 (Review Section)** _(추후 구현)_

- 교육생 후기 목록 표시
- 후기 작성 폼 (교육생 직접 작성)
- 후기 승인/거부 기능 (관리자)
- 별점 평가 시스템
- 후기 필터링 및 정렬 기능

**5. Q&A 섹션 (FAQ Section)**

- 질문과 답변 목록 표시
- 아코디언 또는 탭 형태로 표시
- 카테고리별 분류 가능
- 검색 기능
- 관리자가 Q&A 추가/수정/삭제 가능

#### 3.1.4 문의 폼

- 이름, 회사명, 연락처, 이메일, 문의내용
- 필수/선택 필드 구분
- 제출 시 PostgreSQL 데이터베이스에 저장
- 제출 완료 메시지 표시
- 이메일 알림 (선택)

#### 3.1.5 사용자 행동 트래킹

- **Vercel Analytics 통합**: 페이지뷰, 세션, 사용자 행동 추적
- **이벤트 트래킹**:
  - 문의 폼 제출 이벤트
  - 섹션별 클릭 이벤트
  - 메뉴 클릭 이벤트
  - 외부 링크 클릭 이벤트
  - CTA 버튼 클릭 이벤트
- **커스텀 이벤트**: 비즈니스 목표에 맞는 커스텀 이벤트 정의 및 추적
- **전환 추적**: 문의 폼 제출을 목표 전환으로 설정
- **사용자 플로우 분석**: 사용자의 페이지 내 이동 경로 분석
- **실시간 대시보드**: Vercel Analytics 대시보드를 통한 실시간 데이터 확인

### 3.2 관리자 기능

#### 3.2.1 섹션 관리

- 섹션 추가/삭제/순서 변경
- 섹션별 설정 (타입, 콘텐츠, 스타일)
- 드래그 앤 드롭으로 순서 변경

#### 3.2.2 메뉴 관리

- 메뉴 항목 추가/삭제/순서 변경
- 메뉴명 및 앵커 링크 설정

#### 3.2.3 콘텐츠 관리

- 섹션별 콘텐츠 편집
- 이미지 업로드 및 관리
- 텍스트 에디터 (기본 서식 지원)

#### 3.2.4 문의 관리

- 제출된 문의 내역 조회
- 문의 상태 관리 (신규/처리중/완료)
- 문의 내역 검색 및 필터링
- CSV/Excel 내보내기 (선택)

#### 3.2.5 교육생 후기 관리 _(추후 구현)_

- 제출된 후기 목록 조회
- 후기 승인/거부 처리
- 후기 수정/삭제 기능
- 후기 통계 및 분석

#### 3.2.6 Q&A 관리

- Q&A 목록 조회 및 관리
- Q&A 추가/수정/삭제
- 카테고리 관리
- Q&A 순서 변경 (드래그 앤 드롭)
- Q&A 검색 기능

---

## 4. 기술 스택

### 4.1 프론트엔드

- **Framework**: Next.js (App Router)
- **언어**: TypeScript
- **스타일링**: Tailwind CSS
- **UI 컴포넌트**: shadcn/ui

### 4.2 백엔드

- **API**: Next.js API Routes
- **ORM**: Prisma
- **데이터베이스**: PostgreSQL (Supabase 또는 다른 PostgreSQL 호스팅)

### 4.3 배포 및 인프라

- **호스팅**: Vercel Hobby 플랜 (동접 100명 대응, 필요 시 Pro 플랜으로 업그레이드)
- **데이터베이스 호스팅**: Supabase (Free Tier) 또는 다른 PostgreSQL 호스팅 서비스
- **CDN**: Vercel Edge Network (전 세계 CDN 자동 배포)
- **모니터링**: Vercel Analytics, Supabase 기본 모니터링
- **에러 추적**: Vercel Logs 또는 Sentry (선택)
- **웹 분석**: Vercel Web Analytics (사용자 행동 추적 및 분석)

---

## 5. 데이터 모델 설계

### 5.1 Section (섹션)

```prisma
model Section {
  id          String   @id @default(uuid())
  type        String   // "image" | "card" | "slider" | "review" | "faq"
  order       Int      // 섹션 순서
  title       String?  // 섹션 제목 (선택)
  config      Json     // 섹션별 설정 (타입에 따라 다름)
  isVisible   Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

### 5.2 Menu (메뉴)

```prisma
model Menu {
  id          String   @id @default(uuid())
  label       String   // 메뉴 표시명
  anchor      String   // 앵커 ID (섹션 ID와 연결)
  order       Int      // 메뉴 순서
  isVisible   Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

### 5.3 Inquiry (문의)

```prisma
model Inquiry {
  id          String   @id @default(uuid())
  name        String
  company     String
  phone       String
  email       String
  content     String
  status      String   @default("new") // "new" | "processing" | "completed"
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

### 5.4 Config (전역 설정)

```prisma
model Config {
  id          String   @id @default(uuid())
  key         String   @unique
  value       Json
  updatedAt   DateTime @updatedAt
}
```

### 5.5 Review (교육생 후기) _(추후 구현)_

```prisma
model Review {
  id          String   @id @default(uuid())
  name        String   // 작성자 이름
  company     String?  // 회사명 (선택)
  rating      Int      // 별점 (1-5)
  title       String   // 후기 제목
  content     String   // 후기 내용
  courseName  String?  // 교육 과정명 (선택)
  isApproved  Boolean  @default(false) // 승인 여부
  isVisible   Boolean  @default(false) // 공개 여부
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

### 5.6 FAQ (Q&A)

```prisma
model FAQ {
  id          String   @id @default(uuid())
  question    String   // 질문
  answer      String   // 답변
  category    String?  // 카테고리 (선택)
  order       Int      // 표시 순서
  isVisible   Boolean  @default(true) // 공개 여부
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

---

## 6. 섹션별 상세 스펙

### 6.1 Image Section (사진 섹션)

**Config 구조:**

```json
{
  "images": [
    {
      "url": "string",
      "alt": "string",
      "caption": "string (optional)",
      "link": "string (optional)"
    }
  ],
  "layout": "single" | "grid" | "fullwidth",
  "columns": 1-4, // grid일 경우
  "spacing": "small" | "medium" | "large"
}
```

### 6.2 Card Section (카드 섹션)

**Config 구조:**

```json
{
  "cards": [
    {
      "title": "string",
      "description": "string",
      "image": "string (optional)",
      "link": "string (optional)",
      "linkText": "string (optional)"
    }
  ],
  "columns": 1-4,
  "spacing": "small" | "medium" | "large",
  "cardStyle": "default" | "minimal" | "highlighted"
}
```

### 6.3 Slider Section (슬라이드 섹션)

**Config 구조:**

```json
{
  "slides": [
    {
      "title": "string",
      "description": "string",
      "image": "string",
      "link": "string (optional)",
      "buttonText": "string (optional)"
    }
  ],
  "autoplay": boolean,
  "interval": number, // milliseconds
  "showIndicators": boolean,
  "showArrows": boolean,
  "transition": "slide" | "fade"
}
```

### 6.4 Review Section (교육생 후기 섹션) _(추후 구현)_

**Config 구조:**

```json
{
  "title": "string",
  "description": "string (optional)",
  "displayCount": number, // 표시할 후기 개수
  "layout": "grid" | "list" | "carousel",
  "columns": 1-4, // grid일 경우
  "showRating": boolean,
  "showCompany": boolean,
  "showCourseName": boolean,
  "allowWrite": boolean, // 후기 작성 폼 표시 여부
  "filterByRating": number | null, // 특정 별점 이상만 표시 (선택)
  "sortBy": "newest" | "oldest" | "rating"
}
```

### 6.5 FAQ Section (Q&A 섹션)

**Config 구조:**

```json
{
  "title": "string",
  "description": "string (optional)",
  "displayType": "accordion" | "tabs" | "list", // 표시 형태
  "showSearch": boolean, // 검색 기능 표시 여부
  "showCategories": boolean, // 카테고리 표시 여부
  "defaultCategory": string | null, // 기본 선택 카테고리
  "allowMultipleOpen": boolean, // 아코디언일 경우 여러 개 동시 열기 가능 여부
  "limitDisplay": number | null // 표시할 Q&A 개수 제한 (null이면 전체)
}
```

---

## 7. 확장성 고려사항

### 7.1 섹션 타입 확장

- 새로운 섹션 타입 추가 시 `Section.type` enum 확장
- 각 섹션 타입은 독립적인 컴포넌트로 구현
- 섹션 타입별 설정 스키마는 JSON으로 유연하게 저장

### 7.2 향후 추가 가능한 섹션 타입

- **텍스트 섹션**: 리치 텍스트 에디터 콘텐츠
- **비디오 섹션**: YouTube/Vimeo 임베드 또는 직접 업로드
- **폼 섹션**: 커스텀 폼 (문의 폼 외)
- **가격표 섹션**: 교육 과정별 가격 정보
- **타임라인 섹션**: 교육 일정/프로세스 표시
- **통계 섹션**: 숫자/차트 기반 정보 표시
- **교육생 후기 섹션**: 교육생 후기 표시 및 작성 (Phase 6에서 구현 예정)
- **Q&A 섹션**: 질문과 답변 표시 및 관리 (Phase 2에서 구현 예정)

### 7.3 확장 가능한 구조 설계

- 섹션 컴포넌트는 Factory Pattern 또는 Strategy Pattern 활용
- 섹션 타입별 설정 스키마는 Zod 또는 Yup으로 검증
- 섹션 렌더링은 동적 컴포넌트 로딩 방식 사용

---

## 8. UI/UX 요구사항

### 8.1 화면 구성도 (Wireframe)

#### 8.1.1 랜딩페이지 전체 구조

```
┌─────────────────────────────────────────┐
│           헤더 (Header)                  │
│  [로고]  [메뉴1] [메뉴2] ... [로그인]   │
├─────────────────────────────────────────┤
│                                         │
│         섹션 1 (예: 히어로 이미지)      │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│         섹션 2 (예: 카드 섹션)          │
│    [카드1]  [카드2]  [카드3]            │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│         섹션 3 (예: 슬라이드)           │
│    [슬라이드 콘텐츠]                    │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│         섹션 4 (예: Q&A)                │
│    [질문1] [질문2] [질문3] ...          │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│         섹션 5 (예: 문의 폼)            │
│    [이름] [회사] [연락처] ...           │
│    [제출 버튼]                          │
│                                         │
├─────────────────────────────────────────┤
│           푸터 (Footer)                 │
│    [회사정보] [링크] [연락처]           │
└─────────────────────────────────────────┘
```

#### 8.1.2 헤더 영역

- **로고**: 좌측 상단에 배치
- **메뉴**: 가로 메뉴바 (데스크톱) / 햄버거 메뉴 (모바일)
  - 메뉴 항목은 관리자가 커스터마이징 가능
  - 메뉴 클릭 시 해당 섹션으로 스크롤 이동
- **로그인/관리자**: 우측 상단 (관리자만 표시)

#### 8.1.3 섹션 영역

- **세로 스크롤 방식**: 섹션들이 세로로 순차적으로 배치
- **섹션 순서**: 관리자가 자유롭게 변경 가능
- **섹션 간격**: 적절한 여백으로 구분
- **섹션별 앵커**: 각 섹션에 고유 ID 부여 (메뉴 링크용)

#### 8.1.4 푸터 영역

- **회사 정보**: 회사명, 주소, 연락처
- **링크**: 이용약관, 개인정보처리방침 등
- **저작권 정보**: Copyright 정보

#### 8.1.5 관리자 페이지 구조

```
┌─────────────────────────────────────────┐
│        관리자 헤더                      │
│  [로고]  [섹션관리] [메뉴] [문의] [로그아웃] │
├─────────────────────────────────────────┤
│                                         │
│    ┌──────────────┐  ┌──────────────┐  │
│    │  섹션 목록   │  │  섹션 편집   │  │
│    │              │  │              │  │
│    │ [섹션1] ⬆⬇  │  │  섹션 설정   │  │
│    │ [섹션2] ⬆⬇  │  │  폼          │  │
│    │ [섹션3] ⬆⬇  │  │              │  │
│    │              │  │              │  │
│    │ [+ 섹션 추가]│  │              │  │
│    └──────────────┘  └──────────────┘  │
│                                         │
│    ┌────────────────────────────────┐  │
│    │      실시간 미리보기           │  │
│    │                                │  │
│    └────────────────────────────────┘  │
│                                         │
└─────────────────────────────────────────┘
```

### 8.1.6 반응형 레이아웃

**데스크톱 (≥1024px):**

- 전체 너비 컨테이너 (최대 1200px)
- 가로 메뉴바
- 섹션별 최적화된 레이아웃

**태블릿 (768px ~ 1023px):**

- 컨테이너 너비 조정
- 메뉴는 가로 또는 햄버거 메뉴
- 카드 그리드: 2-3열

**모바일 (<768px):**

- 전체 너비 사용
- 햄버거 메뉴
- 카드 그리드: 1열
- 터치 친화적 버튼 크기

### 8.2 디자인 원칙

- 깔끔하고 전문적인 디자인
- 모바일 우선 반응형 디자인
- 빠른 로딩 속도
- 접근성 고려 (WCAG 2.1 AA 수준 권장)

### 8.3 사용자 경험

- 스크롤 시 부드러운 섹션 전환
- 메뉴 클릭 시 해당 섹션으로 부드러운 스크롤
- 문의 폼 제출 시 명확한 피드백
- 로딩 상태 표시

### 8.4 관리자 경험

- 직관적인 드래그 앤 드롭 인터페이스
- 실시간 미리보기 기능
- 변경사항 저장 전 확인
- 섹션별 설정 UI가 타입에 맞게 동적 변경

---

## 9. 성능 요구사항

### 9.1 동시 접속자 처리 능력

- **목표 동접자 수**: 100명
- **피크 시간대 처리**: 동시 100명의 사용자가 페이지를 조회할 수 있어야 함
- **문의 폼 제출 처리**: 초당 최소 10건의 문의 제출 처리 가능
- **페이지 응답 시간**: 동접 100명 상황에서도 3초 이내 로딩 유지

### 9.2 페이지 로딩

- 초기 로딩 시간: 3초 이내 (동접 100명 기준)
- 이미지 최적화 (Next.js Image 컴포넌트 활용)
- 코드 스플리팅 및 지연 로딩
- 정적 콘텐츠는 CDN을 통한 전송

### 9.3 API 응답 시간

- 섹션 데이터 조회: 500ms 이내 (동접 100명 기준)
- 문의 제출: 1초 이내
- 관리자 작업: 2초 이내
- API Rate Limiting 적용 (DDoS 방지)

### 9.4 확장성 및 인프라 전략

#### 9.4.1 캐싱 전략

- **Next.js ISR (Incremental Static Regeneration)**: 섹션 데이터는 ISR로 캐싱하여 재생성 주기 설정
- **API Route 캐싱**: Vercel Edge Network를 활용한 API 응답 캐싱
- **Redis 캐싱**: 향후 확장 시 고려 (현재는 선택사항)
- **CDN 캐싱**: 이미지 및 정적 자산은 Vercel CDN 활용
- **캐시 무효화**: 관리자가 콘텐츠 수정 시 관련 캐시 자동 무효화

#### 9.4.2 데이터베이스 최적화

- **인덱싱**: PostgreSQL 인덱스 최적화
  - Section: `order`, `type`, `isVisible` 복합 인덱스
  - Menu: `order`, `isVisible` 복합 인덱스
  - Inquiry: `createdAt`, `status` 인덱스
  - FAQ: `category`, `order`, `isVisible` 복합 인덱스
- **Connection Pooling**: Supabase Connection Pooling 또는 PgBouncer 활용 (서버리스 환경 최적화)
- **읽기 전용 복제본**: 향후 확장 시 고려 (현재는 선택사항)
- **쿼리 최적화**: N+1 쿼리 문제 방지, 필요한 필드만 조회
- **트랜잭션 관리**: PostgreSQL 트랜잭션을 활용한 데이터 일관성 보장

#### 9.4.3 서버리스 아키텍처

- **Vercel Serverless Functions**: 자동 스케일링으로 트래픽 증가에 대응
- **Edge Functions**: 정적 콘텐츠는 Edge에서 처리하여 지연 시간 최소화
- **Function Timeout**: API Route 타임아웃 설정 (최대 10초)

#### 9.4.4 모니터링 및 알림

- **Vercel Analytics**: 실시간 트래픽 모니터링
- **Supabase Monitoring**: 데이터베이스 성능 모니터링 (쿼리 성능, 연결 수 등)
- **에러 추적**: Sentry 또는 Vercel Logs를 통한 에러 모니터링
- **알림 설정**:
  - 동접자 수가 80명 이상일 때 알림
  - API 응답 시간이 1초 이상일 때 알림
  - 에러율이 1% 이상일 때 알림
  - 데이터베이스 연결 풀 고갈 시 알림

#### 9.4.4.1 Vercel Analytics 트래킹

- **페이지뷰 추적**: 자동으로 모든 페이지뷰 추적
- **사용자 세션 추적**: 세션 기반 사용자 행동 분석
- **이벤트 추적**:
  - 문의 폼 제출 (`inquiry_submit`)
  - 섹션별 조회 (`section_view`)
  - 메뉴 클릭 (`menu_click`)
  - 외부 링크 클릭 (`external_link_click`)
  - CTA 버튼 클릭 (`cta_click`)
- **커스텀 속성**:
  - 섹션 타입별 조회 추적
  - 문의 폼 제출 시 교육 과정 정보 추적
- **실시간 모니터링**: 실시간 사용자 활동 모니터링
- **대시보드**: Vercel 대시보드에서 트래픽, 이벤트, 전환율 확인
- **데이터 내보내기**: 필요 시 분석 데이터 내보내기 (Pro 플랜)

#### 9.4.5 부하 테스트

- **로드 테스트**: 동접 100명 시나리오로 부하 테스트 수행
- **스트레스 테스트**: 최대 처리 능력 확인 (목표: 동접 200명 이상)
- **테스트 도구**: k6, Artillery, 또는 Vercel Analytics 활용
- **테스트 주기**: 배포 전 필수, 분기별 정기 테스트

#### 9.4.6 Rate Limiting 및 보안

- **API Rate Limiting**:
  - 일반 사용자: IP당 초당 50회 요청 제한
  - 문의 폼 제출: IP당 분당 5회 제한
- **DDoS 방어**: Vercel의 자동 DDoS 방어 기능 활용
- **Bot 방지**: reCAPTCHA 또는 hCaptcha를 문의 폼에 적용 (선택)

#### 9.4.7 비용 최적화

- **Vercel 플랜**: Hobby 플랜으로 시작 가능, 필요 시 Pro 플랜으로 업그레이드
- **Supabase**: Free Tier로 시작 가능, 필요 시 Pro 플랜으로 업그레이드 (동접 100명 기준)
- **CDN 비용**: Vercel 기본 CDN 활용
- **모니터링 비용**: Vercel Analytics 및 Supabase 기본 모니터링 활용

---

## 10. 보안 요구사항

### 10.1 관리자 인증

- 관리자 페이지 접근 제한 (인증 필요)
- 세션 관리 또는 JWT 토큰 활용

### 10.2 데이터 보안

- 문의 폼 입력값 검증 및 Sanitization
- SQL Injection 방지 (Prisma ORM 활용)
- XSS 공격 방지

### 10.3 파일 업로드

- 이미지 파일 타입 및 크기 제한
- 파일 업로드 경로 검증
- 악성 파일 스캔 (선택)

---

## 11. 성공 지표 (KPI)

### 11.1 비즈니스 지표

- 월간 문의 건수
- 문의 전환율 (문의 → 실제 계약)
- 페이지 체류 시간
- 이탈률

### 11.2 기술 지표

- 페이지 로딩 속도
- API 응답 시간
- 에러 발생률
- 사용자 만족도 (선택)
- 동시 접속자 수 (목표: 100명 이상 처리 가능)
- 서버 응답 시간 (동접 100명 기준 3초 이내)
- 데이터베이스 쿼리 성능 (평균 응답 시간 500ms 이내)
- 캐시 히트율 (목표: 70% 이상)

### 11.3 사용자 행동 지표 (Vercel Analytics)

- **페이지뷰**: 일일/월간 페이지뷰 수
- **고유 방문자**: 일일/월간 고유 방문자 수
- **평균 세션 시간**: 사용자 평균 체류 시간
- **이탈률**: 단일 페이지뷰 후 이탈하는 비율
- **전환율**: 문의 폼 제출 전환율
- **섹션별 조회율**: 각 섹션의 조회 빈도
- **인기 섹션**: 가장 많이 조회되는 섹션 순위
- **사용자 플로우**: 사용자의 페이지 내 이동 경로
- **이벤트 발생률**:
  - 문의 폼 제출 이벤트 발생 횟수
  - 메뉴 클릭 이벤트 발생 횟수
  - 외부 링크 클릭 이벤트 발생 횟수
  - CTA 버튼 클릭 이벤트 발생 횟수

---

## 12. 개발 일정 (예시)

### Phase 1: 기본 인프라 구축 (1-2주)

- Next.js 프로젝트 설정
- PostgreSQL 및 Prisma 설정
- 기본 레이아웃 및 라우팅

### Phase 2: 섹션 시스템 개발 (2-3주)

- 섹션 데이터 모델 및 API
- 기본 섹션 타입 4개 구현 (Image, Card, Slider, FAQ)
- 섹션 렌더링 시스템
- Q&A 관리 기능

### Phase 3: 관리자 페이지 개발 (2-3주)

- 관리자 인증 시스템
- 섹션 관리 UI
- 메뉴 관리 UI
- 문의 관리 UI
- Q&A 관리 UI

### Phase 4: 문의 폼 및 통합 (1주)

- 문의 폼 구현
- API 연동
- 알림 시스템 (선택)
- **Vercel Analytics 통합**
  - Vercel Web Analytics 설치 및 설정
  - 기본 페이지뷰 추적 설정
  - 커스텀 이벤트 트래킹 구현
  - 문의 폼 제출 이벤트 추적
  - 섹션별 조회 이벤트 추적

### Phase 5: 테스트 및 배포 (1-2주)

- 통합 테스트
- 성능 최적화
  - 캐싱 전략 구현 (ISR, API 캐싱)
  - 데이터베이스 인덱싱 최적화
  - 이미지 최적화 및 CDN 설정
- 부하 테스트
  - 동접 100명 시나리오 테스트
  - 성능 병목 지점 파악 및 개선
  - 스트레스 테스트 (동접 200명 이상)
- Vercel 배포 및 모니터링 설정
  - Vercel Analytics 설정
  - Supabase Monitoring 설정
  - 에러 추적 도구 설정 (Sentry 등)
  - 알림 시스템 구축

### Phase 6: 교육생 후기 기능 개발 _(추후 구현)_

- 교육생 후기 데이터 모델 및 API
- 후기 작성 폼 구현
- 후기 섹션 컴포넌트 개발
- 관리자 후기 승인 시스템
- 후기 통계 및 분석 기능

---

## 13. 향후 개선 사항

### 13.1 기능 개선

- **교육생 후기 기능**: 교육생이 직접 후기를 작성하고 관리자가 승인하는 시스템 (Phase 6)
- **Q&A 기능**: 자주 묻는 질문 관리 및 표시 (Phase 2)
- **고급 분석 기능**:
  - A/B 테스트 기능
  - 사용자 세그먼트 분석
  - 퍼널 분석 (문의 폼까지의 전환 경로)
  - 코호트 분석
- 분석 도구 통합 (Google Analytics 등)
- 다국어 지원
- SEO 최적화

### 13.4 확장성 개선

- **Redis 캐싱 도입**: 동접자 수 증가 시 고빈도 조회 데이터의 Redis 캐싱으로 DB 부하 감소
- **데이터베이스 업그레이드**: 동접 500명 이상 시 Supabase Pro 플랜 또는 전용 PostgreSQL 인스턴스로 업그레이드
- **Vercel Pro 플랜 업그레이드**: 트래픽 증가 시 Pro 플랜으로 업그레이드
- **읽기 전용 복제본**: 동접 500명 이상 시 PostgreSQL Read Replica 설정
- **실시간 모니터링 대시보드**: 관리자를 위한 실시간 성능 모니터링 대시보드

### 13.2 사용자 경험 개선

- 애니메이션 효과 추가
- 다크 모드 지원
- 접근성 개선

### 13.3 관리자 기능 개선

- 템플릿 시스템
- 섹션 복사/붙여넣기
- 변경 이력 관리
- 롤백 기능

---

## 14. 제약사항 및 가정

### 14.1 제약사항

- 회원가입 기능 없음
- 관리자만 콘텐츠 수정 가능
- 랜딩페이지 단일 페이지만 제공

### 14.2 가정

- 관리자는 기술적 지식이 있음
- 이미지는 외부 호스팅 또는 Next.js public 폴더 사용
- 문의 알림은 이메일 또는 관리자 페이지에서 확인
- 동시 접속자 수는 최대 100명을 기준으로 설계
- 피크 시간대에도 서비스 안정성 유지 필요
- Vercel Hobby 플랜으로 시작 가능, 필요 시 Pro 플랜으로 업그레이드
- Supabase Free Tier로 시작 가능, 필요 시 Pro 플랜으로 업그레이드

---

## 15. 참고사항

### 15.1 기술적 고려사항

- Next.js App Router 사용 시 Server Components 적극 활용
- 이미지 최적화는 Next.js Image 컴포넌트 필수 사용
- Prisma Schema는 확장 가능하도록 설계
- shadcn/ui 컴포넌트를 활용하여 일관된 UI/UX 제공
- Vercel 배포 환경에 최적화된 구조로 설계

### 15.1.1 Vercel Analytics 구현 가이드

**설치 및 설정:**

```bash
npm install @vercel/analytics
```

**기본 설정 (app/layout.tsx):**

```typescript
import { Analytics } from "@vercel/analytics/react";

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

**커스텀 이벤트 추적:**

```typescript
import { track } from "@vercel/analytics";

// 문의 폼 제출 이벤트
track("inquiry_submit", {
  section: "contact",
  company: inquiry.company,
});

// 섹션 조회 이벤트
track("section_view", {
  sectionType: section.type,
  sectionId: section.id,
});

// 메뉴 클릭 이벤트
track("menu_click", {
  menuLabel: menu.label,
  anchor: menu.anchor,
});

// 외부 링크 클릭 이벤트
track("external_link_click", {
  url: linkUrl,
  section: sectionId,
});
```

**이벤트 추적 구현 위치:**

- 섹션 컴포넌트에 `useEffect`로 조회 이벤트 자동 추적
- 문의 폼 제출 성공 시 이벤트 트리거
- 외부 링크 클릭 시 이벤트 트리거
- CTA 버튼 클릭 시 이벤트 트리거
- 메뉴 클릭 시 이벤트 트리거

**개인정보 보호:**

- GDPR 준수를 위한 쿠키 동의 처리 (필요 시)
- 개인정보는 추적하지 않음 (이름, 이메일 등)
- IP 주소는 익명화 처리
- Vercel Analytics는 기본적으로 개인정보를 수집하지 않음

### 15.2 동접 100명 대응 전략

#### 15.2.1 아키텍처 설계 원칙

- **Stateless 설계**: 서버리스 함수는 상태를 가지지 않도록 설계
- **비동기 처리**: 문의 제출 등은 비동기로 처리하여 응답 시간 단축
- **데이터베이스 연결 최소화**: Prisma Connection Pool 기본 설정 활용
- **에러 핸들링**: 일시적 오류에 대한 재시도 로직 구현

#### 15.2.2 코드 최적화

- **번들 크기 최소화**: 불필요한 의존성 제거, Tree Shaking 활용
- **Lazy Loading**: 섹션 컴포넌트는 필요 시에만 로드
- **메모이제이션**: React.memo, useMemo를 활용한 불필요한 리렌더링 방지
- **이미지 포맷 최적화**: WebP, AVIF 포맷 우선 사용

#### 15.2.3 데이터베이스 설계

- **기본 인덱싱**: 필수 인덱스만 설정하여 쿼리 성능 최적화
- **트랜잭션 최소화**: 필요한 경우에만 트랜잭션 사용
- **쿼리 최적화**: N+1 쿼리 문제 방지, 필요한 필드만 조회
- **데이터 아카이빙**: 오래된 문의 데이터는 별도 컬렉션으로 아카이빙 (선택)

#### 15.2.4 모니터링 및 대응

- **기본 모니터링**: Vercel Analytics 및 Supabase 기본 모니터링 활용
- **자동 스케일링**: Vercel의 자동 스케일링 기능 활용
- **백업 전략**: Supabase 자동 백업 설정 (일일 백업)
- **재해 복구 계획**: 장애 발생 시 빠른 복구를 위한 계획 수립

### 15.3 개발 가이드라인

- 컴포넌트는 재사용 가능하도록 설계
- 타입 안정성 확보 (TypeScript strict mode)
- 코드 리뷰 및 테스트 작성 권장

---

**문서 버전**: 1.0  
**작성일**: 2025-01-XX  
**최종 수정일**: 2025-01-XX

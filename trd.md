# HRD코리아 랜딩페이지 TRD (Technical Requirements Document)

## 1. 문서 개요

### 1.1 문서 목적

본 문서는 HRD코리아 랜딩페이지 프로젝트의 기술적 구현 요구사항을 정의합니다. PRD(Product Requirements Document)에서 정의된 기능 요구사항을 실제 구현 가능한 기술적 세부사항으로 변환합니다.

### 1.2 참조 문서

- PRD (Product Requirements Document): `prd.md`
- Next.js 공식 문서: https://nextjs.org/docs
- Prisma 공식 문서: https://www.prisma.io/docs
- shadcn/ui 문서: https://ui.shadcn.com

### 1.3 기술 스택 요약

- **프론트엔드**: Next.js 15+ (App Router), React 19, TypeScript
- **스타일링**: Tailwind CSS 4
- **UI 컴포넌트**: shadcn/ui
- **백엔드**: Next.js API Routes (Server Actions)
- **ORM**: Prisma 6+
- **데이터베이스**: PostgreSQL (Supabase 또는 다른 PostgreSQL 호스팅)
- **배포**: Vercel
- **분석**: Vercel Analytics

---

## 2. 프로젝트 구조

### 2.1 디렉토리 구조

```
hrd-korea-landing/
├── app/                          # Next.js App Router
│   ├── (landing)/               # 랜딩페이지 그룹
│   │   └── page.tsx             # 메인 랜딩페이지
│   ├── admin/                   # 관리자 페이지
│   │   ├── layout.tsx           # 관리자 레이아웃
│   │   ├── sections/            # 섹션 관리
│   │   ├── menus/               # 메뉴 관리
│   │   ├── inquiries/           # 문의 관리
│   │   └── faqs/                # Q&A 관리
│   ├── api/                     # API Routes
│   │   ├── sections/            # 섹션 API
│   │   ├── menus/               # 메뉴 API
│   │   ├── inquiries/           # 문의 API
│   │   └── faqs/                # Q&A API
│   ├── layout.tsx               # 루트 레이아웃
│   └── globals.css              # 전역 스타일
├── components/                  # React 컴포넌트
│   ├── sections/               # 섹션 컴포넌트
│   │   ├── base/               # 공통 섹션 컴포넌트
│   │   │   ├── SectionBase.tsx
│   │   │   ├── SectionTypes.ts
│   │   │   └── SectionRenderer.tsx
│   │   ├── image/               # 이미지 섹션
│   │   │   ├── ImageSection.tsx
│   │   │   └── imageSectionSchema.ts
│   │   ├── card/                # 카드 섹션
│   │   │   ├── CardSection.tsx
│   │   │   └── cardSectionSchema.ts
│   │   ├── slider/              # 슬라이드 섹션
│   │   │   ├── SliderSection.tsx
│   │   │   └── sliderSectionSchema.ts
│   │   ├── faq/                 # FAQ 섹션
│   │   │   ├── FAQSection.tsx
│   │   │   └── faqSectionSchema.ts
│   │   └── review/              # 후기 섹션 (추후)
│   │       ├── ReviewSection.tsx
│   │       └── reviewSectionSchema.ts
│   ├── layout/                  # 레이아웃 컴포넌트
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── Navigation.tsx
│   ├── forms/                   # 폼 컴포넌트
│   │   └── InquiryForm.tsx
│   └── ui/                      # shadcn/ui 컴포넌트
│       ├── button.tsx
│       ├── input.tsx
│       ├── card.tsx
│       └── ...
├── lib/                         # 유틸리티 및 라이브러리
│   ├── prisma.ts                # Prisma Client 인스턴스
│   ├── validations/             # Zod 스키마
│   │   ├── section.ts
│   │   ├── inquiry.ts
│   │   └── faq.ts
│   └── utils.ts                 # 공통 유틸리티
├── prisma/                      # Prisma 설정
│   ├── schema.prisma            # Prisma 스키마
│   └── seed.ts                  # 시드 데이터
├── public/                      # 정적 파일
│   ├── images/                  # 이미지 파일
│   └── favicon.ico
├── types/                       # TypeScript 타입 정의
│   └── index.ts
├── .env.local                   # 환경 변수 (로컬)
├── .env.example                 # 환경 변수 예시
├── next.config.js               # Next.js 설정
├── tailwind.config.ts           # Tailwind CSS 설정
├── tsconfig.json                # TypeScript 설정
└── package.json                 # 의존성 관리
```

### 2.2 주요 파일 설명

**app/layout.tsx**: 루트 레이아웃, Vercel Analytics 설정 포함
**app/(landing)/page.tsx**: 메인 랜딩페이지, 섹션 렌더링
**components/sections/SectionRenderer.tsx**: 섹션 타입에 따른 동적 렌더링
**lib/prisma.ts**: Prisma Client 싱글톤 인스턴스
**prisma/schema.prisma**: 데이터베이스 스키마 정의

---

## 3. 데이터베이스 설계

### 3.1 Prisma Schema 설정

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Section {
  id          String   @id @default(uuid())
  type        String   // "image" | "card" | "slider" | "review" | "faq"
  order       Int      // 섹션 순서
  title       String?  // 섹션 제목 (선택)
  config      Json     // 섹션별 설정 (타입에 따라 다름)
  isVisible   Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([order, isVisible])
  @@index([type, isVisible])
  @@map("sections")
}

model Menu {
  id          String   @id @default(uuid())
  label       String   // 메뉴 표시명
  anchor      String   // 앵커 ID (섹션 ID와 연결)
  order       Int      // 메뉴 순서
  isVisible   Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([order, isVisible])
  @@map("menus")
}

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

  @@index([createdAt])
  @@index([status])
  @@map("inquiries")
}

model FAQ {
  id          String   @id @default(uuid())
  question    String   // 질문
  answer      String   // 답변
  category    String?  // 카테고리 (선택)
  order       Int      // 표시 순서
  isVisible   Boolean  @default(true)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([category, order, isVisible])
  @@map("faqs")
}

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

  @@index([isApproved, isVisible])
  @@index([rating])
  @@map("reviews")
}

model Config {
  id          String   @id @default(uuid())
  key         String   @unique
  value       Json
  updatedAt   DateTime @updatedAt

  @@map("configs")
}
```

### 3.2 Prisma Client 설정

```typescript
// lib/prisma.ts

import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log:
      process.env.NODE_ENV === "development"
        ? ["query", "error", "warn"]
        : ["error"],
  });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

### 3.3 데이터베이스 연결

**환경 변수 설정 (.env.local):**

```env
# Supabase 사용 시 (Connection Pooling 권장)
DATABASE_URL="postgresql://postgres:[YOUR-PASSWORD]@[PROJECT-REF].supabase.co:5432/postgres?pgbouncer=true&connection_limit=1"

# 또는 일반 PostgreSQL
DATABASE_URL="postgresql://username:password@localhost:5432/hrd-korea?schema=public"
```

**PostgreSQL 데이터베이스 설정:**

**Supabase 사용 시:**
- Supabase에서 프로젝트 생성
- Settings → Database → Connection string 복사
- Connection Pooling URL 사용 권장 (서버리스 환경 최적화)
- `[YOUR-PASSWORD]`를 실제 데이터베이스 비밀번호로 변경

**로컬 PostgreSQL 사용 시:**
- PostgreSQL 설치 및 데이터베이스 생성
- 연결 문자열 형식: `postgresql://username:password@host:port/database?schema=public`

---

## 4. Next.js App Router 구조

### 4.1 루트 레이아웃

```typescript
// app/layout.tsx

import type { Metadata } from "next";
import { Inter } from "next/font/google";
import { Analytics } from "@vercel/analytics/react";
import "./globals.css";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "HRD코리아 - 기업 의무교육 전문",
  description: "기업 대상 의무교육을 소개하고 문의를 받는 랜딩페이지",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ko">
      <body className={inter.className}>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

### 4.2 메인 랜딩페이지

```typescript
// app/(landing)/page.tsx

import { prisma } from "@/lib/prisma";
import { SectionRenderer } from "@/components/sections/SectionRenderer";
import { Header } from "@/components/layout/Header";
import { Footer } from "@/components/layout/Footer";

export const revalidate = 3600; // ISR: 1시간마다 재생성

async function getSections() {
  const sections = await prisma.section.findMany({
    where: { isVisible: true },
    orderBy: { order: "asc" },
  });
  return sections;
}

async function getMenus() {
  const menus = await prisma.menu.findMany({
    where: { isVisible: true },
    orderBy: { order: "asc" },
  });
  return menus;
}

export default async function LandingPage() {
  const [sections, menus] = await Promise.all([getSections(), getMenus()]);

  return (
    <>
      <Header menus={menus} />
      <main>
        {sections.map((section) => (
          <SectionRenderer key={section.id} section={section} />
        ))}
      </main>
      <Footer />
    </>
  );
}
```

### 4.3 API Routes 구조

**섹션 조회 API:**

```typescript
// app/api/sections/route.ts

import { NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";

export async function GET() {
  try {
    const sections = await prisma.section.findMany({
      where: { isVisible: true },
      orderBy: { order: "asc" },
    });
    return NextResponse.json(sections);
  } catch (error) {
    return NextResponse.json(
      { error: "Failed to fetch sections" },
      { status: 500 }
    );
  }
}
```

**문의 제출 API:**

```typescript
// app/api/inquiries/route.ts

import { NextResponse } from "next/server";
import { prisma } from "@/lib/prisma";
import { inquirySchema } from "@/lib/validations/inquiry";
import { track } from "@vercel/analytics";

export async function POST(request: Request) {
  try {
    const body = await request.json();
    const validatedData = inquirySchema.parse(body);

    const inquiry = await prisma.inquiry.create({
      data: validatedData,
    });

    // Vercel Analytics 이벤트 추적
    track("inquiry_submit", {
      company: inquiry.company,
    });

    return NextResponse.json(inquiry, { status: 201 });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        { error: "Validation error", details: error.errors },
        { status: 400 }
      );
    }
    return NextResponse.json(
      { error: "Failed to create inquiry" },
      { status: 500 }
    );
  }
}
```

---

## 5. 섹션 시스템 구현

### 5.1 섹션 타입 정의

```typescript
// components/sections/base/SectionTypes.ts

import { z } from "zod";
import { Section } from "@prisma/client";

export interface SectionComponentProps {
  section: Section;
  config: SectionConfig;
}

export interface SectionConfigFormProps {
  config: SectionConfig;
  onChange: (config: SectionConfig) => void;
}

export interface SectionTypeDefinition {
  type: string;
  label: string;
  component: React.ComponentType<SectionComponentProps>;
  configForm: React.ComponentType<SectionConfigFormProps>;
  schema: z.ZodSchema;
  defaultConfig: SectionConfig;
}

export type SectionConfig = Record<string, any>;
```

### 5.2 섹션 레지스트리

```typescript
// components/sections/SectionRegistry.ts

import { SectionTypeDefinition } from "./base/SectionTypes";
import { ImageSection } from "./image/ImageSection";
import { CardSection } from "./card/CardSection";
import { SliderSection } from "./slider/SliderSection";
import { FAQSection } from "./faq/FAQSection";

class SectionRegistry {
  private registry: Map<string, SectionTypeDefinition> = new Map();

  register(definition: SectionTypeDefinition) {
    this.registry.set(definition.type, definition);
  }

  get(type: string): SectionTypeDefinition | undefined {
    return this.registry.get(type);
  }

  getAll(): SectionTypeDefinition[] {
    return Array.from(this.registry.values());
  }
}

export const sectionRegistry = new SectionRegistry();

// 섹션 타입 등록
sectionRegistry.register({
  type: "image",
  label: "사진 섹션",
  component: ImageSection,
  configForm: ImageSectionConfig,
  schema: imageSectionSchema,
  defaultConfig: { images: [], layout: "single" },
});

// ... 기타 섹션 타입 등록
```

### 5.3 섹션 렌더러

```typescript
// components/sections/SectionRenderer.tsx

"use client";

import { sectionRegistry } from "./SectionRegistry";
import { Section } from "@prisma/client";
import { SectionBase } from "./base/SectionBase";

export function SectionRenderer({ section }: { section: Section }) {
  const definition = sectionRegistry.get(section.type);

  if (!definition) {
    console.error(`Unknown section type: ${section.type}`);
    return null;
  }

  const Component = definition.component;
  const config = section.config as Record<string, any>;

  return (
    <SectionBase section={section}>
      <Component section={section} config={config} />
    </SectionBase>
  );
}
```

### 5.4 이미지 섹션 구현 예시

```typescript
// components/sections/image/ImageSection.tsx

"use client";

import Image from "next/image";
import { SectionComponentProps } from "../base/SectionTypes";
import { imageSectionSchema } from "./imageSectionSchema";
import { track } from "@vercel/analytics";
import { useEffect } from "react";

export function ImageSection({ section, config }: SectionComponentProps) {
  const validatedConfig = imageSectionSchema.parse(config);

  useEffect(() => {
    // 섹션 조회 이벤트 추적
    track("section_view", {
      sectionType: section.type,
      sectionId: section.id,
    });
  }, [section]);

  return (
    <div className={`image-section layout-${validatedConfig.layout}`}>
      {validatedConfig.images.map((image, index) => (
        <div key={index} className="image-item">
          <Image
            src={image.url}
            alt={image.alt}
            width={800}
            height={600}
            priority={index === 0}
          />
          {image.caption && <p>{image.caption}</p>}
        </div>
      ))}
    </div>
  );
}
```

```typescript
// components/sections/image/imageSectionSchema.ts

import { z } from "zod";

export const imageSectionSchema = z.object({
  images: z.array(
    z.object({
      url: z.string().url(),
      alt: z.string(),
      caption: z.string().optional(),
      link: z.string().url().optional(),
    })
  ),
  layout: z.enum(["single", "grid", "fullwidth"]),
  columns: z.number().min(1).max(4).optional(),
  spacing: z.enum(["small", "medium", "large"]).optional(),
});

export type ImageSectionConfig = z.infer<typeof imageSectionSchema>;
```

---

## 6. 관리자 페이지 구현

### 6.1 관리자 레이아웃

```typescript
// app/admin/layout.tsx

import { redirect } from "next/navigation";
import { AdminNav } from "@/components/admin/AdminNav";

async function checkAuth() {
  // 관리자 인증 로직
  // 세션 또는 JWT 토큰 확인
  const isAuthenticated = false; // 실제 인증 로직 구현 필요

  if (!isAuthenticated) {
    redirect("/admin/login");
  }
}

export default async function AdminLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  await checkAuth();

  return (
    <div className="admin-layout">
      <AdminNav />
      <main className="admin-content">{children}</main>
    </div>
  );
}
```

### 6.2 섹션 관리 페이지

```typescript
// app/admin/sections/page.tsx

"use client";

import { useState, useEffect } from "react";
import { prisma } from "@/lib/prisma";
import { SectionList } from "@/components/admin/sections/SectionList";
import { SectionEditor } from "@/components/admin/sections/SectionEditor";
import { DragDropContext, Droppable, Draggable } from "@hello-pangea/dnd";

export default function SectionsPage() {
  const [sections, setSections] = useState([]);
  const [selectedSection, setSelectedSection] = useState(null);

  useEffect(() => {
    fetchSections();
  }, []);

  const fetchSections = async () => {
    const res = await fetch("/api/sections");
    const data = await res.json();
    setSections(data);
  };

  const handleDragEnd = async (result: any) => {
    if (!result.destination) return;

    const items = Array.from(sections);
    const [reorderedItem] = items.splice(result.source.index, 1);
    items.splice(result.destination.index, 0, reorderedItem);

    // 순서 업데이트
    const updates = items.map((item, index) => ({
      id: item.id,
      order: index,
    }));

    await fetch("/api/sections/reorder", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ sections: updates }),
    });

    setSections(items);
  };

  return (
    <div className="sections-admin">
      <DragDropContext onDragEnd={handleDragEnd}>
        <Droppable droppableId="sections">
          {(provided) => (
            <div {...provided.droppableProps} ref={provided.innerRef}>
              {sections.map((section, index) => (
                <Draggable
                  key={section.id}
                  draggableId={section.id}
                  index={index}>
                  {(provided) => (
                    <div
                      ref={provided.innerRef}
                      {...provided.draggableProps}
                      {...provided.dragHandleProps}>
                      <SectionList
                        section={section}
                        onSelect={setSelectedSection}
                      />
                    </div>
                  )}
                </Draggable>
              ))}
              {provided.placeholder}
            </div>
          )}
        </Droppable>
      </DragDropContext>

      {selectedSection && (
        <SectionEditor
          section={selectedSection}
          onSave={fetchSections}
          onClose={() => setSelectedSection(null)}
        />
      )}
    </div>
  );
}
```

---

## 7. 보안 구현

### 7.1 API Route 보안

```typescript
// lib/auth.ts

import { NextRequest } from "next/server";
import { cookies } from "next/headers";

export async function verifyAdmin(request: NextRequest) {
  const cookieStore = await cookies();
  const sessionToken = cookieStore.get("admin_session")?.value;

  if (!sessionToken) {
    return false;
  }

  // 세션 검증 로직
  // JWT 검증 또는 데이터베이스 세션 확인
  return true;
}

export async function requireAdmin(request: NextRequest) {
  const isAuthenticated = await verifyAdmin(request);

  if (!isAuthenticated) {
    throw new Error("Unauthorized");
  }
}
```

### 7.2 Rate Limiting

```typescript
// lib/rate-limit.ts

import { NextRequest } from "next/server";

const rateLimitMap = new Map<string, { count: number; resetTime: number }>();

export function rateLimit(
  request: NextRequest,
  limit: number = 50,
  windowMs: number = 1000
): boolean {
  const ip = request.ip || "unknown";
  const now = Date.now();

  const record = rateLimitMap.get(ip);

  if (!record || now > record.resetTime) {
    rateLimitMap.set(ip, { count: 1, resetTime: now + windowMs });
    return true;
  }

  if (record.count >= limit) {
    return false;
  }

  record.count++;
  return true;
}
```

### 7.3 입력값 검증

```typescript
// lib/validations/inquiry.ts

import { z } from "zod";

export const inquirySchema = z.object({
  name: z.string().min(1).max(100),
  company: z.string().min(1).max(200),
  phone: z.string().regex(/^[0-9-]+$/),
  email: z.string().email(),
  content: z.string().min(10).max(2000),
});

export type InquiryInput = z.infer<typeof inquirySchema>;
```

---

## 8. 성능 최적화

### 8.1 이미지 최적화

```typescript
// next.config.js

/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    domains: ["your-image-domain.com"],
    formats: ["image/avif", "image/webp"],
  },
  experimental: {
    optimizePackageImports: ["@radix-ui/react-icons"],
  },
};

module.exports = nextConfig;
```

### 8.2 ISR (Incremental Static Regeneration)

```typescript
// app/(landing)/page.tsx

export const revalidate = 3600; // 1시간마다 재생성

// 또는 특정 조건에서 재검증
export async function generateStaticParams() {
  // 정적 경로 생성
  return [];
}
```

### 8.3 코드 스플리팅

```typescript
// 동적 import 사용
import dynamic from "next/dynamic";

const AdminSectionEditor = dynamic(
  () => import("@/components/admin/SectionEditor"),
  { ssr: false }
);
```

---

## 9. Vercel Analytics 통합

### 9.1 설치 및 설정

```bash
npm install @vercel/analytics
```

```typescript
// app/layout.tsx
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

### 9.2 이벤트 추적

```typescript
// lib/analytics.ts

import { track } from "@vercel/analytics";

export const analytics = {
  trackInquirySubmit: (company: string) => {
    track("inquiry_submit", { company });
  },

  trackSectionView: (sectionType: string, sectionId: string) => {
    track("section_view", { sectionType, sectionId });
  },

  trackMenuClick: (menuLabel: string, anchor: string) => {
    track("menu_click", { menuLabel, anchor });
  },
};
```

---

## 10. 배포 전략

### 10.1 Vercel 배포 설정

**vercel.json:**

```json
{
  "buildCommand": "prisma generate && next build",
  "framework": "nextjs",
  "regions": ["icn1"],
  "env": {
    "DATABASE_URL": "@database_url"
  }
}
```

### 10.2 환경 변수 설정

Vercel 대시보드에서 설정:

- `DATABASE_URL`: PostgreSQL 연결 문자열 (Supabase의 경우 Connection Pooling URL 사용 권장)
- `NEXTAUTH_SECRET`: 관리자 인증용 시크릿 (선택)
- `ADMIN_PASSWORD`: 관리자 비밀번호 해시 (선택)

### 10.3 데이터베이스 마이그레이션

```bash
# 로컬에서 스키마 푸시
npx prisma db push

# 프로덕션 배포 시 자동 실행
# Vercel Build Command에 포함
```

---

## 11. 테스트 전략

### 11.1 단위 테스트

```typescript
// __tests__/components/ImageSection.test.tsx

import { render, screen } from "@testing-library/react";
import { ImageSection } from "@/components/sections/image/ImageSection";

describe("ImageSection", () => {
  it("renders images correctly", () => {
    const section = { id: "1", type: "image" };
    const config = {
      images: [{ url: "/test.jpg", alt: "Test" }],
      layout: "single",
    };

    render(<ImageSection section={section} config={config} />);
    expect(screen.getByAltText("Test")).toBeInTheDocument();
  });
});
```

### 11.2 통합 테스트

```typescript
// __tests__/api/inquiries.test.ts

import { POST } from "@/app/api/inquiries/route";

describe("POST /api/inquiries", () => {
  it("creates inquiry successfully", async () => {
    const request = new Request("http://localhost/api/inquiries", {
      method: "POST",
      body: JSON.stringify({
        name: "Test User",
        company: "Test Company",
        phone: "010-1234-5678",
        email: "test@example.com",
        content: "Test inquiry content",
      }),
    });

    const response = await POST(request);
    expect(response.status).toBe(201);
  });
});
```

---

## 12. 모니터링 및 로깅

### 12.1 에러 추적

```typescript
// lib/error-handler.ts

export function logError(error: Error, context?: Record<string, any>) {
  console.error("Error:", error.message, context);

  // Vercel Logs 또는 Sentry로 전송
  if (process.env.NODE_ENV === "production") {
    // Sentry.captureException(error, { extra: context })
  }
}
```

### 12.2 성능 모니터링

```typescript
// lib/performance.ts

export function measurePerformance(name: string, fn: () => Promise<any>) {
  return async (...args: any[]) => {
    const start = performance.now();
    try {
      const result = await fn(...args);
      const duration = performance.now() - start;
      console.log(`[Performance] ${name}: ${duration}ms`);
      return result;
    } catch (error) {
      const duration = performance.now() - start;
      console.error(`[Performance] ${name} failed after ${duration}ms:`, error);
      throw error;
    }
  };
}
```

---

## 13. 개발 가이드라인

### 13.1 코드 스타일

- **TypeScript**: strict mode 사용
- **ESLint**: Next.js 기본 설정 + 커스텀 규칙
- **Prettier**: 코드 포맷팅 자동화
- **컴포넌트**: PascalCase로 명명
- **함수**: camelCase로 명명
- **상수**: UPPER_SNAKE_CASE로 명명

### 13.2 Git 워크플로우

- **브랜치 전략**: Git Flow
  - `main`: 프로덕션 브랜치
  - `develop`: 개발 브랜치
  - `feature/*`: 기능 개발 브랜치
  - `fix/*`: 버그 수정 브랜치

### 13.3 커밋 메시지 규칙

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포맷팅
refactor: 코드 리팩토링
test: 테스트 추가/수정
chore: 빌드 설정 변경
```

---

## 14. 참고 자료

### 14.1 공식 문서

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [shadcn/ui Documentation](https://ui.shadcn.com)
- [Vercel Analytics](https://vercel.com/docs/analytics)
- [Supabase Documentation](https://supabase.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

### 14.2 유용한 라이브러리

- **@hello-pangea/dnd**: 드래그 앤 드롭
- **zod**: 스키마 검증
- **react-hook-form**: 폼 관리
- **@radix-ui/react-\***: UI 컴포넌트 기반

---

**문서 버전**: 1.0  
**작성일**: 2025-01-XX  
**최종 수정일**: 2025-01-XX

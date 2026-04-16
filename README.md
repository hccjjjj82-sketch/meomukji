# 🍽️ 뭐먹지? — 그룹 메뉴 추천 서비스

직장 팀원이 함께하는 점심·저녁·회식 메뉴 결정 고민을 AI가 해소해드려요.
**컨디션 체크인 + 회식 외교관 + 직급 가중치** 세 가지 축을 종합 분석해 그룹 최적 메뉴를 추천합니다.

---

## 🚀 로컬 개발 시작

```bash
# 1. 의존성 설치
npm install

# 2. 개발 서버 실행
npm run dev

# 3. 브라우저에서 확인
open http://localhost:3000
```

---

## 📁 프로젝트 구조

```
meomukji/
├── app/
│   ├── page.tsx              # 랜딩 페이지
│   ├── onboarding/page.tsx   # 프로필 설정 (3단계)
│   ├── home/page.tsx         # 홈 대시보드
│   ├── dining-type/page.tsx  # 회식 유형 선택 (6종)
│   ├── checkin/page.tsx      # 컨디션 체크인
│   ├── result/page.tsx       # AI 추천 결과
│   ├── vote/page.tsx         # 그룹 투표
│   ├── layout.tsx            # 루트 레이아웃
│   └── globals.css           # 글로벌 스타일
├── public/
│   └── manifest.json         # PWA 매니페스트
├── vercel.json               # Vercel 배포 설정
└── package.json
```

---

## 🌐 GitHub + Vercel 배포 방법

### Step 1 — GitHub 레포 생성 및 푸시

```bash
cd meomukji

# Git 초기화
git init
git add .
git commit -m "feat: 뭐먹지 초기 프로젝트 세팅"

# GitHub에서 새 레포 생성 후 (예: meomukji)
git remote add origin https://github.com/YOUR_USERNAME/meomukji.git
git branch -M main
git push -u origin main
```

### Step 2 — Vercel 연동

1. [vercel.com](https://vercel.com) 접속 → **New Project**
2. GitHub 레포 `meomukji` 선택
3. Framework: **Next.js** (자동 감지됨)
4. **Deploy** 클릭

> 이후 `main` 브랜치에 `git push`할 때마다 자동 배포됩니다.

### Step 3 — 환경변수 설정 (추후 백엔드 연동 시)

Vercel 대시보드 → Settings → Environment Variables

```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
ANTHROPIC_API_KEY=your_claude_api_key
NEXT_PUBLIC_KAKAO_MAP_KEY=your_kakao_map_key
```

---

## 🛠️ 기술 스택

| 영역 | 기술 |
|------|------|
| 프론트엔드 | Next.js 14 (App Router) |
| 스타일링 | Tailwind CSS |
| 배포 | Vercel |
| 백엔드/DB (예정) | Supabase (PostgreSQL + Realtime) |
| AI 추천 (예정) | Claude API (claude-sonnet-4-20250514) |
| 지도 (예정) | 카카오맵 API |
| 인증 (예정) | Supabase Auth + 카카오 OAuth |

---

## 🗺️ 개발 로드맵

### Phase 1 — MVP (현재, 4~6주)
- [x] 모바일 UI 전체 화면 구현
- [x] 회식 유형 선택 (6종)
- [x] 컨디션 체크인 (슬라이더 3개)
- [x] AI 추천 결과 화면
- [x] 그룹 투표 화면
- [ ] Supabase 연동 (프로필·그룹 저장)
- [ ] Claude API 실제 추천 엔진 연결
- [ ] 카카오 OAuth 로그인

### Phase 2 — 소셜 & 피드백 (3~4주)
- [ ] 식사 후 리뷰 작성
- [ ] 카카오맵 식당 연동
- [ ] Supabase Realtime 체크인 현황

### Phase 3 — 개인화 고도화 (3~4주)
- [ ] 취향 분석 리포트
- [ ] 커스텀 직급 가중치
- [ ] 그룹 추천 학습 루프

---

## 📱 화면 구성 (PRD v2.0 기반)

| 화면 | 경로 |
|------|------|
| 랜딩·스플래시 | `/` |
| 온보딩·프로필 | `/onboarding` |
| 홈 대시보드 | `/home` |
| 회식 유형 선택 | `/dining-type` |
| 컨디션 체크인 | `/checkin` |
| AI 추천 결과 | `/result` |
| 그룹 투표 | `/vote` |

---

## 📄 라이선스

MIT

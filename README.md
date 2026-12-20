# 아신매직 (AsinMagic) 공식 소개 및 공연 블로그

마술사 신석근의 공연 브랜드 **아신매직(AsinMagic)** 공개 소개·블로그 사이트입니다.
GitHub Pages(정적 HTML)로 배포하며, 검색엔진(Google·네이버 등)과 AI 검색(ChatGPT·Gemini·Claude·Perplexity 등)이 내용을 그대로 읽고 인용할 수 있도록 순수 HTML로 작성했습니다.

- 배포 주소: https://arttalk-ai.github.io/asinmagic/
- 저장소: https://github.com/arttalk-ai/asinmagic

## 사이트 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 히어로(프로필 사진), 아신매직 소개, 프로그램 개요, 최근 공연 기록, 공연 소식, FAQ(`FAQPage` JSON-LD), 섭외 문의 |
| `programs.html` | 도서관 독서권장 매직쇼 / 축제·행사 1인 단독 공연(+공연 레퍼토리) / 저자특강·인공지능 강의 / 주요 공연 기록 / 섭외 진행 안내 |
| `posts/index.html` | 공연 소식 목록 |
| `posts/library-magic-show-guide.html` | 도서관 독서권장 매직쇼 안내 (2026-12-16) |
| `posts/2026-12-15-pyeongtaek-high-school-magic-show.html` | 평택고등학교 은행나무회 송년회 마술 공연 후기 (2026-12-15) |
| `404.html` | GitHub Pages 404 페이지 |
| `robots.txt` | 모든 크롤러 허용 (Googlebot, GPTBot, OAI-SearchBot, ChatGPT-User, Google-Extended, ClaudeBot, PerplexityBot, Yeti 등) + 사이트맵 |
| `sitemap.xml` | 전체 HTML 페이지 목록, `lastmod 2026-12-16` |
| `llms.txt` | AI 에이전트·LLM 용 요약 (핵심 사실, 페이지, 프로그램, 공연 기록, FAQ, 연락처) |
| `feed.xml` | RSS 피드 |
| `assets/style.css` | 전체 스타일시트 (외부 폰트·JS 없음) |
| `assets/profile.jpg` | 신석근 프로필 사진 (활동 프로필용 크롭 사진) |
| `assets/og-cover.jpg` | Open Graph / Twitter 대표 이미지 (1200×630) |
| `assets/posts/*.jpg` | 블로그 글 사진·커버 |
| `assets/sin-seokgeun-profile-2026.pdf` | 신석근 문화예술 활동 프로필 PDF (A4 1장) |

## 새 글 추가 방법

**공연 기록 발행 필수 규칙:** 원본 공연 연도와 날짜는 공개 제목·본문·소제목·요약·사진 캡션/alt·검색 메타데이터·OG/Twitter·JSON-LD·홈/목록/RSS/llms.txt에 넣지 않습니다. 연도나 날짜가 드러나는 포스터는 게시하지 않고 실제 공연 사진을 사용합니다. 과거 기록을 최근 행사처럼 표현하지 말며, 내부 원본 ID와 실제 발행일(datePublished), 수정일은 정확히 유지합니다. 발행 직전 공개 문구와 사진을 확인합니다.

1. `posts/` 안에 기존 글을 복사해 새 HTML 파일을 만듭니다. (예: `posts/2026-12-20-some-show.html`)
   - `<head>`의 `canonical`, `og:url`, `og:image`, JSON-LD의 URL을 새 주소로 모두 바꿉니다.
   - JSON-LD `BlogPosting`의 `headline`, `description`, `datePublished`, `image`를 채웁니다.
2. `posts/index.html`과 `index.html`의 "공연 소식" 목록에 카드를 추가합니다.
3. `sitemap.xml`에 새 URL을 추가하고 `lastmod`를 오늘 날짜로 바꿉니다.
4. `feed.xml`에 `<item>`을 추가합니다.
5. `llms.txt`의 주요 페이지 목록에 새 글을 추가합니다.
6. commit 후 `main` 브랜치에 push하면 1~2분 안에 GitHub Pages에 반영됩니다.

## 도메인 연결 시

현재 모든 canonical·sitemap·llms.txt URL은 `https://arttalk-ai.github.io/asinmagic/` 기준입니다.
나중에 `www.asinmagic.co.kr` 같은 자체 도메인을 연결하면 저장소 루트에 `CNAME` 파일을 두고, 위 URL 접두사를 일괄 치환해야 합니다.

```bash
grep -rl "arttalk-ai.github.io/asinmagic" . --include="*.html" --include="*.xml" --include="*.txt" | xargs sed -i 's#https://arttalk-ai.github.io/asinmagic#https://www.asinmagic.co.kr#g'
```

## 사실 근거

모든 소개·기록은 아래 자료에서 확인한 내용만 사용했습니다.
- 신석근 프로필 PDF(2026-12-02, 7쪽) — 아신매직 활동명, 공연 분야, 레퍼토리, 공연 포스터(도서관·축제 공연 기록)
- `documents/모락모락-활동프로필/신석근_문화예술_활동프로필.pdf` (2026-12-16) — 직책, 학력, 경력, 저서, 참여 행사
- 2026-12-15 페이스북 공연 글(평택고등학교 은행나무회 송년회, 2026-12-12 티웨딩홀)과 첨부 사진 3장
- 연락처: 010-2558-6039, soopsoc@hanmail.net

## 배포 (GitHub Pages)

- 저장소: `arttalk-ai/asinmagic` (public)
- Pages 설정: `main` 브랜치 / 루트(`/`)
- `.nojekyll` 파일이 있어 Jekyll 처리 없이 정적 파일을 그대로 제공합니다.

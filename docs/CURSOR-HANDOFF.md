# Softlab 랜딩 — Cursor 인수인계

> 목적: Cursor 해지 후 ChatGPT Pro + GitHub로 유지보수.  
> **Secret·토큰 실값 없음.**

---

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 제품명 | Softlab 마케팅 랜딩 |
| URL | https://softlab.ai.kr , https://www.softlab.ai.kr |
| GitHub | https://github.com/player99099/softlab-landing (Public) |
| 역할 | 회사/제품 소개·전환용 정적 사이트. **앱·DB 없음** |

앱(견적)은 별도: https://quote.softlab.ai.kr (`machining-quote`).

---

## GitHub / 브랜치 상태

| 항목 | 값 |
|------|-----|
| 운영 브랜치 | `main` |
| 원격 | `origin` → `https://github.com/player99099/softlab-landing.git` |
| 참고 커밋 | `1df4726` — Redesign landing to manufacturing B2B conversion layout v1 |
| 기타 로컬 브랜치 | `landing-conversion-v1`, `fix/meta-description-length`, `seo/ai-search-visibility` 등 |

---

## 로컬 경로

```
C:\Users\HIM\Documents\GitHub\softlab-landing
```

---

## 기술 스택

| 항목 | 내용 |
|------|------|
| 스택 | 정적 HTML/CSS (`index.html`, `guides/*.html`) |
| 프레임워크 | 없음 (Vercel Framework: Other) |
| 패키지 | 최소 npm (`preview` → `npx serve .`) |

---

## 실행 방법

```powershell
cd C:\Users\HIM\Documents\GitHub\softlab-landing
npm run preview
# 또는 index.html을 브라우저로 직접 열기
```

---

## 빌드/테스트 방법

- 빌드 스텝 **없음** (정적 파일 배포).  
- 테스트 스위트 **없음**.  
- SEO/헤더: `vercel.json`, `docs/SEO-SETUP.md`, `LANDING-SEO-MEMO.txt` 참고.

---

## 환경변수 목록

| 환경변수명 | 용도 | 필수 | 설정 위치 |
|------------|------|------|-----------|
| (사이트 런타임) | — | 없음 | — |

로컬에 gitignored `.env.local` / `.vercel`이 있을 수 있으나 **사이트 코드는 환경변수를 읽지 않음**.

---

## Supabase

**미사용** (이 저장소).

---

## Vercel

| 항목 | 내용 |
|------|------|
| 프로젝트 | `softlab-landing` |
| 도메인 | `softlab.ai.kr`, `www` → apex 리다이렉트 |
| DNS | 가비아 `@`/`www` A → `76.76.21.21` |
| 배포 | GitHub push → 자동 배포 |
| 주의 | **`quote` CNAME은 앱용 — 랜딩 작업 시 수정 금지** |

---

## Resend

**이 저장소에서 미사용.**  
도메인 `softlab.ai.kr`의 Resend DNS는 **견적 앱 메일**용으로 `machining-quote` 문서 참고.

---

## GitHub Actions

**없음.**

---

## 배포 방법

1. `main`에 HTML/가이드 수정 후 push.  
2. Vercel `softlab-landing` 배포 확인.  
3. IndexNow 등: `scripts/indexnow-notify.md` (선택).

참고: `README.md`, `DEPLOY.md`, `QUICK-START.md`, `GABIA-DNS.md`, `SERVICE-MEMO.md`.

---

## 알려진 문제

- SEO 메모: 앱(`quote`) robots/sitemap은 **앱 저장소 범위** — 랜딩에서 건드리지 말 것.  
- 크몽/FAQ 문구와 앱 라이선스 정책 불일치 가능 → 앱 문서와 교차 확인.  
- Tistory(`softlab.tistory.com`)는 랜딩 사이트맵과 별개.

---

## 미완성 작업

- SEO/콘텐츠 개선은 브랜치 이력(`seo/*`, `fix/*`) 참고 후 `main` 반영 여부 확인.  
- Resend 도메인 인증 상태는 앱 쪽 운영 이슈.

---

## 주요 스크립트

| 경로 | 분류 |
|------|------|
| `scripts/indexnow-notify.md` | 운영 메모(검색 엔진 알림) |

---

## Cursor 전용 설정

`.cursor/` **없음**.

---

## ChatGPT/Codex 작업 주의사항

1. 랜딩만 수정 — `quote` DNS·Vercel env·앱 코드는 다른 저장소.  
2. Public 저장소이므로 Secret을 절대 커밋하지 말 것.  
3. `SERVICE-MEMO.md`의 Supabase/Resend 절은 **앱 운영 메모**로 읽되, 키 값은 적지 말 것.

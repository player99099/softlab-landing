# 검색·SEO 설정 가이드 (softlab-landing)

랜딩(`https://softlab.ai.kr`) 전용. 앱(`quote.softlab.ai.kr` / machining-quote)은 이 문서 범위 밖입니다.

## 1. 검색엔진 사이트 인증 (실 meta 값은 HTML에 넣지 않음)

인증 코드를 받으면 아래 **삽입 위치**에만 추가하세요. 저장소에는 placeholder 실값을 커밋하지 않는 것이 기본입니다.

### Google Search Console
1. https://search.google.com/search-console 에서 `https://softlab.ai.kr` 속성 추가
2. HTML 태그 인증을 선택하면 `content="...."` 값이 발급됨
3. `index.html` `<head>` 안, canonical 근처 주석 `SEARCH_CONSOLE_VERIFICATION` 위치에 한 줄 추가:
   ```html
   <meta name="google-site-verification" content="발급받은값">
   ```
4. 또는 루트에 구글 HTML 인증 파일을 업로드해도 됨

### Bing Webmaster Tools
1. https://www.bing.com/webmasters
2. 사이트 추가 후 메타태그 또는 `BingSiteAuth.xml` 파일 방식
3. 메타 사용 시 동일하게 `SEARCH_CONSOLE_VERIFICATION` 주석 구역에 추가

### 네이버 서치어드바이저
1. https://searchadvisor.naver.com
2. 사이트 등록 후 인증 메타 또는 HTML 파일
3. 메타 예: `<meta name="naver-site-verification" content="발급받은값">`
4. 삽입 위치는 동일 주석 구역

## 2. IndexNow

- 키 파일(루트): `8f3a2c1b9e7d4a6f8c2b1d0e9f7a5c3b.txt` (내용 = 키 문자열)
- 공개 URL: `https://softlab.ai.kr/8f3a2c1b9e7d4a6f8c2b1d0e9f7a5c3b.txt`
- Bing Webmaster에서 IndexNow 키를 등록한 뒤, URL 변경 시 알림 API를 호출하면 됩니다.
- 알림 예시(배포 후 사용자 실행):

```powershell
$key = "8f3a2c1b9e7d4a6f8c2b1d0e9f7a5c3b"
$body = @{
  host = "softlab.ai.kr"
  key = $key
  keyLocation = "https://softlab.ai.kr/$key.txt"
  urlList = @(
    "https://softlab.ai.kr/",
    "https://softlab.ai.kr/guides/",
    "https://softlab.ai.kr/sitemap.xml"
  )
} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "https://api.indexnow.org/indexnow" -ContentType "application/json; charset=utf-8" -Body $body
```

## 3. Sitemap / robots

- Sitemap: `https://softlab.ai.kr/sitemap.xml`
- robots.txt: `https://softlab.ai.kr/robots.txt`
- GSC·Bing·네이버에 sitemap URL을 제출하세요.

## 4. 범위 밖 TODO (앱 — 수정하지 않음)

- `https://quote.softlab.ai.kr/robots.txt` 404 등 앱 SEO는 machining-quote 별도 작업
- 이 랜딩 작업에서 앱 Vercel·코드·환경변수를 건드리지 말 것

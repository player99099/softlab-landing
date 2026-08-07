# IndexNow 알림 (softlab-landing)

키 파일: 저장소 루트 `8f3a2c1b9e7d4a6f8c2b1d0e9f7a5c3b.txt`  
공개 URL: https://softlab.ai.kr/8f3a2c1b9e7d4a6f8c2b1d0e9f7a5c3b.txt

IndexNow 키는 저장소에 이미 생성된 `8f3a2c1b9e7d4a6f8c2b1d0e9f7a5c3b`를 사용합니다. (별도 키 발급 불필요)

Production 배포 후 Bing Webmaster에 이 키를 등록하고, 아래 명령으로 IndexNow 제출을 실행합니다:

```powershell
$key = "8f3a2c1b9e7d4a6f8c2b1d0e9f7a5c3b"
$body = @{
  host = "softlab.ai.kr"
  key = $key
  keyLocation = "https://softlab.ai.kr/$key.txt"
  urlList = @(
    "https://softlab.ai.kr/",
    "https://softlab.ai.kr/guides/",
    "https://softlab.ai.kr/guides/cnc-quote-method.html",
    "https://softlab.ai.kr/guides/mct-cost-factors.html",
    "https://softlab.ai.kr/guides/why-quotes-differ.html",
    "https://softlab.ai.kr/guides/small-lot-pricing.html",
    "https://softlab.ai.kr/guides/cost-breakdown.html",
    "https://softlab.ai.kr/guides/excel-vs-program.html"
  )
} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "https://api.indexnow.org/indexnow" -ContentType "application/json; charset=utf-8" -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
```

상세: `docs/SEO-SETUP.md`

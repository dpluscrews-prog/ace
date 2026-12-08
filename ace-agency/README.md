# A.C.E. — Anomaly Control and Evaluation Agency

A.C.E. 세계관 소개 사이트의 입장 페이지입니다. 정문 검문소를 지나면 본부 로비(기관 포털)로 들어갑니다.

- `index.html` — 사이트 전체 (외부 빌드 없음, 단일 파일)
- `robots.txt`, `_headers`, `vercel.json` — 검색엔진 색인 차단

## 배포

빌드 과정이 없는 정적 사이트입니다.

- **GitHub Pages**: `.github/workflows/pages.yml`이 `main`에 push될 때마다 `ace-agency` 폴더를 배포합니다. 저장소 Settings → Pages → Source를 `GitHub Actions`로 설정해야 합니다. 주소: https://dpluscrews-prog.github.io/dpluscrews-personal/

- **Cloudflare Pages**: Framework preset `None`, Build command 비움, Build output directory `ace-agency`
- **Vercel**: Framework Preset `Other`, Root Directory `ace-agency`, Build Command 비움

`index.html` 끝에 `#lobby`를 붙이면 정문을 건너뛰고 로비로 바로 들어갑니다.

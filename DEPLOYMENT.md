# ASCEND 임시 배포 안내 — Cloudflare Workers Static Assets

Cloudflare의 현재 문서는 새 정적 HTML 사이트에 Workers Static Assets 사용을 안내합니다. 이 프로젝트는 프레임워크와 빌드 과정이 없는 정적 HTML이므로 Workers Static Assets 구성을 포함했습니다.

## 권장 배포: GitHub + Workers Builds

1. GitHub에서 새 저장소 `ascend-website`를 만듭니다.
2. 이 프로젝트의 모든 파일을 저장소 루트에 올립니다. `wrangler.jsonc`가 저장소 루트에 있고 사이트 파일은 `public/` 폴더 안에 있어야 합니다.
3. Cloudflare 대시보드 → Workers & Pages → Create application → GitHub를 선택합니다.
4. GitHub 계정을 연결하고 `ascend-website` 저장소를 선택합니다.
5. 빌드/배포 설정에서 빌드 명령은 비워 두고, 배포 명령은 `npx wrangler deploy`로 설정합니다. 프로젝트 루트의 `wrangler.jsonc`가 정적 자산 폴더를 `./public`으로 지정합니다.
6. 배포가 끝나면 Cloudflare가 제공하는 `*.workers.dev` 주소에서 사이트를 확인합니다.
7. 스테이징 동안 `public/index.html`의 `noindex,nofollow` 설정을 유지합니다.

## 로컬 테스트 및 CLI 배포 대안
Node.js가 설치되어 있다면 프로젝트 루트에서 다음 명령을 실행할 수 있습니다.

```bash
npx wrangler dev
```

배포하려면 Cloudflare 계정 인증 후:

```bash
npx wrangler deploy
```

## 비용 참고
Cloudflare Workers 문서상 정적 자산 요청은 무료이며 무제한입니다. 다만 나중에 글로벌 랭킹 API를 Worker 코드로 실행하면 Worker 요청 한도와 사용량 조건이 적용됩니다. 무료 요금제의 Worker 호출 한도는 현재 공식 제한 문서에서 확인해야 합니다.

## 최종 도메인 연결 전 체크리스트
- 독립 도메인 구매 및 Cloudflare에 연결
- HTTPS 인증서와 DNS 상태 확인
- canonical, Open Graph 주소, favicon 경로 확인
- robots.txt 및 sitemap.xml 실제 도메인 반영
- 검색 색인 설정을 `index,follow`로 전환
- 운영자 정보, 문의 이메일, 개인정보처리방침 및 이용약관 확정
- 게임물 등급분류 대상 여부 확인
- AdSense 심사와 개인정보/동의 요건 확인 후 광고 적용

## 글로벌 랭킹에 관한 중요 사항
현재 버전은 글로벌 랭킹을 구현하지 않았습니다. 전 세계 이용자 기록을 공유하려면 Worker API와 D1 데이터베이스, 점수 검증, rate limiting, 부정 기록 방지, 개인정보 처리 설계가 추가로 필요합니다. 이 배포본은 우선 사이트와 게임을 공개·검증하는 스테이징 버전입니다.

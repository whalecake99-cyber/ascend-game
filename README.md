# ASCEND 웹사이트 V1.2

## 프로젝트 구조
- `public/`: 실제 공개되는 정적 사이트 파일 (`index.html`, 아이콘, SEO 파일, OG 이미지)
- `wrangler.jsonc`: Cloudflare Workers Static Assets 설정
- `DEPLOYMENT.md`: 임시 공개 및 배포 절차
- `.gitignore`: 개발 환경 파일 제외 설정

## 로컬 미리보기
정적 사이트이므로 `public/index.html`을 브라우저에서 열어 기본 화면을 볼 수 있습니다. Cloudflare Workers 환경과 유사하게 로컬 테스트하려면 Node.js 설치 후 프로젝트 루트에서 `npx wrangler dev`를 실행하세요.

## 공개 전 필수 확인
1. `public/index.html`의 `YOUR-DOMAIN.example`을 최종 도메인으로 교체 (canonical, og:url, og:image).
2. `public/robots.txt`, `public/sitemap.xml`의 주소를 최종 도메인에 맞게 수정하고 robots에 sitemap 주소를 추가.
3. `public/index.html`의 `noindex,nofollow`를 최종 공개 시점에 `index,follow`로 변경.
4. 서비스 소개/개인정보처리방침/이용약관/문의하기의 `[대괄호]`를 실제 운영자 정보로 교체하고 운영 방식에 맞게 법률 검토.
5. 호스팅 사업자 및 접속 로그의 실제 처리 항목·목적·보유 기간·국외 이전 여부를 개인정보처리방침에 반영.
6. 게임물 등급분류 대상 여부를 담당 기관에 확인.
7. 광고는 승인, 정책 및 개인정보·동의 설정을 확인한 뒤에만 삽입.
8. AdSense 승인 후 Google이 제공한 정확한 publisher 행만 `public/ads.txt`에 게시.

## 현재 기능의 한계
- 현재는 정적 프론트엔드 버전이며 외부 API/데이터베이스가 없습니다.
- 최고 기록과 프로필은 브라우저 LocalStorage에 저장됩니다.
- 랭킹은 샘플 데이터와 해당 기기의 기록을 보여주는 데모입니다. 실제 글로벌 랭킹은 Worker API, D1 데이터베이스, 점수 검증, 요청 제한 및 악용 방지 기능을 별도 구현해야 합니다.
- 실제 광고 코드는 포함되어 있지 않습니다. `public/index.html`의 `<!-- AD_SLOT -->` 위치에 승인 후 추가할 자리만 마련되어 있습니다.

## 도메인 및 검색엔진
현재 `noindex,nofollow`는 스테이징용입니다. 최종 도메인과 법률 검토가 끝난 뒤에만 `index,follow`로 바꾸고 canonical·Open Graph·sitemap·robots를 함께 갱신하세요.

# MoaPop Frontend

팝업스토어 굿즈 재고를 현장 방문자의 제보로 공유하는 서비스 **MoaPop**의 프론트엔드입니다.
React + TypeScript + Vite + Tailwind CSS로 만든 모바일 우선 웹앱입니다.

> **현재 상태**: 화면은 브라우저 저장소(목업 데이터)로 동작합니다.
> 백엔드(Supabase) 연결 작업을 진행 중이며, 연결이 끝나면 아래 환경 변수를 사용합니다.

🔗 배포: https://moapop-frontend.vercel.app

## 화면

**찾기** · 지금 제보가 많은 팝업을 보고, 이름으로 검색해 상세 정보와 판매 굿즈를 확인합니다.

| 홈 · 실시간 제보 TOP3 | 팝업 검색 | 팝업 상세 |
|:---:|:---:|:---:|
| <img src="docs/screenshots/01-home.jpg" width="240" alt="홈: 최근 24시간 제보가 많은 팝업 TOP3"> | <img src="docs/screenshots/02-search.jpg" width="240" alt="팝업 이름 검색 결과"> | <img src="docs/screenshots/03-popup-detail.jpg" width="240" alt="팝업 상세: 장소, 기간, 운영 시간, 판매 굿즈"> |

**확인** · 굿즈별 재고 상태(여유 · 소진 임박 · 품절)를 보고, 팝업 반경 500m 안에서 현장 인증을 합니다.

| 실시간 재고 현황 | 현장 인증 | 인증 완료 |
|:---:|:---:|:---:|
| <img src="docs/screenshots/04-stock.jpg" width="240" alt="굿즈별 재고 상태와 제보 수"> | <img src="docs/screenshots/05-verify.jpg" width="240" alt="현재 위치 확인: 팝업 반경 500m 안에 있어야 함"> | <img src="docs/screenshots/06-verified.jpg" width="240" alt="인증 완료: 2시간 동안 제보 가능"> |

**제보** · 인증한 사람만 2시간 동안 재고 상태를 제보하고, 제보할 때마다 포인트와 칭호가 쌓입니다.

| 재고 제보 | 제보 완료 +10P | 마이페이지 · 모덕우 칭호 |
|:---:|:---:|:---:|
| <img src="docs/screenshots/07-report.jpg" width="240" alt="재고 상태 제보: 소진 임박 또는 품절 선택"> | <img src="docs/screenshots/08-report-done.jpg" width="240" alt="제보 완료 토스트: +10P"> | <img src="docs/screenshots/09-mypage.jpg" width="240" alt="마이페이지: 포인트, 칭호 단계, 제보·인증 이력"> |

## 로컬 실행

필요한 것: Node.js(LTS 권장)

```bash
npm install     # 의존성 설치
npm run dev     # 개발 서버 실행 (주소는 터미널에 표시)
npm run build   # 배포용 빌드 (dist/에 생성)
```

실제 스크립트 이름은 `package.json`의 `scripts`를 기준으로 합니다.

## Docker로 실행

수업 구성(프론트엔드 · 백엔드 · DB 세 컨테이너)에 맞춰 로컬에서 모두 Docker로 띄울 수 있습니다.

| 상자 | 띄우는 방법 | Docker Desktop에 보이는 이름 |
|---|---|---|
| 프론트엔드 | 이 저장소에서 `docker compose --env-file .env.local up --build` → http://localhost:8080 | `moapop-frontend` 묶음의 `frontend` |
| 백엔드 | 백엔드 저장소에서 `supabase start` (API·로그인·실시간·Edge Function) | `backend` 묶음의 `supabase_rest_…`, `supabase_auth_…`, `supabase_realtime_…`, `supabase_edge_runtime_…`, `supabase_kong_…` |
| DB | 위와 같이 `supabase start`로 함께 뜸 (PostgreSQL) | `backend` 묶음의 `supabase_db_backend` |

- 이미지는 두 단계로 만듭니다. Node로 빌드한 결과(`dist`)만 nginx에 담으므로, 소스·`node_modules`·`.env.local`은 이미지에 들어가지 않습니다.
- `VITE_*` 값은 빌드할 때 화면 코드에 들어가므로, 값을 바꾸면 `--build`로 다시 만듭니다.
- 배포는 Docker가 아니라 Vercel(프론트)과 Supabase 클라우드(백엔드·DB)로 합니다.

## 환경 변수

키는 코드에 적지 않고 환경 변수로만 읽습니다.

1. `.env.example`을 복사해 `.env.local`을 만듭니다.
   ```bash
   cp .env.example .env.local
   ```
2. `.env.local`에 값을 채웁니다. 로컬 개발이면 백엔드 폴더에서 `supabase status`로 확인한 값을 씁니다.

| 변수 | 내용 |
|---|---|
| `VITE_SUPABASE_URL` | Supabase API 주소 |
| `VITE_SUPABASE_ANON_KEY` | Supabase **공개 키(anon)**. 브라우저에 노출되는 것을 전제로 한 키이며, 데이터 보호는 백엔드의 RLS가 맡는다 |

- `.env.local`은 git에 올라가지 않습니다(`.gitignore`). 저장소에는 빈 값 예시인 `.env.example`만 둡니다.
- 모든 권한을 가진 서버 키(`service_role`)는 **절대 프론트에 넣지 않습니다.**
- 배포(Vercel) 때는 같은 이름의 환경 변수를 Vercel 프로젝트 설정에 등록합니다.

## 폰트

`fonts/`에는 화면에 쓰는 글자만 남긴 서브셋 정보가 있습니다. 원본 폰트 파일은 이 저장소에 포함하지 않습니다.
서브셋을 다시 만드는 방법은 `fonts/kkukkuk-text.txt`에 있습니다.

## 관련 저장소

- 백엔드: MoaPop-Backend (Supabase 마이그레이션, 시드, RLS·RPC, 확인 스크립트)

배포 주소: (고정 주소를 여기에)

배포 주소: https://moapop-frontend.vercel.app/

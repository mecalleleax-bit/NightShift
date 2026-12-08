# 밝은 밤 · BrightNight

공개 배포 사이트에서 브라우저로 전달되는 프런트엔드를 바탕으로, 동료가 로컬에서 실행할 수 있게 정리했습니다. 원본 Spacefast 프로젝트와 서버 측 소스는 포함되지 않습니다.

## 로컬에서 실행

Python 3.10 이상이 필요합니다. 저장소를 받은 뒤 아래 명령을 실행하세요.

```bash
cp .env.example .env
```

`.env`에 팀의 Supabase 설정을 채웁니다.

```dotenv
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-public-anon-or-publishable-key
```

그 다음 서버를 실행합니다.

```bash
python server.py
```

브라우저에서 `http://127.0.0.1:5173`을 엽니다. 의존성 설치는 필요하지 않습니다. Leaflet과 Pretendard, OpenStreetMap 지도 타일을 불러오려면 인터넷 연결이 필요합니다.

## 배포

이 앱은 프런트엔드이므로 `.env`는 GitHub Pages에 자동으로 적용되지 않습니다. Pages 배포에서는 `/config.js`를 제공하는 별도의 HTTPS 백엔드가 필요합니다. 로컬 실행은 `.env`를 서버가 읽고 `/config.js`를 동적으로 만들어 처리합니다. 공개 키만 브라우저로 전달하고, Supabase 테이블의 읽기·쓰기 권한은 프로젝트의 RLS 정책으로 제한하세요.

## 구성

- `index.html`은 지도, 밝은 길 경로 비교, 시간·조명 레이어, 제보와 점검 화면입니다.
- `server.py`는 로컬 정적 파일 서버이며 `.env`를 읽어 브라우저 설정을 제공합니다.
- `.env.example`은 로컬 환경 변수 이름만 보여주는 예시입니다.
- `config.js.example`은 브라우저 설정의 형식을 설명하는 예시입니다.

공개 사이트에서 보행망 데이터 파일과 원본 DB 스키마를 내려받을 수 없어 저장소에 포함하지 않았습니다. Supabase에서 허용된 데이터가 제공되지 않으면 지도는 열리지만 실시간 경로 자료가 표시되지 않을 수 있습니다. 실시간 서울 도시데이터도 연결된 서버리스 함수가 허용되어야 표시됩니다.

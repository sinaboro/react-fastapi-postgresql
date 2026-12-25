# React + FastAPI + PostgreSQL 학습 교안

React 를 처음 배우는 학생을 위한 **2단계(기초 · 심화) 학습 교안과 실습 코드**입니다.
하나의 게시판을 기초 과정에서 만들고, 심화 과정에서 Router · Context · 로그인(JWT)을 더해 키워 갑니다.

**웹 교안: https://sinaboro.github.io/react-fastapi-postgresql/** (PC·휴대폰에서 장별로 읽기, 코드 복사 단추)

| 구분 | 1단계 React 기초 | 2단계 React 심화 |
|---|---|---|
| 대상 | React 처음 배우는 학생 | React 기초 과정 수료자 |
| 시간 | 40시간 (5일) | 40시간 (5일) |
| React | JSX, 컴포넌트, props, state, 이벤트, 폼, useEffect, fetch | useRef, useReducer, 커스텀 훅, React Router, Context |
| FastAPI | 게시글 CRUD REST API, CORS | 회원가입, 로그인(JWT), 인증 의존성, 소유권 검사 |
| PostgreSQL | Docker 로 DB 실행, posts 테이블 | users · posts 관계(FK), 비밀번호 해시 |
| 결과물 | 게시판 CRUD 웹 서비스 | 로그인 기반 게시판 (본인 글만 수정·삭제) |
| 교안 | [docs/React_기초_학습교안.pdf](docs/React_기초_학습교안.pdf) | [docs/React_심화_학습교안.pdf](docs/React_심화_학습교안.pdf) |

## 혼자 공부하는 방법

1. **기초 0장의 "시작 전 실력 확인"** 다섯 문제를 풀어 본다. HTML·CSS·JavaScript 를 조금 써 봤다면 시작할 수 있다.
2. **"혼자 공부할 때 - 나눠서 하는 계획"** 표대로 하루 1~2시간씩 한다. 기초 28일, 심화 30일쯤 걸린다.
3. 예제는 직접 치고, 장 끝의 **"여기까지 됐나요?"** 표가 모두 맞으면 다음 장으로 간다.
4. 막히면 기초 부록 **A-0 "막혔을 때 이 순서로"** 를 따른다. 완성 코드는 `basic/`, `advanced/` 에 모두 있다.
5. 확인 문제와 **도전 과제 풀이**는 부록 C 에 있다. 마지막에 9장 끝의 **"스스로 마무리 점검"** 으로 확인한다.

## 폴더 구성

```text
basic/                     1단계 기초
  js/                      2장  React 를 위한 JavaScript 문법 (node 로 실행)
  examples/                3~8장 예제 완성본 (Vite 앱, 왼쪽 메뉴에서 예제 선택)
  board/                   9장  게시판 CRUD 완성본
    docker-compose.yml       PostgreSQL 18 (localhost:5433, DB board)
    backend/                 FastAPI + psycopg
    frontend/                React (state 로 화면 전환)
advanced/                  2단계 심화
  examples/                1·2·3·5장 예제 완성본 (useRef, useReducer, 커스텀 훅, Context)
  router-demo/             4장  React Router 연습 프로젝트
  concepts/                6장  비밀번호 해시 · JWT 실험 (auth_demo.py)
  board-router/frontend/   7장  완성본: 기초 게시판 + React Router + API 모듈 (백엔드는 basic/board/backend)
  board/                   8·9장 로그인 게시판 완성본
    docker-compose.yml       PostgreSQL 18 (localhost:5434, DB authboard)
    backend/                 FastAPI + JWT(PyJWT) + Argon2(pwdlib)
    frontend/                React + React Router + AuthContext
docs/
  basic/, advanced/        교안 원고 (Markdown)
  images/                  개념 그림과 실행 화면
  React_기초_학습교안.pdf, React_심화_학습교안.pdf
tools/
  make_figures.py          개념 그림 만들기
  build_guide.py           원고 → PDF (코드 상자는 저장소의 실제 파일로 자동 채움)
  build_site.py            원고 → 웹 교안 (docs/index.html, docs/basic·advanced/*.html)
```

## 실행 환경

- Node.js 22 이상 (LTS), Python 3.12 이상, Docker Desktop, VS Code, Git
- 확인한 버전: React 19.3, Vite 8.3, react-router 8.5, FastAPI 0.162, PostgreSQL 18

## 빠르게 실행해 보기

```powershell
# 1) 기초 게시판 DB
cd basic\board
docker compose up -d

# 2) API 서버 (새 터미널)
cd basic\board\backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload          # http://localhost:8000/docs

# 3) React (새 터미널)
cd basic\board\frontend
npm install
npm run dev                        # http://localhost:5173
```

심화 로그인 게시판은 `advanced\board` 에서 같은 순서로 실행합니다 (DB 포트 5434).
두 과정의 API 서버는 모두 8000 번을 쓰므로 하나씩 켭니다.

## 교안 다시 만들기

```powershell
pip install reportlab matplotlib markdown
python tools\make_figures.py
python tools\build_guide.py              # 두 권 모두
python tools\build_guide.py basic        # 기초만
python tools\build_site.py               # 웹 교안 (GitHub Pages, docs/ 폴더)
```

강사 김대철

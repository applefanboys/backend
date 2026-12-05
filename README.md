# 경제 숏폼 뉴스 | 백엔드

경제 기사를 읽을 시간이 부족한 사용자에게 관심 분야 뉴스를 추천하고, 주요 내용을 짧은 음성으로 들려주는 Android 서비스의 API 서버입니다.

| 구분 | 내용 |
| --- | --- |
| 진행 기간 | 2025.10.27 ~ 2025.12.14 |
| 배포 기간 | 2025.12.03 ~ 2025.12.14 |
| 팀 구성 | 4명 · 백엔드 2명, 프론트엔드 2명 |
| 김재범 역할 | PM 및 개발·기술 총괄. 추천·요약·음성 기능의 백엔드 개발에 참여 |

## 뉴스가 음성으로 제공되는 과정

1. 네이버 뉴스 검색 API로 관심 키워드에 맞는 기사를 가져옵니다.
2. 온보딩에서 받은 선호를 검색에 반영하고, 키워드 관련도와 최신성을 기준으로 추천 순서를 정합니다.
3. 선택한 기사 내용을 OpenAI API로 짧은 대본으로 요약하고, TTS로 합성한 음성을 Android 앱에 제공합니다.

## 코드 살펴보기

| 경로 | 담당 기능 |
| --- | --- |
| [App/api/naverNewsAPI.py](App/api/naverNewsAPI.py) | 네이버 기사 검색 |
| [App/ai_news](App/ai_news) | 사용자별 키워드와 기사 추천 |
| [App/tts](App/tts) | 대본 생성 및 음성 합성 API |
| [main.py](main.py) | FastAPI 애플리케이션과 라우터 등록 |

**기술 스택** · Python, FastAPI, SQLAlchemy, MySQL, Docker Compose, 네이버 뉴스 검색 API, OpenAI API

## 로컬 실행

[docker-compose.yml](docker-compose.yml)의 환경변수 구성을 참고해 DB와 외부 API 설정을 준비한 후, 저장소 루트에서 `docker compose up --build`를 실행합니다. 서버 시작 후 실행 포트의 Swagger UI (`/docs`)에서 API를 확인할 수 있습니다.

[팀 Android 앱](https://github.com/applefanboys/frontend/tree/develop)

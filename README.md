# SEOUL GUIDE | 서울 통합 안내

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-264DE4?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![jQuery Mobile](https://img.shields.io/badge/jQuery_Mobile-1.4.5-244B38) ![GitHub Pages](https://img.shields.io/badge/Deployment-GitHub_Pages-24292F?logo=github)

> **서울을 만나는 세 가지 방법.**  
> 오늘의 날씨를 확인하고, 목적지까지 길을 찾고, 경복궁의 역사와 문화를 탐방하는 통합 모바일 웹 애플리케이션입니다.

## 1. 프로젝트 소개

SEOUL GUIDE는 모바일 프로그래밍 수업에서 제작한 **지역별 날씨 앱, 서울 길찾기 앱, 경복궁 문화유산 탐방 앱**을 하나의 웹사이트로 통합한 교육용 프로젝트입니다.

각 애플리케이션을 독립된 HTML 문서로 유지하고 `index.html`에서 iframe을 이용해 실행하도록 설계했습니다. 별도의 백엔드 서버 없이 정적 웹 호스팅 환경에서 실행할 수 있으며, PC와 모바일 화면에 대응하는 반응형 인터페이스를 제공합니다.

최신 수정본에서는 경복궁 앱의 화면 디자인을 전면 개선하고, 실제 첨부 사진·영상·음악에 맞추어 상대경로 및 콘텐츠 이름을 정리했습니다.

## 2. 서비스 바로가기

| 서비스 | 주요 기능 | 소스 파일 |
| --- | --- | --- |
| 통합 메인 | 카드형 메뉴, 앱 전환, 새 탭 실행 | [index.html](./index.html) |
| WEATHER · 지역별 날씨 | 날씨 조회, 도시 검색, 24시간 그래프, 7일 예보 | [Weather](./Weather/weather-app-integrated.html) |
| NAVIGATION · 서울 길찾기 | Google Maps, 장소 검색, GPS, 이동 경로 안내 | [SeoulNavigation](./SeoulNavigation/Seoul_GoogleMaps_GPS_Navigation.html) |
| HERITAGE · 경복궁 탐방 | 궁궐 소개, 드론 영상, 음악, 사진 갤러리 | [Kyungbok](./Kyungbok/Gyeongbokgung.html) |

위 링크는 저장소 내 소스 파일을 가리킵니다. 실제 웹 앱은 로컬 웹 서버 또는 GitHub Pages에서 실행합니다.

## 3. 주요 기능

### 3.1 통합 메인 페이지

- 딥 그린과 아이보리 계열의 통일된 디자인 및 서비스 카드 제공
- 상단 메뉴에서 홈·날씨·지도·경복궁 화면 전환
- iframe을 활용하여 선택한 앱을 동일 화면에 표시
- 개별 앱을 새 탭에서 열기 및 통합 홈으로 돌아가기
- URL 해시(`#home`, `#weather`, `#map`, `#palace`)를 통한 앱 선택과 브라우저 탐색 지원
- iframe의 위치 및 전체 화면 권한 설정, 반응형 레이아웃

### 3.2 지역별 날씨 앱 (Weather)

- 서울·부산·제주·대전의 학습용 모의 데이터 제공
- Open-Meteo Forecast API를 활용한 현재 기온, 최고·최저 기온, 습도, 풍속, 체감온도 및 날씨 상태 조회
- SVG 기반 24시간 기온·강수확률 그래프, 시간별 예보 및 7일 예보
- Open-Meteo Geocoding API를 통한 도시 검색 및 위도·경도 직접 입력
- Geolocation API를 통한 현재 위치 날씨 조회
- 즐겨찾기 등록·삭제(최대 10개), 섭씨·화씨 전환 및 localStorage 저장
- 시스템 설정에 따른 라이트·다크 테마, 요청 오류 및 시간 초과 처리

> 기본 실행 상태는 모의 데이터입니다. 실제 날씨를 확인하려면 **Open-Meteo API** 모드를 선택하세요.

### 3.3 서울 길찾기 앱 (SeoulNavigation)

- Google Maps JavaScript API를 활용한 지도 표시 및 일반·위성 지도 전환
- Places API (New)를 통한 장소명·주소 검색과 좌표 입력
- 출발지·도착지 설정, 교환 및 초기화
- 대중교통·자동차·도보·자전거 이동 수단 선택
- Routes API 응답을 기반으로 한 경로선, 거리, 예상 소요 시간 및 상세 이동 단계 표시
- GPS 현재 위치 확인, 출발지 설정 및 위치 마커 추적
- 최근 검색 기록과 빠른 경로 예제
- Google 지도 외부 열기 및 선택적 Maps Embed API 연동
- Google에서 경로를 제공하지 않을 경우, 사용자 동의를 전제로 openrouteservice 경로 조회 지원(자동차·도보·자전거)

> 앱 내부 지도와 경로 검색에는 API 키와 서비스 활성화가 필요합니다. 이동 수단 및 지역별 API 지원 범위에 따라 경로를 받지 못할 수 있으며, 임의의 거리·시간·경로를 생성하지 않습니다.

### 3.4 경복궁 문화유산 탐방 앱 (Kyungbok) — 디자인 개선판

**서울의 시간을 걷다. — GYEONGBOKGUNG**

광화문 야경과 전통 건축의 색감을 활용해 현대적인 문화유산 안내 사이트 형태로 개편했습니다. 딥 포레스트, 아이보리, 앤틱 골드, 차콜을 중심으로 색상을 구성하고 사진 중심의 카드와 반응형 레이아웃을 적용했습니다.

| 페이지 | ID | 기능 |
| --- | --- | --- |
| 메인 | `home` | 광화문 야경 배너, 서비스 카드, 상단 메뉴 |
| 궁궐의 이야기 | `intro` | 역사·건축물·관람 예절 접이식 콘텐츠 및 공식 안내 링크 |
| 하늘에서 본 경복궁 | `movie` | 로컬 MP4 드론 영상 및 서울시 YouTube 영상 |
| 궁궐의 선율 | `music1` | 안예은 메롱해치 MP3, 앨범형 재생 화면 |
| 메롱해치 뮤직비디오 | `music2` | 공식 뮤직비디오 YouTube 플레이어 |
| 순간의 기록 | `gallery` | 13장 사진 갤러리, 이미지 확대 팝업 |
| 재생 안내 | `media-help` | 미디어 재생 방법 및 외부 링크 이용 안내 |

기존 jQuery Mobile의 다중 페이지 구조를 유지하고, 이미지 호버 효과, JPG → WebP 대체 로딩, 미디어 오류 안내, 페이지 이동 시 영상·음악 정지, 클릭 시 YouTube 플레이어 생성 기능을 적용했습니다. jQuery Mobile CDN 연결 실패 시 기본 해시 탐색과 사진 확대를 제공하는 대체 모드도 포함합니다.

## 4. 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript |
| UI | Responsive Web Design, CSS Grid, Flexbox, SVG |
| 통합 | iframe, URL Hash, DOM Event |
| 경복궁 UI | jQuery 1.11.1, jQuery Mobile 1.4.5 |
| 날씨 데이터 | Open-Meteo Forecast API, Geocoding API |
| 지도 및 경로 | Google Maps JavaScript API, Places API (New), Routes API, 선택적 Maps Embed API, openrouteservice |
| 위치 | Browser Geolocation API |
| 브라우저 저장소 | localStorage(날씨 설정 및 즐겨찾기), sessionStorage(지도 API 설정) |
| 멀티미디어 | HTML5 Audio / Video, YouTube iframe |
| 배포 | GitHub Pages |

## 5. 시스템 구조

```mermaid
flowchart TD
    A[SEOUL GUIDE - index.html] -->|iframe| B[Weather]
    A -->|iframe| C[SeoulNavigation]
    A -->|iframe| D[Kyungbok]
    B --> E[Open-Meteo APIs]
    B --> F[Geolocation / localStorage]
    C --> G[Google Maps APIs]
    C --> H[openrouteservice - 선택]
    C --> I[Geolocation / sessionStorage]
    D --> J[로컬 이미지 / MP4 / MP3]
    D --> K[YouTube / jQuery Mobile CDN]
```

각 앱의 HTML, CSS, JavaScript는 독립적으로 실행되므로 전역 변수와 스타일 충돌을 줄일 수 있습니다. 통합 페이지에서 다른 앱으로 전환하면 기존 iframe 문서가 교체되므로 입력 상태와 재생 위치가 유지되지 않을 수 있습니다.

## 6. 프로젝트 폴더 구조

```text
통합예제/                              # 저장소 루트
├── index.html                         # 통합 메인 페이지
├── README.md                          # 전체 프로젝트 문서 (이 파일)
├── Kyungbok/
│   ├── Gyeongbokgung.html             # 수정된 경복궁 앱
│   ├── style.css                      # 수정된 경복궁 스타일시트
│   ├── assets/                        # 기존 폴더 유지
│   ├── vendor/                        # 기존 폴더 유지
│   └── imges/                         # 기존 폴더명 그대로 유지
│       ├── scene-01.jpg ~ scene-12.jpg # 또는 같은 이름의 .webp
│       ├── 광화문.webp
│       ├── 경회루.webp
│       ├── [4K Drone] GyeongBokGung Palace.mp4
│       └── HAECHI.mp3
├── SeoulNavigation/
│   └── Seoul_GoogleMaps_GPS_Navigation.html
└── Weather/
    └── weather-app-integrated.html
```

`imges`는 실제 프로젝트 폴더명이므로 `images`로 변경하지 않습니다. GitHub Pages는 파일명과 폴더명의 대소문자를 구분합니다. `scene-02.zip`을 사용한다면 `Kyungbok/imges/` 안에 직접 압축을 풀어 JPG 파일이 위치하도록 합니다. ZIP 자체는 실행에 필요하지 않습니다.

### 상대경로 연결

```text
index.html → ./Weather/weather-app-integrated.html
index.html → ./SeoulNavigation/Seoul_GoogleMaps_GPS_Navigation.html
index.html → ./Kyungbok/Gyeongbokgung.html
```

```html
<!-- 경복궁 앱 내부의 CSS와 로컬 미디어 연결 -->
<link rel="stylesheet" href="./style.css">
<img src="./imges/scene-01.jpg" alt="광화문의 밤">
<video controls playsinline>
  <source src="./imges/%5B4K%20Drone%5D%20GyeongBokGung%20Palace.mp4" type="video/mp4">
</video>
<audio controls>
  <source src="./imges/HAECHI.mp3" type="audio/mpeg">
</audio>
```

영상 파일명의 공백 및 대괄호는 URL 인코딩하여 연결했습니다. 실제 파일명은 변경할 필요가 없습니다.

## 7. 경복궁 미디어 구성

### 사진 갤러리

| 파일명 | 표시 제목 |
| --- | --- |
| `scene-01.jpg` | 광화문의 밤 |
| `scene-02.jpg` | 비 오는 날의 광화문 |
| `scene-04.jpg` | 궁궐의 문과 마당 |
| `scene-05.jpg` | 근정전 전경 |
| `scene-06.jpg` | 궁궐 전각 |
| `scene-07.jpg` | 가을의 경회루 |
| `scene-08.jpg` | 향원정 |
| `scene-09.jpg` | 꽃담과 굴뚝 |
| `scene-10.jpg` | 궁궐의 꽃담 |
| `scene-11.jpg` | 단청과 처마 |
| `scene-12.jpg` | 궁궐 담장 곁 누각 |
| `경회루.webp` | 경회루와 연못 |
| `광화문.webp` | 광화문 수문장 |

`scene-03`은 `scene-02`와 중복되어 표시 목록에서 제외했습니다. JPG가 없는 경우 동일한 이름의 WebP 파일을 사용할 수 있습니다. 정확한 건축물 명칭을 확인하기 어려운 사진에는 일반적인 설명을 적용했습니다.

### 영상 및 음악

| 콘텐츠 | 연결 방식 |
| --- | --- |
| 경복궁 드론 영상 | 로컬 `[4K Drone] GyeongBokGung Palace.mp4` |
| 드론으로 만나는 경복궁의 낮과 밤 | [YouTube 영상](https://www.youtube.com/watch?v=KF54KKt2oBE) |
| 안예은 – 메롱해치 (HAECHI) | 로컬 `HAECHI.mp3` |
| 메롱해치 뮤직비디오 | [YouTube 공식 MV](https://www.youtube.com/watch?v=dt7nSzn0VU4) |

두 번째 로컬 음원이 제공되지 않아 음악 2 페이지는 공식 뮤직비디오로 구성했습니다. YouTube 임베드가 제한되는 경우 직접 보기 링크를 이용합니다.

## 8. 로컬 실행 방법

1. VS Code에서 `통합예제` 폴더 전체를 엽니다.
2. 수정된 `Gyeongbokgung.html`과 `style.css`를 기존 `Kyungbok/`에 덮어씁니다. 기존 `imges/`, `assets/`, `vendor/`는 유지합니다.
3. 이 `README.md`와 통합 `index.html`을 저장소 최상위 폴더에 배치합니다.
4. Live Server 확장 기능을 이용해 `index.html`을 실행합니다.
5. 메인 화면의 서비스 카드를 클릭하여 각 앱을 이용합니다.

Python을 사용할 수 있는 경우 저장소 루트에서 다음 명령으로 실행할 수도 있습니다.

```bash
python -m http.server 8000
```

브라우저에서 `http://localhost:8000/`에 접속합니다. GPS 기능은 HTTPS 또는 localhost 환경에서 위치 권한을 허용한 후 사용합니다.

## 9. API 설정

### Open-Meteo

날씨 앱에 구현된 공개 Forecast 및 Geocoding API 요청에는 별도의 키 입력이 없습니다. 실제 날씨를 조회하려면 인터넷 연결 후 Open-Meteo API 모드를 선택합니다. 서비스 이용 조건 및 호출 제한을 준수해야 합니다.

### Google Maps Platform

1. [Google Cloud Console](https://console.cloud.google.com/google/maps-apis/overview)에서 프로젝트를 생성하고 결제 계정을 연결합니다.
2. Maps JavaScript API, Places API (New), Routes API를 활성화합니다. 지도에 직접 표시 기능을 이용하려면 Maps Embed API도 활성화합니다.
3. 브라우저용 API 키를 발급하고 웹사이트(HTTP 리퍼러) 제한 및 API 제한을 설정합니다.
4. 로컬 실행 주소와 실제 GitHub Pages 배포 주소를 필요한 범위에서 허용합니다.
5. 지도 앱의 **API 설정** 메뉴에서 키를 입력하고 저장합니다.

키는 현재 탭의 sessionStorage에 보관되며, 공개 저장소에 실제 키를 직접 작성하지 않습니다. 키 없이도 외부 Google 지도 열기 기능을 이용할 수 있습니다. API 사용량과 요금은 사용자 계정 및 서비스 정책에 따릅니다.

### openrouteservice (선택)

[openrouteservice](https://openrouteservice.org/) 키를 지도 앱 설정에 입력하고 좌표 전송에 동의하면 Google 경로 미제공 시 자동차·도보·자전거 경로의 대체 조회에 사용할 수 있습니다. 실시간 교통 상황은 반영하지 않습니다. 대중교통에는 적용하지 않습니다.

## 10. GitHub Pages 배포 방법

1. GitHub에서 저장소를 생성합니다.
2. `index.html`, 이 `README.md`, `Kyungbok/`, `SeoulNavigation/`, `Weather/`를 저장소 루트에 업로드합니다. 공개 허락을 받은 미디어만 함께 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment → Source → Deploy from a branch**를 선택합니다.
5. `main` 브랜치와 `/(root)`를 선택한 뒤 Save를 누릅니다.
6. Pages에서 제공하는 HTTPS 배포 주소로 접속해 동작을 확인합니다.

일반적인 프로젝트 배포 주소 형식:

```text
https://<GitHub-사용자명>.github.io/<저장소명>/
```

앱별 바로가기 예시(실제 배포 주소 뒤에 추가):

| 해시 | 실행 화면 |
| --- | --- |
| `#home` | 통합 홈 |
| `#weather` | 날씨 |
| `#map` | 서울 길찾기 |
| `#palace` | 경복궁 |

`README.md`는 저장소 소개 문서이며, GitHub Pages의 실제 시작 페이지는 `index.html`입니다. 저장소 주소와 배포 주소가 제공되지 않아 실제 배포 URL은 기재하지 않았습니다.

## 11. 최신 변경 사항

| 항목 | 수정 내용 |
| --- | --- |
| 경복궁 디자인 | 대형 야경 배너, 전통 색상, 사진 카드, 반응형 UI 적용 |
| 미디어 경로 | 잘못된 `../assets/` 및 역슬래시 경로를 실제 `./imges/` 중심으로 정리 |
| 사진 갤러리 | 중복 사진 제외, 제목 수정, 총 13장 구성, WebP 대체 로딩 |
| 동영상 | 실제 MP4 파일명 연결, 중복 영상 제거, YouTube 링크 수정 |
| 음악 | 로컬 MP3 연결 및 두 번째 음악 화면을 공식 MV로 대체 |
| 팝업 | 중복 `photoPopup` ID 제거 및 확대·닫기 동작 개선 |
| 미디어 관리 | 페이지 이동·숨김 시 로컬 미디어 정지 및 YouTube 플레이어 종료 |
| 호환성 | 기존 경복궁 파일명, jQuery Mobile 구조 및 통합 index 경로 유지 |

## 12. 배포 전 확인 사항

- [ ] 저장소 루트의 `index.html`에서 세 앱으로 이동되는지 확인
- [ ] 날씨 모의 데이터와 Open-Meteo 실제 조회 확인
- [ ] 도시 검색, 즐겨찾기 및 온도 단위 전환 확인
- [ ] 지도 API 키 제한, 지도 표시 및 경로 조회 확인
- [ ] GPS 권한 허용·거부 시 동작 확인
- [ ] 경복궁 이미지 13장 및 확대 팝업 확인
- [ ] 로컬 MP4·MP3와 YouTube 재생 및 화면 전환 시 정지 확인
- [ ] PC·모바일 레이아웃과 외부 링크 확인
- [ ] 공개 미디어 이용 허락 및 출처, API 키 미포함 여부 확인

기존 수정 작업에서는 상대경로, 내부 링크, JavaScript 문법 및 중복 ID를 검사했습니다. 실제 브라우저 구동과 외부 API 인증, CDN 및 YouTube 임베드 재생은 작업 환경의 제한으로 검증이 완료되지 않았으므로 배포 후 직접 확인해야 합니다. 이 문서 작성 시에도 실제 배포 주소 및 서비스 인증은 확인하지 않았습니다.

## 13. 문제 해결

| 증상 | 확인할 사항 |
| --- | --- |
| 앱을 열면 404 오류 발생 | 폴더명·파일명·대소문자, Pages 배포 루트 확인 |
| 경복궁 사진이 표시되지 않음 | `Kyungbok/imges/` 내부의 JPG 또는 WebP 파일명 확인 |
| 영상·음악 재생 실패 | 실제 미디어 파일명과 경로, 브라우저 지원 여부 확인 |
| YouTube 영상 재생 실패 | 인터넷 연결, 임베드 허용 여부 확인 및 직접 보기 이용 |
| 지도 연결 실패 | API 키, 결제, 활성화 API, HTTP 리퍼러 제한 확인 |
| 길찾기 결과 없음 | 지역별 경로 지원 범위 및 이동 수단 확인, 선택적 대체 경로 이용 |
| GPS 사용 불가 | HTTPS/localhost 실행 및 브라우저 위치 권한 확인 |
| 날씨 API 오류 | 네트워크 상태, 좌표 범위, API 호출 제한 확인 |

## 14. 데이터 출처 및 이용 안내

- [Open-Meteo](https://open-meteo.com/) — 날씨 및 도시 검색 데이터
- [Google Maps Platform](https://developers.google.com/maps) — 지도 및 장소·경로 검색
- [openrouteservice](https://openrouteservice.org/) / [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) — 선택적 대체 경로
- [jQuery](https://jquery.com/) / [jQuery Mobile](https://jquerymobile.com/) — 경복궁 앱 UI 라이브러리
- [궁능유적본부](https://royal.khs.go.kr/) — 궁궐 공식 관람 안내
- [YouTube](https://www.youtube.com/) — 서울시 경복궁 드론 영상 및 GENIE MUSIC 뮤직비디오(위 미디어 표 참조)
- 로컬 사진·영상·음원 — 실습에 제공된 자료. 일부 사진에는 서울시 '내 손안에 서울', 한국학중앙연구원 등의 출처 표시가 포함되어 있으며 개별 원본 출처 및 재배포 허락은 별도로 확인해야 합니다.

본 프로젝트는 모바일 프로그래밍 교육용 비공식 안내 서비스입니다. 외부 데이터와 미디어의 권리는 각 권리자에게 있으며, 공개 저장소에 업로드할 수 있는 권한이 확인되지 않은 미디어는 공개하지 않고 공식 링크 등으로 대체해야 합니다. 사진의 원본 출처 표시는 유지합니다. 별도의 프로젝트 라이선스는 지정되지 않았습니다.

날씨 즐겨찾기에는 사용자가 저장한 위치 좌표가 브라우저 localStorage에 보관될 수 있습니다. 위치 기반 조회 시 각 외부 API로 좌표가 전달될 수 있으므로 실제 개인 위치나 API 키를 공개 저장소에 포함하지 않습니다.

---

**SEOUL GUIDE · WEATHER / NAVIGATION / HERITAGE**  
모바일 프로그래밍 실습 프로젝트

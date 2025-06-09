# 📘 Soulmate 프론트엔드 위키

## 1. 📁 프로젝트 구조 설명

```
src/
├── assets/               # 정적 파일 (로고, 아이콘 등)
├── components/           # 공통 및 기능별 UI 컴포넌트
│   ├── common/           # TheFooter 등 재사용 UI
│   ├── diary/            # 다이어리 기능 관련 컴포넌트
│   ├── home/             # 홈 화면 관련 컴포넌트
│   ├── login/            # 로그인 화면 컴포넌트
├── pages/                # 주요 페이지 구성
│   ├── chatting/         # 채팅 및 설정 페이지
│   ├── collection/       # 코멘트, 해시태그 모음
│   ├── writing/          # 일기 작성/수정 페이지
├── services/             # API, 상태관리, GPT 등 서비스 모듈
│   ├── apis/             # 기능별 API 모듈
│   ├── gpt/              # OpenAI 관련 API
│   ├── zustand/          # Zustand 상태 저장소
├── App.tsx / main.tsx    # 앱 진입점 및 라우터 설정
└── styles/ (옵션)        # 전역 스타일 또는 테마

public/
└── images/               # 캐릭터 및 아이콘 이미지
```

## 2. 📦 주요 라이브러리 목록

| 종류       | 라이브러리                        |
|------------|-----------------------------------|
| UI         | React 19, styled-components       |
| 라우팅     | react-router-dom v7               |
| 상태관리   | Zustand                           |
| 통신       | axios                             |
| 애니메이션 | react-mobile-picker               |
| 아이콘     | react-icons                       |
| 번들러     | Vite + SWC                        |

## 3. ✍️ 코딩 컨벤션

- **Prettier**
  - 세미콜론 사용: `true`
  - 따옴표: `'` (싱글)
  - 탭 너비: 2
  - 줄바꿈: `LF`

- **ESLint**
  - `eslint`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` 사용
  - `typescript-eslint`과 통합 린팅

- **네이밍 규칙**
  - 컴포넌트/페이지: `PascalCase`  
  - 변수/함수: `camelCase`  
  - 폴더: `kebab-case`

## 4. 🌐 라우팅 구조

- **react-router-dom v7 사용**
  - `BrowserRouter` 기반 설정
  - 페이지 컴포넌트는 `/src/pages/` 하위에 위치
  - 예시:
    ```tsx
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/login" element={<LoginPage />} />
      <Route path="/chat" element={<ChatPage />} />
    </Routes>
    ```

## 5. 🔌 API 통신 규칙

- **axios 인스턴스 분리**
  - `/services/apis/axiosInstance.ts`: 일반 요청용
  - `/services/apis/axiosInstanceWithToken.ts`: 토큰 포함 요청용

- **호출 예시**
  ```ts
  import axios from './axiosInstance';

  export const fetchDiaries = async () => {
    const res = await axios.get('/diary');
    return res.data;
  };
  ```

- **응답 처리**
  - 기본적으로 `try-catch` 또는 wrapper 사용
  - 인터셉터 설정 가능

## 6. 🎨 스타일 가이드

- **styled-components 기반**
- **테마 관리 (선택적 적용 가능)**
  ```ts
  export const theme = {
    colors: {
      primary: '#3B82F6',
      background: '#F9FAFB',
      text: '#111827',
    },
    fontSize: {
      sm: '14px',
      base: '16px',
      lg: '20px',
    },
  };
  ```

- **폰트**
  - Pretendard, Noto Sans 등 Figma 기반 폰트 사용
  - `index.css` 또는 `GlobalStyle`에서 설정

## 7. ⚙️ 개발 환경 세팅법

- **Node.js 버전**
  - `v18 이상 권장`, `.nvmrc` 파일 존재 시 `nvm use`

- **Vite + SWC 기반**
  - `@vitejs/plugin-react-swc` 플러그인 사용
  - 빠른 번들링과 HMR 지원

- **설치 및 실행**
  ```bash
  git clone https://github.com/OpenKetchupSource/Web.git
  cd Web
  npm install
  npm run dev
  ```

## 8. 🚀 배포 방법

- **Netlify 배포**
  - 배포 주소: [https://withsoulmate.netlify.app](https://withsoulmate.netlify.app)
  - 기본 설정:
    - `npm run build` → 정적 파일 생성
    - `/dist` 폴더를 Netlify에 업로드
  - `_redirects` 파일로 SPA 라우팅 대응

- **GitHub Actions 설정**
  - 자동 린트, 빌드 파이프라인 구성 (기여자: 정선빈)
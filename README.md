# My Portfolio

React + Vite 기반 포트폴리오 사이트입니다.

- 배포: GitHub Pages
- 글 CMS: Firebase Authentication + Cloud Firestore
- Notion 대표 작업: `src/data/posts.json`
- 방문자 모니터링 실험: `exposurewatch-backend`

## 콘텐츠 구조

- **Selected Work**에는 `src/data/posts.json`에 등록한 작업과 CMS에서 공개한 글을 표시합니다.
- **Journey**의 교육 이력은 `src/App.jsx`의 `experienceItems`에서 관리합니다.
- **Study Notes**는 `src/data/knowledge.json`의 `domains[].items`에 공개할 글이 있을 때만 표시합니다. 본문이 있는 글은 `public/knowledge-content.json`의 `notes[slug].body`에서 Markdown을 읽습니다. `date`에는 최초 게시일을 한국 시간 기준 `YYYY-MM-DD`로 기록하고 글을 수정해도 유지합니다. 본문의 `study/` 이미지 경로는 배포 기본 경로에 맞춰 표시합니다. `public`에 넣은 파일은 목록에 없어도 배포됩니다.

## 자동 배포

`main` 브랜치에 변경 사항이 push되면 GitHub Actions가 의존성을 설치하고 `npm run build`를 실행한 뒤 `dist`를 GitHub Pages에 배포합니다.

Vite `base`는 저장소명 기준인 `/my_portpolio/`를 사용합니다.

## Firebase CMS

사이트의 `ADMIN` 메뉴에서 본인 Firebase 계정으로 로그인하면 글을 직접 작성, 수정, 삭제할 수 있습니다.

지원 필드:

- 제목
- slug
- 분류
- 요약
- Markdown 본문과 미리보기
- 대표 이미지 URL
- 외부 글 URL
- 태그
- 공개/비공개
- 작성일/수정일

일반 방문자는 공개 글만 읽을 수 있고, 관리자 UID와 일치하는 계정만 쓰기 작업을 할 수 있습니다.

### 1. Firebase 프로젝트 설정

1. Firebase Console에서 프로젝트를 생성합니다.
2. Web App을 등록하고 Firebase 설정값을 복사합니다.
3. Authentication에서 `Email/Password` 로그인을 활성화합니다.
4. 관리자용 이메일 사용자를 1명 생성합니다.
5. Authentication 사용자 목록에서 해당 사용자의 UID를 복사합니다.
6. Firestore Database를 생성합니다.
7. `firestore.rules`의 `PASTE_YOUR_FIREBASE_AUTH_UID`를 실제 UID로 바꾼 뒤 Firestore Rules에 배포합니다.

### 2. 로컬 환경변수

`.env.example`을 `.env`로 복사하고 값을 채웁니다.

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_OWNER_UID=
```

### 3. GitHub Pages 배포용 Secrets

GitHub 저장소의 `Settings → Secrets and variables → Actions`에서 다음 Repository secrets를 만듭니다.

```text
VITE_FIREBASE_API_KEY
VITE_FIREBASE_AUTH_DOMAIN
VITE_FIREBASE_PROJECT_ID
VITE_FIREBASE_STORAGE_BUCKET
VITE_FIREBASE_MESSAGING_SENDER_ID
VITE_FIREBASE_APP_ID
VITE_FIREBASE_OWNER_UID
```

필요하면 `VITE_EXPOSUREWATCH_API_URL`도 같은 방식으로 추가합니다.

Secrets를 저장한 뒤 GitHub Actions의 `Deploy to GitHub Pages` workflow를 다시 실행하면 Firebase 설정이 포함된 사이트가 배포됩니다.

## 로컬 실행

```bash
npm install
npm run dev
```

빌드 확인:

```bash
npm run build
```

## ExposureWatch Backend

ExposureWatch는 포트폴리오 방문 이벤트를 Spring Boot 백엔드에 저장하고 위험 점수, 트래픽 분류, 관리자 대시보드로 확인하는 별도 실험 프로젝트입니다. Firebase CMS와는 독립적입니다.

### 기술 스택

- Frontend: React + Vite
- Backend: Java 17, Spring Boot 3.x, Gradle
- Database: MySQL
- Dashboard: Thymeleaf + Chart.js

### 백엔드 실행

```powershell
cd exposurewatch-backend
.\gradlew.bat bootRun
```

기본 개발 주소:

```text
Backend: http://localhost:8080
Dashboard: http://localhost:8080/admin/dashboard
```

프런트엔드에서는 `.env`에 아래 값을 설정할 수 있습니다.

```env
VITE_EXPOSUREWATCH_API_URL=http://localhost:8080
```

백엔드가 실행되지 않아도 포트폴리오와 Firebase CMS는 독립적으로 동작합니다.

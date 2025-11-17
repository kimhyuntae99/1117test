# My Health Report 🌿

중고등학생을 위한 종합 건강 리포트 분석 웹앱

스마트워치 데이터를 포함한 다양한 건강 지표를 기록하고, AI 분석과 PDF 리포트로 건강을 체계적으로 관리하세요.

## ✨ 주요 기능

### 📝 건강 데이터 입력
- **기본 정보**: 이름, 날짜, 체중, 키
- **혈압 & 바이탈**: 수축기/이완기 혈압, 심박수, 혈당
- **활동 지표**: 수면 시간, 운동 시간, 걸음 수, 물 섭취량
- **컨디션**: 기분, 스트레스 수준, 메모
- **스마트워치 데이터** 수동 입력 가능
- **자동 계산**: BMI 지수 자동 계산
- **로컬 스토리지**에 안전하게 저장

### 📊 건강 데이터 시각화
- **8개 통계 카드**: 체중, 혈압, 심박수, 혈당, 수면, 운동, 걸음 수, 수분
- **Chart.js 인터랙티브 차트**: 7개 지표 동시 비교
- **기간별 조회**: 7일/14일/30일
- **최근 기록** 상세 목록
- **트렌드 분석**: 시간에 따른 변화 추적

### 📥 건강 리포트 PDF 다운로드
- **자동 생성**: 클릭 한 번으로 전문 리포트 생성
- **포함 내용**:
  - 사용자 정보 및 분석 기간
  - 8개 건강 지표 요약 통계
  - 시각화 차트 이미지
  - **맞춤형 건강 조언** (혈압, 혈당, 수면, 운동 등)
  - 최근 기록 상세 테이블
- **html2pdf.js** 사용

### 💬 AI 건강 상담 챗봇
- 건강 지표별 맞춤 조언
- 실시간 데이터 분석
- 혈압, 혈당, 심박수, 수면, 운동 관련 질문 응답
- **GPT API 연동 준비 완료**

## 🎨 디자인 특징

- **색상**: 연녹색, 크림색, 베이지, 파스텔 톤
- **레이아웃**: 탭 기반 SPA (Single Page Application)
- **스타일**: 라운드 박스, 부드러운 그림자, 편안한 폰트
- **접근성**: 키보드 내비게이션, 고대비 모드 지원
- **반응형**: 모바일, 태블릿, 데스크톱 완벽 대응

## 🚀 빠른 시작

### 1. 설치

```bash
git clone https://github.com/kimhyuntae99/1117test.git
cd 1117test/vite-project
npm install
```

### 2. 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:5173` 접속

### 3. 바로 사용! 🎉

Firebase 연동 없이 모든 기능 사용 가능:
- ✅ 건강 데이터 입력 및 저장
- ✅ 차트 시각화
- ✅ PDF 리포트 다운로드
- ✅ AI 챗봇 상담

## 📖 사용 방법

### 1️⃣ 건강 데이터 입력하기

1. **📝 건강 입력** 탭 선택
2. 이름과 날짜 입력
3. 건강 데이터 입력:
   - 체중, 키 (BMI 자동 계산)
   - 혈압 (수축기/이완기)
   - 심박수, 혈당
   - 수면 시간, 운동 시간
   - 걸음 수, 물 섭취량
   - 기분, 스트레스
4. **저장하기** 클릭

💡 **Tip**: 스마트워치 데이터를 확인 후 수동으로 입력하세요!

### 2️⃣ 데이터 시각화 보기

1. **📊 시각화** 탭 선택
2. 기간 선택 (7일/14일/30일)
3. 8개 통계 카드 확인
4. 차트에서 트렌드 분석
5. 최근 기록 목록 확인

### 3️⃣ PDF 리포트 다운로드

1. **📊 시각화** 탭에서
2. **📥 건강 리포트 PDF 다운로드** 버튼 클릭
3. PDF 자동 생성 및 다운로드
4. 리포트 확인:
   - 건강 지표 요약
   - 시각화 차트
   - 맞춤형 건강 조언
   - 최근 기록 상세

### 4️⃣ AI 상담 받기

1. **💬 AI 상담** 탭 선택
2. 질문 입력 (예시):
   - "혈압에 대해 알려줘"
   - "내 건강 상태 분석해줘"
   - "운동은 얼마나 해야 해?"
   - "혈당 관리 방법"
3. AI의 맞춤 조언 확인

## 📁 프로젝트 구조

```
vite-project/
┣ src/
┃ ┣ index.js         → 메인 로직 (입력, 차트, PDF, 챗봇)
┃ ┣ styles.css       → UI 스타일
┃ ┣ firebaseConfig.js → Firebase 설정 (향후 연동)
┃ ┣ main.js          → 대시보드 (별도 페이지)
┃ ┗ report.js        → 리포트 (별도 페이지)
┣ index.html         → 메인 SPA
┣ package.json       → 의존성
┗ README.md          → 문서
```

## 🛠️ 기술 스택

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Build**: Vite
- **Charts**: Chart.js (인터랙티브 차트)
- **PDF**: html2pdf.js (리포트 생성)
- **Storage**: LocalStorage (현재) → Firebase Firestore (예정)
- **Auth**: Firebase Authentication (예정)
- **AI**: GPT API (예정)

## 💾 데이터 저장

**현재**: 브라우저 로컬 스토리지
- ✅ 인터넷 연결 불필요
- ✅ 빠른 응답 속도
- ✅ 개인정보 보호
- ⚠️ 브라우저 데이터 삭제 시 함께 삭제
- ⚠️ 다른 기기에서 접근 불가

**Firebase 연동 후**:
- ✅ 클라우드 안전 저장
- ✅ 여러 기기 동기화
- ✅ 데이터 백업
- ✅ Google 로그인

## 📊 건강 지표 기준

### 혈압
- 정상: 수축기 < 120, 이완기 < 80 mmHg
- 주의: 수축기 120-129, 이완기 < 80 mmHg
- 고혈압: 수축기 ≥ 130 또는 이완기 ≥ 80 mmHg

### 혈당 (공복)
- 정상: < 100 mg/dL
- 전단계: 100-125 mg/dL
- 당뇨: ≥ 126 mg/dL

### 심박수 (안정 시)
- 정상: 60-100 bpm
- 운동 선수: 40-60 bpm

### BMI
- 저체중: < 18.5
- 정상: 18.5-24.9
- 과체중: 25-29.9
- 비만: ≥ 30

### 수면 (중고등학생)
- 권장: 8-10시간

### 운동
- 권장: 하루 30분 이상

### 걸음 수
- 목표: 하루 10,000보

## 🔜 향후 개발 계획

### Phase 2: Firebase 연동
- [ ] Firebase Authentication (Google 로그인)
- [ ] Firestore Database (클라우드 저장)
- [ ] 실시간 동기화
- [ ] 사용자별 데이터 관리

### Phase 3: AI 고도화
- [ ] GPT API 연동 (실시간 AI 상담)
- [ ] 건강 트렌드 예측
- [ ] 개인 맞춤형 목표 추천
- [ ] 이상 징후 자동 감지

### Phase 4: 추가 기능
- [ ] 스마트워치 API 연동 (자동 데이터 수집)
- [ ] 알림 기능 (데이터 입력 리마인더)
- [ ] 목표 설정 및 달성도 추적
- [ ] 데이터 내보내기/가져오기 (CSV, JSON)
- [ ] 건강 데이터 공유 기능
- [ ] 월간/연간 리포트

## 🎯 활용 사례

### 개인 건강 관리
- 매일 건강 데이터 기록
- 트렌드 분석으로 건강 상태 파악
- PDF 리포트로 병원 방문 시 활용

### 학교 보건 교육
- 학생들의 건강 습관 형성
- 건강 데이터의 중요성 교육
- 실습 자료로 활용

### 가족 건강 관리
- 가족 구성원별 계정 관리 (Firebase 연동 후)
- 건강 정보 공유
- 함께 목표 달성

## 📱 브라우저 지원

- ✅ Chrome (권장)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ 모바일 브라우저

## 📄 라이선스

MIT License

## 👤 Author

kimhyuntae99

---

**💡 Tip**: 
- 개발자 도구(F12) > Application > Local Storage에서 저장된 데이터 확인 가능
- 매일 같은 시간에 데이터를 기록하면 더 정확한 트렌드 분석 가능
- PDF 리포트는 정기적으로 다운로드하여 보관하세요!

**🌟 현재 상태**: 완전히 작동하는 건강 관리 웹앱! Firebase 없이도 모든 기능 사용 가능합니다!

### 📊 건강 데이터 시각화
- 기간별 데이터 조회 (7일/14일/30일)
- 평균 체중, 수면, 운동, 수분 통계
- **Chart.js** 기반 인터랙티브 차트
- 최근 기록 목록 표시

### 💬 AI 건강 상담 챗봇
- 건강 관련 질문 응답
- 키워드 기반 맞춤 조언
- 사용자 데이터 기반 분석
- **GPT API 연동 준비 완료**

## 🎨 디자인 특징

- **색상**: 연녹색, 크림색, 베이지, 파스텔 민트 등 따뜻하고 건강한 톤
- **레이아웃**: 탭 기반 싱글 페이지 애플리케이션
- **스타일**: 라운드 박스, 부드러운 그림자, 편안한 폰트
- **접근성**: 키보드 내비게이션, 고대비 모드, 감소된 모션 지원
- **반응형**: 모바일, 태블릿, 데스크톱 완벽 지원

## 🚀 빠른 시작

### 1. 프로젝트 클론 및 설치

```bash
git clone https://github.com/kimhyuntae99/1117test.git
cd 1117test/vite-project
npm install
```

### 2. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:5173` 접속

### 3. 바로 사용 가능! 🎉

Firebase 연동 없이 바로 사용할 수 있습니다:
- ✅ 건강 데이터 입력 및 저장 (로컬 스토리지)
- ✅ 차트 시각화
- ✅ AI 챗봇 상담 (기본 기능)

## 📁 프로젝트 구조

```
vite-project/
┣ src/
┃ ┣ index.js         → 메인 애플리케이션 로직 (탭, 데이터, 차트, 챗봇)
┃ ┣ styles.css       → 건강하고 따뜻한 UI 스타일
┃ ┣ firebaseConfig.js → Firebase 설정 (향후 연동용)
┃ ┣ main.js          → 대시보드 로직 (별도 페이지용)
┃ ┗ report.js        → 리포트 로직 (별도 페이지용)
┣ index.html         → 메인 SPA (건강 입력, 시각화, 챗봇)
┣ dashboard.html     → 대시보드 페이지 (옵션)
┣ reportView.html    → 리포트 페이지 (옵션)
┗ package.json       → 의존성 관리
```

## 🛠️ 기술 스택

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Build Tool**: Vite
- **Charts**: Chart.js
- **Storage**: LocalStorage (현재) → Firebase Firestore (예정)
- **Auth**: Firebase Authentication (예정)
- **AI**: GPT API (예정)
- **PDF**: html2pdf.js (예정)

## 📖 사용 방법

### 건강 데이터 입력하기

1. **📝 건강 입력** 탭 선택
2. 날짜와 건강 데이터 입력
3. **저장하기** 버튼 클릭
4. 데이터가 로컬 스토리지에 자동 저장됨

### 데이터 시각화 보기

1. **📊 시각화** 탭 선택
2. 기간 선택 (7일/14일/30일)
3. 통계 카드와 차트 확인
4. 최근 기록 목록 확인

### AI 상담 받기

1. **💬 AI 상담** 탭 선택
2. 건강 관련 질문 입력
3. AI의 맞춤 조언 확인
4. 대화 계속하기

**질문 예시:**
- "수면에 대해 알려줘"
- "운동은 얼마나 해야 해?"
- "내 건강 상태 분석해줘"
- "스트레스 관리 방법"

## 🔜 향후 개발 계획

### Phase 2: Firebase 연동
- [ ] Firebase Authentication (Google 로그인)
- [ ] Firestore Database (클라우드 데이터 저장)
- [ ] 실시간 동기화
- [ ] 사용자별 데이터 관리

### Phase 3: 고급 기능
- [ ] GPT API 연동 (실시간 AI 상담)
- [ ] PDF 리포트 다운로드
- [ ] 목표 설정 및 달성도 추적
- [ ] 알림 기능
- [ ] 데이터 내보내기/가져오기
- [ ] 친구와 건강 데이터 공유

## 💾 데이터 저장

현재는 **브라우저의 로컬 스토리지**에 데이터가 저장됩니다:
- ✅ 인터넷 연결 불필요
- ✅ 빠른 응답 속도
- ⚠️ 브라우저 데이터 삭제 시 함께 삭제됨
- ⚠️ 다른 기기에서 접근 불가

Firebase 연동 후:
- ✅ 클라우드 저장 (안전)
- ✅ 여러 기기에서 동기화
- ✅ 데이터 백업

## 🎯 챗봇 기능

현재 **키워드 기반** 응답 시스템:
- 수면, 운동, 물, 스트레스, 체중 관련 조언
- 사용자 데이터 기반 간단한 분석

GPT API 연동 후:
- 🤖 실시간 AI 대화
- 📊 심층 데이터 분석
- 💡 개인 맞춤형 건강 조언
- 🎯 목표 설정 도우미

## 🔐 Firebase 설정 (선택사항)

Firebase를 연동하려면:

1. [Firebase Console](https://console.firebase.google.com/) 접속
2. 프로젝트 생성
3. Authentication 설정 (Google 로그인)
4. Firestore Database 생성
5. `src/firebaseConfig.js` 업데이트

자세한 내용은 `src/firebaseConfig.js` 파일의 주석 참고

## 📱 브라우저 지원

- ✅ Chrome (권장)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ 모바일 브라우저

## 📄 라이선스

MIT License

## 👤 Author

kimhyuntae99

---

**💡 Tip**: 브라우저 개발자 도구(F12)의 Application > Local Storage에서 저장된 데이터를 확인할 수 있습니다!

**🌟 현재 상태**: Firebase 연동 없이 완전히 작동하는 건강 관리 웹앱입니다!

## 📁 프로젝트 구조

```
vite-project/
┣ src/
┃ ┣ firebaseConfig.js → Firebase 설정 (Auth, Firestore 포함)
┃ ┣ index.js → 메인 페이지, 로그인/로그아웃 처리
┃ ┣ main.js → 사용자 건강 데이터 입력 및 시각화 로직
┃ ┣ report.js → 리포트 요약 및 PDF 저장 처리
┃ ┗ styles.css → 건강하고 따뜻한 UI 스타일 정의
┣ index.html → 메인 페이지 (접속 후 첫화면)
┣ dashboard.html → 건강 데이터 입력 및 차트 보기
┗ reportView.html → PDF 리포트 보기 및 다운로드
```

## 🛠️ 기술 스택

- **HTML/CSS/JavaScript** (Vanilla)
- **Firebase Authentication** - Google 로그인
- **Firebase Firestore** - 사용자 건강 데이터 저장, 리포트 저장
- **html2pdf.js** - 건강 리포트 PDF 저장
- **Chart.js** - 건강 데이터 시각화
- **Vite** - 빌드 도구

## 🎨 디자인 컨셉

- **색상**: 연녹색, 크림색, 베이지, 파스텔 민트 등 따뜻하고 건강한 톤
- **스타일**: 라운드 박스, 부드러운 그림자, 편안한 폰트
- **접근성**: 키보드 내비게이션, 고대비 모드, 감소된 모션 지원
- **반응형**: 모바일, 태블릿, 데스크톱 최적화

## 🚀 시작하기

### 1. 프로젝트 클론

```bash
git clone https://github.com/kimhyuntae99/1117test.git
cd 1117test/vite-project
```

### 2. 의존성 설치

```bash
npm install
```

### 3. Firebase 설정

1. [Firebase Console](https://console.firebase.google.com/) 접속
2. 새 프로젝트 생성 (예: `my-health-report`)
3. **Authentication 설정**:
   - Authentication > Sign-in method
   - Google 로그인 활성화
4. **Firestore Database 생성**:
   - Firestore Database > 데이터베이스 만들기
   - 테스트 모드로 시작
   - 지역: asia-northeast3 (서울)
5. **웹 앱 추가**:
   - 프로젝트 개요 > 웹 앱 추가
   - Firebase SDK 구성 정보 복사
6. **설정 파일 업데이트**:
   - `src/firebaseConfig.js` 파일 열기
   - Firebase SDK 구성 정보 붙여넣기

```javascript
// src/firebaseConfig.js
export const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 4. Firestore 보안 규칙 설정

Firestore Database > 규칙 탭에서 다음 규칙 적용:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // 사용자는 자신의 데이터만 읽고 쓸 수 있음
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /healthData/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /reports/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### 5. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:5173` 접속

### 6. 빌드 (프로덕션)

```bash
npm run build
npm run preview
```

## 📖 주요 기능

### ✅ 완료된 기능 (1단계)

- [x] 따뜻한 UI/UX 디자인 시스템
- [x] Google 로그인/로그아웃
- [x] 반응형 레이아웃
- [x] 접근성 최적화
- [x] 메인 페이지 구성
- [x] 건강 데이터 입력 페이지
- [x] 리포트 보기 페이지

### 🔜 향후 구현 예정 (2-3단계)

- [ ] Firestore 데이터 저장/불러오기
- [ ] Chart.js 차트 구현
- [ ] PDF 다운로드 기능
- [ ] GPT API 연동 (AI 건강 분석)
- [ ] 건강 데이터 통계 계산
- [ ] 최근 기록 목록 표시

## 🔐 환경 변수 설정 (권장)

프로덕션 환경에서는 환경 변수 사용을 권장합니다:

```bash
# .env 파일 생성
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

`.gitignore`에 `.env` 추가:
```
.env
.env.local
```

## 📱 화면 구성

### 메인 페이지 (index.html)
- 웹앱 소개
- Google 로그인 버튼
- 로그인 후: 건강 데이터 입력/리포트 보기 버튼

### 대시보드 (dashboard.html)
- 건강 데이터 입력 폼
  - 날짜, 체중, 키
  - 수면 시간, 운동 시간, 물 섭취량
  - 기분, 스트레스 수준, 메모
- 최근 기록 목록

### 리포트 (reportView.html)
- 기간 선택 (7일/30일/90일)
- 건강 통계 요약
- 건강 트렌드 차트
- AI 건강 분석 (GPT API 연동 예정)
- PDF 다운로드

## 🎯 프로젝트 목표

1. **사용자 친화적**: 중고등학생도 쉽게 사용할 수 있는 직관적인 UI
2. **데이터 보안**: Firebase를 통한 안전한 데이터 관리
3. **시각화**: Chart.js를 활용한 건강 데이터 시각화
4. **AI 분석**: GPT API를 통한 개인 맞춤형 건강 조언
5. **접근성**: 모든 사용자가 접근 가능한 웹 접근성 준수

## 📄 라이선스

MIT License

## 👤 Author

kimhyuntae99

---

**참고**: Firebase 설정을 완료해야 로그인 기능이 정상 작동합니다.

# 프리미엄 스튜디오 - 촬영 & 행사 전문

세종, 대전, 충남 지역의 촬영 및 행사 전문 샵을 위한 고급스러운 홍보용 웹사이트입니다.

## 프로젝트 개요

- **목적**: 세종, 대전, 충남 지역 촬영 및 행사 전문 샵 홍보
- **타겟**: 웨딩, 행사, 상업 촬영을 필요로 하는 고객
- **특징**: 고급스러운 디자인, 반응형 레이아웃, 인터랙티브 UI

## 주요 기능

### ✨ 완성된 기능

1. **반응형 네비게이션**
   - 고정 헤더 (스크롤 시 크기 변화)
   - 모바일 햄버거 메뉴
   - 부드러운 스크롤 효과

2. **히어로 섹션**
   - 풀스크린 배경 이미지
   - 매력적인 헤드라인
   - CTA 버튼 (상담 신청, 포트폴리오)
   - 스크롤 인디케이터 애니메이션

3. **서비스 섹션**
   - 6가지 주요 서비스 소개
   - 웨딩 촬영, 영상 제작, 행사 촬영
   - 프로필 촬영, 상업 촬영, 졸업 촬영
   - 호버 효과 및 아이콘

4. **포트폴리오 섹션**
   - 필터링 기능 (전체/웨딩/행사/상업/프로필)
   - 6개의 샘플 포트폴리오
   - 이미지 호버 효과
   - 오버레이 정보 표시

5. **회사 소개 섹션**
   - 10년 경력 강조
   - 3가지 핵심 가치 (전문성, 최신 장비, 고객 만족)
   - 통계 카운터 애니메이션 (1000+ 촬영, 850+ 만족 고객)
   - 스튜디오 이미지

6. **문의 폼**
   - 이름 (필수)
   - 연락처 (필수, 자동 포맷팅)
   - 문의사항 (필수)
   - 개인정보 수집 동의 체크박스 (필수)
   - 개인정보 처리방침 모달
   - 폼 유효성 검사
   - 성공/실패 메시지

7. **연락처 정보**
   - 주소, 전화번호, 이메일, 운영시간
   - 아이콘 기반 시각적 표현

8. **푸터**
   - 소셜 미디어 링크
   - 사이트맵
   - 연락처 정보
   - 저작권 표시

9. **추가 기능**
   - 맨 위로 버튼
   - 스크롤 애니메이션
   - 포트폴리오 필터링
   - 통계 카운터 애니메이션

## 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 
  - Flexbox & Grid 레이아웃
  - CSS Variables
  - 애니메이션 & 트랜지션
  - 반응형 디자인
- **JavaScript (Vanilla)**:
  - DOM 조작
  - 이벤트 핸들링
  - Intersection Observer API
  - 폼 유효성 검사
- **외부 라이브러리**:
  - Google Fonts (Noto Sans KR, Playfair Display)
  - Font Awesome 6.4.0 (아이콘)
  - Unsplash (샘플 이미지)

## 디자인 특징

### 색상 팔레트
- **Primary**: `#c9a961` (골드)
- **Secondary**: `#2c2c2c` (다크 그레이)
- **Accent**: `#d4af37` (골든)
- **Background**: `#f8f8f8` (라이트 그레이)

### 타이포그래피
- **본문**: Noto Sans KR (300, 400, 500, 700, 900)
- **헤딩**: Playfair Display (장식용)

### 디자인 원칙
- 고급스러운 골드 컬러 사용
- 넉넉한 여백과 공간감
- 부드러운 애니메이션
- 그림자 효과로 깊이감 표현
- 명확한 계층 구조

## 파일 구조

```
webapp/
├── index.html          # 메인 HTML 파일
├── styles.css          # 스타일시트
├── script.js           # JavaScript 기능
├── README.md           # 프로젝트 문서
└── .gitignore         # Git 제외 파일
```

## 로컬 실행 방법

1. **저장소 클론**
```bash
git clone [repository-url]
cd webapp
```

2. **브라우저에서 열기**
- `index.html` 파일을 더블클릭하거나
- Live Server 확장 프로그램 사용 (VS Code)
- 간단한 HTTP 서버 실행:
```bash
python -m http.server 8000
# 또는
npx serve
```

3. **브라우저에서 확인**
- http://localhost:8000 접속

## Netlify 배포 가이드

### 방법 1: GitHub 연동 (추천)

1. **GitHub 저장소 생성**
   - GitHub에서 새 저장소 생성
   - 로컬 코드를 GitHub에 푸시

2. **Netlify 계정 연동**
   - https://www.netlify.com 접속
   - GitHub 계정으로 로그인
   - "New site from Git" 클릭

3. **저장소 선택**
   - GitHub 저장소 선택
   - Branch: `main` 선택
   - Build settings: 비워두기 (정적 사이트)

4. **배포**
   - "Deploy site" 클릭
   - 자동으로 배포 완료

### 방법 2: Netlify CLI

```bash
# Netlify CLI 설치
npm install -g netlify-cli

# 로그인
netlify login

# 배포
netlify deploy --prod --dir .
```

### 방법 3: 드래그 & 드롭

1. https://app.netlify.com/drop 접속
2. 프로젝트 폴더를 드래그 & 드롭
3. 즉시 배포 완료

## 커스터마이징 가이드

### 1. 연락처 정보 변경
`index.html` 파일에서 다음 섹션 수정:
- 전화번호: `010-XXXX-XXXX`
- 이메일: `info@premiumstudio.com`
- 주소 정보

### 2. 색상 변경
`styles.css` 파일의 `:root` 섹션에서 CSS 변수 수정:
```css
:root {
    --primary-color: #c9a961;  /* 메인 컬러 */
    --secondary-color: #2c2c2c; /* 서브 컬러 */
    --accent-color: #d4af37;   /* 강조 컬러 */
}
```

### 3. 이미지 교체
- 히어로 이미지: `index.html` `.hero` 섹션의 `background-image` URL
- 포트폴리오 이미지: `.portfolio-item img` 태그의 `src` 속성
- 회사 소개 이미지: `.about-image img` 태그의 `src` 속성

### 4. 서비스 내용 수정
`index.html`의 `.services-grid` 섹션에서 각 `.service-card` 내용 수정

### 5. 소셜 미디어 링크
`index.html`의 `.social-links` 섹션에서 링크 URL 수정

## 폼 제출 처리

현재 폼은 프론트엔드에서만 유효성 검사를 수행합니다. 실제 운영을 위해서는 백엔드 처리가 필요합니다.

### 추천 솔루션:

1. **Netlify Forms** (무료)
```html
<form name="contact" method="POST" data-netlify="true">
  <input type="hidden" name="form-name" value="contact">
  <!-- 폼 필드 -->
</form>
```

2. **Formspree** (https://formspree.io)
3. **EmailJS** (https://www.emailjs.com)
4. **Google Forms** 연동

## 반응형 브레이크포인트

- **데스크톱**: 1200px+
- **태블릿**: 768px - 1199px
- **모바일**: 480px - 767px
- **소형 모바일**: ~479px

## 브라우저 지원

- Chrome (최신)
- Firefox (최신)
- Safari (최신)
- Edge (최신)
- 모바일 브라우저 (iOS Safari, Chrome Mobile)

## 성능 최적화

- ✅ CSS/JS 파일 최소화
- ✅ 이미지 지연 로딩
- ✅ 폰트 최적화
- ✅ 애니메이션 최적화
- ✅ 반응형 이미지

## 접근성 (Accessibility)

- 시맨틱 HTML 사용
- ARIA 레이블 적용
- 키보드 네비게이션 지원
- 충분한 색상 대비
- Alt 텍스트 제공

## 라이선스

이 프로젝트는 개인/상업적 용도로 자유롭게 사용 가능합니다.

## 문의

프로젝트 관련 문의사항이 있으시면 연락 주세요.

---

**Last Updated**: 2024-11
**Version**: 1.0.0

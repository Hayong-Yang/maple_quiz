# 초성 퀴즈 검색 웹서비스

한글 초성을 입력하면 메이플스토리 퀴즈 정답을 찾아주는 웹서비스입니다.

## 파일 구조

- `index.html` - 메인 HTML 파일
- `style.css` - 스타일시트
- `script.js` - 검색 로직 및 정답지 데이터

## 배포 방법

### 방법 1: GitHub Pages (추천)

1. **GitHub 저장소 생성**
   - GitHub에 로그인
   - 새 저장소 생성 (예: `maple-quiz`)

2. **파일 업로드**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/사용자명/저장소명.git
   git push -u origin main
   ```

3. **GitHub Pages 활성화**
   - 저장소 Settings → Pages
   - Source에서 "main" 브랜치 선택
   - Save 클릭

4. **접속 URL**
   - `https://사용자명.github.io/저장소명`

### 방법 2: Netlify (드래그 앤 드롭)

1. **Netlify 접속**
   - https://www.netlify.com 접속
   - 무료 계정 생성

2. **배포**
   - 대시보드에서 "Sites" 클릭
   - "Add new site" → "Deploy manually"
   - 폴더를 드래그 앤 드롭
   - 자동으로 배포 완료!

3. **접속 URL**
   - 자동 생성된 URL로 접속 가능
   - 예: `https://random-name-12345.netlify.app`

### 방법 3: Vercel

1. **Vercel 접속**
   - https://vercel.com 접속
   - GitHub 계정으로 로그인

2. **배포**
   - "New Project" 클릭
   - GitHub 저장소 선택
   - 자동 배포 완료!

## 사용 방법

1. 웹페이지 접속
2. 초성 입력 (예: `ㄴㅇㅌ`)
3. 검색 버튼 클릭 또는 Enter 키
4. 카테고리별로 정답 확인

## 포함된 정답지

- 마을+사냥터 (140 단어)
- NPC (166 단어)
- 몬스터 (70 단어)
- 전리품 (203 단어)
- 주문서+귀환서 (43 단어)
- 아이템 (49 단어)
- 기타+중복정답 (21 단어)

**총 692 단어**


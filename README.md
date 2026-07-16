# 경비 증빙 장부 (모바일 PWA)

영수증 촬영 → AI 분석 → 증빙자료 자동 생성. 아이폰 홈 화면에 설치해서 앱처럼 사용합니다.

## 배포 (GitHub Pages, 5분)

1. github.com 에서 새 리포지토리 생성 (예: `expense-ledger`, **Private 가능 — 단 Private Pages는 유료 플랜 필요하므로 Public 권장. 키는 파일에 없어서 공개돼도 안전**)
2. 이 폴더의 파일 5개를 리포지토리에 업로드
   - index.html / manifest.webmanifest / sw.js / icon-192.png / icon-512.png / apple-touch-icon.png
3. 리포지토리 **Settings → Pages → Branch: main, / (root) → Save**
4. 1~2분 후 `https://아이디.github.io/expense-ledger/` 접속 가능

## 아이폰 설치

1. Safari로 위 주소 접속
2. 공유 버튼(□↑) → **홈 화면에 추가**
3. 홈 화면 아이콘으로 실행 → 전체화면 앱처럼 동작

## 첫 설정

1. console.anthropic.com → API Keys → 키 생성
2. 앱에서 메뉴(⋯) → 설정 → 키 붙여넣기 → 연결 테스트 → 저장
3. API 키는 폰 브라우저에만 저장됩니다 (GitHub에 올라가지 않음)

## 사용

- **영수증 촬영**: 하단 초록 버튼 → 카메라로 바로 촬영 → 자동 분석·등록
- **앨범**: 이미 찍어둔 사진 여러 장 한 번에 등록
- **수정**: 카드 탭 → 수정 시트. ⚠ 표시는 AI가 판독 확신이 낮다는 뜻이니 금액 확인
- **증빙 출력**: 메뉴 → 증빙자료 출력 → 인쇄/PDF → 공유 → 파일에 저장
- **백업**: 메뉴 → 백업 내보내기. 월 1회 권장 (데이터는 폰에만 저장되므로)

## 비용

Sonnet 4.6 기준 영수증 1장 분석에 약 5~15원 수준.

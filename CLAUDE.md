# 사과주문앱

판매자(지인)가 모바일에서 상품·재고·계좌·주문을 관리하는 사과 주문 페이지.

## 구조
- `docs/index.html` — 화면 전체(구매자 + 판매자 모드). GitHub Pages로 서비스: https://andong-apple.github.io
  (저장소 andong-apple/andong-apple.github.io, main 브랜치 /docs)
- `gas/Code.js` — 구글 시트에 연결된 Apps Script. `doPost`로 JSON 요청을 받아 `API` 객체에 등록된 함수만 실행.
  `doGet`은 예전 /exec 링크로 온 사람을 새 주소로 안내만 함.
- `원본_기관계정/` — 기관 계정(admin@gndcsenior.org)에서 가져온 최초 원본. 수정하지 않음.

## 계정
- 소유 계정: bachtearvibe@gmail.com (시트·스크립트). 기관 계정은 쓰지 않음.
- Script ID: 1JhUXpe_iHXWsfqX_5rzZD4boOUEyPagG4JLbN4rIX3yYj1qCFuqP50Yn
- 배포 ID(주소 고정): AKfycbxkK0MdcI7WfoLM6kD601azygIwlVaNBXRgf_iEAjL8p-KUXJfKEVXRA38O3l1WpwY

## 배포 방법
- 화면 수정: `git push` → 1~2분 후 GitHub Pages 반영.
- 서버 수정 (주소 유지를 위해 반드시 같은 배포 ID를 업데이트, 새 배포 만들지 말 것):
  ```
  cd gas
  clasp push --force --user vibe
  clasp update-deployment AKfycbxkK0MdcI7WfoLM6kD601azygIwlVaNBXRgf_iEAjL8p-KUXJfKEVXRA38O3l1WpwY --user vibe
  ```
- 서버 함수를 새로 만들면 `API` 객체에 등록해야 화면에서 호출 가능.
- 서버 버전 표시는 `Code.js`의 `VER`. 배포 후 getPublic 응답의 `ver`로 반영 여부 확인
  (clasp push가 시간 초과로 끊겨도 다음 명령이 실행될 수 있으니 "Pushed" 출력을 꼭 확인).
- 서버와 화면을 같이 바꿀 때는 서버 먼저 배포하고, 서버는 예전 화면 요청도 받도록 호환 유지.
- 주문 시트 열(HEAD) 순서를 바꿀 때는 ensureHeader_에서 기존 시트 열을 moveColumns로 옮기는 처리를 함께 넣을 것.
  화면은 열 이름으로 찾음(`docs/index.html`의 `COLS`가 표·엑셀 표시 순서).

## 주의
- 판매자 비밀번호는 스크립트 속성(PW, 해시)에 저장. 잊으면 편집기에서 `resetPassword` 실행 → 1234.
- 저장소는 공개. 계좌·고객정보·비밀번호는 코드에 넣지 말 것(시트/스크립트 속성에만).

## 택배 엑셀
- 판매자 주문내역의 "택배 엑셀" = `docs/lotte-template.xlsx`(롯데택배 양식, 원본은 루트의 `롯데택배명단 양식.xlsx`)에 값만 채워 내려받기. ExcelJS 사용(서식 보존).
- 받는 곳 한 줄당 한 행. 상품명·보내는사람(입금자)·연락처는 주문 맨 윗줄 값을 이어받음.
- 보내는 사람 주소는 `docs/index.html`의 `SENDER_ADDR` 상수.

## 속도 관련
- 설정(설정!B1)은 `writeCfg_`로만 저장 → 캐시('cfg', 10분)도 같이 갱신. 시트에서 B1을 직접 고치면 최대 10분 뒤 반영.
- 매 요청마다 시트에 쓰는 작업을 넣지 말 것(쓰기가 응답을 크게 늦춤). 판매자 화면은 저장 후 전체 재조회 대신 화면 상태만 갱신.

## 보안
- 비밀번호: 스크립트 속성 PW/SALT/PWV(=2면 새 방식, 8자 이상). PWV 없을 때 로그인한 비번이 8자 이상·쉽지 않으면 자동으로 새 방식 저장, 1234·8자 미만이면 변경 강제(토큰 값에 'w').
- 토큰 값 = 비밀번호 세대 GEN. 비밀번호를 바꾸면 GEN이 올라가 다른 기기 로그인이 끊김.
- 계좌(bank) 변경은 saveConfig에 비밀번호 재확인 필요, 변경 시각은 속성 BANKAT.
- 주문표 '옵션' 칸에는 optLabel_(이름 + 뱃지)로 저장. 주문 취소(cancelOrder)는 이 이름으로 재고 복구.
- 개인정보: 구매 화면에 수집·이용 안내 + 필수 동의. 보유 6개월 → 설정 탭 '6개월 지난 보관 주문 삭제'(purgeOld).
- 개인정보 암호화: 주문표의 입금자명·연락처·받는사람·받는사람연락처·우편번호·배송지(`SECRET`)는
  시트에 `v1:...` 형태로만 저장. 열쇠는 스크립트 속성 ENCKEY(HMAC-SHA256 키스트림 + 검증표식, `enc_`/`dec_`).
  판매자 화면(adminData)에서만 풀어서 보냄 → 시트를 직접 열면 알아볼 수 없음. ENCKEY를 지우면 기존 주문 복구 불가.
  암호화 전에 쌓인 주문은 adminData 최초 1회 `migrateEncrypt_`로 변환(완료 표시: 속성 ENCMIG).
  주문표에 열을 추가할 때 개인정보면 SECRET에도 넣을 것.
- 택배 엑셀을 받으면 markLotte로 엑셀에 들어간 마지막 주문시각을 속성 LOTTEAT에 기록. '새로운 판매 시작' 때 그 뒤에 들어온(취소 제외) 주문이 있으면 경고.

## 보류 중인 작업
- 대표 사진 업로드(드라이브 저장)는 `photo-wip` 브랜치에 보관. 드라이브 권한 승인(편집기에서 authorizeDrive 실행) 후 main에 합쳐 배포.
- 주의: 구글 쪽 HEAD에는 사진 기능 코드(v19)가 올라가 있지만 운영 배포는 v18. main에서 서버를 다시 push하면 HEAD가 main 코드로 덮임(정상).

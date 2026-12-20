# 🏢 우리 팀 오피스 (team-office)

Firebase **Realtime Database**로 실시간 동기화되는 팀 공유 오피스입니다. 정적 파일 하나(`index.html`)로 동작하며 **GitHub Pages**에 배포됩니다.

- 오피스 페이지: https://kwangjae76.github.io/team-office/
- Firebase 프로젝트: `team-office` (ID `team-office-58ff9`, 리전 `asia-southeast1`)
- Realtime Database: `https://team-office-58ff9-default-rtdb.asia-southeast1.firebasedatabase.app`

## 기능

1. **수익 대시보드** — 총 누적 수익 / 이번 달 수익 / 이번 달 목표 달성률을 실시간 집계합니다. 항목명·담당자(멋쟁이 / 멋쟁이강사 / 뮤즈 / 형님)·금액·메모·날짜로 수익 내역을 추가·삭제하면 `/revenue`에 저장되고, 목표 금액은 `/revenue_meta/monthlyGoal`(기본 1,000,000원)로 바꿀 수 있습니다.
2. **협업 보드(채팅)** — 작성자(형님 / 멋쟁이 / 뮤즈)를 고르고 메시지를 보내면 `/messages`에 즉시 저장되고, 다른 창·다른 기기에서 새로고침 없이 반영됩니다.
3. **할 일 보드** — 제목·담당자·상태(대기 / 진행중 / 완료)를 추가하고, 상태를 바로 바꾸거나 삭제할 수 있습니다. `/tasks`에 실시간 동기화됩니다.
4. **자료방** — 사진·영상을 올리면(최대 100MB, 192KB 조각으로 나눠 `/material_chunks`에 저장) 협업 보드에 다운로드 링크(`#material=<id>`)가 함께 공유됩니다. 링크는 로그인+허용 목록을 통과한 팀원만 열 수 있습니다. 자료를 받아본 뒤 **자료 확인** 버튼을 누르면 `/material_confirmations`에 기록되고 체크 표시가 켜지며, 협업 보드에도 '자료 확인' 답글이 남습니다. Firebase Storage 버킷이 없어 유료 요금제 전환 없이 무료 Realtime Database로 구현했습니다.
5. **연동 정보 패널** — 오피스 주소, Realtime Database REST 주소, JSON 예시와 `curl` 예시를 접었다 펼 수 있습니다.

## REST API (외부 도구 · 뮤즈 연동용)

```bash
DB=https://team-office-58ff9-default-rtdb.asia-southeast1.firebasedatabase.app

# 읽기
curl "$DB/messages.json"
curl "$DB/tasks.json"
curl "$DB/revenue.json"
curl "$DB/revenue_meta/monthlyGoal.json"

# 메시지 보내기
curl -X POST "$DB/messages.json" -H 'Content-Type: application/json' \
  -d '{"author":"뮤즈","text":"안녕하세요","ts":1797388800000}'

# 할 일 추가
curl -X POST "$DB/tasks.json" -H 'Content-Type: application/json' \
  -d '{"title":"자료 정리","owner":"뮤즈","status":"대기","ts":1797388800000}'

# 할 일 상태 변경
curl -X PATCH "$DB/tasks/<key>.json" -H 'Content-Type: application/json' -d '{"status":"완료"}'

# 수익 추가
curl -X POST "$DB/revenue.json" -H 'Content-Type: application/json' \
  -d '{"title":"유튜브 쇼츠","owner":"멋쟁이","amount":15000,"note":"12월 정산","ts":1797388800000}'

# 수익 내역 삭제
curl -X DELETE "$DB/revenue/<key>.json"

# 이번 달 목표 금액 변경
curl -X PUT "$DB/revenue_meta/monthlyGoal.json" -H 'Content-Type: application/json' -d '1000000'
```

## 데이터 구조

```
/messages/{pushId}          = { author, text, ts }
/tasks/{pushId}             = { title, owner, status, ts }
/revenue/{pushId}           = { title, owner, amount, note, date, ts }
/revenue_meta/monthlyGoal   = 1000000   // 이번 달 목표 금액(원)
/materials/{pushId}         = { name, fileName, size, type, chunks, uploader, status, ts }
/material_chunks/{id}/{n}   = { data }  // base64 조각
/material_confirmations/{id}/{이름} = { name, ts }
```

## 보안 규칙

계정 로그인 + 세 계정 허용 목록(kwangjae76@gmail.com, kwangjae76+meotjaengi@gmail.com, mutjaengi.gangsa@team-office.app)으로 잠겨 있습니다. 로그인 없이는 읽을 수 없고, 삭제(null 쓰기)는 막혀 있습니다. 규칙 원본은 `database.rules.json`이며, 변경 시 Firebase 콘솔 → Realtime Database → 규칙에 붙여넣어 게시해야 실제로 적용됩니다.

## 로컬에서 보기

`index.html`을 브라우저로 열면 됩니다(`file://`에서도 동작). 배포는 `main` 브랜치 루트 → GitHub Pages.

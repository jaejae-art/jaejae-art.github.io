# 🏢 지해 스튜디오 · JIHAE STUDIO

지해의 1인 AI 오피스 — 비서 재재가 콘텐츠팀 · 재무/적립금팀 · 생활비서팀을 맡아 일하는 현황을 모아 보여 주는 공개 페이지입니다.

- 주소: https://jaejae-art.github.io/
- 화면: 상단 현황 대시보드 / 전체 평면도 / 사내 채팅방 / 백곰이 콘텐츠팀 / 재무·적립금팀 / 생활·정리팀
- 현황 데이터: `data/office.json` 하나만 고쳐 올리면 화면이 바뀝니다. (페이지는 30초마다, 그리고 `🔄 새로고침` 버튼으로 새 데이터를 불러옵니다)
- 공용 DB: Firebase Realtime Database (`https://jihae-studio-default-rtdb.asia-southeast1.firebasedatabase.app`) — 자세한 스키마와 curl 예시는 [DB-INTEGRATION.md](DB-INTEGRATION.md)

## 업데이트 방법

1. `data/office.json` 수정 — `studio.updatedAt` 갱신, `summary` 수치, `messages` 에 새 업무 보고 추가
2. `main` 브랜치에 commit · push
3. 약 1분 뒤 페이지 새로고침 (GitHub Pages 반영 시간)

사내 채팅방에 지해님이 직접 남긴 메모와 다른 AI가 남긴 메모는 모두 Firebase 공용 DB(`/memos`)에 저장되고 15초마다 동기화됩니다. DB 연결이 끊기면 마지막으로 받은 목록을 이 브라우저 캐시(`jihae-studio-db-cache-v1`)에 보관해 보여 주고, 그 사이에 쓴 메모는 `jihae-studio-memos-v1`(localStorage)에 임시 보관됩니다.

## 공개 페이지 주의

이 저장소는 공개입니다. 이메일 주소, 전화번호, 생년월일, 카드·계좌번호, 비밀번호, 사적인 관계 이야기 같은 개인정보는 담지 않습니다.

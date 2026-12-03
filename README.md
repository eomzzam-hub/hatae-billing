# 하태이엔텍 수금 관리 (PWA)

구글 시트(Apps Script)와 연결되는 수금 관리 앱입니다. 휴대폰 브라우저에서 열고
「홈 화면에 추가」하면 앱처럼 설치됩니다.

- 앱: https://eomzzam-hub.github.io/hatae-billing/
- 잠금 비밀번호: 1728 (최초 1번 입력하면 기기에 기억되어 다음부터는 바로 열립니다. 상단 🔒 를 누르면 잊습니다.)
- 데이터: 구글 스프레드시트 「수금 현황」·「수금 내역」 탭
- 연동: Apps Script 웹 앱 — `?action=getData&pin=…` (읽기), POST JSON (쓰기)

## 연동이 안 될 때

Apps Script 에서 `Code.gs` 를 최신 내용으로 바꾼 뒤, **배포 → 관리 → 편집**
에서 액세스를 **모든 사용자**로 두고 새 버전으로 배포해야 합니다.
(「링크가 있는 사용자」는 구글 로그인을 요구해서 이 앱에서 시트를 읽을 수 없습니다.)

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 화면 (잠금 화면 + 표·카드·상세 시트·CSV) |
| `manifest.json` | 앱 이름·아이콘·standalone 설정 |
| `sw.js` | Service Worker (홈화면 앱 설치 조건·오프라인 캐시) |
| `icon-192.png` `icon-512.png` `icon-180.png` | 앱 아이콘 |

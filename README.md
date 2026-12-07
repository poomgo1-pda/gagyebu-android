# 우리집 가계부 (GitHub Pages)

갤럭시는 Chrome에서 **앱 설치**, 아이폰은 Safari에서 **홈 화면에 추가**로 쓰는 가계부예요.
데이터는 구글 시트에 저장되고, 이 저장소에는 화면 파일만 있어요. PIN 없이는 아무것도 볼 수 없어요.

| 파일 | 하는 일 |
|---|---|
| `index.html` | 가계부 화면 |
| `config.js` | Apps Script 웹앱 주소 (여기만 고치면 됨) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png`, `apple-touch-icon.png` | 홈 화면 앱 설정, 아이콘 |

## 화면을 고칠 때
새 `index.html`을 **Add file > Upload files**로 올려서 덮어쓰고 Commit하면, 1~2분 뒤 두 폰에 반영돼요.
(서버 쪽 Code.gs는 지금처럼 Apps Script에서 고치고 **배포 관리 > 수정 > 새 버전**으로 배포)

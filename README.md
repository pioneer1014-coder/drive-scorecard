# drive-scorecard 업데이트 서버 (GitHub Pages)

새 버전 배포 = 이 폴더 파일 교체 후 커밋하면 끝.

- 화면·기능만 바뀐 경우: `app/index.html` 교체 → `version.json`의 `web` 숫자 +1
  → 설치된 앱이 다음 실행 때 자동으로 받아 적용 (재설치 없음)
- 앱 자체(APK)가 바뀐 경우: `drive-scorecard.apk` 교체 → `apk.code`·`apk.name`·`note` 수정
  → 앱에 「새 버전 업데이트」 알림이 뜨고, 한 번 눌러 설치

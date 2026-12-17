# Android Studio 없이 APK 만들기 (GitHub Actions)

이 프로젝트에는 GitHub Actions 빌드 설정이 포함되어 있습니다. GitHub의 무료 공개 저장소에서 클라우드 빌드를 실행할 수 있습니다.

1. GitHub 계정으로 로그인하고 새 저장소(repository)를 만듭니다. 처음에는 Public으로 만들면 무료 Actions 사용이 간단합니다.
2. 이 ZIP을 PC에서 압축 해제합니다.
3. 압축 해제한 `focus_lock_android` 폴더 안의 파일과 `.github` 폴더를 저장소 최상위에 업로드/커밋합니다. `.github/workflows/build-apk.yml` 경로가 유지되어야 합니다.
4. 저장소의 **Actions** 탭을 엽니다.
5. 왼쪽에서 **Build FOCUS LOCK APK**를 선택하고 **Run workflow**를 누릅니다.
6. 실행이 초록색 체크로 끝나면 해당 실행 항목을 엽니다.
7. 아래 **Artifacts**에서 `focus-lock-debug-apk`를 다운로드합니다.
8. ZIP을 풀면 `app-debug.apk`가 있습니다. 이를 안드로이드 휴대폰으로 옮겨 설치합니다. 휴대폰에서 출처를 알 수 없는 앱 설치를 허용해야 할 수 있습니다.

## 참고
- GitHub 계정과 인터넷 연결이 필요합니다. PC 없이도 GitHub 웹사이트에서 파일 업로드를 시도할 수 있지만, 폴더 구조를 보존하기 위해 PC 브라우저 사용을 권장합니다.
- 이 결과물은 테스트용 debug APK이며 Play 스토어 배포용 서명 APK가 아닙니다.
- 설치 후 앱이 요청하는 알림 정책 접근 권한을 사용자가 직접 허용해야 방해금지 제어를 시험할 수 있습니다.
- 긴급재난문자 차단, OS 강제 종료 방지, 모든 기기에서의 전화 차단은 보장되지 않습니다.

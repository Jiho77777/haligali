# 할리갈리 온라인

모바일/PC 브라우저에서 같은 방 코드로 2명이 실시간 대결하는 게임입니다.

## GitHub Pages
1. Repository Settings → Pages
2. Deploy from a branch → main → /(root) → Save
3. 공개 주소: https://jiho77777.github.io/haligali/

## 실시간 멀티플레이 연결 (Firebase 무료 Spark 플랜)
정적 GitHub Pages만으로는 여러 기기 사이 실시간 방 동기화가 불가능하므로 Firebase Realtime Database를 사용합니다.

1. Firebase Console에서 프로젝트를 만들고 Web App을 추가합니다.
2. Realtime Database를 생성합니다.
3. 테스트 단계에서는 Database Rules를 아래처럼 설정할 수 있습니다. 공개 배포 전에는 반드시 인증/검증 규칙으로 바꾸세요.

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

4. Firebase 프로젝트 설정의 SDK config를 복사해 `index.html` 안의 `firebaseConfig` 객체에 붙여넣습니다. `PASTE_API_KEY`, `PASTE_PROJECT`, `PASTE_APP_ID` 값을 모두 교체하세요.
5. GitHub Pages를 켜면 호스트/입장 코드로 다른 기기에서 플레이할 수 있습니다.

## 현재 구현
- 방 만들기 / 6자리 코드 입장 / 2인 대기실
- 캐릭터 선택 및 코인 상점
- 카드 공개, 과일 합계 표시, 벨 버튼, 승리 코인 지급
- 코인/보유 캐릭터는 각 기기의 브라우저에 저장됩니다.

## 참고
현재는 프로토타입입니다. 실제 정식 할리갈리 규칙(덱 구성, 카드 회수/벌칙, 동시 벨 판정), 서버 검증형 코인 저장, 재접속/방 정리, 관전자/다인원 기능은 추가 개선이 필요합니다. Firebase 공개 쓰기 규칙은 치팅과 데이터 변조에 취약하므로 공개 서비스에는 사용하지 마세요.

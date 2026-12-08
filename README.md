# Zotero Tray

Windows용 Zotero 트레이 플러그인입니다. 창을 닫아도 Zotero가 트레이에서 계속 실행됩니다.

[lisontowind/zotero-tray](https://github.com/lisontowind/zotero-tray) 0.1.4를 포크했습니다.

## 기능

- 창 닫기(X, Alt+F4): 트레이로 숨기고 Zotero는 계속 실행
- 트레이 아이콘 클릭: 창 복원, 창 위치·크기·최대화 상태 유지
- 트레이 아이콘 우클릭: "Show Zotero", "Quit Zotero" (종료는 Zotero의 일반 종료 절차를 따름)
- 트레이에 있는 상태에서 바로가기나 작업 표시줄 아이콘으로 Zotero를 다시 실행: 숨겨 둔 창 표시
- 최소화 버튼, 리더 창, 설정 창은 원래대로 동작

설치 파일에는 읽을 수 있는 소스와 라이선스만 들어 있습니다. EXE, DLL, 보조 프로세스는 없습니다. 트레이는 Windows 시스템 DLL(user32, shell32, gdi32, kernel32)을 js-ctypes로 별도 스레드(ChromeWorker)에서 호출해 만듭니다.

## 원본과 다른 점

| | 원본 0.1.4 | 이 포크 0.2.0 |
|---|---|---|
| 지원 Zotero | 10.0.x | 9.0 – 10.0.x (둘 다 Firefox 140 ESR 기반) |
| 다시 실행하면 창 표시 | 없음 (Zotero는 이미 실행 중이면 아무것도 하지 않음) | 있음 (Word/LibreOffice 인용 명령은 제외) |
| 플러그인 ID | `zotero-tray@local` | `zotero-tray@seaweedsoup98.github.io` |
| 업데이트 주소 | 원본 저장소 Releases | 이 저장소 Releases |

ID와 업데이트 주소를 바꿨기 때문에 원본 저장소에 올라오는 버전은 설치되지 않습니다. 업데이트는 이 저장소 Releases에 게시한 버전만 받습니다.

## 설치

1. `python scripts/build.py`로 `dist/zotero-tray-0.2.0.xpi`를 만듭니다.
2. Zotero의 도구 → 플러그인 → 톱니바퀴 → "파일에서 플러그인 설치…"로 xpi를 선택합니다.
3. 다른 트레이 플러그인이 있으면 먼저 비활성화합니다.

## 알아둘 점

시스템 DLL을 Zotero 프로세스 안에서 호출하므로, Windows나 Zotero 업데이트 후 문제가 생기면 Zotero 전체에 영향을 줄 수 있습니다.

## 테스트

```powershell
python scripts/build.py
node --test tests/controller.test.cjs tests/appearance.test.cjs tests/tray-events.test.cjs tests/worker-native.test.cjs
python -m unittest discover -s tests -p test_package.py
```

`README.zh-CN.md`, `VALIDATION*.md`, `docs/`는 원본 0.1.x의 문서와 검증 기록입니다.

## 라이선스

MIT. 원저작자 lisontowind. [LICENSE](LICENSE)를 보세요.

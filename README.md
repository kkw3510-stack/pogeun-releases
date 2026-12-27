# 포근한 앱 배포 릴리스 (pogeun-releases)

이 저장소는 **배포용 앱의 빌드된 APK 릴리스와 버전 정보(version.json)만** 올리는 공개 배포소입니다.

- **소스코드는 이 저장소에 없습니다.** 소스코드는 비공개 저장소에만 있습니다.
- 개인 나스 주소·토큰·개인정보는 이 저장소와 릴리스 파일에 넣지 않습니다(0건).
- 앱은 아래 `apps/<앱>/version.json` 을 읽어 새 버전이 있는지 확인하고, `apkUrl` 의 APK를 SHA-256 검증 뒤 안내·설치합니다.

## 앱별 버전 정보

| 앱 | 패키지 | version.json |
|---|---|---|
| 포근한 수납장 (배포용) | `com.nuri.pogeun.storage` | [`apps/storage/version.json`](apps/storage/version.json) |
| 포근한 가계부 | `com.nuri.budget.public` | [`apps/budget/version.json`](apps/budget/version.json) |
| 포근한 정리함 | `com.nuri.appcleaner` | [`apps/app-cleaner/version.json`](apps/app-cleaner/version.json) |
| 언제나 내품에 (배포용) | `com.nuri.alwayswithme` | [`apps/always-with-me/version.json`](apps/always-with-me/version.json) |
| 포근한 언어숲 | `com.nuri.pogeun.langhub` | [`apps/langhub/version.json`](apps/langhub/version.json) |
| 아캉뽀 | `com.nuri.akangbbo` | [`apps/akangbbo/version.json`](apps/akangbbo/version.json) |
| 씨엘넥트 | `com.nuri.cielnect` | [`apps/cielnect/version.json`](apps/cielnect/version.json) |

## version.json 형식

```json
{
  "app": "storage",
  "name": "포근한 수납장",
  "packageId": "com.nuri.pogeun.storage",
  "version": "1.0.7",
  "versionCode": 8,
  "apkUrl": "https://github.com/kkw3510-stack/pogeun-releases/releases/download/storage-v1.0.7/nuri-inventory-public-1.0.7.apk",
  "sha256": "<64자 sha256>",
  "notes": "이번에 바뀐 것",
  "releaseTag": "storage-v1.0.7",
  "publishedAt": "2026-12-23T05:38:00+09:00"
}
```

- 앱 업데이트 확인 주소(기본값): `https://raw.githubusercontent.com/kkw3510-stack/pogeun-releases/main/apps/<앱>/version.json`
- APK 파일은 GitHub **Releases**(태그 `<앱>-v<버전>`)에 첨부합니다.

## 업데이트 안내(`notes`) 작성 규칙 (2026-12-28 재발 방지)

앱의 업데이트 팝업은 `notes` 를 있는 그대로 보여 줍니다. 한 줄로 붙이면 다시 가로로 나오므로 아래 형식을 지킵니다. 어기면 CI 게이트(`scripts/ci_apk_gate.py`)와 검사기(`scripts/check_update_notes.py`)가 FAIL 을 냅니다.

- 첫 줄은 정확히 `변경사항`
- 둘째 줄부터 한 줄에 항목 하나: `• 추가: ...` / `• 개선: ...` / `• 수정: ...` / `• 변경: ...` / `• 유지: ...`
- JSON 문자열 안에는 실제 줄바꿈을 `\n` 이스케이프로 저장합니다: `"notes": "변경사항\n• 추가: ..."`
- `"변경사항 • 추가: ..."` 처럼 ` • ` 로 항목을 한 줄에 이어 붙이지 않습니다.
- 2000자 이하(앱이 2000자에서 자릅니다).
- 나스 `docker-compose.yml` 의 `environment` 에 넣을 때는 이중따옴표 안에 실제 줄바꿈을 적지 말고 `\n` 이스케이프로 적습니다 — YAML 이 이중따옴표 안의 실제 줄바꿈을 공백으로 접습니다. `scripts/nas_notes_patch.py` 를 쓰면 안전합니다.

```json
{
  "notes": "변경사항\n• 추가: 새 기능 한 줄\n• 개선: 달라진 점 한 줄\n• 수정: 고친 문제 한 줄"
}
```

검사 예: `python3 scripts/check_update_notes.py --releases-dir work/top5_20261226/pogeun-releases/apps`

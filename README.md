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
  "version": "1.0.6",
  "versionCode": 7,
  "apkUrl": "https://github.com/kkw3510-stack/pogeun-releases/releases/download/storage-v1.0.6/nuri-inventory-public-1.0.6.apk",
  "sha256": "<64자 sha256>",
  "notes": "이번에 바뀐 것",
  "releaseTag": "storage-v1.0.6",
  "publishedAt": "2026-12-23T05:38:00+09:00"
}
```

- 앱 업데이트 확인 주소(기본값): `https://raw.githubusercontent.com/kkw3510-stack/pogeun-releases/main/apps/<앱>/version.json`
- APK 파일은 GitHub **Releases**(태그 `<앱>-v<버전>`)에 첨부합니다.

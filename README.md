# BIBI POKE Remote Update Host

이 폴더의 파일을 정적 호스팅에 올리면 `BIBIClientInstaller.exe`의 `업데이트 확인` 기능이 원격 업데이트를 수행합니다.
중요한 조건은 `latest.json`의 공개 URL이 계속 같은 주소로 유지되는 것입니다.

필수 파일:

- `latest.json`
- `client-overlay-버전.zip`
- `index.html`
- `netlify.toml`

배포 후 `latest.json`의 공개 URL을 클라이언트 설치 폴더의 `updater-settings.json`에 넣어야 합니다.
`launcher/Deploy-Remote-Update-Netlify.ps1`을 쓰면 Netlify 배포 후 이 반영과 URL 검증까지 자동으로 처리합니다.

예:

```json
{
  "manifestUrl": "https://example.netlify.app/latest.json"
}
```

# BeziDrive Privacy Policy

## English

Developer: fbezita · App: BeziDrive · Effective date: December 30, 2026

BeziDrive does not require a BeziDrive account. It has no advertising, analytics, crash-reporting or tracking SDKs. It does not upload the projected video or audio stream to BeziDrive servers.

### Data processed locally

BeziDrive processes the following data on the Android device and in the connected browser to provide its features:

- video and audio from Android Auto and video from virtual displays;
- optional navigation destination history and corrections, plus a rough region for automatic day/night mode;
- optional Bluetooth vehicle data such as speed, battery level and range. The phone stores the Tesla BLE key pair and paired vehicle details. The phone sends a random phone ID and commands for enabled features to S3XY Commander;
- optional audio from selected application UIDs;
- touch and text input sent by the browser;
- names, package names and icons of apps with launcher icons, and information about browsers that can open HTTPS links;
- notification title, text, sender, app name, and timestamp when notification access is enabled;
- local diagnostic logs, which the user can optionally upload for support.

The phone and approved browser exchange screen and audio streams, input, app lists, notifications and vehicle information directly over local WebRTC. Notification history stays in browser memory during the session. Logs leave the phone when you share or submit them. The server assigns each upload a report ID and removes reports older than 14 days during scheduled cleanup.

### External connections

BeziDrive can make these external network requests:

- Google Play handles updates for Play installations. If you installed an APK, BeziDrive checks GitHub Releases for new versions. Tapping the update notice on the home screen opens that version’s page in your browser, where you can download and install the APK yourself. Automatic Android Auto certificate setup downloads files from GitHub.
- At startup, Firebase Remote Config retrieves Kakao and TMAP API keys. Google processes a Firebase installation ID, country and language codes, time zone, platform and OS versions, app ID, package name and SDK version to deliver settings and maintain the service. See [Firebase disclosures](https://firebase.google.com/docs/android/play-data-disclosure).
- For pairing and WebRTC setup, `drive.fbezita.com` receives a shortened hash of the Android ID, local network addresses, browser approval and connection information. Reconnection credentials allow an approved browser to reconnect.
- For Commander access, the same server verifies the participation code at registration and checks a signed request with an installation public key and, when required, app verification evidence. It keeps a key-derived identifier and registration, renewal and revocation records.
- If you submit a report, `drive.fbezita.com` receives diagnostic logs with certain sensitive fields filtered out, your description, device identifier, phone model, system and app versions, language, time zone and app verification evidence. Logs can include browser diagnostics, crashes and the package names of apps you launched. Commander reports can also include Bluetooth settings, vehicle status, controls and road guidance. Please omit secrets from your description.
- Destination lookup and corrections can send a place name or address to TMAP or Kakao. If you enable transfer, the app sends the name, address or coordinates to the Tesla app, automatically if configured.
- Sites opened in the built-in browser may receive requests and set cookies, including third-party cookies.
- When voice announcements are enabled, the phone requests a forecast using its approximate location or the navigation destination, rounded to two decimal places. During Android Auto navigation, the phone also sends the estimated arrival time to the BeziDrive server when available. The server does not share this time with the Korea Meteorological Administration. The BeziDrive server converts coordinates to a 5 km forecast grid, sends the grid to the Korea Meteorological Administration through the public data portal, and caches forecasts in memory. The device geocoding provider can also receive the approximate phone location to resolve a district or city name;
- You can ask Gemini to vary the wording of an announcement. The request uses language, tone, and placeholders for the greeting and forecast fields. The phone inserts the custom greeting and actual forecast details after Gemini returns the template.
- Drive remark generation is off by default. If you turn it on, the app sends your request, language, and up to 20 recently generated remarks to Gemini. The app keeps those remarks in its private storage on your phone.
- Android Auto questions can run automatically or when you tap a configured button. Both are off by default. The phone reads the question aloud to Android Auto as microphone input. It can include a destination, address, arrival time, time or distance remaining, battery level or range. The browser displays the question over local WebRTC. With permission, the phone also passes live microphone audio to Android Auto on request, including for follow-up questions. Google Assistant or Gemini may process this audio through Google services. It does not go through the BeziDrive server.
- You can choose Gemini or Azure Speech for cloud speech synthesis. The phone sends the text to be read directly to the registered provider, including the greeting and any place names or weather information that appear in the announcement. The app may try the other registered provider when the preferred provider is unavailable. Each provider authenticates requests with the key you enter. Voice previews send the sample text, or the custom greeting for a greeting preview, when cloud synthesis is used.
- The app uses DNS and HTTPS to reach these services.

Gemini and Azure Speech keys are stored on the phone with Android Keystore protection. Saved previews and synthesized drive remarks are held in the app’s private storage. Installed offline TTS voices synthesize speech on the phone. Audio and video from the projection session still travel over local WebRTC.

Pairing and signaling establish the connection used to send video, audio, touch, and notifications directly between the phone and browser. As with any HTTPS request, service operators and network providers may observe standard connection metadata such as the source public IP and request time.

### Permissions and special access

| Access | Purpose |
|---|---|
| Wireless debugging | Pair once with Android, then run BeziDrive’s local privileged service for virtual displays, task routing, input injection, and display configuration |
| Microphone/audio capture | Capture selected app audio or pass phone microphone audio to Android Auto for voice interaction |
| Local network, Wi-Fi, and hotspot | Connect the phone and Tesla browser |
| Bluetooth | Optional Tesla detection, Tesla BLE key registration, vehicle status and Commander communication. Android 11 may require fine location permission for BLE scanning |
| App list and browsers | Show apps with launcher icons in the connected browser and find a browser for HTTPS links |
| Notification access | Show selected notifications, keep a history during the session and read destinations from supported navigation alerts when enabled |
| Foreground service and wake lock | Keep an active mirroring session running |
| Approximate location while the app is in use | Local forecasts and automatic day/night mode |

You can leave optional access off. Clearing app data removes local settings, keys and history. It does not delete server records or remove a key registered in the vehicle.

### Contact and deletion requests

Email fbezita@gmail.com with the data you want removed and, for uploaded logs, the report ID and approximate submission date. We may ask for information to verify the request. Do not send passwords, API keys or pairing codes. For data held independently by another service, contact that provider.

## 한국어

개발자 fbezita · 앱 BeziDrive · 시행일 2026년 12월 30일

BeziDrive는 회원 가입 없이 사용합니다. 광고, 사용 분석, 오류 보고, 추적용 SDK를 쓰지 않습니다. 차량 화면에 나오는 영상과 소리는 BeziDrive 서버에 올리지 않습니다.

### 기기에서 처리하는 데이터

BeziDrive는 기능 제공을 위해 Android 기기와 연결된 브라우저에서 다음 데이터를 처리합니다.

- Android Auto 화면과 소리, 가상 화면에 띄운 앱의 영상
- 목적지 기록과 수정한 내용, 주간·야간 화면을 자동으로 바꿀 때 쓰는 대략적인 지역
- 차량을 블루투스로 연결한 경우 속도, 배터리 잔량, 주행 가능 거리 등 차량 정보. 휴대폰에 Tesla BLE 키와 연결한 차량 정보를 저장합니다. S3XY Commander에는 임의로 만든 휴대폰 식별자와 설정한 기능에 필요한 명령을 보냅니다.
- 선택한 앱의 소리(오디오 스트리밍을 켠 경우)
- 브라우저에서 전송한 터치 및 텍스트 입력
- 실행 아이콘이 있는 앱의 이름, 패키지 이름과 아이콘, HTTPS 링크를 열 수 있는 브라우저 정보
- 알림 접근 권한을 켠 경우 알림 제목, 본문, 발신자, 앱 이름과 시각
- 로컬 진단 로그 및 사용자가 고객 지원을 위해 선택적으로 업로드한 로그

휴대폰과 사용자가 허용한 브라우저는 같은 네트워크에서 WebRTC로 화면, 소리, 입력 내용, 앱 목록, 알림, 차량 정보를 직접 주고받습니다. 알림 기록은 연결 중에만 브라우저 메모리에 남습니다. 진단 로그는 사용자가 공유하거나 전송할 때만 휴대폰 밖으로 나갑니다. 서버는 보고서마다 접수번호를 붙이고, 정기 정리 때 14일이 지난 보고서를 삭제합니다.

### 외부 연결

BeziDrive는 다음 외부 네트워크 요청을 수행할 수 있습니다.

- Google Play에서 설치한 앱은 Play에서 업데이트합니다. APK로 설치한 경우 BeziDrive는 GitHub Releases에서 새 버전을 확인합니다. 홈 화면의 새 버전 안내를 누르면 브라우저에서 해당 버전 페이지가 열립니다. 그곳에서 사용자가 직접 APK를 내려받아 설치합니다. Android Auto 인증서를 자동으로 받을 때는 GitHub에서 파일을 내려받습니다.
- 앱을 시작하면 Firebase Remote Config로 카카오와 TMAP 검색용 API 키를 받습니다. Google은 설정을 전달하고 서비스를 유지하기 위해 Firebase 설치 ID, 국가·언어 코드, 시간대, 플랫폼·운영체제 버전, 앱 ID, 패키지 이름, SDK 버전을 처리합니다. [Firebase 안내](https://firebase.google.com/docs/android/play-data-disclosure)에서 자세히 볼 수 있습니다.
- 브라우저를 등록하고 연결할 때 Android ID를 해시로 바꿔 앞부분만 쓴 기기 식별자, 내부 네트워크 주소, 브라우저 승인 정보와 연결 정보를 `drive.fbezita.com`으로 보냅니다. 승인한 브라우저는 재연결용 인증 정보로 다시 접속할 수 있습니다.
- Commander를 등록할 때 같은 서버에서 참여코드를 확인합니다. 이용 권한을 확인할 때 설치별 공개키와 서명, 필요한 경우 앱 검증 자료도 보냅니다. 서버에 공개키로 만든 식별자와 등록·갱신·해지 기록이 남습니다.
- 진단 보고서를 보내면 일부 민감한 내용을 가린 로그와 직접 적은 증상, 기기 식별자, 휴대폰 모델, 운영체제와 앱 버전, 언어, 시간대, 앱 검증 자료가 `drive.fbezita.com`으로 전송됩니다. 로그에는 브라우저 연결 상태, 오류 기록, 실행한 앱의 패키지 이름이 들어갈 수 있습니다. Commander 보고서에는 블루투스 설정, 차량 상태, 제어 내역과 도로 안내 정보도 포함될 수 있습니다. 증상에는 비밀번호 등 비밀 정보를 적지 마세요.
- 목적지를 찾거나 수정할 때 장소명이나 주소를 TMAP 또는 카카오에 보낼 수 있습니다. Tesla 앱으로 보내기를 사용하면 장소명, 주소 또는 좌표가 해당 앱에 전달됩니다. 자동 전송을 켜면 매번 누르지 않아도 보냅니다.
- 앱 안에서 웹사이트를 열면 해당 사이트에 접속 요청이 전달됩니다. 이때 다른 업체의 쿠키를 포함해 쿠키가 저장될 수 있습니다.
- 음성 안내를 켠 경우 날씨 조회를 위해 휴대폰의 대략적인 현재 위치 또는 내비 목적지 좌표를 소수점 둘째 자리까지 반올림하여 전송합니다. Android Auto 길 안내 중에는 도착 예정 시각을 알 수 있으면 BeziDrive 서버로 함께 보냅니다. 서버는 도착 예정 시각을 기상청에 보내지 않습니다. BeziDrive 서버는 좌표를 5 km 예보 격자로 변환해 공공데이터포털의 기상청 API에 전달하고 예보를 메모리에 캐시합니다. 기기의 주소 변환 제공자가 시·구 이름을 찾기 위해 대략적인 현재 위치를 받을 수 있습니다.
- **멘트 바꿔 읽기**를 켜면 문장 구성을 요청하기 위해 언어, 말투와 인사와 예보가 들어갈 자리를 표시한 문구를 Gemini로 보냅니다. Gemini가 반환한 문장에 직접 입력한 인사와 실제 예보를 채우는 작업은 휴대폰에서 합니다.
- **Gemini가 멘트 만들기**는 기본으로 꺼져 있습니다. 켜면 직접 적은 요청과 언어, 최근에 만든 멘트 최대 20개를 Gemini로 보냅니다. 이 멘트는 휴대폰의 앱 전용 저장소에 보관합니다.
- Android Auto에서 질문을 자동으로 하거나 설정한 버튼을 눌러 물어볼 수 있습니다. 두 기능 모두 기본으로 꺼져 있습니다. 휴대폰은 질문을 음성으로 만들어 Android Auto에 마이크 입력으로 전달하고, 질문 문구를 연결된 브라우저에 표시합니다. 질문에는 목적지, 주소, 도착 예정 시각, 남은 시간과 거리, 배터리 잔량, 주행 가능 거리가 들어갈 수 있습니다. 마이크를 허용하면 대화를 이어 갈 때 등 Android Auto가 요청할 때 휴대폰 마이크 소리도 전달합니다. Google 어시스턴트나 Gemini가 Google 서비스를 통해 음성을 처리할 수 있습니다. 이때 BeziDrive 서버는 거치지 않습니다.
- **AI 목소리**를 사용하면 휴대폰이 읽을 문장을 등록한 Gemini 또는 Azure Speech로 직접 보냅니다. 문장에 포함된 인사, 장소 이름, 날씨 정보가 전달될 수 있습니다. 먼저 선택한 서비스를 쓸 수 없으면 다른 등록 서비스를 시도할 수 있습니다. 각 서비스 인증에는 사용자가 등록한 키가 쓰입니다. 클라우드 미리 듣기는 예시 문장을, 첫인사 미리 듣기는 입력한 인사를 합성 요청에 포함할 수 있습니다.
- 위 서비스에 접속할 때 도메인 이름을 조회하고 HTTPS로 통신합니다.

Gemini와 Azure Speech 키는 Android Keystore로 보호해 휴대폰에 보관합니다. 미리 듣기 음원과 음성으로 만든 드라이브 멘트는 앱 전용 저장소에 보관합니다. 설치된 오프라인 기기 TTS는 휴대폰에서 음성을 만듭니다. 화면과 소리는 같은 네트워크에서 WebRTC로 직접 보냅니다.

서비스 운영자와 네트워크 사업자는 접속한 공인 IP 주소와 요청 시각 같은 연결 정보를 확인할 수 있습니다.

### 권한 및 특수 접근

| 접근 | 용도 |
|---|---|
| 무선 디버깅 | 휴대폰 앱을 별도 화면에 띄우고 창 위치와 크기를 조절하며 터치와 키 입력 전달 |
| 마이크와 오디오 녹음 | 선택한 앱 소리를 브라우저로 보내거나 음성 대화 중 휴대폰 마이크 소리를 Android Auto에 전달 |
| 로컬 네트워크, Wi-Fi, 핫스팟 | 휴대폰과 Tesla 브라우저 연결 |
| Bluetooth | Tesla 접근·연결 감지, Tesla BLE 키 등록, 차량 상태 확인과 Commander 통신. Android 11에서는 주변 기기를 찾을 때 정확한 위치 권한이 필요할 수 있습니다. |
| 앱 목록과 브라우저 | 실행 아이콘이 있는 앱을 차량 화면에 표시하고 HTTPS 링크를 열 브라우저 찾기 |
| 알림 접근 | 선택한 앱의 알림 표시와 연결 중 기록 보관, 목적지 감지를 켠 경우 내비 안내 알림에서 목적지 읽기 |
| 포그라운드 서비스와 WakeLock | 활성 미러링 세션 유지 |
| 앱 사용 중 대략적 위치 | 현재 지역 날씨 안내와 주간·야간 화면 자동 전환 |

관련 기능을 사용하지 않으면 선택 권한은 허용하지 않아도 됩니다. 앱 데이터를 지우면 휴대폰에 저장한 설정, 키, 기록이 삭제됩니다. 서버 기록과 차량에 등록된 키는 따로 삭제해야 합니다.

### 문의와 삭제 요청

fbezita@gmail.com으로 삭제할 자료를 알려 주세요. 진단 로그는 접수번호와 보낸 날짜를 함께 적어 주세요. 요청을 확인하기 위해 추가 정보를 여쭤볼 수 있습니다. 비밀번호, API 키, 페어링 코드는 보내지 마세요. 다른 서비스가 별도로 보관하는 자료는 해당 업체에 문의해 주세요.

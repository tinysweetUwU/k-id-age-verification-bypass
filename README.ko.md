# k-ID Age Verification Bypass

[![Support](https://img.shields.io/discord/1557983883704795217?style=for-the-badge&logo=discord&logoColor=white&label=Support&color=5865F2)](https://discord.gg/wkwsthag5D)
[![Status](https://img.shields.io/badge/Status-Working-success?style=for-the-badge)](https://discord.gg/wkwsthag5D)

> Discord 봇이 **k-ID Age Verification**을 자동으로 완료해 줍니다.

**언어:** [English](README.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Español](README.es.md)

<a href="https://ko-fi.com/tinysweet"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=3" width="145" alt="Support me on Ko-fi"></a>

---

### 빠른 시작

1. 지원 서버 참여 → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. 키 받기 (구매 또는 경품 이벤트)
3. 스크립트로 인증 링크 생성
4. 명령 채널에서 명령어 실행
5. 봇이 **Success** 라고 답변하면 → 계정 확인

### 연락처 & 키

- 연락처: **`tinysweet._.`**
- 키 구매: 서버 참여 후 `tinysweet._.` 에게 DM
- 무료 키: 서버 내 경품 이벤트 참여

**지원 서버:** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**명령 채널:** [여기 클릭](https://discord.com/channels/1557983883704795217/1558457990259155034)

### 이용 가능한 플랜

| 플랜         | 내용                        |
|--------------|-----------------------------|
| `trial`      | 24시간 (시간 제한)          |
| `1 day`      | 1일                         |
| `7 day`      | 7일                         |
| `30 day`     | 30일                        |
| `lifetime`   | 영구 (만료 없음)            |

> 모든 플랜과 상세 내용은 웹사이트에서 확인: [https://tizenteam.xyz](https://tizenteam.xyz)

> 현재 **Credit Card**, **AgeKey**, **ID Scan** 을 지원합니다.  
> **ID Scan** 은 링크 생성 전에 패널 **Locale** 을 **Vietnamese (`vi`)** 로 선택하세요.  
> **Credit Card** 및 **AgeKey** 는 **Locale** 을 **Default (no override)** 로 유지하면 됩니다.  
> 다른 방법은 `Unsupported method` 로 표시됩니다.

### 필요 사항

- Discord 웹: [discord.com/app](https://discord.com/app)
- Chromium 브라우저 (Chrome / Edge / Brave) — Firefox 도 가능
- 콘솔 (F12)

### 사용 방법

**1단계 – 링크 생성**

1. 브라우저에서 Discord 를 열고 인증할 계정으로 로그인
2. **F12** 누르기 → **Console** 탭 열기
3. `allow pasting` 입력 후 Enter
4. **전체 스크립트** ([English README](README.md) 하단) 붙여넣고 Enter
5. 떠 있는 아이콘 클릭 → 패널 열기
6. 인증 방법 선택:
   - **ID Scan**: 링크 생성 전 **Locale** 을 **Vietnamese (`vi`)** 로 선택
   - **Credit Card** / **AgeKey**: **Locale** 을 **Default (no override)** 로 유지
7. **Generate verification link** 클릭
8. 링크가 자동으로 복사됩니다. 안 되면 **Copy** 클릭

![Generate verification link](panel%20generate%20link.png)

**2단계 – 키 리딤** (이미 리딤했다면 건너뛰기)

명령 채널로 이동:  
👉 [https://discord.com/channels/1557983883704795217/1558457990259155034](https://discord.com/channels/1557983883704795217/1558457990259155034)

> 이미 키가 있고 `/redeem` 을 실행했다면 이 단계를 건너뛰세요.

명령어 실행:

```
/redeem key:당신의-키
```

> `당신의-키` 를 실제 받은 키로 바꾸세요.

![Redeem key](redeem%20key.png)

**3단계 – 링크 인증**

같은 채널에서 실행:

```
/verify link:https://family.k-id.com/verify?token=...
```

![Verify link](verify%20link.png)

**4단계 – 성공**

봇이 성공 메시지를 보냅니다:

![Success](success.png)

### 동영상 가이드

[![전체 단계별 동영상 가이드](https://img.youtube.com/vi/c6zHyAJZEvM/maxresdefault.jpg)](https://www.youtube.com/watch?v=c6zHyAJZEvM)

> 전체 단계별 가이드 시청: [https://www.youtube.com/watch?v=c6zHyAJZEvM](https://www.youtube.com/watch?v=c6zHyAJZEvM)

### 인증 방법

| Method ID | 제목         | Vendor | 제공자           | 봇 지원 |
|-----------|--------------|--------|------------------|---------|
| 5         | Credit Card  | 1      | Provided by k-ID | 지원 (기본 locale) |
| 3         | Video Selfie | 1      | Provided by k-ID | 미지원 |
| 1         | ID Scan      | 1      | Provided by k-ID | 지원 (생성 전 **Vietnamese (`vi`)** 선택) |
| 10        | AgeKey       | 1      | Provided by k-ID | 지원 (기본 locale) |

플랜 및 상세:[https://tizenteam.xyz](https://tizenteam.xyz)

### 문제 해결

| 문제                                 | 해결 방법                                                               |
|--------------------------------------|-------------------------------------------------------------------------|
| Verification module unavailable      | 페이지를 새로고침하고 스크립트를 다시 실행                              |
| Request timed out after 20 seconds   | Discord API 가 느리거나 차단됨. Network 탭 확인                         |
| 콘솔에서 붙여넣기 차단               | 먼저 `allow pasting` 입력                                               |
| 아이콘이 나타나지 않음               | 스크립트에서 오류가 발생했을 수 있음. 콘솔 확인                         |
| 링크는 열리지만 인증 실패            | 링크는 세션에 바인딩됨. 인증할 계정과 같은 계정에서 생성                |
| 봇이 "No active key" 라고 함         | 먼저 `/redeem` 실행하거나 `tinysweet._.` 에게 키 요청                   |
| 봇이 "Link expired" 라고 함          | 새 링크를 생성한 후 다시 `/verify`                                      |

> 전체 스크립트는 [English README](README.md) 하단을 확인하세요.

### 면책 고지

이 프로젝트는 독립적인 커뮤니티 도구이며 **Discord, k-ID, Stripe, Veratad 및 기타 제공자와 제휴, 보증 또는 연결되어 있지 않습니다**. 모든 이름, 로고 및 상표는 각 권리자에게 귀속됩니다.

본 내용은 **있는 그대로** 제공되며 어떠한 보증도 없습니다. 이용자는 사용하는 서비스의 약관과 규정을 준수할 책임이 있습니다.

### DMCA 통지 및 삭제 요청

면책 고지는 권리 귀속과 비제휴를 밝히는 문장이며 **DMCA 통지가 아닙니다**. 17 U.S.C. § 512(c)(3)에 따라 저작권자 또는 권한 대리인은 침해가 의심되는 자료의 삭제를 요청하는 서면 통지를 보냅니다.

이 저장소에 대한 삭제 요청은 Discord 에서 **`tinysweet._.`** 에게 연락하고 다음을 포함해 주세요.

- 본인 또는 권한 대리인의 서명 또는 전자 서명
- 저작권이 있는 작품의 식별 정보
- 이 저장소 내 문제 자료의 정확한 위치
- 연락처 정보
- 해당 사용이 승인되지 않았다는 선의의 믿음에 대한 진술
- 정보가 정확하며 권리자를 대리할 권한이 있다는 진술

유효한 요청은 신속히 검토하여 처리합니다.

```

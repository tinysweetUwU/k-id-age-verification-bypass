# k-ID Age Verification Bypass

[![Support](https://img.shields.io/discord/1557983883704795217?style=for-the-badge&logo=discord&logoColor=white&label=Support&color=5865F2)](https://discord.gg/wkwsthag5D)
[![Browser](https://img.shields.io/badge/Browser%20Console-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](#usage)
[![Status](https://img.shields.io/badge/Status-Working-success?style=for-the-badge)](https://discord.gg/wkwsthag5D)

> Discord bot that automatically completes **k-ID Age Verification** for you.

**Choose your language / Chọn ngôn ngữ / 选择语言 / 언어 선택 / 言語を選択 / Elige tu idioma:**

[English](#english) · [Tiếng Việt](#tiếng-việt) · [中文](#中文) · [한국어](#한국어) · [日本語](#日本語) · [Español](#español)

<a href="https://ko-fi.com/tinysweet"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=3" width="145" alt="Support me on Ko-fi"></a>

---

## English

### Quick Start

1. Join the support server → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. Get a key (buy or win giveaway)
3. Generate a verification link with the script (see below)
4. Go to the command channel and run the commands
5. Bot replies **Success** → check your account

### Contact & Key

- Contact: **`tinysweet._.`**
- Buy key: join the server then DM `tinysweet._.`
- Free key: participate in giveaways in the server

**Support server:** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**Command channel:** [Click here to open](https://discord.com/channels/1557983883704795217/1558457990259155034)

### Available Plans

| Plan       | Details                      |
|------------|------------------------------|
| `trial`    | Limited uses (1–3 times)     |
| `monthly`  | 30 days                      |
| `lifetime` | Permanent                    |

> Currently supports **Credit Card** and **AgeKey**.  
> Other methods will return `Unsupported method`.

### Requirements

- Discord Web: [discord.com/app](https://discord.com/app)
- Chromium browser (Chrome / Edge / Brave) — Firefox also works
- Console (F12)

### Usage

**Step 1 – Generate the link**

1. Open Discord in your browser and log in to the account you want verified
2. Press **F12** → open the **Console** tab
3. Type `allow pasting` and press Enter
4. Paste the **entire script** (collapsible at the bottom) and press Enter
5. Click the floating icon → open the panel
6. Select a verification method → click **Generate verification link**
7. The link is auto-copied. If not, click **Copy**

![Generate verification link](panel%20generate%20link.png)

**Step 2 – Redeem your key** *(skip if you already redeemed)*

Go to the command channel:  
👉 [https://discord.com/channels/1557983883704795217/1558457990259155034](https://discord.com/channels/1557983883704795217/1558457990259155034)

> If you already have a key and already ran `/redeem`, skip this step.

Run the command:

```
/redeem key:tinysweet-XXXX-XXXX-XXXX-XXXX
```

![Redeem key](redeem%20key.png)

**Step 3 – Verify the link**

In the same channel, run:

```
/verify link:https://family.k-id.com/verify?token=...
```

![Verify link](verify%20link.png)

**Step 4 – Success**

The bot will reply with a success message:

![Success](success.png)

### Verification methods

| Method ID | Title        | Vendor | Provider         |
|-----------|--------------|--------|------------------|
| 5         | Credit Card  | 1      | Provided by k-ID |
| 3         | Video Selfie | 1      | Provided by k-ID |
| 1         | ID Scan      | 1      | Provided by k-ID |
| 10        | AgeKey       | 1      | Provided by k-ID |

The list is fetched live from Discord. The table above is the fallback if module discovery fails.

### Troubleshooting

| Problem                              | Fix                                                                      |
|--------------------------------------|--------------------------------------------------------------------------|
| Verification module unavailable      | Reload the page and re-run the script. Discord rotated the module ID.    |
| Request timed out after 20 seconds   | Discord API slow or blocked. Check the Network tab.                      |
| Paste blocked in console             | Type `allow pasting` first.                                              |
| Icon does not appear                 | Script may have thrown. Check the console for errors.                    |
| Link opens but verification fails    | Link is session-bound. Generate from the same account you want verified. |
| Bot says "No active key"             | Run `/redeem` first, or ask `tinysweet._.` for a key.                    |
| Bot says "Link expired"              | Generate a fresh link and `/verify` again.                               |

---

## Tiếng Việt

### Bắt đầu nhanh

1. Join server hỗ trợ → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. Lấy key (mua hoặc win giveaway)
3. Dùng script để Generate verification link
4. Vào kênh lệnh và chạy lệnh
5. Bot trả lời **Success** → kiểm tra lại tài khoản

### Liên hệ & Key

- Liên hệ: **`tinysweet._.`**
- Mua key: vào server rồi DM `tinysweet._.`
- Lấy key free: tham gia **giveaways** trong server

**Support server:** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**Kênh nhập lệnh:** [Bấm vào đây để mở](https://discord.com/channels/1557983883704795217/1558457990259155034)

### Gói hiện có

| Plan       | Chi tiết                          |
|------------|-----------------------------------|
| `trial`    | Số lần verify giới hạn (1–3 lần)  |
| `monthly`  | 30 ngày                           |
| `lifetime` | Vĩnh viễn                         |

> Hiện bot hỗ trợ **Credit Card** và **AgeKey**.  
> Các phương thức khác sẽ báo `Unsupported method`.

### Yêu cầu

- Discord Web: [discord.com/app](https://discord.com/app)
- Trình duyệt Chromium (Chrome / Edge / Brave) — Firefox cũng dùng được
- Console (F12)

### Cách sử dụng

**Bước 1 – Generate link**

1. Mở Discord trên trình duyệt, đăng nhập tài khoản cần xác minh
2. Nhấn **F12** → tab **Console**
3. Gõ `allow pasting` rồi Enter
4. Paste **toàn bộ script** (phần thu gọn cuối README) → Enter
5. Click icon nổi → mở panel
6. Chọn phương thức → **Generate verification link**
7. Link tự copy. Nếu không thì nhấn **Copy**

![Generate verification link](panel%20generate%20link.png)

**Bước 2 – Redeem key** *(bỏ qua nếu đã redeem rồi)*

Vào kênh lệnh:  
👉 [https://discord.com/channels/1557983883704795217/1558457990259155034](https://discord.com/channels/1557983883704795217/1558457990259155034)

> Nếu bạn đã có key và đã chạy `/redeem` rồi thì **bỏ qua bước này**.

Chạy lệnh:

```
/redeem key:tinysweet-XXXX-XXXX-XXXX-XXXX
```

![Redeem key](redeem%20key.png)

**Bước 3 – Verify link**

Trong cùng kênh, chạy:

```
/verify link:https://family.k-id.com/verify?token=...
```

![Verify link](verify%20link.png)

**Bước 4 – Thành công**

Bot sẽ trả lời thành công như sau:

![Success](success.png)

### Phương thức xác minh

| Method ID | Tên          | Vendor | Nhà cung cấp     |
|-----------|--------------|--------|------------------|
| 5         | Credit Card  | 1      | Provided by k-ID |
| 3         | Video Selfie | 1      | Provided by k-ID |
| 1         | ID Scan      | 1      | Provided by k-ID |
| 10        | AgeKey       | 1      | Provided by k-ID |

### Xử lý sự cố

| Vấn đề                               | Cách khắc phục                                                          |
|--------------------------------------|-------------------------------------------------------------------------|
| Verification module unavailable      | Reload trang và chạy lại script                                         |
| Request timed out after 20 seconds   | Discord API chậm hoặc bị chặn. Kiểm tra tab Network                     |
| Console chặn paste                   | Gõ `allow pasting` trước                                                |
| Icon không xuất hiện                 | Script có thể bị lỗi. Kiểm tra console                                  |
| Link mở được nhưng verify thất bại   | Link gắn với session. Generate từ đúng tài khoản cần xác minh           |
| Bot báo "No active key"              | Chạy `/redeem` trước, hoặc hỏi `tinysweet._.` để lấy key                |
| Bot báo "Link expired"               | Tạo link mới rồi `/verify` lại                                          |

---

## 中文

### 快速开始

1. 加入支持服务器 → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. 获取密钥（购买或参与抽奖）
3. 运行 `/redeem <key>`
4. 使用下方脚本生成验证链接
5. 运行 `/verify <link>`
6. 机器人回复 **`success`** → 检查你的账号

### 联系与密钥

- 联系方式：**`tinysweet._.`**
- 购买密钥：加入服务器后私信 `tinysweet._.`
- 免费密钥：参加服务器内的抽奖活动

**支持服务器：** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**命令频道：** [点击打开](https://discord.com/channels/1557983883704795217/1558457990259155034)

### 可用套餐

| 套餐         | 详情                     |
|--------------|--------------------------|
| `trial`      | 限制次数（1–3 次）       |
| `monthly`    | 30 天                    |
| `lifetime`   | 永久                     |

> 目前支持 **Credit Card** 和 **AgeKey**。  
> 其他方法会返回 `Unsupported method`。

### 使用要求

- Discord 网页版：[discord.com/app](https://discord.com/app)
- Chromium 浏览器（Chrome / Edge / Brave）— Firefox 也可以
- 控制台（F12）

### 使用方法

1. 在浏览器中打开 Discord 并登录需要验证的账号
2. 按 **F12** → 打开 **Console** 标签
3. 输入 `allow pasting` 并回车
4. 粘贴**完整脚本**（README 底部可展开部分）并回车
5. 点击浮动图标 → 打开面板
6. 选择验证方式 → 点击 **Generate verification link**
7. 链接会自动复制。如果没有，点击 **Copy**
8. 在支持服务器中运行：`/redeem <key>` → `/verify <link>`
9. 等待机器人回复 **`success`**

### 验证方式

| Method ID | 名称         | Vendor | 提供商           |
|-----------|--------------|--------|------------------|
| 5         | Credit Card  | 1      | Provided by k-ID |
| 3         | Video Selfie | 1      | Provided by k-ID |
| 1         | ID Scan      | 1      | Provided by k-ID |
| 10        | AgeKey       | 1      | Provided by k-ID |

### 故障排除

| 问题                                 | 解决方法                                                                |
|--------------------------------------|-------------------------------------------------------------------------|
| Verification module unavailable      | 刷新页面并重新运行脚本                                                  |
| Request timed out after 20 seconds   | Discord API 较慢或被阻止。检查 Network 标签                             |
| 控制台阻止粘贴                       | 先输入 `allow pasting`                                                  |
| 图标不出现                           | 脚本可能报错。检查控制台错误信息                                        |
| 链接可以打开但验证失败               | 链接与会话绑定。请从需要验证的同一账号生成                              |
| 机器人提示 "No active key"           | 先运行 `/redeem`，或向 `tinysweet._.` 索取密钥                          |
| 机器人提示 "Link expired"            | 生成新链接后再次 `/verify`                                              |

---

## 한국어

### 빠른 시작

1. 지원 서버 참여 → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. 키 받기 (구매 또는 경품 이벤트)
3. `/redeem <key>` 실행
4. 아래 스크립트로 인증 링크 생성
5. `/verify <link>` 실행
6. 봇이 **`success`** 라고 답변하면 → 계정 확인

### 연락처 & 키

- 연락처: **`tinysweet._.`**
- 키 구매: 서버 참여 후 `tinysweet._.` 에게 DM
- 무료 키: 서버 내 경품 이벤트 참여

**지원 서버:** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**명령 채널:** [여기 클릭](https://discord.com/channels/1557983883704795217/1558457990259155034)

### 이용 가능한 플랜

| 플랜         | 내용                        |
|--------------|-----------------------------|
| `trial`      | 제한된 횟수 (1–3회)         |
| `monthly`    | 30일                        |
| `lifetime`   | 영구                        |

> 현재 **Credit Card** 와 **AgeKey** 를 지원합니다.  
> 다른 방법은 `Unsupported method` 라고 표시됩니다.

### 필요 사항

- Discord 웹: [discord.com/app](https://discord.com/app)
- Chromium 브라우저 (Chrome / Edge / Brave) — Firefox 도 가능
- 콘솔 (F12)

### 사용 방법

1. 브라우저에서 Discord 를 열고 인증할 계정으로 로그인
2. **F12** 누르기 → **Console** 탭 열기
3. `allow pasting` 입력 후 Enter
4. **전체 스크립트** (README 하단 접을 수 있는 부분) 붙여넣고 Enter
5. 떠 있는 아이콘 클릭 → 패널 열기
6. 인증 방법 선택 → **Generate verification link** 클릭
7. 링크가 자동으로 복사됩니다. 안 되면 **Copy** 클릭
8. 지원 서버에서: `/redeem <key>` → `/verify <link>`
9. 봇이 **`success`** 라고 답할 때까지 기다리기

### 인증 방법

| Method ID | 제목         | Vendor | 제공자           |
|-----------|--------------|--------|------------------|
| 5         | Credit Card  | 1      | Provided by k-ID |
| 3         | Video Selfie | 1      | Provided by k-ID |
| 1         | ID Scan      | 1      | Provided by k-ID |
| 10        | AgeKey       | 1      | Provided by k-ID |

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

---

## 日本語

### クイックスタート

1. サポートサーバーに参加 → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. キーを取得（購入またはギブアウェイ）
3. `/redeem <key>` を実行
4. 下のスクリプトで認証リンクを生成
5. `/verify <link>` を実行
6. ボットが **`success`** と返信したら → アカウントを確認

### 連絡先 & キー

- 連絡先：**`tinysweet._.`**
- キー購入：サーバーに参加後、`tinysweet._.` にDM
- 無料キー：サーバー内のギブアウェイに参加

**サポートサーバー：** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**コマンドチャンネル：** [ここをクリック](https://discord.com/channels/1557983883704795217/1558457990259155034)

### 利用可能なプラン

| プラン       | 詳細                        |
|--------------|-----------------------------|
| `trial`      | 回数制限（1～3回）          |
| `monthly`    | 30日間                      |
| `lifetime`   | 永久                        |

> 現在 **Credit Card** と **AgeKey** に対応しています。  
> その他の方法は `Unsupported method` と表示されます。

### 必要条件

- Discord Web：[discord.com/app](https://discord.com/app)
- Chromium ブラウザ（Chrome / Edge / Brave）— Firefox も可
- コンソール（F12）

### 使い方

1. ブラウザで Discord を開き、認証したいアカウントでログイン
2. **F12** を押す → **Console** タブを開く
3. `allow pasting` と入力して Enter
4. **スクリプト全体**（README 下部の折りたたみ部分）を貼り付けて Enter
5. フローティングアイコンをクリック → パネルを開く
6. 認証方法を選択 → **Generate verification link** をクリック
7. リンクが自動でコピーされます。されない場合は **Copy** をクリック
8. サポートサーバーで：`/redeem <key>` → `/verify <link>`
9. ボットが **`success`** と返信するまで待つ

### 認証方法

| Method ID | タイトル     | Vendor | プロバイダー     |
|-----------|--------------|--------|------------------|
| 5         | Credit Card  | 1      | Provided by k-ID |
| 3         | Video Selfie | 1      | Provided by k-ID |
| 1         | ID Scan      | 1      | Provided by k-ID |
| 10        | AgeKey       | 1      | Provided by k-ID |

### トラブルシューティング

| 問題                                 | 解決方法                                                                |
|--------------------------------------|-------------------------------------------------------------------------|
| Verification module unavailable      | ページを再読み込みしてスクリプトを再実行                                |
| Request timed out after 20 seconds   | Discord API が遅い、またはブロックされている。Network タブを確認        |
| コンソールで貼り付けがブロックされる | 先に `allow pasting` と入力                                             |
| アイコンが表示されない               | スクリプトでエラーが発生した可能性あり。コンソールを確認                |
| リンクは開けるが認証に失敗する       | リンクはセッションに紐づいています。認証したいアカウントと同じもので生成 |
| ボットが "No active key" と表示      | 先に `/redeem` を実行するか、`tinysweet._.` にキーを依頼                |
| ボットが "Link expired" と表示       | 新しいリンクを生成して再度 `/verify`                                    |

---

## Español

### Inicio rápido

1. Únete al servidor de soporte → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. Obtén una key (cómprala o gana en sorteo)
3. Ejecuta `/redeem <key>`
4. Genera un enlace de verificación con el script de abajo
5. Ejecuta `/verify <link>`
6. El bot responde **`success`** → revisa tu cuenta

### Contacto & Key

- Contacto: **`tinysweet._.`**
- Comprar key: únete al servidor y envía DM a `tinysweet._.`
- Key gratis: participa en los sorteos del servidor

**Servidor de soporte:** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**Canal de comandos:** [Haz clic aquí](https://discord.com/channels/1557983883704795217/1558457990259155034)

### Planes disponibles

| Plan         | Detalles                     |
|--------------|------------------------------|
| `trial`      | Usos limitados (1–3 veces)   |
| `monthly`    | 30 días                      |
| `lifetime`   | Permanente                   |

> Actualmente soporta **Credit Card** y **AgeKey**.  
> Otros métodos devolverán `Unsupported method`.

### Requisitos

- Discord Web: [discord.com/app](https://discord.com/app)
- Navegador Chromium (Chrome / Edge / Brave) — Firefox también funciona
- Consola (F12)

### Uso

1. Abre Discord en el navegador e inicia sesión con la cuenta que quieres verificar
2. Pulsa **F12** → abre la pestaña **Console**
3. Escribe `allow pasting` y pulsa Enter
4. Pega el **script completo** (sección desplegable al final del README) y pulsa Enter
5. Haz clic en el icono flotante → abre el panel
6. Selecciona un método de verificación → haz clic en **Generate verification link**
7. El enlace se copia automáticamente. Si no, haz clic en **Copy**
8. En el servidor de soporte: `/redeem <key>` → `/verify <link>`
9. Espera a que el bot responda **`success`**

### Métodos de verificación

| Method ID | Título       | Vendor | Proveedor        |
|-----------|--------------|--------|------------------|
| 5         | Credit Card  | 1      | Provided by k-ID |
| 3         | Video Selfie | 1      | Provided by k-ID |
| 1         | ID Scan      | 1      | Provided by k-ID |
| 10        | AgeKey       | 1      | Provided by k-ID |

### Solución de problemas

| Problema                             | Solución                                                                |
|--------------------------------------|-------------------------------------------------------------------------|
| Verification module unavailable      | Recarga la página y vuelve a ejecutar el script                         |
| Request timed out after 20 seconds   | La API de Discord está lenta o bloqueada. Revisa la pestaña Network     |
| Pegar bloqueado en la consola        | Escribe `allow pasting` primero                                         |
| El icono no aparece                  | El script puede haber fallado. Revisa la consola                        |
| El enlace se abre pero falla la verificación | El enlace está vinculado a la sesión. Genéralo desde la misma cuenta |
| El bot dice "No active key"          | Ejecuta `/redeem` primero, o pide una key a `tinysweet._.`              |
| El bot dice "Link expired"           | Genera un enlace nuevo y vuelve a hacer `/verify`                       |

---

<details>
<summary><b>Full Script</b> — click to expand</summary>

```js
(() => {
    const existing = document.getElementById('age-verification-ui');
    if (existing) existing.remove();

    const w = webpackChunkdiscord_app.push([[Symbol()], {}, r => r]);
    webpackChunkdiscord_app.pop();

    function moduleExports(id) {
        try { return w(id); } catch { return null; }
    }

    function findAgeApi() {
        for (const [id, factory] of Object.entries(w.m || {})) {
            const source = Function.prototype.toString.call(factory);
            if (!source.includes('VERIFY_AGE_V2') ||
                !source.includes('AGE_VERIFICATION_METHODS_LOAD_START')) continue;

            const exports = moduleExports(id);
            if (!exports || typeof exports !== 'object') continue;
            const request = Object.values(exports).find(fn => {
                if (typeof fn !== 'function' || fn.length !== 2) return false;
                const code = Function.prototype.toString.call(fn);
                return /method\s*:\s*[^,}]+/.test(code) &&
                    /vendor\s*:\s*[^,}]+/.test(code);
            });
            const loadMethods = Object.values(exports).find(fn => {
                if (typeof fn !== 'function' || fn.length !== 0) return false;
                const code = Function.prototype.toString.call(fn);
                return code.includes('AGE_VERIFICATION_METHODS_LOAD_START') &&
                    code.includes('AGE_VERIFICATION_METHODS_LOAD_SUCCESS');
            });
            if (request) return { request, loadMethods, id };
        }
        return null;
    }

    function findMethodGetters() {
        const getters = [];
        for (const [id, factory] of Object.entries(w.m || {})) {
            const source = Function.prototype.toString.call(factory);
            if (!source.includes('AGE_VERIFICATION_METHODS')) continue;
            const getter = moduleExports(id)?.J;
            if (typeof getter === 'function') getters.push(getter);
        }
        return getters;
    }

    const defaultMethods = [
        { method: 5,  vendor: 1, title: 'Credit Card',  by: 'Provided by k-ID' },
        { method: 3,  vendor: 1, title: 'Video Selfie', by: 'Provided by k-ID' },
        { method: 1,  vendor: 1, title: 'ID Scan',      by: 'Provided by k-ID' },
        { method: 10, vendor: 1, title: 'AgeKey',       by: 'Provided by k-ID' },
    ];
    let methodList = defaultMethods;
    let selectedMethod = methodList.find(x => x.method === 5 && x.vendor === 1) || methodList[0];

    const ageApi = findAgeApi();
    const methodGetters = findMethodGetters();

    (async () => {
        for (const getMethods of methodGetters) {
            try {
                const methods = await getMethods();
                if (Array.isArray(methods) && methods.length) {
                    methodList = methods;
                    populateSelect();
                    setStatus('Ready');
                    return;
                }
            } catch {}
        }
        try { ageApi?.loadMethods?.(); } catch {}
    })();

    const host = document.createElement('div');
    host.id = 'age-verification-ui';
    host.style.cssText = 'position:fixed;inset:0;width:0;height:0;z-index:2147483647;pointer-events:none';
    document.documentElement.appendChild(host);
    const shadow = host.attachShadow({ mode: 'open' });

    const style = document.createElement('style');
    style.textContent = `
        * { box-sizing: border-box; }
        #icon {
            position: fixed; right: 18px; bottom: 18px;
            width: 56px; height: 56px; border-radius: 16px;
            overflow: hidden; background: #5865f2;
            box-shadow: 0 10px 35px rgba(0,0,0,.45);
            cursor: grab; pointer-events: auto;
            touch-action: none; user-select: none;
        }
        #icon.dragging { cursor: grabbing; transform: scale(.97); }
        #icon img { display: block; width: 100%; height: 100%; object-fit: cover; pointer-events: none; }
        #panel {
            position: fixed; right: 18px; bottom: 86px;
            width: 420px; max-width: calc(100vw - 24px);
            display: none; overflow: visible; border-radius: 17px;
            background: #111214; color: #fff;
            border: 1px solid rgba(255,255,255,.08);
            box-shadow: 0 25px 80px rgba(0,0,0,.55);
            font-family: 'gg sans', 'Noto Sans', Whitney, 'Helvetica Neue', Helvetica, Roboto, Arial, sans-serif;
            pointer-events: auto;
        }
        #head {
            height: 52px; padding: 0 12px 0 16px;
            display: flex; align-items: center; justify-content: space-between;
            background: #18191c; border-radius: 17px 17px 0 0; cursor: grab;
            user-select: none; touch-action: none;
        }
        #head.dragging { cursor: grabbing; }
        #title { display: flex; align-items: center; gap: 9px; font-size: 14px; font-weight: 600; letter-spacing: .3px; }
        #dot { display: none; }
        #closeBtn {
            width: 32px; height: 32px; border: 0; border-radius: 8px;
            background: transparent; color: #b5bac1; cursor: pointer;
            display: flex; align-items: center; justify-content: center; transition: .15s;
        }
        #closeBtn:hover { background: #2b2d31; color: #fff; }
        #body { padding: 16px; }
        #methodLabel { display: flex; align-items: center; gap: 7px; margin-bottom: 7px; color: #b5bac1; font-size: 12px; }
        #methodPicker { position: relative; z-index: 10; margin-bottom: 10px; user-select: none; }
        #methodPicker.open { z-index: 20; }
        #methodTrigger {
            width: 100%; height: 46px; padding: 0 13px; border: 1px solid #3f4147;
            border-radius: 11px; outline: none; background: #1e1f22; color: #f2f3f5;
            display: flex; align-items: center; justify-content: space-between;
            text-align: left; cursor: pointer; transition: border-color .15s, background .15s;
        }
        #methodTrigger:hover, #methodPicker.open #methodTrigger { border-color: #5865f2; background: #24252a; }
        #methodCurrent { min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-size: 13px; }
        #methodChevron { width: 16px; height: 16px; color: #949ba4; transition: transform .18s; flex: 0 0 auto; }
        #methodPicker.open #methodChevron { transform: rotate(180deg); }
        #methodMenu {
            display: none; position: absolute; z-index: 5; top: calc(100% + 7px); left: 0; right: 0;
            max-height: 230px; overflow-y: auto; padding: 5px; border: 1px solid #3f4147;
            border-radius: 12px; background: #18191c; box-shadow: 0 14px 35px rgba(0,0,0,.5);
        }
        #methodPicker.open #methodMenu { display: block; }
        .methodOption {
            width: 100%; min-height: 48px; padding: 7px 10px; border: 0; border-radius: 9px;
            display: flex; align-items: center; justify-content: flex-start; gap: 10px;
            background: transparent; color: #dbdee1; text-align: left; cursor: pointer;
            user-select: none; transition: background .12s, color .12s;
        }
        .methodOption:hover, .methodOption:focus-visible { outline: none; background: #2b2d31; color: #fff; }
        .methodOption.active { background: rgba(88,101,242,.17); color: #c9ceff; }
        .methodIcon {
            width: 30px; height: 30px; flex: 0 0 30px; display: grid; place-items: center;
            border-radius: 9px; color: #a5adff; background: rgba(88,101,242,.13);
        }
        .methodIcon svg { width: 16px; height: 16px; }
        .methodText { min-width: 0; display: flex; flex: 1; flex-direction: column; gap: 2px; }
        .methodText strong { font-size: 12px; font-weight: 600; }
        .methodText small { color: #949ba4; font-size: 10px; white-space: nowrap; }
        .methodCheck { width: 15px; height: 15px; color: #a5adff; opacity: 0; flex: 0 0 auto; }
        .methodOption.active .methodCheck { opacity: 1; }
        #urlFrame {
            position: relative; isolation: isolate; width: 100%; height: 48px;
            margin-top: 10px; padding: 2px; border-radius: 12px;
            overflow: hidden; background: #292b36;
            box-shadow: 0 0 0 1px rgba(111,126,255,.28),
                        0 0 10px rgba(88,101,242,.38),
                        0 0 20px rgba(139,92,246,.2);
        }
        #urlFrame::before {
            content: ''; position: absolute; z-index: -1;
            width: 220%; height: 520%; left: -60%; top: -210%;
            background: conic-gradient(from 0deg,
                transparent 0deg 250deg,
                #5865f2 275deg, #38bdf8 292deg,
                #c084fc 310deg, #5865f2 330deg,
                transparent 350deg 360deg);
            animation: urlBorderSpin 2.8s linear infinite;
            filter: drop-shadow(0 0 5px #818cf8);
        }
        #urlFrame::after {
            content: ''; position: absolute; inset: 2px; z-index: 0;
            border-radius: 10px; background: #1e1f22;
        }
        @keyframes urlBorderSpin { to { transform: rotate(360deg); } }
        @media (prefers-reduced-motion: reduce) {
            #urlFrame::before { animation-duration: 12s; }
        }
        #urlInput {
            position: relative; z-index: 1; display: block;
            width: 100%; height: 44px; padding: 0 11px; margin: 0;
            border: 0; border-radius: 10px; outline: none;
            background: transparent; color: #fff; user-select: text;
        }
        #panel, #panel *:not(input) { -webkit-user-select: none; user-select: none; }
        .btn {
            height: 42px; border: 0; border-radius: 10px;
            display: flex; align-items: center; justify-content: center;
            gap: 8px; font-weight: 700; cursor: pointer; transition: .15s;
        }
        .btn svg { width: 15px; height: 15px; flex: 0 0 15px; }
        #methodLabel svg { flex: 0 0 14px; }
        #genBtn {
            width: 100%;
            background: linear-gradient(135deg, #e5a900, #ffd34d);
            color: #242424; letter-spacing: .3px;
        }
        #genBtn:hover:not(:disabled) { background: linear-gradient(135deg, #cc9700, #f0bd32); box-shadow: 0 4px 15px rgba(240,189,50,.35); }
        #genBtn:disabled { opacity: .55; cursor: default; box-shadow: none; }
        #genBtn.success { background: linear-gradient(135deg, #248a50, #57f287); color: #fff; }
        #genBtn.success:hover:not(:disabled) { background: linear-gradient(135deg, #1e7041, #3dcc70); box-shadow: 0 4px 15px rgba(87,242,135,.3); }
        #genBtn.error { background: linear-gradient(135deg, #c0392b, #e74c3c); color: #fff; }
        #genBtn.error:hover:not(:disabled) { background: linear-gradient(135deg, #a93226, #c0392b); box-shadow: 0 4px 15px rgba(231,76,60,.4); }
        #actions { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }
        #copyBtn, #openBtn { background: #2b2d31; color: #dbdee1; }
        #copyBtn:hover, #openBtn:hover { background: #36393f; color: #fff; }
        #statusMsg { min-height: 18px; margin-top: 10px; color: #949ba4; font-size: 12px; line-height: 18px; word-break: break-word; }
        #statusMsg.ok  { color: #57f287; }
        #statusMsg.err { color: #ed4245; }
        @media (max-width: 520px) {
            #panel { left: 12px !important; right: 12px !important; width: auto; max-width: none; bottom: 82px; }
            #icon  { right: 14px; bottom: 14px; }
        }
    `;
    shadow.appendChild(style);

    const iconEl = document.createElement('div');
    iconEl.id = 'icon';
    iconEl.innerHTML = '<img alt="">';
    iconEl.querySelector('img').src = 'https://cdn.discordapp.com/icons/1557983883704795217/fe40ed3b5225f619bfed03c40d33d975.webp?size=80&quality=lossless';

    const panelEl = document.createElement('div');
    panelEl.id = 'panel';

    const headEl = document.createElement('div');
    headEl.id = 'head';
    headEl.innerHTML = `
        <div id="title"><span id="dot"></span><span>Age Verification</span></div>
        <button id="closeBtn" type="button">
            <svg viewBox="0 0 24 24" width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
        </button>`;

    const bodyEl = document.createElement('div');
    bodyEl.id = 'body';

    const methodLabel = document.createElement('div');
    methodLabel.id = 'methodLabel';
    methodLabel.innerHTML = `
        <svg viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="3"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14M4.93 4.93a10 10 0 0 0 0 14.14"/>
        </svg>
        <span>Verification method</span>`;

    const methodPicker = document.createElement('div');
    methodPicker.id = 'methodPicker';
    methodPicker.innerHTML = `
        <button id="methodTrigger" type="button" aria-haspopup="listbox" aria-expanded="false">
            <span id="methodCurrent">Choose verification method</span>
            <svg id="methodChevron" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m6 9 6 6 6-6"/></svg>
        </button>
        <div id="methodMenu" role="listbox" aria-label="Verification methods"></div>`;
    const methodTrigger = methodPicker.querySelector('#methodTrigger');
    const methodCurrent = methodPicker.querySelector('#methodCurrent');
    const methodMenu = methodPicker.querySelector('#methodMenu');

    const genBtn = document.createElement('button');
    genBtn.id = 'genBtn';
    genBtn.className = 'btn';
    genBtn.innerHTML = `
        <svg viewBox="0 0 24 24" width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
            <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
        </svg>
        <span>Generate verification link</span>`;

    const urlFrame = document.createElement('div');
    urlFrame.id = 'urlFrame';
    const urlInput = document.createElement('input');
    urlInput.id = 'urlInput';
    urlInput.readOnly = true;
    urlInput.placeholder = 'Verification URL will appear here';
    urlFrame.appendChild(urlInput);

    const actionsEl = document.createElement('div');
    actionsEl.id = 'actions';

    const copyBtn = document.createElement('button');
    copyBtn.id = 'copyBtn';
    copyBtn.className = 'btn';
    copyBtn.innerHTML = `
        <svg viewBox="0 0 256 256" width="16" height="16" fill="currentColor">
            <path d="M216,32H88a8,8,0,0,0-8,8V80H40a8,8,0,0,0-8,8V216a8,8,0,0,0,8,8H168a8,8,0,0,0,8-8V176h40a8,8,0,0,0,8-8V40A8,8,0,0,0,216,32ZM160,208H48V96H160Zm48-48H176V88a8,8,0,0,0-8-8H96V48H208Z"/>
        </svg>
        <span>Copy link</span>`;

    const openBtn = document.createElement('button');
    openBtn.id = 'openBtn';
    openBtn.className = 'btn';
    openBtn.innerHTML = `
        <svg viewBox="0 0 256 256" width="16" height="16" fill="currentColor">
            <path d="M224,104a8,8,0,0,1-16,0V59.32l-82.34,82.34a8,8,0,0,1-11.32-11.32L196.68,48H152a8,8,0,0,1,0-16h64a8,8,0,0,1,8,8Zm-40,24a8,8,0,0,0-8,8v72H48V80h72a8,8,0,0,0,0-16H48A16,16,0,0,0,32,80V208a16,16,0,0,0,16,16H176a16,16,0,0,0,16-16V136A8,8,0,0,0,184,128Z"/>
        </svg>
        <span>Open</span>`;

    const statusMsg = document.createElement('div');
    statusMsg.id = 'statusMsg';

    actionsEl.append(copyBtn, openBtn);
    bodyEl.append(methodLabel, methodPicker, genBtn, urlFrame, actionsEl, statusMsg);
    panelEl.append(headEl, bodyEl);
    shadow.append(iconEl, panelEl);

    function methodName(item) {
        return item.by ? `${item.title} • ${item.by}` : item.title;
    }

    function populateSelect() {
        methodMenu.innerHTML = '';
        for (const item of methodList) {
            const option = document.createElement('button');
            option.type = 'button';
            option.className = 'methodOption';
            option.setAttribute('role', 'option');
            option.dataset.value = `${item.method}:${item.vendor}`;
            const title = item.title || `Method ${item.method}`;
            const iconPath = /card|payment/i.test(title)
                ? '<rect x="2.5" y="5" width="19" height="14" rx="2"/><path d="M3 10h18"/>'
                : /selfie|video/i.test(title)
                ? '<rect x="3" y="6" width="13" height="12" rx="2"/><path d="m16 10 5-3v10l-5-3z"/>'
                : /id|scan|document/i.test(title)
                ? '<path d="M7 3h7l4 4v14H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2Z"/><path d="M14 3v5h5M9 13h6M9 17h6"/>'
                : /agekey|age key/i.test(title)
                ? '<circle cx="8.5" cy="8.5" r="4.5"/><path d="m12 12 8 8m-3-3 2-2m-5-1 2-2"/>'
                : '<circle cx="12" cy="12" r="9"/><path d="M8 12h8M12 8v8"/>';
            option.innerHTML = `<span class="methodIcon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">${iconPath}</svg></span><span class="methodText"><strong></strong><small></small></span><svg class="methodCheck" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="m5 12 4 4L19 6"/></svg>`;
            option.querySelector('strong').textContent = title;
            option.querySelector('.methodText small').textContent = item.by || '';
            option.addEventListener('click', () => {
                selectedMethod = item;
                methodCurrent.textContent = methodName(item);
                methodMenu.querySelectorAll('.methodOption').forEach(el => {
                    const active = el === option;
                    el.classList.toggle('active', active);
                    el.setAttribute('aria-selected', String(active));
                });
                methodPicker.classList.remove('open');
                methodTrigger.setAttribute('aria-expanded', 'false');
                urlInput.value = '';
                genBtn.classList.remove('success', 'error');
                genBtn.querySelector('span').textContent = 'Generate verification link';
                setStatus('');
            });
            methodMenu.appendChild(option);
        }
        selectedMethod = methodList.find(x => x.method === selectedMethod.method && x.vendor === selectedMethod.vendor) || methodList[0];
        if (selectedMethod) {
            methodCurrent.textContent = methodName(selectedMethod);
            const selected = `${selectedMethod.method}:${selectedMethod.vendor}`;
            methodMenu.querySelectorAll('.methodOption').forEach(el => {
                const active = el.dataset.value === selected;
                el.classList.toggle('active', active);
                el.setAttribute('aria-selected', String(active));
            });
        }
    }

    function setStatus(text, type = '') {
        statusMsg.textContent = text;
        statusMsg.className = type;
    }

    function clamp(el) {
        const rect = el.getBoundingClientRect();
        el.style.left   = `${Math.max(8, Math.min(rect.left, innerWidth  - rect.width  - 8))}px`;
        el.style.top    = `${Math.max(8, Math.min(rect.top,  innerHeight - rect.height - 8))}px`;
        el.style.right  = 'auto';
        el.style.bottom = 'auto';
    }

    function makeDraggable(el, grip, isIcon) {
        let active = false, moved = false;
        let startX = 0, startY = 0, startLeft = 0, startTop = 0;

        grip.addEventListener('pointerdown', e => {
            if (e.button !== 0) return;
            if (e.target.closest?.('#closeBtn')) return;
            active = true; moved = false;
            const rect = el.getBoundingClientRect();
            startX = e.clientX; startY = e.clientY;
            startLeft = rect.left; startTop = rect.top;
            el.style.left = `${startLeft}px`; el.style.top = `${startTop}px`;
            el.style.right = 'auto'; el.style.bottom = 'auto';
            (isIcon ? iconEl : headEl).classList.add('dragging');
            grip.setPointerCapture?.(e.pointerId);
        });

        grip.addEventListener('pointermove', e => {
            if (!active) return;
            const dx = e.clientX - startX;
            const dy = e.clientY - startY;
            if (Math.abs(dx) > 5 || Math.abs(dy) > 5) moved = true;
            if (!moved) return;
            const rect = el.getBoundingClientRect();
            el.style.left = `${Math.max(8, Math.min(startLeft + dx, innerWidth  - rect.width  - 8))}px`;
            el.style.top  = `${Math.max(8, Math.min(startTop  + dy, innerHeight - rect.height - 8))}px`;
            e.preventDefault();
        });

        grip.addEventListener('pointerup', e => {
            if (!active) return;
            active = false;
            (isIcon ? iconEl : headEl).classList.remove('dragging');
            if (isIcon && moved) iconEl.dataset.dragged = '1';
            grip.releasePointerCapture?.(e.pointerId);
        });

        grip.addEventListener('pointercancel', () => {
            active = false; moved = false;
            iconEl.classList.remove('dragging');
            headEl.classList.remove('dragging');
        });
    }

    iconEl.onclick = () => {
        if (iconEl.dataset.dragged === '1') { iconEl.dataset.dragged = '0'; return; }
        const show = panelEl.style.display !== 'block';
        panelEl.style.display = show ? 'block' : 'none';
        if (show) clamp(panelEl);
    };

    const closeBtn = headEl.querySelector('#closeBtn');
    closeBtn.addEventListener('pointerdown', e => e.stopPropagation());
    closeBtn.addEventListener('click', e => { e.stopPropagation(); panelEl.style.display = 'none'; });

    methodTrigger.addEventListener('click', () => {
        const open = !methodPicker.classList.contains('open');
        methodPicker.classList.toggle('open', open);
        methodTrigger.setAttribute('aria-expanded', String(open));
    });
    document.addEventListener('pointerdown', e => {
        if (!host.contains(e.target) && !methodPicker.contains(e.target)) {
            methodPicker.classList.remove('open');
            methodTrigger.setAttribute('aria-expanded', 'false');
        }
    });
    methodTrigger.addEventListener('keydown', e => {
        if (e.key === 'Escape') {
            methodPicker.classList.remove('open');
            methodTrigger.setAttribute('aria-expanded', 'false');
        }
        if (e.key === 'ArrowDown' || e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            methodPicker.classList.add('open');
            methodTrigger.setAttribute('aria-expanded', 'true');
            methodMenu.querySelector('.methodOption')?.focus();
        }
    });
    methodMenu.addEventListener('keydown', e => {
        const options = [...methodMenu.querySelectorAll('.methodOption')];
        const index = options.indexOf(shadow.activeElement);
        if (e.key === 'ArrowDown' || e.key === 'ArrowUp') {
            e.preventDefault();
            options[(index + (e.key === 'ArrowDown' ? 1 : -1) + options.length) % options.length]?.focus();
        } else if (e.key === 'Escape') {
            methodPicker.classList.remove('open');
            methodTrigger.setAttribute('aria-expanded', 'false');
            methodTrigger.focus();
        }
    });

    genBtn.onclick = async () => {
        genBtn.classList.remove('error', 'success');
        genBtn.disabled = true;
        genBtn.querySelector('span').textContent = 'Generating...';
        urlInput.value = '';
        setStatus('Contacting Discord...');
        try {
            const api = findAgeApi();
            if (typeof api?.request !== 'function') throw new Error('Verification module unavailable');
            const res = await Promise.race([
                api.request(selectedMethod.method, selectedMethod.vendor),
                new Promise((_, reject) => setTimeout(() => reject(new Error('Request timed out after 20 seconds')), 20000))
            ]);
            const link = res?.verification_webview_url;
            if (!link) throw new Error('Discord did not return a verification URL');
            genBtn.classList.remove('error');
            genBtn.classList.add('success');
            urlInput.value = link;
            try {
                await navigator.clipboard.writeText(link);
                setStatus('Generated and copied to clipboard', 'ok');
            } catch {
                setStatus('Verification link generated', 'ok');
            }
            console.log('[Age Verification]', res);
        } catch (e) {
            console.error('[Age Verification]', e);
            const rawError = e?.message || String(e);
            const requestUrl = e?.request?.url || e?.config?.url || e?.response?.url || e?.url || e?.path;
            const requestMethod = e?.request?.method || e?.config?.method || e?.response?.config?.method || e?.method || 'POST';
            const statusCode = e?.response?.status ?? e?.status ?? e?.statusCode;
            const cleanError = rawError
                .replace(/(?:GET|POST|PUT|PATCH|DELETE)\s+\/age-verification\/verify\/v\w+\s*\[\d{3}\]\s*:?\s*/i, '')
                .trim();
            const detail = requestUrl
                ? `${requestMethod.toUpperCase()} ${requestUrl}${statusCode != null ? ` [${statusCode}` : ''}${cleanError ? ` — ${cleanError}` : ''}`
                : rawError.replace(/\/age-verification\/verify\/vxxx/gi, requestUrl || '');
            setStatus(detail, 'err');
            genBtn.classList.remove('success');
            genBtn.classList.add('error');
            genBtn.querySelector('span').textContent = 'Try again';
        } finally {
            genBtn.disabled = false;
            if (!genBtn.classList.contains('error')) {
                genBtn.querySelector('span').textContent = genBtn.classList.contains('success') ? 'Link generated' : 'Generate verification link';
            }
        }
    };

    copyBtn.onclick = async () => {
        if (!urlInput.value) { setStatus('No verification link', 'err'); return; }
        try {
            await navigator.clipboard.writeText(urlInput.value);
            setStatus('Copied to clipboard', 'ok');
        } catch {
            urlInput.select();
            document.execCommand('copy');
            setStatus('Copied to clipboard', 'ok');
        }
    };

    openBtn.onclick = () => {
        if (!urlInput.value) { setStatus('No verification link', 'err'); return; }
        window.open(urlInput.value, '_blank', 'noopener,noreferrer');
    };

    makeDraggable(iconEl,  iconEl, true);
    makeDraggable(panelEl, headEl, false);

    addEventListener('resize', () => {
        clamp(iconEl);
        if (panelEl.style.display === 'block') clamp(panelEl);
    });

    populateSelect();
    setStatus(methodList.length + ' verification methods available');
    console.log('%c[Age Verification] Ready', 'color:#5865f2;font-weight:bold');
})();
```
</details>
```
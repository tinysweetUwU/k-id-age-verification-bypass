# k-ID Age Verification Bypass

[![Support](https://img.shields.io/discord/1557983883704795217?style=for-the-badge&logo=discord&logoColor=white&label=Support&color=5865F2)](https://discord.gg/wkwsthag5D)
[![Status](https://img.shields.io/badge/Status-Working-success?style=for-the-badge)](https://discord.gg/wkwsthag5D)

> Discord bot that automatically completes **k-ID Age Verification** for you.

**Languages:** [English](README.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Español](README.es.md)

<a href="https://ko-fi.com/tinysweet"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=3" width="145" alt="Support me on Ko-fi"></a>

---

### Quick Start

1. Join the support server → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. Get a key (buy or win giveaway)
3. Generate a verification link with the script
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
| `trial`    | 24 hours (time-limited)      |
| `1 day`    | 1 day                        |
| `7 day`    | 7 days                       |
| `30 day`   | 30 days                      |
| `lifetime` | Never expires                |

> View all plans and details on the website: [https://tizenteam.xyz](https://tizenteam.xyz)

> Currently supports **Credit Card**, **AgeKey**, and **ID Scan**.  
> For **ID Scan**, choose **Vietnamese (`vi`)** in the panel **Locale** before generating the verification link.  
> For **Credit Card** and **AgeKey**, leave **Locale** at **Default (no override)**.  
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
6. Choose the verification method:
   - **ID Scan**: set **Locale** to **Vietnamese (`vi`)** before generating the link
   - **Credit Card** / **AgeKey**: leave **Locale** at **Default (no override)**
7. Click **Generate verification link**
8. The link is auto-copied. If not, click **Copy**

![Generate verification link](panel%20generate%20link.png)

**Step 2 – Redeem your key** *(skip if you already redeemed)*

Go to the command channel:  
👉 [https://discord.com/channels/1557983883704795217/1558457990259155034](https://discord.com/channels/1557983883704795217/1558457990259155034)

> If you already have a key and already ran `/redeem`, skip this step.

Run the command:

```
/redeem key:your-key-here
```

> Replace `your-key-here` with the actual key you received.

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

### Video Guide

[![Detailed step-by-step video guide](https://img.youtube.com/vi/c6zHyAJZEvM/maxresdefault.jpg)](https://www.youtube.com/watch?v=c6zHyAJZEvM)

> Watch the full step-by-step guide: [https://www.youtube.com/watch?v=c6zHyAJZEvM](https://www.youtube.com/watch?v=c6zHyAJZEvM)

### Verification methods

| Method ID | Title        | Vendor | Provider         | Bot support |
|-----------|--------------|--------|------------------|-------------|
| 5         | Credit Card  | 1      | Provided by k-ID | Supported (default locale) |
| 3         | Video Selfie | 1      | Provided by k-ID | Unsupported |
| 1         | ID Scan      | 1      | Provided by k-ID | Supported (select **Vietnamese (`vi`)** locale before generating link) |
| 10        | AgeKey       | 1      | Provided by k-ID | Supported (default locale) |

Plans and details: [https://tizenteam.xyz](https://tizenteam.xyz)

### Troubleshooting

| Problem                              | Fix                                                                      |
|--------------------------------------|--------------------------------------------------------------------------|
| Verification module unavailable      | Reload the page and re-run the script                                    |
| Request timed out after 20 seconds   | Discord API slow or blocked. Check the Network tab                       |
| Paste blocked in console             | Type `allow pasting` first                                               |
| Icon does not appear                 | Script may have thrown. Check the console for errors                     |
| Link opens but verification fails    | Link is session-bound. Generate from the same account you want verified  |
| Bot says "No active key"             | Run `/redeem` first, or ask `tinysweet._.` for a key                     |
| Bot says "Link expired"              | Generate a fresh link and `/verify` again                                |

### Disclaimer

This project is an independent community tool and is **not affiliated with, endorsed by, or connected to Discord, k-ID, Stripe, Veratad, or any other provider**. All names, logos, and trademarks belong to their respective owners.

The content is provided **as-is** without warranty of any kind. Users are responsible for following the terms and rules of the services they use.

### DMCA Notice and Takedown

A disclaimer states ownership and non-affiliation. It is **not** a DMCA notice. Under 17 U.S.C. § 512(c)(3), a copyright owner or authorized agent sends a written takedown notice to request removal of allegedly infringing material.

To send a takedown request for this repository, contact **`tinysweet._.`** on Discord and include:

- Your signature or electronic signature
- Identification of the copyrighted work
- The exact file or location in this repository
- Your contact information
- A good-faith belief statement that the use is not authorized
- A statement that the information is accurate and that you are authorized to act for the rights holder

Valid requests will be reviewed and handled promptly.

---

<details>
<summary><b>Full Script</b> — click to expand</summary>

```js
(() => {
    const existing = document.getElementById('age-verification-ui');
    if (existing) existing.remove();

    let w = null;
    try {
        w = webpackChunkdiscord_app.push([[Symbol('av')], {}, r => (w = r, r)]);
        webpackChunkdiscord_app.pop();
    } catch {}
    if (typeof w !== 'function') throw new Error('webpack runtime unavailable');

    const sourceOf = fn => {
        try { return Function.prototype.toString.call(fn); } catch { return ''; }
    };

    function findLocaleStore() {
        for (const [id, factory] of Object.entries(w.m || {})) {
            const source = sourceOf(factory);
            if (!source.includes('USER_SETTINGS_LOCALE_OVERRIDE')) continue;
            let exp;
            try { exp = w(id); } catch { continue; }
            if (!exp || typeof exp !== 'object') continue;
            for (const value of Object.values(exp)) {
                if (value && typeof value === 'object' && 'locale' in value && 'systemLocale' in value) {
                    return value;
                }
            }
        }
        return null;
    }

    function findLocaleOptions() {
        const out = [];
        for (const factory of Object.values(w.m || {})) {
            const source = sourceOf(factory);
            if (!source.includes('postgresLang') || !source.includes('"code":"en-US"')) continue;
            const re = /"englishName":"([^"]+)","code":"([^"]+)"/g;
            let m;
            while ((m = re.exec(source))) {
                let name = m[1];
                try { name = JSON.parse(`"${name}"`); } catch {}
                out.push({ code: m[2], name });
            }
            if (out.length) break;
        }
        return out;
    }

    function findDispatcher() {
        let fallback = null;
        for (const [id, factory] of Object.entries(w.m || {})) {
            const source = sourceOf(factory);
            const score =
                (source.includes('persist') ? 3 : 0) +
                (source.includes('addBreadcrumb') ? 2 : 0) +
                (source.includes('mk') ? 1 : 0);
            if (!score) continue;
            let exp;
            try { exp = w(id); } catch { continue; }
            if (!exp || typeof exp !== 'object') continue;
            for (const value of Object.values(exp)) {
                if (!value || typeof value !== 'object') continue;
                if (typeof value.dispatch !== 'function') continue;
                if (typeof value.subscribe === 'function') return value;
                if (!fallback) fallback = value;
            }
        }
        return fallback;
    }

    function discover() {
        let rest = null;
        let bestScore = -1;
        let tokenGetter = null;
        const paths = new Set();

        for (const [id, factory] of Object.entries(w.m || {})) {
            const source = sourceOf(factory);

            if (source.includes('age-verification') || source.includes('safety-hub')) {
                const re = /["'](\/[A-Za-z0-9@/._-]*(?:age-verification|safety-hub)\/[A-Za-z0-9/_-]+)["']/g;
                let m;
                while ((m = re.exec(source))) paths.add(m[1]);
            }

            if (!tokenGetter && source.includes('getSuspendedUserToken')) {
                let exp;
                try { exp = w(id); } catch {}
                if (exp && typeof exp === 'object') {
                    for (const value of Object.values(exp)) {
                        if (value && typeof value === 'object' && typeof value.getSuspendedUserToken === 'function') {
                            tokenGetter = () => value.getSuspendedUserToken();
                            break;
                        }
                    }
                }
            }

            if (source.includes('rejectWithError')) {
                let exp;
                try { exp = w(id); } catch {}
                if (exp && typeof exp === 'object') {
                    for (const value of Object.values(exp)) {
                        if (!value || typeof value !== 'object') continue;
                        if (typeof value.post !== 'function' || typeof value.get !== 'function') continue;
                        const code = sourceOf(value.post);
                        const score =
                            (code.includes('rejectWithError') ? 3 : 0) +
                            (code.includes('failImmediatelyWhenRateLimited') ? 2 : 0) +
                            (code.includes('url') ? 2 : 0) +
                            (code.includes('body') ? 1 : 0) +
                            (code.includes('fetch') ? 1 : 0);
                        if (score > bestScore) {
                            bestScore = score;
                            rest = value;
                        }
                    }
                }
            }
        }

        const all = [...paths];
        const pick = test => all.find(test);
        const verify =
            pick(p => /\/verify\/v\d+$/.test(p)) ||
            pick(p => /\/verify$/.test(p)) ||
            pick(p => /verify/i.test(p));
        const methods =
            pick(p => /\/methods\/v\d+$/.test(p)) ||
            pick(p => /\/methods$/.test(p)) ||
            pick(p => /methods/i.test(p));
        const suspendedMethods =
            pick(p => /suspended/i.test(p) && /methods/i.test(p));
        const suspendedVerify =
            pick(p => /^\/safety-hub\/suspended\/request-verification\/v\d+$/.test(p)) ||
            pick(p => /suspended/i.test(p) && /request-verification/i.test(p));

        if (!rest || !verify || !methods) {
            throw new Error('Verification endpoints not found. Open the age verification dialog once, then run again.');
        }

        return { rest, verify, methods, suspendedMethods, suspendedVerify, tokenGetter, all };
    }

    async function loadMethods() {
        if (forceMethods) return defaultMethods.slice();
        const found = discover();
        const token = found.tokenGetter ? found.tokenGetter() : null;
        const useSuspended = Boolean(token && found.suspendedMethods);
        const url = useSuspended ? found.suspendedMethods : found.methods;
        const init = {
            url,
            rejectWithError: true,
            failImmediatelyWhenRateLimited: true
        };
        if (useSuspended) init.body = { token };

        const res = useSuspended ? await found.rest.post(init) : await found.rest.get(init);
        const data = res && res.body ? res.body : {};
        const raw = Array.isArray(data.methods)
            ? data.methods
            : (Array.isArray(data) ? data : []);

        return raw.map(item => ({
            method: item.method,
            vendor: item.vendor,
            title: item.title || item.name || `Method ${item.method}`,
            by: item.provided_by || item.providedBy || 'Provided by k-ID'
        })).filter(item => item.method != null && item.vendor != null);
    }

    async function requestVerification(method, vendor) {
        const found = discover();
        const token = found.tokenGetter ? found.tokenGetter() : null;
        const useSuspended = Boolean(token && found.suspendedVerify);
        const init = {
            url: useSuspended ? found.suspendedVerify : found.verify,
            body: useSuspended ? { token, method, vendor } : { method, vendor },
            rejectWithError: true,
            failImmediatelyWhenRateLimited: true
        };
        const res = await found.rest.post(init);
        return res && res.body;
    }

    const defaultMethods = [
        { method: 5,  vendor: 1, title: 'Credit Card',  by: 'Provided by k-ID' },
        { method: 3,  vendor: 1, title: 'Video Selfie', by: 'Provided by k-ID' },
        { method: 1,  vendor: 1, title: 'ID Scan',      by: 'Provided by k-ID' },
        { method: 10, vendor: 1, title: 'AgeKey',       by: 'Provided by k-ID' },
    ];
    let methodList = defaultMethods;
    let selectedMethod = methodList.find(x => x.method === 5 && x.vendor === 1) || methodList[0];
    let forceMethods = false;

    (async () => {
        try {
            const methods = await loadMethods();
            if (Array.isArray(methods) && methods.length) {
                methodList = methods;
                populateSelect();
                setStatus('Ready');
                return;
            }
        } catch (e) {
            setStatus('Using default methods', 'err');
            return;
        }
        setStatus('Using default methods');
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
        #methodPicker, #localePicker { position: relative; z-index: 10; margin-bottom: 10px; user-select: none; }
        #methodPicker.open, #localePicker.open { z-index: 20; }
        #methodTrigger, #localeTrigger {
            width: 100%; height: 46px; padding: 0 13px; border: 1px solid #3f4147;
            border-radius: 11px; outline: none; background: #1e1f22; color: #f2f3f5;
            display: flex; align-items: center; justify-content: space-between;
            text-align: left; cursor: pointer; transition: border-color .15s, background .15s;
        }
        #methodTrigger:hover, #methodPicker.open #methodTrigger,
        #localeTrigger:hover, #localePicker.open #localeTrigger { border-color: #5865f2; background: #24252a; }
        #methodCurrent, #localeCurrent { min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-size: 13px; }
        #methodChevron, #localeChevron { width: 16px; height: 16px; color: #949ba4; transition: transform .18s; flex: 0 0 auto; }
        #methodPicker.open #methodChevron, #localePicker.open #localeChevron { transform: rotate(180deg); }
        #methodMenu, #localeMenu {
            display: none; position: absolute; z-index: 5; top: calc(100% + 7px); left: 0; right: 0;
            max-height: 230px; overflow-y: auto; padding: 5px; border: 1px solid #3f4147;
            border-radius: 12px; background: #18191c; box-shadow: 0 14px 35px rgba(0,0,0,.5);
            scrollbar-width: none; -ms-overflow-style: none;
        }
        #methodMenu::-webkit-scrollbar, #localeMenu::-webkit-scrollbar { display: none; width: 0; height: 0; }
        #methodPicker.open #methodMenu, #localePicker.open #localeMenu { display: block; }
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
    iconEl.querySelector('img').src = 'https://cdn.discordapp.com/icons/1557983883704795217/0308188748cfab4df221e2c06c2ab993.webp?size=100&amp;quality=lossless';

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

    const LOCALE_OPTIONS = [{ code: '', name: 'Default (no override)' }].concat(
        findLocaleOptions().length
            ? findLocaleOptions()
            : [
                { code: 'en-US', name: 'English, US' },
                { code: 'vi', name: 'Vietnamese' }
            ]
    );

    const localeStore = findLocaleStore();
    const dispatcher = findDispatcher();
    let originalLocale = null;
    try { originalLocale = localeStore?.locale ?? null; } catch {}

    const localePicker = document.createElement('div');
    localePicker.id = 'localePicker';
    localePicker.innerHTML = `
        <button id="localeTrigger" type="button" aria-haspopup="listbox" aria-expanded="false">
            <span id="localeCurrent">Default (no override)</span>
            <svg id="localeChevron" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m6 9 6 6 6-6"/></svg>
        </button>
        <div id="localeMenu" role="listbox" aria-label="Locale"></div>`;
    const localeTrigger = localePicker.querySelector('#localeTrigger');
    const localeCurrent = localePicker.querySelector('#localeCurrent');
    const localeMenu = localePicker.querySelector('#localeMenu');

    for (const item of LOCALE_OPTIONS) {
        const option = document.createElement('button');
        option.type = 'button';
        option.className = 'methodOption';
        option.setAttribute('role', 'option');
        option.dataset.code = item.code;
        option.innerHTML = `<span class="methodText"><strong></strong><small></small></span>`;
        option.querySelector('strong').textContent = item.name;
        option.querySelector('.methodText small').textContent = item.code || 'no override';
        option.addEventListener('click', () => {
            const code = item.code;
            if (!code && originalLocale == null) {
                localeCurrent.textContent = 'Default (no override)';
                localeMenu.querySelectorAll('.methodOption').forEach(el => {
                    const active = el === option;
                    el.classList.toggle('active', active);
                    el.setAttribute('aria-selected', String(active));
                });
                localePicker.classList.remove('open');
                localeTrigger.setAttribute('aria-expanded', 'false');
                setStatus('Locale: default', 'ok');
                return;
            }
            try {
                if (!dispatcher?.dispatch) throw new Error('dispatcher unavailable');
                dispatcher.dispatch({
                    type: 'USER_SETTINGS_LOCALE_OVERRIDE',
                    locale: code || originalLocale
                });
                localeCurrent.textContent = code ? `${item.name} (${code})` : 'Default (no override)';
                localeMenu.querySelectorAll('.methodOption').forEach(el => {
                    const active = el === option;
                    el.classList.toggle('active', active);
                    el.setAttribute('aria-selected', String(active));
                });
                localePicker.classList.remove('open');
                localeTrigger.setAttribute('aria-expanded', 'false');
                setStatus(code ? `Locale: ${code}` : 'Locale: default', 'ok');
            } catch (e) {
                setStatus('Locale override failed', 'err');
            }
        });
        localeMenu.appendChild(option);
    }
    const firstLocaleOption = localeMenu.querySelector('.methodOption');
    if (firstLocaleOption) {
        firstLocaleOption.classList.add('active');
        firstLocaleOption.setAttribute('aria-selected', 'true');
    }

    localeTrigger.addEventListener('click', () => {
        const open = !localePicker.classList.contains('open');
        localePicker.classList.toggle('open', open);
        localeTrigger.setAttribute('aria-expanded', String(open));
    });
    const closeLocale = () => {
        localePicker.classList.remove('open');
        localeTrigger.setAttribute('aria-expanded', 'false');
    };
    document.addEventListener('pointerdown', e => {
        if (!host.contains(e.target)) closeLocale();
    });
    shadow.addEventListener('pointerdown', e => {
        if (!localePicker.contains(e.target)) closeLocale();
    });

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

    const forceBtn = document.createElement('button');
    forceBtn.id = 'forceBtn';
    forceBtn.className = 'btn';
    forceBtn.textContent = 'Show hidden methods';
    forceBtn.style.cssText = 'width:100%;height:34px;margin-bottom:10px;background:#2b2d31;color:#dbdee1;font-size:12px';

    const genBtn = document.createElement('button');
    genBtn.id = 'genBtn';
    genBtn.className = 'btn';
    genBtn.innerHTML = `
        <svg viewBox="0 0 24 24" width="15" height="15" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
            <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
        </svg>
        <span id="genLabel">Generate verification link</span>`;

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
    bodyEl.append(methodLabel, localePicker, methodPicker, forceBtn, genBtn, urlFrame, actionsEl, statusMsg);
    panelEl.append(headEl, bodyEl);
    shadow.append(iconEl, panelEl);

    const genLabel = shadow.querySelector('#genLabel');

    forceBtn.onclick = async () => {
        forceMethods = !forceMethods;
        forceBtn.textContent = forceMethods ? 'Using hidden methods' : 'Show hidden methods';
        forceBtn.style.background = forceMethods ? '#4e456f' : '#2b2d31';

        if (forceMethods) {
            methodList = defaultMethods.slice();
            selectedMethod = methodList.find(x => x.method === 5 && x.vendor === 1) || methodList[0];
            populateSelect();
            setStatus('Hidden methods enabled');
            return;
        }

        setStatus('Loading methods...');
        try {
            const methods = await loadMethods();
            methodList = Array.isArray(methods) && methods.length ? methods : defaultMethods.slice();
            selectedMethod = methodList.find(x => x.method === 5 && x.vendor === 1) || methodList[0];
            populateSelect();
            setStatus('Ready');
        } catch (e) {
            methodList = defaultMethods.slice();
            selectedMethod = methodList[0];
            populateSelect();
            setStatus('Using default methods', 'err');
        }
    };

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
            option.innerHTML = `<span class="methodText"><strong></strong><small></small></span>`;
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
                genLabel.textContent = 'Generate verification link';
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
        genLabel.textContent = 'Generating...';
        urlInput.value = '';
        setStatus('Contacting Discord...');
        try {
            const res = await Promise.race([
                requestVerification(selectedMethod.method, selectedMethod.vendor),
                new Promise((_, reject) => setTimeout(() => reject(new Error('Request timed out after 20 seconds')), 20000))
            ]);
            const link = res?.verification_webview_url;
            if (!link) throw new Error('Discord did not return a verification URL');
            genBtn.classList.remove('error');
            genBtn.classList.add('success');
            genLabel.textContent = 'Link generated';
            urlInput.value = link;
            try {
                await navigator.clipboard.writeText(link);
                setStatus('Generated and copied to clipboard', 'ok');
            } catch {
                setStatus('Verification link generated', 'ok');
            }
            console.log('[Age Verification] success: ' + link);
        } catch (e) {
            const toText = value => {
                if (value == null) return '';
                if (typeof value === 'string') return value;
                if (typeof value === 'number' || typeof value === 'boolean') return String(value);
                try { return JSON.stringify(value); } catch { return String(value); }
            };
            const body = e?.body ?? e?.response?.body ?? e?.data;
            const bodyText = body ? toText(body) : '';
            const messageText = typeof e?.message === 'string'
                ? e.message
                : (e instanceof Error ? (e.message || '') : '');
            let raw = messageText || bodyText || toText(e);
            if (messageText && bodyText && !raw.includes(bodyText)) {
                raw = `${messageText} — ${bodyText}`;
            }
            const url =
                e?.request?.url || e?.config?.url ||
                e?.response?.url || e?.response?.config?.url ||
                e?.url || e?.path || '';
            const method =
                e?.request?.method || e?.config?.method ||
                e?.response?.config?.method || e?.method || 'POST';
            const statusFromText = raw.match(/\[(\d{3})\]/);
            const status =
                e?.response?.status ?? e?.status ?? e?.statusCode ??
                (statusFromText ? Number(statusFromText[1])
                    : (/retry_after/i.test(bodyText) ? 429 : null));

            let version = 'v2';
            try {
                const foundNow = discover();
                const endpoint = foundNow.suspendedVerify || foundNow.verify || '';
                const match = endpoint.match(/\/v(\d+)$/);
                if (match) version = `v${match[1]}`;
            } catch {}
            let detail = raw.replace(/\/vxxx\b/gi, `/${version}`);

            const path = url ? (() => {
                try { return new URL(url, location.href).pathname; }
                catch { return url; }
            })() : '';
            const shortPath = path.replace(/^\/api\/v\d+/, '');

            if (url && !detail.includes(url) && !detail.includes(shortPath)) {
                detail = `${method.toUpperCase()} ${shortPath}${detail ? ` — ${detail}` : ''}`;
            }
            if (status != null && !detail.includes(`[${status}]`)) {
                detail = `${detail}${detail ? ' — ' : ''}[${status}]`;
            }

            console.error('[Age Verification] error: ' + detail);
            setStatus(detail, 'err');
            genBtn.classList.remove('success');
            genBtn.classList.add('error');
            genLabel.textContent = 'Try again';
        } finally {
            genBtn.disabled = false;
            if (!genBtn.classList.contains('error') && !genBtn.classList.contains('success')) {
                genLabel.textContent = 'Generate verification link';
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
})();
```
</details>

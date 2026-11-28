# k-ID Age Verification Bypass

[![Support](https://img.shields.io/discord/1557983883704795217?style=for-the-badge&logo=discord&logoColor=white&label=Support&color=5865F2)](https://discord.gg/wkwsthag5D)
[![Status](https://img.shields.io/badge/Status-Working-success?style=for-the-badge)](https://discord.gg/wkwsthag5D)

> Discord ボットが **k-ID Age Verification** を自動で完了します。

**言語:** [English](README.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Español](README.es.md)

<a href="https://ko-fi.com/tinysweet"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=3" width="145" alt="Support me on Ko-fi"></a>

---

### クイックスタート

1. サポートサーバーに参加 → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. キーを取得（購入またはギブアウェイ）
3. スクリプトで認証リンクを生成
4. コマンドチャンネルでコマンドを実行
5. ボットが **Success** と返信したら → アカウントを確認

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

**ステップ1 – リンク生成**

1. ブラウザで Discord を開き、認証したいアカウントでログイン
2. **F12** を押す → **Console** タブを開く
3. `allow pasting` と入力して Enter
4. **スクリプト全体**（[English README](README.md) 下部）を貼り付けて Enter
5. フローティングアイコンをクリック → パネルを開く
6. 認証方法を選択 → **Generate verification link** をクリック
7. リンクが自動でコピーされます。されない場合は **Copy** をクリック

![Generate verification link](panel%20generate%20link.png)

**ステップ2 – キーのリディーム**（すでにリディーム済みならスキップ）

コマンドチャンネルへ：  
👉 [https://discord.com/channels/1557983883704795217/1558457990259155034](https://discord.com/channels/1557983883704795217/1558457990259155034)

> すでにキーがあり `/redeem` を実行済みの場合は、このステップをスキップしてください。

コマンドを実行：

```
/redeem key:あなたのキー
```

> `あなたのキー` を実際に受け取ったキーに置き換えてください。

![Redeem key](redeem%20key.png)

**ステップ3 – リンク認証**

同じチャンネルで実行：

```
/verify link:https://family.k-id.com/verify?token=...
```

![Verify link](verify%20link.png)

**ステップ4 – 成功**

ボットが成功メッセージを返信します：

![Success](success.png)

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

> 完全なスクリプトは [English README](README.md) の下部を確認してください。
```

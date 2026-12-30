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
| `trial`      | 24時間（時間制限）          |
| `1 day`      | 1日間                       |
| `7 day`      | 7日間                       |
| `30 day`     | 30日間                      |
| `lifetime`   | 無期限（有効期限なし）      |

> すべてのプランと詳細はウェブサイトで確認：[https://tizenteam.xyz](https://tizenteam.xyz)

> 現在 **Credit Card**、**AgeKey**、**ID Scan** に対応しています。  
> **ID Scan** の場合、リンク生成前にパネルの **Locale** を **Vietnamese (`vi`)** に設定してください。  
> **Credit Card** と **AgeKey** は **Locale** を **Default (no override)** のままにしてください。  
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
6. 認証方法を選択：
   - **ID Scan**：リンク生成前に **Locale** を **Vietnamese (`vi`)** に設定
   - **Credit Card** / **AgeKey**：**Locale** は **Default (no override)** のまま
7. **Generate verification link** をクリック
8. リンクが自動でコピーされます。されない場合は **Copy** をクリック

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

### 動画ガイド

[![詳細なステップバイステップ動画ガイド](https://img.youtube.com/vi/c6zHyAJZEvM/maxresdefault.jpg)](https://www.youtube.com/watch?v=c6zHyAJZEvM)

> 詳細なステップバイステップガイドを見る: [https://www.youtube.com/watch?v=c6zHyAJZEvM](https://www.youtube.com/watch?v=c6zHyAJZEvM)

### 認証方法

| Method ID | タイトル     | Vendor | プロバイダー     | ボット対応 |
|-----------|--------------|--------|------------------|------------|
| 5         | Credit Card  | 1      | Provided by k-ID | 対応（既定 locale） |
| 3         | Video Selfie | 1      | Provided by k-ID | 非対応 |
| 1         | ID Scan      | 1      | Provided by k-ID | 対応（生成前に **Vietnamese (`vi`)** を選択） |
| 10        | AgeKey       | 1      | Provided by k-ID | 対応（既定 locale） |

プランと詳細：[https://tizenteam.xyz](https://tizenteam.xyz)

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

### 免責事項

本プロジェクトは独立したコミュニティツールであり、**Discord、k-ID、Stripe、Veratad、およびその他の提供元と提携、承認、関連付けされていません**。すべての名称、ロゴ、商標は各権利者に帰属します。

本内容は**現状のまま**提供され、いかなる保証も付随しません。利用者は利用するサービスの規約およびルールを遵守する責任を負います。

### DMCA 通知と削除請求

免責事項は権利帰属と非関連を表明するものであり、**DMCA 通知ではありません**。17 U.S.C. § 512(c)(3) に基づき、著作権者または権限ある代理人が侵害が疑われる資料の削除を求める書面通知を送ります。

本リポジトリへの削除請求は Discord で **`tinysweet._.`** に連絡し、以下を含めてください。

- 本人または権限ある代理人の署名または電子署名
- 著作権対象作品の特定
- 本リポジトリ内の該当ファイルまたは場所
- 連絡先情報
- 使用が許可されていないと誠実に信じている旨の表明
- 記載内容が正確であり権利者を代理する権限がある旨の表明

有効な請求は速やかに確認し対応します。

```

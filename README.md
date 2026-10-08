# 公開用リポジトリ（プライバシー・アカウント削除）

アプリ本体は **private** のまま、**このフォルダだけ**を別の **public** GitHub リポジトリに置き、GitHub Pages で公開します。

## 含まれるファイル

| ファイル | 用途 |
|----------|------|
| `index.html` | 入口 |
| `privacy-policy.html` | Play / App Store のプライバシーポリシー URL |
| `account-deletion.html` | Play「データの削除」用の説明 URL |

## 1. 公開リポジトリを作る

例: リポジトリ名 `music-practice-legal`（public）

```bash
# このフォルダだけコピーして新リポジトリを作る例
cd /path/to/music-practice-apuri/docs/public
git init -b main
git add index.html privacy-policy.html account-deletion.html README.md
git commit -m "Add public privacy policy and account deletion pages"
```

GitHub で **New repository** → **Public** → 上記を push:

```bash
git remote add origin https://github.com/<YOUR_USER>/music-practice-legal.git
git push -u origin main
```

## 2. GitHub Pages を有効化

1. 公開リポジトリ → **Settings** → **Pages**
2. **Source**: Deploy from a branch
3. **Branch**: `main` / **Folder**: `/ (root)`
4. 数分後、URL が表示されます（例）  
   `https://<YOUR_USER>.github.io/music-practice-legal/`

## 3. ストアに登録する URL

| 項目 | URL 例 |
|------|--------|
| プライバシーポリシー | `https://<YOUR_USER>.github.io/music-practice-legal/privacy-policy.html` |
| アカウント削除 | `https://<YOUR_USER>.github.io/music-practice-legal/account-deletion.html` |

## 4. アプリ側（private リポジトリ）

EAS Secrets または `.env`（コミットしない）:

```bash
EXPO_PUBLIC_PRIVACY_POLICY_URL=https://<YOUR_USER>.github.io/music-practice-legal/privacy-policy.html
```

`app.config.ts` の `extra.privacyPolicyUrl` に焼き込まれます。  
アカウント削除 URL は主に **Play Console の「データの削除」** 欄に直接貼ります。

## 5. 文言を更新するとき

1. アプリ内の正本: `lib/legal/privacyPolicySections.ts`
2. 公開 HTML を同期: `docs/public/privacy-policy.html` を更新（または生成スクリプトを後から追加）
3. **公開リポジトリだけ** commit & push（本体アプリは private のまま）

## 注意

- `.env` や Supabase キーは **絶対に公開リポジトリに含めない**
- このフォルダには HTML のみを置く想定

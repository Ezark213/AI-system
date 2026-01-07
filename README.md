# AI-system

経費精算自動化システム - 証憑アップロード → AI抽出 → freee会計連携

## 概要

領収書・レシートをアップロードすると、Gemini AIが自動で情報を抽出し、freee会計に取引として登録するシステム。

## アーキテクチャ

```
Webアプリ (Next.js) → Google Drive → GAS + Gemini → freee会計
```

## ディレクトリ構成

```
AI-system/
├── web/                    # Next.jsアプリ
│   ├── app/
│   │   ├── page.tsx        # アップロード画面
│   │   ├── dashboard/      # 処理状況
│   │   └── api/
│   │       ├── auth/       # NextAuth
│   │       └── upload/     # Driveアップロード
│   ├── components/
│   ├── lib/
│   └── package.json
├── gas/                    # Google Apps Script
│   ├── main.js             # エントリポイント
│   ├── drive-scanner.js    # Driveスキャン
│   ├── gemini-extractor.js # Gemini抽出
│   ├── freee-client.js     # freee API
│   └── sheets-db.js        # Sheets操作
└── docs/
    └── DESIGN.md           # 設計書
```

## 技術スタック

- **Frontend**: Next.js 14 (App Router)
- **Auth**: NextAuth.js + Google OAuth
- **Storage**: Google Drive
- **Processing**: Google Apps Script + Gemini 2.0 Flash
- **Database**: Google Sheets
- **Accounting**: freee API

## セットアップ

詳細は [docs/DESIGN.md](docs/DESIGN.md) を参照。

### 必要な準備

1. Google Cloud Project（Drive API, Gemini API有効化）
2. freeeアプリ登録（Client ID/Secret取得）
3. Vercelアカウント

## ライセンス

MIT

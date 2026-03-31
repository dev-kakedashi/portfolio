# OneFit v1.0（MVPリリース）

## 🎉 リリース概要

食事・トレーニング・身体情報を管理し、  
日々のカロリー収支を可視化するボディメイク管理アプリをリリースしました。

本バージョンでは、健康管理の基本となる機能を中心に実装し、  
日々の記録と可視化ができるMVPとして構築しています。

---

## 🚀 主な機能

### ■ 身体設定

* 身長・体重・年齢・性別・活動レベルの登録
* 基礎代謝（BMR）の自動計算
* 必須カロリー（TDEE）の自動算出

---

### ■ 食事記録

* 食事内容の登録
* カロリーの記録
* 日付ごとの管理

---

### ■ トレーニング記録

* トレーニング内容の登録
* 消費カロリーの記録
* 日付ごとの管理

---

### ■ ダッシュボード

* 1日のカロリー収支の可視化
* 摂取カロリー / 消費カロリーの表示
* プロフィール登録有無の判定

---

## 🛠 技術構成

### Backend
* FastAPI（Python）
* SQLAlchemy / Alembic

### Frontend
* React / TypeScript
* Vite / Tailwind CSS

### Infrastructure
* Docker / Docker Compose
* Nginx

### CI / テスト
* pytest / Vitest
* GitHub Actions（自動テスト）

---

## 🏗 設計のポイント

* レイヤ分離（Controller / Service / Repository）による保守性の向上
* エラーコード設計による一貫した例外管理
* REST APIベースのシンプルな構成
* テストおよびCIによる品質担保

---

## 🔗 関連リンク

[github_OneFit v1.0](https://github.com/dev-kakedashi/OneFit/releases/tag/release)

---

## 💡 補足

今後は段階的に機能拡張を行い、ボディメイクを一つのアプリで完結できるプロダクトへと発展させていきます。
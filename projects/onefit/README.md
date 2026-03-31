# OneFit（フィットネスアプリ）

体調・食事・トレーニングを一元管理し、  
日々のカロリー収支を可視化するWebアプリです。

---

## 📌 アプリ概要

OneFitは、日々の「食事・運動・身体情報」を一元管理し、  
カロリー収支をベースにした健康管理をサポートするアプリです。

「どれくらい食べたか」「どれくらい消費したか」を可視化し、  
継続しやすい体調管理を実現することを目的としています。

---

## 🖼 画面イメージ

![Dashboard](../images/onefit/dashboard.png)
![meal](../images/onefit/meal.png)
![profile](../images/onefit/profile.png)
![workout](../images/onefit/workout.png)

---

## 🚀 主な機能

* 基礎代謝・必須カロリーの自動計算
* 食事記録（摂取カロリー管理）
* トレーニング記録（消費カロリー管理）
* 1日のカロリー収支の可視化

---

## 🛠 技術スタック

### Backend

* FastAPI（Python）
* SQLAlchemy / Alembic

### Frontend

* React / TypeScript
* Vite / React Router / Tailwind CSS

### Database

* MySQL

### Infrastructure

* Docker / Docker Compose / Nginx

### CI

* GitHub Actions

---

## 🧪 テスト・品質

* pytest / Vitest による単体テスト
* レイヤ分離（Controller / Service / Repository / Domain）による責務の明確化と変更影響の局所化
* mockを用いた依存切り離し
* GitHub Actions による自動テスト（CI）

👉 詳細: [テスト方針](./testing.md)

---

## 🏗 設計の特徴

* レイヤ分離（Controller / Service / Repository / Domain）による責務の明確化
* エラーコード設計による一貫した例外管理
* REST APIベースのシンプルな設計
* フロントエンドとバックエンドの分離

---

## 📚 ドキュメント

### 基本設計

* [概要](./overview.md)
* [機能一覧（最新版）](./features.md)
* [DB設計](./database.md)

### 技術仕様

* [API仕様](./api.md)
* [エラー仕様](./errors.md)
* [テスト方針](./testing.md)

### リリース履歴

* [リリース履歴](././releases/CHANGELOG.md)

---

## 🔗 Repository

* [OneFit](https://github.com/dev-kakedashi/OneFit)

---

## 🚀 今後の展開

OneFitは「料理・筋トレ・体調管理を一つのアプリで完結する」ことを目指して開発しています。

### 📌 機能拡張の方向性

#### 食事・栄養管理

* 食材 / レシピ管理
* カロリー・栄養素（PFC）の可視化
* 水分摂取・サプリ管理

#### トレーニング管理

* メニュー管理
* セット・回数・重量の記録
* 部位別トレーニング量の可視化

#### 体調・身体管理

* 体重の推移グラフ
* 体調メモ
* 睡眠時間の目安

#### 分析・目標管理

* 週間 / 月間レポート
* カロリー収支の分析
* 目標設定と改善提案


## 💡 このプロジェクトで意識したこと

* 継続的に改善・機能追加できる設計（段階的に拡張可能な構成）
* テストとCIによる品質担保

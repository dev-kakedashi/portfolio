# DB設計

---

## 1. 概要

- DBMS: MySQL 8.0
- ORM: SQLAlchemy
- Migration: Alembic

### テーブル構成

- users（プロフィール）
- meals（食事記録）
- workouts（トレーニング記録）

---

## 2. 設計方針

- 本アプリは現時点では単一ユーザー前提
- `meals` / `workouts` に `user_id` は持たない
- ダッシュボードのサマリーは保持せず、都度集計
- `created_at` / `updated_at` はアプリケーション側で管理
- `DATETIME` はタイムゾーンを持たない

---

## 3. ER概要

* 現状、外部キー制約はなし
* users: プロフィール情報
* meals: 食事記録
* workouts: トレーニング記録

```mermaid
erDiagram

    users {
        int id PK
        float height
        float weight
        int age
        string gender
        string activity_level
        float basal_metabolism
        float required_calories
        datetime created_at
        datetime updated_at
    }

    meals {
        int id PK
        string meal_name
        int calories
        datetime eaten_at
        string memo
        datetime created_at
        datetime updated_at
    }

    workouts {
        int id PK
        string workout_name
        int burned_calories
        datetime worked_out_at
        string memo
        datetime created_at
        datetime updated_at
    }
```

---

## 4. テーブル一覧

| テーブル名 | 用途 |
|------------|------|
| users | 身体設定および計算済みカロリーの保持 |
| meals | 食事記録の保持 |
| workouts | トレーニング記録の保持 |

---

## 5. テーブル詳細

---

### 5.1 users

| カラム名 | 型 | NULL | PK | AI | 説明 |
|----------|----|------|----|----|------|
| id | INT | × | ○ | ○ | 主キー |
| height | FLOAT | × | - | - | 身長(cm) |
| weight | FLOAT | × | - | - | 体重(kg) |
| age | INT | × | - | - | 年齢 |
| gender | ENUM | × | - | - | 性別 |
| activity_level | ENUM | × | - | - | 活動レベル |
| basal_metabolism | FLOAT | × | - | - | 基礎代謝 |
| required_calories | FLOAT | × | - | - | 必須カロリー |
| created_at | DATETIME | × | - | - | 作成日時 |
| updated_at | DATETIME | × | - | - | 更新日時 |

#### 補足

* 先頭1件を現在のプロフィールとして扱う
* DB上は複数行登録可能（制約なし）
* 基礎代謝・必要カロリーは計算して保存

---

### 5.2 meals

| カラム名 | 型 | NULL | PK | AI | 説明 |
|----------|----|------|----|----|------|
| id | BIGINT | × | ○ | ○ | 主キー |
| meal_name | VARCHAR(100) | × | - | - | 食事名 |
| calories | INT | × | - | - | カロリー |
| eaten_at | DATETIME | × | - | - | 食事日時 |
| memo | TEXT | ○ | - | - | メモ |
| created_at | DATETIME | × | - | - | 作成日時 |
| updated_at | DATETIME | × | - | - | 更新日時 |

#### 補足

* 日次集計は `eaten_at` を基準
* memo は任意入力

---

### 5.3 workouts

| カラム名 | 型 | NULL | PK | AI | 説明 |
|----------|----|------|----|----|------|
| id | BIGINT | × | ○ | ○ | 主キー |
| workout_name | VARCHAR(100) | × | - | - | 種目名 |
| burned_calories | INT | × | - | - | 消費カロリー |
| worked_out_at | DATETIME | × | - | - | 実施日時 |
| memo | TEXT | ○ | - | - | メモ |
| created_at | DATETIME | × | - | - | 作成日時 |
| updated_at | DATETIME | × | - | - | 更新日時 |

#### 補足

* 日次集計は `worked_out_at` を基準
* memo は任意入力

---

## 6. 制約

---

### 6.1 DBレベル制約

| テーブル | 制約 |
|----------|------|
| users | 主キー（id） |
| meals | 主キー（id） |
| workouts | 主キー（id） |

---

### 6.2 アプリケーションレベル制約

#### users

* height > 0
* weight > 0
* age > 0
* gender は列挙値のみ
* activity_level は列挙値のみ

#### meals

* meal_name は空不可
* calories >= 0
* eaten_at は日時形式
* meal_id > 0

#### workouts

* workout_name は空不可
* burned_calories >= 0
* worked_out_at は日時形式
* workout_id > 0

---

## 7. インデックス・外部キー

---

### 7.1 インデックス

* 主キーインデックスのみ
* 補助インデックス（日時系）は未定義

---

### 7.2 外部キー

* 外部キー制約なし

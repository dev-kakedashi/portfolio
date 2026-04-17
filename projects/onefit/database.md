# DB設計

## 1. 概要

- DBMS: MySQL 8.0
- ORM: SQLAlchemy
- Migration: Alembic

### テーブル構成

| テーブル名 | 用途 |
|---|---|
| users | プロフィール情報と計算済みカロリーの保持 |
| meals | 食事記録の保持 |
| workouts | トレーニング記録の保持 |
| water_logs | 水分記録の保持 |
| body_make_plans | ボディメイク計画の保持 |

## 2. 設計方針

- アプリは現時点で単一プロフィール前提だが、DB上は `users` に複数行を登録できる。
- `meals` / `workouts` / `water_logs` に `user_id` は持たない。
- ダッシュボードの集計結果は保持せず、都度集計する。
- `created_at` / `updated_at` は SQLAlchemy の `default` / `onupdate` でアプリケーション側が設定する。
- `DATETIME` はタイムゾーンを持たない naive datetime とする。
- `body_make_plans` は `users` への外部キーを持つ唯一の関連テーブルである。
- `body_make_plans` には `(user_id, effective_from)` の UNIQUE 制約を持たせ、同日付の計画は upsert する。
- `body_make_plans` には `user_id` 単独インデックスも持たせる。
- 計算結果として保存するカラムは、検索時に再計算しない。
- `body_make_plans` は保存時点のプロフィール値から計算した結果を固定保存し、後からプロフィールを更新しても過去計画は再計算しない。

## 3. ER概要

```mermaid
erDiagram
    users ||--o{ body_make_plans : has

    users {
        int id PK
        float height
        float weight
        int age
        string gender
        string activity_level
        float basal_metabolism
        float required_calories
        int daily_water_goal_ml
        datetime created_at
        datetime updated_at
    }

    meals {
        bigint id PK
        string meal_name
        int calories
        datetime eaten_at
        string memo
        datetime created_at
        datetime updated_at
    }

    workouts {
        bigint id PK
        string workout_name
        int burned_calories
        datetime worked_out_at
        string memo
        datetime created_at
        datetime updated_at
    }

    water_logs {
        int id PK
        int amount_ml
        datetime drank_at
        string memo
        datetime created_at
        datetime updated_at
    }

    body_make_plans {
        int id PK
        int user_id FK
        string course
        date effective_from
        int duration_days
        date target_end_date
        float target_weight_kg
        string memo
        float start_weight_kg
        int maintenance_calories
        int daily_calorie_adjustment
        int target_calories
        datetime created_at
        datetime updated_at
    }
```

## 4. テーブル一覧

| テーブル名 | 用途 |
|---|---|
| users | 身体設定および計算済みカロリーの保持 |
| meals | 食事記録の保持 |
| workouts | トレーニング記録の保持 |
| water_logs | 水分記録の保持 |
| body_make_plans | ボディメイク計画の保持 |

## 5. テーブル詳細

### 5.1 users

| カラム名 | 型 | NULL | PK | AI | FK | 説明 |
|---|---|---|---|---|---|---|
| id | INT | × | ○ | ○ | - | 主キー |
| height | FLOAT | × | - | - | - | 身長(cm) |
| weight | FLOAT | × | - | - | - | 体重(kg) |
| age | INT | × | - | - | - | 年齢 |
| gender | ENUM('male', 'female', 'other') | × | - | - | - | 性別 |
| activity_level | ENUM('sedentary', 'light', 'moderate', 'active', 'very_active') | × | - | - | - | 活動レベル |
| basal_metabolism | FLOAT | × | - | - | - | 基礎代謝 |
| required_calories | FLOAT | × | - | - | - | 必要カロリー |
| daily_water_goal_ml | INT | ○ | - | - | - | 1日あたりの水分目標量 |
| created_at | DATETIME | × | - | - | - | 作成日時 |
| updated_at | DATETIME | × | - | - | - | 更新日時 |

#### 補足

- `basal_metabolism` と `required_calories` は `FLOAT` で保持する。
- 計算ロジックは整数を返すが、保存型は現行実装のまま `FLOAT` である。
- `daily_water_goal_ml` は任意項目で、ダッシュボードの日次集計で利用する。
- 実装上は `UserRepository.get_first()` で先頭1件をプロフィールとして扱う。

---

### 5.2 meals

| カラム名 | 型 | NULL | PK | AI | FK | 説明 |
|---|---|---|---|---|---|---|
| id | BIGINT | × | ○ | ○ | - | 主キー |
| meal_name | VARCHAR(100) | × | - | - | - | 食事名 |
| calories | INT | × | - | - | - | カロリー |
| eaten_at | DATETIME | × | - | - | - | 食事日時 |
| memo | TEXT | ○ | - | - | - | メモ |
| created_at | DATETIME | × | - | - | - | 作成日時 |
| updated_at | DATETIME | × | - | - | - | 更新日時 |

#### 補足

- `meal_name` は空白不可の業務ルールがある。
- 一覧取得は `eaten_at` の昇順で返す。
- `memo` は任意入力で、`NULL` を許容する。

---

### 5.3 workouts

| カラム名 | 型 | NULL | PK | AI | FK | 説明 |
|---|---|---|---|---|---|---|
| id | BIGINT | × | ○ | ○ | - | 主キー |
| workout_name | VARCHAR(100) | × | - | - | - | 種目名 |
| burned_calories | INT | × | - | - | - | 消費カロリー |
| worked_out_at | DATETIME | × | - | - | - | 実施日時 |
| memo | TEXT | ○ | - | - | - | メモ |
| created_at | DATETIME | × | - | - | - | 作成日時 |
| updated_at | DATETIME | × | - | - | - | 更新日時 |

#### 補足

- `workout_name` は空白不可の業務ルールがある。
- 一覧取得は `worked_out_at` の昇順で返す。
- `memo` は任意入力で、`NULL` を許容する。

---

### 5.4 water_logs

| カラム名 | 型 | NULL | PK | AI | FK | 説明 |
|---|---|---|---|---|---|---|
| id | INT | × | ○ | ○ | - | 主キー |
| amount_ml | INT | × | - | - | - | 摂取量(ml) |
| drank_at | DATETIME | × | - | - | - | 飲水日時 |
| memo | TEXT | ○ | - | - | - | メモ |
| created_at | DATETIME | × | - | - | - | 作成日時 |
| updated_at | DATETIME | × | - | - | - | 更新日時 |

#### 補足

- `amount_ml` は 0 より大きい値のみを許容する。
- 一覧取得は `drank_at` の昇順で返す。
- `memo` は任意入力で、`NULL` を許容する。

---

### 5.5 body_make_plans

| カラム名 | 型 | NULL | PK | AI | FK | 説明 |
|---|---|---|---|---|---|---|
| id | INT | × | ○ | ○ | - | 主キー |
| user_id | INT | × | - | - | ○ | `users.id` への外部キー |
| course | ENUM('maintenance', 'diet', 'bulk') | × | - | - | - | コース種別 |
| effective_from | DATE | × | - | - | - | 適用開始日 |
| duration_days | INT | × | - | - | - | 期間(日数) |
| target_end_date | DATE | × | - | - | - | 目標終了日 |
| target_weight_kg | FLOAT | × | - | - | - | 目標体重変化量 |
| memo | TEXT | ○ | - | - | - | メモ |
| start_weight_kg | FLOAT | × | - | - | - | 計画開始時点の体重 |
| maintenance_calories | INT | × | - | - | - | 維持カロリー |
| daily_calorie_adjustment | INT | × | - | - | - | 1日あたりのカロリー調整量 |
| target_calories | INT | × | - | - | - | 目標摂取カロリー |
| created_at | DATETIME | × | - | - | - | 作成日時 |
| updated_at | DATETIME | × | - | - | - | 更新日時 |

#### 補足

- `user_id` は `users.id` を参照する。
- `(user_id, effective_from)` に UNIQUE 制約があり、同じユーザーの同日計画は 1 件に制限される。
- 一覧取得と最新取得は `effective_from DESC, id DESC` の順で返す。
- `start_weight_kg`、`maintenance_calories`、`daily_calorie_adjustment`、`target_calories`、`target_end_date` は保存時に計算した結果を保持する。
- `memo` は任意入力で、`NULL` を許容する。
- `course` は `maintenance / diet / bulk` のいずれかである。

## 6. 制約

### 6.1 DBレベル制約

| テーブル | 制約 |
|---|---|
| users | 主キー `id` |
| meals | 主キー `id` |
| workouts | 主キー `id` |
| water_logs | 主キー `id` |
| body_make_plans | 主キー `id`、外部キー `user_id -> users.id`、UNIQUE `(user_id, effective_from)` |

### 6.2 アプリケーションレベル制約

| テーブル | 制約 |
|---|---|
| users | `height > 0`、`weight > 0`、`age > 0`、`gender` は列挙値のみ、`activity_level` は列挙値のみ、`daily_water_goal_ml` は未指定または `> 0` |
| meals | `meal_name` は空白不可、`calories >= 0`、`eaten_at` は日時形式、`meal_id > 0` |
| workouts | `workout_name` は空白不可、`burned_calories >= 0`、`worked_out_at` は日時形式、`workout_id > 0` |
| water_logs | `amount_ml > 0`、`drank_at` は日時形式、`water_log_id > 0` |
| body_make_plans | `course` は列挙値のみ、`maintenance` は `target_weight_kg = 0` かつ `duration_days = 0`、`diet` / `bulk` は `target_weight_kg > 0` かつ `duration_days > 0`、`diet` では目標カロリーが基礎代謝未満なら保存不可 |

## 7. インデックス・外部キー

| 対象 | 内容 |
|---|---|
| users | 補助インデックスなし。主キーインデックスのみ |
| meals | 補助インデックスなし。主キーインデックスのみ |
| workouts | 補助インデックスなし。主キーインデックスのみ |
| water_logs | 補助インデックスなし。主キーインデックスのみ |
| body_make_plans | `user_id` 単独インデックスあり |
| body_make_plans | UNIQUE インデックス `(user_id, effective_from)` あり |
| 外部キー | `body_make_plans.user_id -> users.id` のみ |
| カスケード | `ON DELETE` / `ON UPDATE` のカスケードは未定義 |

## 8. 補足

- `created_at` / `updated_at` はすべてのテーブルで保持する。
- `created_at` / `updated_at` は DB トリガーではなく、SQLAlchemy のモデル定義で管理する。
- `meals` / `workouts` / `water_logs` はログ系の独立テーブルとして扱う。
- `body_make_plans` はプロフィールと紐づくが、ログ系テーブルとは直接関連しない。
- `users` はアプリケーション上は 1 件目を現在のプロフィールとして扱う。
- 一覧系の検索は、`meals` は `eaten_at`、`workouts` は `worked_out_at`、`water_logs` は `drank_at` を基準にする。
- `body_make_plans` の検索は `user_id` と `effective_from` を基準にする。

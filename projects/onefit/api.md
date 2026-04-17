# API仕様

## 1. 概要
本 API はローカル開発環境では `http://localhost:8000` をベース URL とする。  
認証はなく、リクエストおよびレスポンスのデータ形式は `application/json` とする。  
日付は `YYYY-MM-DD`、日時は ISO 8601 形式を使用する。  
`/dashboard/monthly-markers` の month も `YYYY-MM-DD` 形式の date を受け取り、年月部分のみを利用する。

### 例:
- 日付: `2025-03-30`
- 日時: `2025-03-30T12:34:56`

## 2. 共通仕様

### 2.1 列挙値

#### gender
- `male`
- `female`
- `other`

#### activity_level
- `sedentary`
- `light`
- `moderate`
- `active`
- `very_active`

#### goal_course
- `maintenance`
- `diet`
- `bulk`

### 2.2 エラーレスポンス
```json
{
  "code": "MEAL-V-0001",
  "message": "INVALID_MEAL_NAME"
}
```
詳細なエラーコード一覧は [エラー仕様](errors.md) を参照する。

### 2.3 ステータスコード
| ステータス | 意味 |
|------------|------|
| 200 | 成功 |
| 201 | 作成成功 |
| 204 | 成功したがレスポンスボディなし |
| 404 | 対象なし |
| 422 | 入力不正、業務バリデーションエラー |
| 500 | service / repository / 想定外例外 |

## 3. API一覧
| 機能 | API | メソッド | パス | ステータス |
|------|-----|----------|------|------------|
| ダッシュボード | 日次サマリー取得 | GET | /dashboard/daily-summary | 200 |
| ダッシュボード | 月次マーカー取得 | GET | /dashboard/monthly-markers | 200 |
| プロフィール | 取得 | GET | /profile | 200 |
| プロフィール | 登録・更新 | PUT | /profile | 200 |
| 食事記録 | 一覧取得 | GET | /meal-logs | 200 |
| 食事記録 | 登録 | POST | /meal-logs | 201 |
| 食事記録 | 更新 | PUT | /meal-logs/{meal_id} | 200 |
| 食事記録 | 削除 | DELETE | /meal-logs/{meal_id} | 204 |
| トレーニング | 一覧取得 | GET | /workout-logs | 200 |
| トレーニング | 登録 | POST | /workout-logs | 201 |
| トレーニング | 更新 | PUT | /workout-logs/{workout_id} | 200 |
| トレーニング | 削除 | DELETE | /workout-logs/{workout_id} | 204 |
| 水分記録 | 一覧取得 | GET | /water-logs | 200 |
| 水分記録 | 登録 | POST | /water-logs | 201 |
| 水分記録 | 更新 | PUT | /water-logs/{water_log_id} | 200 |
| 水分記録 | 削除 | DELETE | /water-logs/{water_log_id} | 204 |
| ボディメイク計画 | 最新取得 | GET | /body-make-plans/latest | 200 |
| ボディメイク計画 | 一覧取得 | GET | /body-make-plans | 200 |
| ボディメイク計画 | 登録・更新 | PUT | /body-make-plans | 200 |
| ヘルスチェック | 取得 | GET | /health | 200 |

## 4. API詳細

### 4.1 ダッシュボード

#### 4.1.1 日次サマリー取得
- **メソッド**: GET
- **パス**: /dashboard/daily-summary
- **クエリ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| date | string | ○ | YYYY-MM-DD |

- **レスポンスモデル**: DashboardDailySummaryResponse

```json
{
  "summary": {
    "target_calories": 2236,
    "maintenance_calories": 2636,
    "daily_calorie_adjustment": 400,
    "intake_calories": 500,
    "burned_calories": 300,
    "calorie_balance": -2036,
    "target_water_intake_ml": 2000,
    "water_intake_ml": 800,
    "remaining_water_intake_ml": 1200,
    "course": "diet",
    "target_end_date": "2026-06-17",
    "target_weight_kg": 5.0,
    "memo": "夏までに絞る",
    "body_make_plan_registered": true,
    "profile_registered": true
  }
}
```

**補足**:
- プロフィール未登録時は `profile_registered=false` で、目標系の値は `null` になる。
- ボディメイク計画未登録時は `body_make_plan_registered=false` で、計画系の値は `null` になる。
- プロフィールのみ存在する場合は、`required_calories` を `target_calories` と `maintenance_calories` に使い、`daily_calorie_adjustment` は 0 になる。
- `calorie_balance` は `intake_calories - burned_calories - target_calories` で算出する。

#### 4.1.2 月次マーカー取得
- **メソッド**: GET
- **パス**: /dashboard/monthly-markers
- **クエリ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| month | string | ○ | YYYY-MM-DD。年月部分のみ使用する。 |

- **レスポンスモデル**: DashboardMonthlyMarkersResponse

```json
{
  "markers": [
    {
      "date": "2026-03-27",
      "has_meal": true,
      "has_workout": false
    },
    {
      "date": "2026-03-28",
      "has_meal": false,
      "has_workout": true
    }
  ]
}
```

**補足**:
- 食事記録とトレーニング記録の存在する日付だけを返す。
- 水分記録は対象外。
- 返却順は `date` の昇順。

### 4.2 プロフィール

#### 4.2.1 取得
- **メソッド**: GET
- **パス**: /profile
- **レスポンスモデル**: UserResponse | None

```json
{
  "id": 1,
  "height": 175.0,
  "weight": 70.0,
  "age": 30,
  "gender": "male",
  "activity_level": "moderate",
  "daily_water_goal_ml": 2000
}
```

**補足**:
- 未登録時は `null` を返す。
- `daily_water_goal_ml` は `null` の場合がある。

#### 4.2.2 登録・更新
- **メソッド**: PUT
- **パス**: /profile
- **リクエストボディ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| height | number | ○ | > 0 |
| weight | number | ○ | > 0 |
| age | integer | ○ | > 0 |
| gender | string | ○ | male / female / other |
| activity_level | string | ○ | sedentary / light / moderate / active / very_active |
| daily_water_goal_ml | integer \| null | - | 任意。未指定時は null。> 0 のみ有効 |

- **レスポンスモデル**: UserResponse

```json
{
  "id": 1,
  "height": 175.0,
  "weight": 70.0,
  "age": 30,
  "gender": "male",
  "activity_level": "moderate",
  "daily_water_goal_ml": 2000
}
```

**補足**:
- 登録と更新を兼ねる。
- `daily_water_goal_ml` は任意で、未指定時は `null` として保存される。

### 4.3 食事記録

#### 4.3.1 一覧取得
- **メソッド**: GET
- **パス**: /meal-logs
- **クエリ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| date | string | ○ | YYYY-MM-DD |

- **レスポンスモデル**: list[MealResponse]

```json
[
  {
    "id": 1,
    "meal_name": "Breakfast",
    "calories": 500,
    "eaten_at": "2026-03-27T08:00:00",
    "memo": "Water"
  }
]
```

**補足**:
- `eaten_at` の昇順で返す。
- 該当データがない場合は空配列を返す。

#### 4.3.2 登録
- **メソッド**: POST
- **パス**: /meal-logs
- **リクエストボディ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| meal_name | string | ○ | 空白不可 |
| calories | integer | ○ | >= 0 |
| eaten_at | string | ○ | ISO 8601 datetime |
| memo | string \| null | - | 任意。未指定時は null |

- **レスポンスモデル**: MealResponse

```json
{
  "id": 1,
  "meal_name": "Breakfast",
  "calories": 500,
  "eaten_at": "2026-03-27T08:00:00",
  "memo": "Water"
}
```

#### 4.3.3 更新
- **メソッド**: PUT
- **パス**: /meal-logs/{meal_id}
- **パスパラメータ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| meal_id | integer | ○ | > 0 |

- **リクエストボディ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| meal_name | string | ○ | 空白不可 |
| calories | integer | ○ | >= 0 |
| eaten_at | string | ○ | ISO 8601 datetime |
| memo | string \| null | - | 任意。未指定時は null |

- **レスポンスモデル**: MealResponse

**補足**:
- 対象が存在しない場合は 404 を返す。

#### 4.3.4 削除
- **メソッド**: DELETE
- **パス**: /meal-logs/{meal_id}
- **パスパラメータ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| meal_id | integer | ○ | > 0 |

- **レスポンス**: 204 No Content

**補足**:
- 対象が存在しない場合は 404 を返す。

### 4.4 トレーニング記録

#### 4.4.1 一覧取得
- **メソッド**: GET
- **パス**: /workout-logs
- **クエリ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| date | string | ○ | YYYY-MM-DD |

- **レスポンスモデル**: list[WorkoutResponse]

```json
[
  {
    "id": 1,
    "workout_name": "Running",
    "burned_calories": 300,
    "worked_out_at": "2026-03-27T19:00:00",
    "memo": null
  }
]
```

**補足**:
- `worked_out_at` の昇順で返す。
- 該当データがない場合は空配列を返す。

#### 4.4.2 登録
- **メソッド**: POST
- **パス**: /workout-logs
- **リクエストボディ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| workout_name | string | ○ | 空白不可 |
| burned_calories | integer | ○ | >= 0 |
| worked_out_at | string | ○ | ISO 8601 datetime |
| memo | string \| null | - | 任意。未指定時は null |

- **レスポンスモデル**: WorkoutResponse

```json
{
  "id": 1,
  "workout_name": "Running",
  "burned_calories": 300,
  "worked_out_at": "2026-03-27T19:00:00",
  "memo": null
}
```

#### 4.4.3 更新
- **メソッド**: PUT
- **パス**: /workout-logs/{workout_id}
- **パスパラメータ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| workout_id | integer | ○ | > 0 |

- **リクエストボディ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| workout_name | string | ○ | 空白不可 |
| burned_calories | integer | ○ | >= 0 |
| worked_out_at | string | ○ | ISO 8601 datetime |
| memo | string \| null | - | 任意。未指定時は null |

- **レスポンスモデル**: WorkoutResponse

**補足**:
- 対象が存在しない場合は 404 を返す。

#### 4.4.4 削除
- **メソッド**: DELETE
- **パス**: /workout-logs/{workout_id}
- **パスパラメータ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| workout_id | integer | ○ | > 0 |

- **レスポンス**: 204 No Content

**補足**:
- 対象が存在しない場合は 404 を返す。

### 4.5 水分記録

#### 4.5.1 一覧取得
- **メソッド**: GET
- **パス**: /water-logs
- **クエリ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| date | string | ○ | YYYY-MM-DD |

- **レスポンスモデル**: list[WaterLogResponse]

```json
[
  {
    "id": 1,
    "amount_ml": 300,
    "drank_at": "2026-03-27T08:00:00",
    "memo": "Water"
  }
]
```

**補足**:
- `drank_at` の昇順で返す。
- 該当データがない場合は空配列を返す。

#### 4.5.2 登録
- **メソッド**: POST
- **パス**: /water-logs
- **リクエストボディ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| amount_ml | integer | ○ | > 0 |
| drank_at | string | ○ | ISO 8601 datetime |
| memo | string \| null | - | 任意。未指定時は null |

- **レスポンスモデル**: WaterLogResponse

```json
{
  "id": 1,
  "amount_ml": 300,
  "drank_at": "2026-03-27T08:00:00",
  "memo": "Water"
}
```

#### 4.5.3 更新
- **メソッド**: PUT
- **パス**: /water-logs/{water_log_id}
- **パスパラメータ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| water_log_id | integer | ○ | > 0 |

- **リクエストボディ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| amount_ml | integer | ○ | > 0 |
| drank_at | string | ○ | ISO 8601 datetime |
| memo | string \| null | - | 任意。未指定時は null |

- **レスポンスモデル**: WaterLogResponse

**補足**:
- 対象が存在しない場合は 404 を返す。

#### 4.5.4 削除
- **メソッド**: DELETE
- **パス**: /water-logs/{water_log_id}
- **パスパラメータ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| water_log_id | integer | ○ | > 0 |

- **レスポンス**: 204 No Content

**補足**:
- 対象が存在しない場合は 404 を返す。

### 4.6 ボディメイク計画

#### 4.6.1 最新取得
- **メソッド**: GET
- **パス**: /body-make-plans/latest
- **レスポンスモデル**: BodyMakePlanResponse | None

```json
{
  "id": 1,
  "user_id": 1,
  "course": "diet",
  "effective_from": "2026-04-06",
  "duration_days": 90,
  "target_end_date": "2026-07-04",
  "target_weight_kg": 5.0,
  "memo": "夏までに絞る",
  "start_weight_kg": 70.0,
  "maintenance_calories": 2636,
  "daily_calorie_adjustment": 400,
  "target_calories": 2236
}
```

**補足**:
- プロフィール未登録時は `null` を返す。
- プロフィールはあるが計画がない場合も `null` を返す。
- 最新判定は `effective_from` 降順、同日なら `id` 降順。

#### 4.6.2 一覧取得
- **メソッド**: GET
- **パス**: /body-make-plans
- **レスポンスモデル**: list[BodyMakePlanResponse]

```json
[
  {
    "id": 2,
    "user_id": 1,
    "course": "diet",
    "effective_from": "2026-04-01",
    "duration_days": 90,
    "target_end_date": "2026-06-29",
    "target_weight_kg": 5.0,
    "memo": "夏までに絞る",
    "start_weight_kg": 70.0,
    "maintenance_calories": 2636,
    "daily_calorie_adjustment": 400,
    "target_calories": 2236
  },
  {
    "id": 1,
    "user_id": 1,
    "course": "maintenance",
    "effective_from": "2026-03-01",
    "duration_days": 0,
    "target_end_date": "2026-03-01",
    "target_weight_kg": 0.0,
    "memo": "現状維持",
    "start_weight_kg": 70.0,
    "maintenance_calories": 2636,
    "daily_calorie_adjustment": 0,
    "target_calories": 2636
  }
]
```

**補足**:
- `effective_from` の降順、同日なら `id` 降順で返す。
- プロフィール未登録時は `[]` を返す。

#### 4.6.3 登録・更新
- **メソッド**: PUT
- **パス**: /body-make-plans
- **リクエストボディ**:

| 項目 | 型 | 必須 | 説明 |
|------|----|------|------|
| course | string | ○ | maintenance / diet / bulk |
| effective_from | string | ○ | YYYY-MM-DD |
| target_weight_kg | number | ○ | >= 0。ただし業務ルールあり |
| duration_days | integer | ○ | >= 0。ただし業務ルールあり |
| memo | string \| null | - | 任意。未指定時は null |

- **レスポンスモデル**: BodyMakePlanResponse

```json
{
  "id": 1,
  "user_id": 1,
  "course": "diet",
  "effective_from": "2026-04-06",
  "duration_days": 90,
  "target_end_date": "2026-07-04",
  "target_weight_kg": 5.0,
  "memo": "夏までに絞る",
  "start_weight_kg": 70.0,
  "maintenance_calories": 2636,
  "daily_calorie_adjustment": 400,
  "target_calories": 2236
}
```

**業務ルール**:

| ルール | 内容 |
|--------|------|
| プロフィール必須 | プロフィール未登録時は PROFILE_REQUIRED |
| maintenance | target_weight_kg = 0 かつ duration_days = 0 |
| diet / bulk | target_weight_kg > 0 かつ duration_days > 0 |
| diet の安全制約 | 目標カロリーが基礎代謝未満なら TARGET_CALORIES_TOO_LOW |
| upsert | 同じ effective_from の計画があれば更新、なければ新規作成 |

### 4.7 ヘルスチェック
- **メソッド**: GET
- **パス**: /health
- **レスポンス**:

```json
{
  "status": "ok"
}
```

## 5. エラー設計

### 5.1 ルール
形式: `{機能}-{レイヤ}-{番号}`

### 5.2 機能コード
| 機能 | コード |
|------|--------|
| dashboard | DASH |
| profile | PROF |
| meal | MEAL |
| workout | WORK |
| water | WATR |
| body-make | BDMK |
| common | COMM |

### 5.3 レイヤコード
| レイヤ | コード |
|--------|--------|
| API | A |
| Validation | V |
| Service | S |
| Repository | R |
| Common | C |

詳細なエラー一覧は [エラー仕様](errors.md) を参照する。

## 6. 補足
- 食事記録、トレーニング記録、水分記録の一覧 API は各レコードの配列を返す。
- ダッシュボードの日次サマリーはサーバー側で集計済みの値を返す。
- GET /meal-logs、GET /workout-logs、GET /water-logs は各記録日時の昇順で返す。
- GET /body-make-plans/latest と GET /body-make-plans は effective_from 降順、同日なら id 降順で返す。
- PUT は 200、POST は 201、DELETE は 204 を返す。
- ID 系の path parameter は > 0 が必須で、違反時は 422 を返す。
- /profile は未登録時に null を返す。
- /body-make-plans/latest は未登録時または計画未作成時に null を返す。
- /body-make-plans は未登録時または計画未作成時に [] を返す。
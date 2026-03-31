# API仕様

## 1. 概要

本 API はローカル開発環境では `http://localhost:8000` をベース URL として利用する。  
認証はなしで、リクエストおよびレスポンスのデータ形式は `application/json` とする。  
日付は `YYYY-MM-DD`、日時は ISO 8601 形式を使用する。

例:
* 日付: `2025-03-30`
* 日時: `2025-03-30T12:34:56`


## 2. API一覧

| 機能 | API | メソッド | パス |
|------|-----|---------|------|
| ダッシュボード | 日次サマリー取得 | GET | `/dashboard/daily-summary` |
| 身体設定 | 取得 | GET | `/profile` |
| 身体設定 | 登録・更新 | PUT | `/profile` |
| 食事記録 | 一覧取得 | GET | `/meal-logs` |
| 食事記録 | 登録 | POST | `/meal-logs` |
| 食事記録 | 更新 | PUT | `/meal-logs/{meal_id}` |
| 食事記録 | 削除 | DELETE | `/meal-logs/{meal_id}` |
| トレーニング | 一覧取得 | GET | `/workout-logs` |
| トレーニング | 登録 | POST | `/workout-logs` |
| トレーニング | 更新 | PUT | `/workout-logs/{workout_id}` |
| トレーニング | 削除 | DELETE | `/workout-logs/{workout_id}` |


## 3. 共通仕様

### 列挙値

#### gender

* male
* female
* other

#### activity_level
* sedentary
* light
* moderate
* active
* very_active

### エラーレスポンス

```json
{
  "code": "MEAL-V-0001",
  "message": "INVALID_MEAL_NAME"
}
```

## 4. API 詳細

### 4.1 日次サマリー取得

* メソッド: GET
* パス: `/dashboard/daily-summary`
* クエリ
    | 項目   | 型      | 必須 | 説明         |
    | ---- | ------ | -- | ---------- |
    | date | string | ○  | YYYY-MM-DD |

* レスポンス
    ```json
    {
        "summary": {
            "target_calories": 2200,
            "intake_calories": 1800,
            "burned_calories": 400,
            "calorie_balance": -800,
            "profile_registered": true
        }
    }
    ```

### 4.2 身体設定取得

* メソッド: GET
* パス: `/profile`
* レスポンス
    ```json
    {
        "id": 1,
        "height": 170.0,
        "weight": 65.0,
        "age": 30,
        "gender": "male",
        "activity_level": "moderate"
    }
    ```

### 4.3 身体設定登録・更新

* メソッド: PUT
* パス: `/profile`
* レスポンス
    ```json
    {
        "height": 170.0,
        "weight": 65.0,
        "age": 30,
        "gender": "male",
        "activity_level": "moderate"
    }
    ```

### 4.4 食事一覧取得

* メソッド: GET
* パス: `/meal-logs`
* クエリ
    | 項目   | 型      | 必須 |
    | ---- | ------ | -- |
    | date | string | ○  |
* レスポンス
    ```json
    [
        {
            "id": 1,
            "meal_name": "朝食",
            "calories": 500,
            "eaten_at": "2025-03-30T08:00:00",
            "memo": "ご飯"
        }
    ]
    ```

### 4.5 食事登録

* メソッド: POST
* パス: `/meal-logs`
* ステータス: 201

### 4.6 食事更新

* メソッド: PUT
* パス: `/meal-logs/{meal_id}`
* ステータス: 201

### 4.7 食事削除

* メソッド: DELETE
* パス: `/meal-logs/{meal_id}`
* ステータス: 204

### 4.8 トレーニング一覧取得

* メソッド: GET
* パス: `/workout-logs`
* ステータス: 200

### 4.9 トレーニング登録

* メソッド: POST
* パス: `/workout-logs`
* ステータス: 201

### 4.10 トレーニング更新

* メソッド: PUT
* パス: `/workout-logs/{workout_id}`

### 4.11 トレーニング削除

* メソッド: DELETE
* パス: `/workout-logs/{workout_id}`
* ステータス: 204

## 5. エラー設計

* ルール
    ```
    {機能}-{レイヤ}-{番号}
    ```
* 機能コード
    * DASH（dashboard）
    * PROF（profile）
    * MEAL（meal）
    * WORK（workout）
    * COMM（common）
* レイヤ
    * A: API
    * V: Validation
    * S: Service
    * R: Repository
    * C: Common

エラーの詳細は以下を参照してください。
* [エラー仕様](./errors.md)

## 6. 補足

* 一覧APIはリストのみ返却し、合計値はフロントエンドで集計
* `/profile` は未登録時 `null` を返却
* IDが不正（<=0）の場合は 422
* POSTは 201、DELETEは 204
# エラー仕様

## エラーコードルール

形式:

```text
{機能}-{レイヤ}-{番号}
```

### 機能コード

| 機能 | コード |
|------|--------|
| dashboard | DASH |
| profile | PROF |
| meal | MEAL |
| workout | WORK |
| water | WATR |
| body-make | BDMK |
| common | COMM |

### レイヤコード

| レイヤ | コード |
|--------|--------|
| API | A |
| Validation | V |
| Service | S |
| Repository | R |
| Common | C |

## エラー一覧

### ダッシュボード

| メソッド | API | コード | メッセージ | HTTP | 条件 | 備考 |
|----------|-----|--------|------------|------|------|------|
| GET | /dashboard/daily-summary | DASH-A-0001 | INVALID_DATE | 422 | date形式不正 | API入力チェック |
| GET | /dashboard/monthly-markers | DASH-A-0001 | INVALID_DATE | 422 | month形式不正 | API入力チェック |
| GET | /dashboard/daily-summary | DASH-S-0001 | SUMMARY_FETCH_FAILED | 500 | 集計失敗 | service例外 |
| GET | /dashboard/monthly-markers | DASH-S-0001 | SUMMARY_FETCH_FAILED | 500 | 集計失敗 | service例外 |
| GET | /dashboard/daily-summary | DASH-R-0001 | DB_ERROR | 500 | DB取得失敗 | repository例外 |
| GET | /dashboard/monthly-markers | DASH-R-0001 | DB_ERROR | 500 | DB取得失敗 | repository例外 |

---

### プロフィール

| メソッド | API | コード | メッセージ | HTTP | 条件 | 備考 |
|----------|-----|--------|------------|------|------|------|
| GET | /profile | PROF-S-0001 | PROFILE_FETCH_FAILED | 500 | 取得失敗 | service例外 |
| GET | /profile | PROF-R-0001 | DB_ERROR | 500 | DB取得失敗 | repository例外 |
| PUT | /profile | PROF-V-0001 | INVALID_HEIGHT | 422 | height <= 0 | validation |
| PUT | /profile | PROF-V-0002 | INVALID_WEIGHT | 422 | weight <= 0 | validation |
| PUT | /profile | PROF-V-0003 | INVALID_AGE | 422 | age <= 0 | validation |
| PUT | /profile | PROF-V-0004 | INVALID_GENDER | 422 | 列挙値不正 | validation |
| PUT | /profile | PROF-V-0005 | INVALID_ACTIVITY_LEVEL | 422 | 列挙値不正 | validation |
| PUT | /profile | PROF-V-0006 | INVALID_DAILY_WATER_GOAL | 422 | daily_water_goal_ml <= 0 | validation |
| PUT | /profile | PROF-S-0002 | PROFILE_SAVE_FAILED | 500 | 保存失敗 | service例外 |
| PUT | /profile | PROF-R-0002 | DB_ERROR | 500 | DB保存失敗 | repository例外 |

---

### 食事

| メソッド | API | コード | メッセージ | HTTP | 条件 | 備考 |
|----------|-----|--------|------------|------|------|------|
| GET | /meal-logs | MEAL-A-0001 | INVALID_DATE | 422 | date形式不正 | API入力チェック |
| GET | /meal-logs | MEAL-S-0001 | MEAL_FETCH_FAILED | 500 | 取得失敗 | service例外 |
| GET | /meal-logs | MEAL-R-0001 | DB_ERROR | 500 | DB取得失敗 | repository例外 |
| POST | /meal-logs | MEAL-V-0001 | INVALID_MEAL_NAME | 422 | 空白 | validation |
| POST | /meal-logs | MEAL-V-0002 | INVALID_CALORIES | 422 | calories < 0 | validation |
| POST | /meal-logs | MEAL-V-0003 | INVALID_EATEN_AT | 422 | 不正 | validation |
| POST | /meal-logs | MEAL-S-0002 | MEAL_SAVE_FAILED | 500 | 保存失敗 | service例外 |
| POST | /meal-logs | MEAL-R-0002 | DB_ERROR | 500 | DB保存失敗 | repository例外 |
| PUT | /meal-logs/{meal_id} | MEAL-A-0002 | INVALID_ID | 422 | <= 0 | Path validation |
| PUT | /meal-logs/{meal_id} | MEAL-S-0003 | MEAL_NOT_FOUND | 404 | 対象なし | not found |
| PUT | /meal-logs/{meal_id} | MEAL-V-0004 | INVALID_MEAL_NAME | 422 | 空白 | validation |
| PUT | /meal-logs/{meal_id} | MEAL-V-0005 | INVALID_CALORIES | 422 | < 0 | validation |
| PUT | /meal-logs/{meal_id} | MEAL-V-0006 | INVALID_EATEN_AT | 422 | 不正 | validation |
| PUT | /meal-logs/{meal_id} | MEAL-S-0004 | MEAL_UPDATE_FAILED | 500 | 更新失敗 | service例外 |
| PUT | /meal-logs/{meal_id} | MEAL-R-0003 | DB_ERROR | 500 | DB更新失敗 | repository例外 |
| DELETE | /meal-logs/{meal_id} | MEAL-A-0003 | INVALID_ID | 422 | <= 0 | Path validation |
| DELETE | /meal-logs/{meal_id} | MEAL-S-0005 | MEAL_NOT_FOUND | 404 | 対象なし | not found |
| DELETE | /meal-logs/{meal_id} | MEAL-S-0006 | MEAL_DELETE_FAILED | 500 | 削除失敗 | service例外 |
| DELETE | /meal-logs/{meal_id} | MEAL-R-0004 | DB_ERROR | 500 | DB削除失敗 | repository例外 |

---

### トレーニング

| メソッド | API | コード | メッセージ | HTTP | 条件 | 備考 |
|----------|-----|--------|------------|------|------|------|
| GET | /workout-logs | WORK-A-0001 | INVALID_DATE | 422 | date形式不正 | API入力チェック |
| GET | /workout-logs | WORK-S-0001 | WORKOUT_FETCH_FAILED | 500 | 取得失敗 | service例外 |
| GET | /workout-logs | WORK-R-0001 | DB_ERROR | 500 | DB取得失敗 | repository例外 |
| POST | /workout-logs | WORK-V-0001 | INVALID_WORKOUT_NAME | 422 | 空白 | validation |
| POST | /workout-logs | WORK-V-0002 | INVALID_BURNED_CALORIES | 422 | < 0 | validation |
| POST | /workout-logs | WORK-V-0003 | INVALID_WORKED_OUT_AT | 422 | 不正 | validation |
| POST | /workout-logs | WORK-S-0002 | WORKOUT_SAVE_FAILED | 500 | 保存失敗 | service例外 |
| POST | /workout-logs | WORK-R-0002 | DB_ERROR | 500 | DB保存失敗 | repository例外 |
| PUT | /workout-logs/{workout_id} | WORK-A-0002 | INVALID_ID | 422 | <= 0 | Path validation |
| PUT | /workout-logs/{workout_id} | WORK-S-0003 | WORKOUT_NOT_FOUND | 404 | 対象なし | not found |
| PUT | /workout-logs/{workout_id} | WORK-V-0004 | INVALID_WORKOUT_NAME | 422 | 空白 | validation |
| PUT | /workout-logs/{workout_id} | WORK-V-0005 | INVALID_BURNED_CALORIES | 422 | < 0 | validation |
| PUT | /workout-logs/{workout_id} | WORK-V-0006 | INVALID_WORKED_OUT_AT | 422 | 不正 | validation |
| PUT | /workout-logs/{workout_id} | WORK-S-0004 | WORKOUT_UPDATE_FAILED | 500 | 更新失敗 | service例外 |
| PUT | /workout-logs/{workout_id} | WORK-R-0003 | DB_ERROR | 500 | DB更新失敗 | repository例外 |
| DELETE | /workout-logs/{workout_id} | WORK-A-0003 | INVALID_ID | 422 | <= 0 | Path validation |
| DELETE | /workout-logs/{workout_id} | WORK-S-0005 | WORKOUT_NOT_FOUND | 404 | 対象なし | not found |
| DELETE | /workout-logs/{workout_id} | WORK-S-0006 | WORKOUT_DELETE_FAILED | 500 | 削除失敗 | service例外 |
| DELETE | /workout-logs/{workout_id} | WORK-R-0004 | DB_ERROR | 500 | DB削除失敗 | repository例外 |

---

### 水分

| メソッド | API | コード | メッセージ | HTTP | 条件 | 備考 |
|----------|-----|--------|------------|------|------|------|
| GET | /water-logs | WATR-A-0001 | INVALID_DATE | 422 | date形式不正 | API入力チェック |
| GET | /water-logs | WATR-S-0001 | WATER_LOG_FETCH_FAILED | 500 | 取得失敗 | service例外 |
| GET | /water-logs | WATR-R-0001 | DB_ERROR | 500 | DB取得失敗 | repository例外 |
| POST | /water-logs | WATR-V-0001 | INVALID_AMOUNT_ML | 422 | amount_ml <= 0 | validation |
| POST | /water-logs | WATR-V-0002 | INVALID_DRANK_AT | 422 | 不正 | validation |
| POST | /water-logs | WATR-S-0002 | WATER_LOG_SAVE_FAILED | 500 | 保存失敗 | service例外 |
| POST | /water-logs | WATR-R-0002 | DB_ERROR | 500 | DB保存失敗 | repository例外 |
| PUT | /water-logs/{water_log_id} | WATR-A-0002 | INVALID_ID | 422 | <= 0 | Path validation |
| PUT | /water-logs/{water_log_id} | WATR-S-0003 | WATER_LOG_NOT_FOUND | 404 | 対象なし | not found |
| PUT | /water-logs/{water_log_id} | WATR-V-0003 | INVALID_AMOUNT_ML | 422 | amount_ml <= 0 | validation |
| PUT | /water-logs/{water_log_id} | WATR-V-0004 | INVALID_DRANK_AT | 422 | 不正 | validation |
| PUT | /water-logs/{water_log_id} | WATR-S-0004 | WATER_LOG_UPDATE_FAILED | 500 | 更新失敗 | service例外 |
| PUT | /water-logs/{water_log_id} | WATR-R-0003 | DB_ERROR | 500 | DB更新失敗 | repository例外 |
| DELETE | /water-logs/{water_log_id} | WATR-A-0003 | INVALID_ID | 422 | <= 0 | Path validation |
| DELETE | /water-logs/{water_log_id} | WATR-S-0005 | WATER_LOG_NOT_FOUND | 404 | 対象なし | not found |
| DELETE | /water-logs/{water_log_id} | WATR-S-0006 | WATER_LOG_DELETE_FAILED | 500 | 削除失敗 | service例外 |
| DELETE | /water-logs/{water_log_id} | WATR-R-0004 | DB_ERROR | 500 | DB削除失敗 | repository例外 |

---

### ボディメイク計画

| メソッド | API | コード | メッセージ | HTTP | 条件 | 備考 |
|----------|-----|--------|------------|------|------|------|
| GET | /body-make-plans/latest | BDMK-S-0002 | BODY_MAKE_PLAN_FETCH_FAILED | 500 | 取得失敗 | service例外 |
| GET | /body-make-plans/latest | BDMK-R-0001 | DB_ERROR | 500 | DB取得失敗 | repository例外 |
| GET | /body-make-plans | BDMK-S-0002 | BODY_MAKE_PLAN_FETCH_FAILED | 500 | 取得失敗 | service例外 |
| GET | /body-make-plans | BDMK-R-0001 | DB_ERROR | 500 | DB取得失敗 | repository例外 |
| PUT | /body-make-plans | BDMK-S-0001 | PROFILE_REQUIRED | 422 | プロフィール未登録 | service層の業務チェック |
| PUT | /body-make-plans | BDMK-V-0004 | INVALID_GOAL_COURSE | 422 | 列挙値不正 | validation |
| PUT | /body-make-plans | BDMK-V-0001 | INVALID_EFFECTIVE_FROM | 422 | date形式不正 | validation |
| PUT | /body-make-plans | BDMK-V-0003 | INVALID_TARGET_WEIGHT_KG | 422 | maintenance 時は 0 のみ、それ以外は 0 より大きい値 | validation |
| PUT | /body-make-plans | BDMK-V-0002 | INVALID_DURATION_DAYS | 422 | maintenance 時は 0 のみ、それ以外は 0 より大きい値 | validation |
| PUT | /body-make-plans | BDMK-V-0005 | TARGET_CALORIES_TOO_LOW | 422 | diet 時に目標カロリーが基礎代謝未満 | validation |
| PUT | /body-make-plans | BDMK-S-0003 | BODY_MAKE_PLAN_SAVE_FAILED | 500 | 保存失敗 | service例外 |
| PUT | /body-make-plans | BDMK-R-0002 | DB_ERROR | 500 | DB保存失敗 | repository例外 |

---

### 共通

| メソッド | API | コード | メッセージ | HTTP | 条件 | 備考 |
|----------|-----|--------|------------|------|------|------|
| 全API | 共通 | COMM-V-0001 | INVALID_REQUEST | 422 | 入力不正 | フォールバック |
| 全API | 共通 | COMM-C-0001 | INTERNAL_SERVER_ERROR | 500 | 予期しない例外 | フォールバック |

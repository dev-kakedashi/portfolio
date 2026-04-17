# テスト一覧

## 1. Backend

| 機能 | テスト対象 | 検証内容 |
| --- | --- | --- |
| 共通 / アプリ基盤 | `GET /health` | `{"status": "ok"}` を返す |
| 共通 / アプリ基盤 | `test_main_helpers` | `route_path` が route 未登録時に URL path を返す。`first_field_name` が空の errors / field 未指定で `None` を返す。Validation / NotFound / App / Unexpected 各ハンドラが適切なレスポンスを返す |
| 共通 / アプリ基盤 | `test_error_handlers` | controller からの `NotFoundException` / `RepositoryException` / 想定外例外を `404` / `500` / `COMM-C-0001` に変換する |
| 共通 / アプリ基盤 | DB セッション | 正常終了時・例外発生時の両方で DB セッションが close される |
| 共通 / アプリ基盤 | Controller unit | Dashboard / BodyMakePlan / Meal / Workout の各 controller が service に正しく委譲する |
| ダッシュボード | Route | `GET /dashboard/daily-summary` がデータなし時に空集計を返す。プロフィールのみ存在する場合の集計、body make plan 反映後の集計、過去 plan 参照時の保持値、`date` 不正時の `422` も確認する |
| ダッシュボード | Route | `GET /dashboard/monthly-markers` が食事・運動の有無を日付別フラグで返す。`month` 不正時の `422` も確認する |
| ダッシュボード | Controller | `daily-summary` / `monthly-markers` が service に委譲される |
| ダッシュボード | Service | 空データ時のサマリー、プロフィールのみ存在する場合のサマリー、body make plan を反映したサマリー、月次マーカーの meal / workout 日付統合、DB 例外変換、想定外例外変換を確認する |
| 身体設定 | Route | `GET /profile` が未登録時に `null` を返す。`PUT /profile` で新規作成・更新できる。`height` / `gender` / `daily_water_goal_ml` 不正時に `422` を返す |
| 身体設定 | Service | 未登録時に `None` を返す。新規作成時に計算値を含めて保存できる。既存プロフィールを更新できる。DB 例外を repository 例外に変換し、想定外例外を service 例外に変換する |
| 身体設定 | Domain | 男性 / 女性 / `other` の基礎代謝を正しく計算する。活動レベルを掛けた必要カロリーを計算する |
| 食事記録 | Route | `GET /meal-logs` の `date` 不正で `422` を返す。`POST /meal-logs` の空 `meal_name` で `422` を返す。`PUT /meal-logs/{meal_id}` の不正 ID で `422` を返す。更新対象・削除対象が存在しない場合は `404` を返す |
| 食事記録 | Controller | create が service に委譲される。update / delete で not found を返す |
| 食事記録 | Service | 一覧取得でレスポンスリストを返す。作成でレスポンスを返す。更新対象なし時に `None`、削除対象なし時に `False` を返す。更新成功時にレスポンスを返し、削除成功時に `True` を返す。DB 例外を repository 例外に変換し、想定外例外を service 例外に変換する |
| 食事記録 | Repository | create / update / delete が DB に正しく反映される |
| トレーニング記録 | Route | `GET /workout-logs` の `date` 不正で `422` を返す。`POST /workout-logs` の空 `workout_name` で `422` を返す。`PUT /workout-logs/{workout_id}` の不正 ID で `422` を返す。更新対象・削除対象が存在しない場合は `404` を返す |
| トレーニング記録 | Controller | create が service に委譲される。update / delete で not found を返す |
| トレーニング記録 | Service | 一覧取得でレスポンスリストを返す。作成でレスポンスを返す。更新対象なし時に `None`、削除対象なし時に `False` を返す。更新成功時にレスポンスを返し、削除成功時に `True` を返す。DB 例外を repository 例外に変換し、想定外例外を service 例外に変換する |
| トレーニング記録 | Repository | create / update / delete が DB に正しく反映される |
| 水分記録 | Route | `GET /water-logs` が日付条件に一致する記録を返す。`POST /water-logs` で新規登録できる。`PUT /water-logs/{water_log_id}` で既存記録を更新できる。`DELETE /water-logs/{water_log_id}` で既存記録を削除できる。`date` / `amount_ml` / `water_log_id` 不正時の `422`、更新対象・削除対象なし時の `404` も確認する |
| 水分記録 | Service | 一覧取得でレスポンスリストを返す。作成でレスポンスを返す。更新対象なし時に `None`、削除対象なし時に `False` を返す。更新成功時にレスポンスを返し、削除成功時に `True` を返す。DB 例外を repository 例外に変換し、想定外例外を service 例外に変換する |
| ボディメイク計画 | Route | `GET /body-make-plans/latest` が未登録時に `null` を返す。`GET /body-make-plans` が登録済み計画を降順で返す。`PUT /body-make-plans` で新規作成・同日 upsert ができる。プロフィール未登録、`course` 不正、`maintenance` の不正 target、`duration_days` 不正、基礎代謝未満の目標カロリーで `422` を返す。安全範囲内の高めの diet / bulk は保存できる |
| ボディメイク計画 | Controller | `latest` / `list` / `upsert` が service に委譲される |
| ボディメイク計画 | Service | プロフィール未登録時に `None` を返す。最新の plan を返す。登録済み plan の一覧を返す。新規作成時に計算値を含めて保存できる。同日 plan を更新できる。プロフィール未登録、maintenance の不正値、duration の不正値、基礎代謝未満の目標カロリーで validation exception を返す。安全範囲内の高めの diet / bulk は保存できる。DB 例外を repository 例外に変換し、想定外例外を service 例外に変換する |
| ボディメイク計画 | Domain | `target_end_date`、`daily_calorie_adjustment`、`target_calories` を maintenance / diet / bulk 向けに正しく計算する |

## 2. Frontend

| 機能 | テスト対象 | 検証内容 |
| --- | --- | --- |
| 共通 | `shared/lib/date.ts` | `Date` を `yyyy-mm-dd` 形式に整形する。date-only 文字列をそのまま扱う。`datetime-local` 用の値に整形する。API 送信用に秒を補完する。選択日を維持したまま現在時刻を初期値に使う。今日判定を行う |
| 共通 | `shared/hooks/useDailyLogPage.ts` | 初回表示時に一覧を取得して日時順に並べる。編集中でないときは日付変更でフォーム初期値を更新する。編集開始後はフォームに値を反映し、日付変更しても編集中の内容を保持する。削除確認後に削除と再取得を行う |
| 身体設定 | `profile/lib/calculations.ts` | 男性の BMR を floor で計算する。女性の BMR を floor で計算する。`other` の BMR を男性式と女性式の平均で計算する。活動レベルを掛けて TDEE を floor で計算する |
| ダッシュボード | `useDashboardCalendarMarkers.tsx` | 月次マーカーを日付キーで参照できる形に整形する。対象月が変わると再取得する。取得失敗時はエラーを返してマーカーを空にする |
| ダッシュボード | `DashboardOverview.tsx` | 水分摂取量カードを表示する。水分目標が未設定でも文言を表示する。目標達成時の文言を表示する |
| ダッシュボード | `HydrationDroplet.tsx` | 目標値に応じて水位を表示する。目標未設定でも最小限の水位を表示できる。値が `0` の場合は空に近い表示になる |
| ダッシュボード | `DashboardCalendar.tsx` | 食事マーカーと筋トレマーカーを表示する。エラー文言を表示する。月移動と日付選択のハンドラーを呼ぶ |
| ダッシュボード | `DashboardPlanStatus.tsx` | 登録済みプランを自然に表示できる。未設定時はボディメイク設定への導線を表示する。過去日を見ているときは「この日のプラン」と表示する |
| ダッシュボード | `DashboardPage.tsx` | 表示中の月に応じて月次マーカーを取得する |
| 水分記録 | `WaterLogPage.tsx` | 一覧を表示する。新規登録できる。記録がない場合の空表示を出す。空表示の導線からフォームを開くと空表示を隠す |
| ボディメイク計画 | `body-make/lib/calculations.ts` | `5kg` を `90日` で目指すと `1日 400kcal` 調整になる。維持コースは維持カロリーをそのまま返す。ダイエットコースは維持カロリーから調整量を引く。増量コースは維持カロリーへ調整量を足す。期間表示を週と月の目安で返す。週あたりの増減ペースを計算する。おすすめ日数を計算する。無理のないダイエット設定は `safe`、基礎代謝を下回るダイエット設定は `blocked`、無理のない増量設定は `safe`、やや高めの増量設定は `warning`、高すぎる増量設定は `danger` になる |
| ボディメイク計画 | `body-make/form.ts` | `maintenance` へ切り替えると目標値を `0` に戻す。`maintenance` 以外へ切り替えると未入力値に初期値を入れる。保存用 input へ変換すると memo を trim する。不正な diet form を検証できる |
| ボディメイク計画 | `body-make/timeline.ts` | 現在プランと予定プランを切り分けられる。既存プランがあると適用開始の初期値は tomorrow になる。保存後のプランを一覧へ上書き反映できる |
| ボディメイク計画 | `BodyMakePage.tsx` | プロフィール未登録時は身体設定への導線を表示する。新規作成時は今日からのダイエットプランを保存できる。既存プランがある場合は明日からが初期選択になる。危険すぎるダイエット設定では保存を止める。危険な増量設定では同意チェック後に保存できる |


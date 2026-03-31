# テスト一覧

## 1. Backend

| 機能 | テスト対象 | 検証内容 |
| --- | --- | --- |
| 共通 / アプリ基盤 | ヘルスチェック | `/health` が `{"status": "ok"}` を返す |
| 共通 / アプリ基盤 | 例外ハンドラ | ValidationException / NotFoundException / RepositoryException / ServiceException / 予期しない例外に対して、適切な `code` / `message` / HTTP ステータスを返す |
| 共通 / アプリ基盤 | DB セッション | 正常終了時・例外発生時の両方で DB セッションが close される |
| ダッシュボード | Route | `GET /dashboard/daily-summary` がデータなし時に空集計を返す |
| ダッシュボード | Route | `GET /dashboard/daily-summary` がプロフィール・食事・運動をもとに正しい集計結果を返す |
| ダッシュボード | Route | `date` が不正な場合に 422 を返す |
| ダッシュボード | Controller | controller が service を正しく委譲する |
| ダッシュボード | Service | データなし時の集計結果を正しく返す |
| ダッシュボード | Service | 食事・運動・プロフィール登録有無をもとに日次サマリーを正しく返す |
| ダッシュボード | Service | DB 例外を repository 例外に変換する |
| ダッシュボード | Service | 想定外例外を service 例外に変換する |
| 身体設定 | Route | `GET /profile` が未登録時に `null` を返す |
| 身体設定 | Route | `PUT /profile` で新規作成できる |
| 身体設定 | Route | `PUT /profile` で既存プロフィールを更新できる |
| 身体設定 | Route | `height` 不正時に 422 を返す |
| 身体設定 | Route | `gender` 不正時に 422 を返す |
| 身体設定 | Service | 未登録時に `None` を返す |
| 身体設定 | Service | 新規作成時に必要な計算値を含めて保存できる |
| 身体設定 | Service | 既存プロフィールを更新できる |
| 身体設定 | Service | DB 例外を repository 例外に変換する |
| 身体設定 | Service | 想定外例外を service 例外に変換する |
| 身体設定 | Domain | basal metabolism を正しく計算する |
| 身体設定 | Domain | required calories を正しく計算する |
| 食事記録 | Route | `GET /meal-logs` の `date` 不正で 422 を返す |
| 食事記録 | Route | `POST /meal-logs` の空 `meal_name` で 422 を返す |
| 食事記録 | Route | `PUT /meal-logs/{meal_id}` の不正 ID で 422 を返す |
| 食事記録 | Route | 更新対象が存在しないと 404 を返す |
| 食事記録 | Route | 削除対象が存在しないと 404 を返す |
| 食事記録 | Controller | create が service に委譲される |
| 食事記録 | Controller | 更新対象なし時に not found を返す |
| 食事記録 | Controller | 削除対象なし時に not found を返す |
| 食事記録 | Service | 一覧取得でレスポンスリストを返す |
| 食事記録 | Service | 作成でレスポンスを返す |
| 食事記録 | Service | 更新対象なし時に `None` を返す |
| 食事記録 | Service | 更新成功時にレスポンスを返す |
| 食事記録 | Service | 削除対象なし時に `False` を返す |
| 食事記録 | Service | 削除成功時に `True` を返す |
| 食事記録 | Service | DB 例外を repository 例外に変換する |
| 食事記録 | Service | 想定外例外を service 例外に変換する |
| 食事記録 | Repository | create が DB に永続化される |
| 食事記録 | Repository | update が DB に反映される |
| 食事記録 | Repository | delete が DB から削除される |
| トレーニング記録 | Route | `GET /workout-logs` の `date` 不正で 422 を返す |
| トレーニング記録 | Route | `POST /workout-logs` の空 `workout_name` で 422 を返す |
| トレーニング記録 | Route | `PUT /workout-logs/{workout_id}` の不正 ID で 422 を返す |
| トレーニング記録 | Route | 更新対象が存在しないと 404 を返す |
| トレーニング記録 | Route | 削除対象が存在しないと 404 を返す |
| トレーニング記録 | Controller | create が service に委譲される |
| トレーニング記録 | Controller | 更新対象なし時に not found を返す |
| トレーニング記録 | Controller | 削除対象なし時に not found を返す |
| トレーニング記録 | Service | 一覧取得でレスポンスリストを返す |
| トレーニング記録 | Service | 作成でレスポンスを返す |
| トレーニング記録 | Service | 更新対象なし時に `None` を返す |
| トレーニング記録 | Service | 更新成功時にレスポンスを返す |
| トレーニング記録 | Service | 削除対象なし時に `False` を返す |
| トレーニング記録 | Service | 削除成功時に `True` を返す |
| トレーニング記録 | Service | DB 例外を repository 例外に変換する |
| トレーニング記録 | Service | 想定外例外を service 例外に変換する |
| トレーニング記録 | Repository | create が DB に永続化される |
| トレーニング記録 | Repository | update が DB に反映される |
| トレーニング記録 | Repository | delete が DB から削除される |

## 2. Frontend

| 機能 | テスト対象 | 検証内容 |
| --- | --- | --- |
| 身体設定 | calculations.ts | 男性の BMR を floor で計算する |
| 身体設定 | calculations.ts | 女性の BMR を floor で計算する |
| 身体設定 | calculations.ts | `other` の BMR を平均ベースで計算する |
| 身体設定 | calculations.ts | 活動レベルを掛けた TDEE を計算する |
| 共通 | date.ts | `Date` を `yyyy-mm-dd` 形式に整形する |
| 共通 | date.ts | `datetime-local` 用の値に整形する |
| 共通 | date.ts | API 送信用に秒を補完する |
| 共通 | date.ts | 選択日を維持したまま現在時刻を初期値に使う |
| 共通 | date.ts | 今日判定を行う |
| 食事記録 / トレーニング記録 | useDailyLogPage.ts | 初回表示時に一覧を取得して日時順に並べる |
| 食事記録 / トレーニング記録 | useDailyLogPage.ts | 編集中でない場合、日付変更でフォーム初期値を更新する |
| 食事記録 / トレーニング記録 | useDailyLogPage.ts | 編集開始後はフォームに値を反映し、日付変更しても編集中の内容を保持する |
| 食事記録 / トレーニング記録 | useDailyLogPage.ts | 削除確認後に削除と再取得を行う |

## 3. 補足

- backend は route / controller / service / repository / domain / app 基盤までテストしている
- frontend は現在、ロジック層を中心にテストしている
- frontend の画面描画テストや E2E テストは未実装

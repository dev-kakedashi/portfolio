# テスト方針

## 1. 目的

OneFitでは、機能追加や修正時のデグレ防止と、継続的な品質担保を目的としてテストを実装しています。  
特に、カロリー計算や入力値検証など、アプリの動作に直結するロジックについては重点的にテストを行っています。

---

## 2. テスト対象

* バックエンドAPI（FastAPI）
* 計算ロジック（基礎代謝・必須カロリー）
* 入力バリデーション
* フロントエンドのロジック層

---

## 3. テスト技術スタック

### Backend

* `pytest`
    * テストランナー
* `pytest-cov`
    * カバレッジ計測
* `httpx`
  * FastAPI の API テスト補助

### Frontend

* `vitest`
    * テストランナー
* `@testing-library/react`
    * React hook / UI テスト
* `jsdom`
  * ブラウザ相当環境のエミュレーション

## 4. テスト内容

### Backend

* Route / Controller / Service / Repository / Domain の各レイヤを分離してテスト
* APIの正常系・異常系の確認
* 入力バリデーションの検証
* DB操作（create / update / delete）の検証
* 例外変換（DB → Repository → Service）の検証

### Frontend

* 計算ロジック（BMR / TDEE）の検証
* 日付変換ロジックの検証
* カスタムフックの状態管理の検証

---

## 5. 設計上の工夫

* 各レイヤを分離し、責務ごとにテスト可能な構成とした（影響範囲を局所化し、変更に強い設計とするため）
* mockを活用し、外部依存を切り離した単体テストを実装
* 例外の変換処理もテスト対象とし、エラー設計との整合性を担保
* カバレッジ計測により、テスト網羅率を確認できるようにしている

---

## 6. CIによる自動化

GitHub Actionsを利用し、push時に自動でテストを実行する構成としています。  

これにより、
* 変更時の不具合を早期検知
* 品質の継続的な担保
を実現しています。

以下はGitHub Actionsの設定例です。
```yaml
name: CI

on:
  push:
    branches:
      - main
      - develop
  pull_request:

jobs:
  backend-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"
          cache-dependency-path: backend/requirements.txt

      - name: Install backend dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r backend/requirements.txt

      - name: Run backend tests
        run: |
          pytest backend/tests --cov=backend --cov-report=term-missing --cov-report=html

      - name: Upload backend coverage html
        uses: actions/upload-artifact@v4
        with:
          name: htmlcov
          path: htmlcov/

  frontend-test:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: frontend

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json

      - name: Install frontend dependencies
        run: npm ci

      - name: Run frontend typecheck
        run: npm run typecheck

      - name: Run frontend tests
        run: npm run test

      - name: Run frontend build
        run: npm run build
```

---

## 7. テスト一覧

詳細なテストケースは以下を参照

👉 [テスト一覧](./test-cases.md)

---

## 8. 今後の改善

* E2Eテストの導入
* テストカバレッジの可視化
* フロントエンドのUIテスト拡充
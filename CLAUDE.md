# CLAUDE.md

Vision AI Scanner（カメラ映像のOCR・物体検出を行う Flask アプリ）。構成・API仕様・デプロイ・テストの説明は `docs/`（01〜07の連番）、確認コマンドは `.github/workflows/ci.yml` と `package.json`、環境変数の見本は `.env.example` にある。ここには、コードを見ても分からない決まりだけを書く。

## 公開

- main へ push すると Render に自動で公開される（https://vision-scanner.onrender.com/）。

## 依存ファイル

- `requirements.in` を直したら `pip-compile requirements.in -o requirements-lock.txt --strip-extras --no-header` で lock を作り直し、`requirements.txt` も手で合わせる（Render は `requirements.txt` を直接読み、CI は `requirements-lock.txt` を使う）。
- `requirements.txt` は直接依存だけを固定しているので、間接依存（Werkzeug・Jinja2等）の版は CI と本番で一致しないことがある。
- 開発依存は `requirements-dev.in` を直したら `requirements-dev.txt` の版も手で合わせる（lock は作っていない）。

## テスト

- 新しいテストは既存の `client` フィクスチャを使う（レート制限が自動でリセットされる）。
- 実APIは呼ばない。`unittest.mock.patch` で `requests.Session.post` をモックする（CI は `VISION_API_KEY=test-dummy-key`）。
- Playwright の起動が遅いPCでは全体で15分以上かかる。UIを変えたとき以外は `pytest tests/ --ignore=tests/e2e` と `npm test` を先に走らせる。
- E2E は別途 `playwright install chromium` が要る。

## 設計の決まり

- ルートハンドラ（`app.py`）は薄く保ち、処理は `vision_api.py` に置く。
- `app.py`・`vision_api.py`・`rate_limiter.py` がそれぞれ `load_dotenv()` を呼ぶのは意図的（単体テストで個別に読み込んでも環境変数が入るように）。まとめない。
- API呼び出しが失敗したら `release_request()` で消費した回数を返す（障害で利用者の日次上限を減らさないため）。
- 環境変数の `int()` 変換は `try/except` で既定値に落とす（`_parse_proxy_hops` を参照）。
- APIキーは `x-goog-api-key` ヘッダーで送る。URLパラメータに入れない。
- `pii_mask.py` の処理順は、パターンの競合を避けるためのもの。並べ替えない。
- `static/scan_core.js` に `module.exports` を足さない（tsc がモジュール扱いにして `script.js` から名前が見えなくなる）。名前を足したら `scan_core.js` の `/* exported */` と `script.js` の `/* global */` も直す。
- `.secrets.baseline` のファイル名の区切りは `/`。Windows で更新したら `/` にそろえる。

## コーディング規約

- コミット形式: `feat:` / `fix:` / `test:` / `refactor:` / `docs:` / `chore:` + 日本語メッセージ
- コメント・docstring は日本語。変数名は英語（ローマ字禁止）。テスト名は日本語可
- XSS対策: フロントエンドでは `innerHTML` ではなくDOM操作（`textContent` / `createTextNode`）を使う
- CSP対策: HTML inline属性（onclick, style）禁止。JSイベントリスナーとCSSクラスを使う
- MVVMや継承パターンは使用しない
- 計画・判断の記録は `docs/plans/` に日付付きで分け、今の仕様と混ぜない

# 顧客管理アプリ

新規開拓先の顧客情報・アプローチ記録を営業担当別に管理するWebアプリです。

- 今日やることのお知らせとワンタップ記録
- 毎月の定期アプローチカレンダー（未 → 済）
- 顧客一覧（担当・店名・住所・定期アプローチ、並べ替え・絞り込み、Excel/CSV一括取り込み、重複チェック）
- レポート（アプローチ → 購買担当接触 → アポ獲得 → 商談 → 成約 の段階表、営業別・都道府県別）

## しくみ

| 役割 | サービス |
|---|---|
| 画面 | Firebase Hosting（https://kokyaku-kanri-3c452.web.app/ 。`main` に push すると自動で公開） |
| データ保存・同期 | Firebase Firestore |
| ログイン | Firebase Authentication（メール / パスワード） |

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | アプリ本体（画面・処理すべて） |
| `firebase-config.js` | Firebase の接続設定 |
| `firestore.rules` | データベースのアクセスルール（Firebase コンソールに貼り付けて使う）。閲覧専用の人は書き込み不可 |
| `manifest.webmanifest`, `icons/` | スマホのホーム画面に追加したときの名前とアイコン |
| `.github/workflows/firebase-hosting.yml` | Firebase Hosting への自動公開 |
| `moved/`, `.github/workflows/pages.yml` | 旧アドレス（GitHub Pages）の移転のお知らせ |

## ログインできる人を増やす・減らす

Firebase コンソール → Authentication → Users で追加・削除します。
アプリ側から新しいアカウントは作れません（Authentication → 設定 → ユーザーアクション で「作成（登録）を有効にする」をオフにしておくこと）。

## バックアップ

顧客一覧の「CSV出力」で、月1回程度パソコンに保存してください。

## 閲覧専用の人（社長など）

1. Firebase コンソール → Authentication → Users でアカウントを作る
2. アプリの「設定・目標」→「閲覧専用でログインする人のメールアドレス」に、その人のメールアドレスを入れて保存

閲覧専用の人は画面上で追加・編集ができず、データベース側（`firestore.rules`）でも書き込みが拒否されます。

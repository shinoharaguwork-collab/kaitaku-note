# 顧客管理アプリ — 開発メモ

- 利用者は日本語話者の営業2名（篠原・天野）。画面の文言・説明はすべて日本語で書く。
- 構成はビルド不要の静的サイト。`index.html` 1ファイルに CSS と JS（ES module）が入っている。Firebase SDK は gstatic の ESM を直接 import。
- 権限: `settings/main.viewers`（小文字メールアドレスの配列）に入っている人は閲覧専用。画面側は `applyRole()`/`gate()` で制御、`firestore.rules` でも書き込み拒否。
- データ: Firestore `prospects/{id}`（顧客1社=1ドキュメント、アプローチ記録 `logs` 配列・定期アプローチ `recDays`/`done` を含む）と `settings/main`（`reps` 営業担当名、`targets` 月間目標）。
- 既存データとの互換を崩さない（フィールド名を変えるときは読み替えを入れる。例：`gyotai` は画面上「店名」、結果の旧値「担当者と話せた」「断り」は読み替えている）。
- レポートの段階表（`reachSegments()`/`metrics()`）: ステータス「既存」（`existing`、アプリを使う前からの取引先）の顧客は一切数えない（旧データの `legacy: true` も同じ扱い。保存時に `legacy`/`deals` は消してステータスで管理）。既存客の新しい業態・問い合わせも新規には数えない。各段階はその会社が初めて達した月に1回だけ数える（2回目以降の商談などは数えない）。先の段階に初めて達したとき、未到達の手前の段階も同じ日付で補完する。判定材料はアプローチ記録の結果、商談メモ（=商談）、`stageAt`（ステータスが初めてアポ獲得・商談中・成約になった日）、成約の `cStart`/`wonAt`、旧データは `updatedAt`。「止まっている段階」は全期間の累計で判定。
- 既存顧客: 成約（status `won`）と既存（`existing`）の顧客は `cState`（active=継続中 / paused=休止中、手入力。旧値 ended は休止中扱い）・`cStart` 契約開始日・`cReason` 休止理由で管理。最新の商談メモから60日以上で「要確認」（商談メモが1件もない会社は対象外）としてお知らせに出す。商談メモは `meetings` 配列（`d`,`who`,`text`,`by`）。
- 顧客の保存は既存ドキュメントを土台に上書きする（フォームにない項目を消さない）。
- 公開先は Firebase Hosting（https://kokyaku-kanri-3c452.web.app/、Firebase プロジェクト `kokyaku-kanri-3c452`、管理アカウントは会社用の別 Gmail）。`main` に push すると `.github/workflows/firebase-hosting.yml` が公開する（Secrets の `FIREBASE_SERVICE_ACCOUNT` が必要）。公開対象は workflow の「公開するファイルを集める」ステップに列挙したファイルのみ。新しいファイルを足したらそこにも追加する。
- 旧プロジェクト `kaitaku-note` は Google にポリシー違反として停止された（github.io 上のログイン画面がフィッシングと誤判定されたと推測）。ログイン画面を github.io など Firebase 以外のドメインで公開しない。GitHub Pages は `moved/` の移転のお知らせだけを出す。
- バックアップ（`backupCsv()`）: 読める列＋「復元用データN」列（`{v,id,doc}` のJSON、Excelの1セル上限対策で3万文字ごとに分割、先頭に `R:`）と、最終行に設定（reps/targets/viewers）。一括取り込みで復元用データ列を見つけたら復元モード（`buildRestore()`/`runRestore()`）：未登録の会社は元のIDで丸ごと復元、登録済みは「消えた記録・商談メモだけ足し戻す（既定）／丸ごと置き換え／何もしない」。反映前に今のデータを自動でバックアップする。毎月、編集できる人がログインすると、その月のバックアップがまだなら案内を出す（`checkBackup()`、記録は `settings/main.lastBackup`）。設定画面からいつでもバックアップできる。ダウンロードのファイル名は半角英数字にする（日本語名だと環境によって「download」になる）。
- 変更後は `node --check` で module スクリプトの構文を確認し、可能なら Playwright で表示を確認する。

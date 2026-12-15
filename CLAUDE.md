# meiko-check 改修ルール（必ず守ること）

## このリポジトリについて
- 明光義塾新屋敷教室のチェックアプリ。単一ファイル index.html（React + in-browser Babel）＋ chapters.json。
- GitHub Pages（mainブランチ）で公開。講師約20名・生徒約130名が毎日実運用中。
- データはGAS（Googleスプレッドシート）に保存。**○×記録・テキスト設定などの生徒データは絶対に壊さないこと（最優先）。**

## バージョン管理
- 修正は必ず「次の整数バージョン」1本で行う（例 v111→v112）。派生版（v112b等）は作らない。
- APP_VERSION定数（先頭付近）を更新し、修正内容の要約コメントを先頭に追記する（既存の履歴は消さない）。
- <title> と <meta name="app-version"> も同じバージョンに揃える。

## 修正の進め方
1. 表示文言・バージョン等を変える前に、必ず該当文字列をgrepで全件洗い出してから修正する（小出しの後追い修正をしない）。
2. 保存・読込まわりを触るときは、キー形式（名前キー shochugaku:records__item__◯◯ 等）を変えない。
   インデックス（並び順の番号）でデータを引く実装は禁止（過去に全生徒ずれ事故の原因になった）。
3. DirectorSetting（教室長UI）はpropsで受け取る方式。新しいstate/関数を渡すときはprops渡しを忘れない（忘れると白画面）。
4. React/Babel/CDNのバージョンは固定済み（react 18.3.1 / @babel/standalone 7.29.0）。変更しない。

## 検証（コミット前に必ず全部やる）
1. 構文検証：text/babel の最大スクリプトブロックを抽出し、@babel/core + preset-react で transform してエラーゼロを確認。
2. データ不変検証：chapters.json や CHAPTERS を触った場合、単元ID集合が変更前後で完全一致することを機械検証
   （単元IDは記録キーなので、1件でも変わると生徒の記録が見えなくなる）。意図的な増減がある場合は差分を明示する。
3. 修正箇所のロジック検証：可能ならNodeで該当関数を切り出して実データ（chapters.json等）でシミュレーションする。

## デプロイ
- 検証がすべて通ったら git add → commit（日本語で「vXXX: 変更内容の要約」）→ push origin main。
- push後、raw.githubusercontent.com の index.html を取得して APP_VERSION が新版になっていることを確認する。

## 完了報告（毎回この形式で）
1. 直した内容（教育現場の人に伝わる平易な日本語で）
2. 検証結果（構文／データ不変／シミュレーション）
3. ブラウザでの確認手順：スーパーリロード（Ctrl+F5）後、F12コンソールに貼るスクリプト
   console.log('version:', document.querySelector('meta[name="app-version"]')?.content);
   console.log('Babel:', Babel.version);
   console.log('root:', document.getElementById('root')?.children.length);
4. 講師・紗耶佳先生向けの一言（運用に影響がある場合のみ）

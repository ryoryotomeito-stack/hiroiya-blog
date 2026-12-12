# 拾い屋のブログ

Supabase + 静的HTMLで動くブログです。

## 公開前の準備
1. Supabase SQL Editorで、会話中に作成した `public.blog_posts` テーブルとRLSポリシーがあることを確認。
2. Supabase Dashboard → Authentication → Providers / Sign In を開き、一般ユーザーの新規登録（Allow new users to sign up）を無効化してください。
3. Supabase Dashboard → Authentication → Users から管理者ユーザーを1名作成し、メールアドレスとパスワードを設定してください。
4. `index.html` の `SUPABASE_URL` と `SUPABASE_PUBLISHABLE_KEY` はプロジェクト用に設定済みです。Publishable keyは公開してよいキーです。Secret keyは絶対にHTMLへ入れないでください。

## Vercelへの公開
1. このフォルダをGitHubリポジトリへアップロード。
2. Vercelで「Add New → Project」からそのリポジトリをImport。
3. Framework PresetはOther、Build CommandとOutput Directoryは空欄のままでDeploy。

## セキュリティ
現在のRLSポリシーは `authenticated` ロールに投稿・編集・削除を許可します。一般ユーザー登録を無効化し、管理者ユーザーだけを作成してください。以前チャットに貼り付けた `sb_secret_` キーは必ずSupabaseでローテーションし、古いキーを無効化してください。


## Google検索への登録
- `sitemap.xml` と `robots.txt` をサイトのルートに配置しています。
- Google Search Consoleのサイトマップ欄に `sitemap.xml` を入力して送信してください。
- 記事本文は現在JavaScriptで一覧・モーダル表示する方式のため、このサイトマップにはトップページのみを登録しています。記事ごとの検索流入を強化するには、記事ごとのURLと検索エンジン向けページ生成が別途必要です。

## ゲーム一覧ページ
- `games.html` がゲーム一覧ページです。トップページのナビゲーションに「🎮 ゲーム」リンクを追加しています。
- 現在、4本のHTMLゲームを `games/` 以下に配置し、ゲーム一覧ページ内のフレームで遊べるようにしています。
- ゲームを追加するときは `games/ゲーム名/index.html` にHTMLを置き、`games.html` にゲームカードとiframeを追加してください。
- 画像・音声・CSS・JavaScriptなどの素材が別ファイルの場合は、ゲーム専用フォルダにまとめてください。
- ゲームのセーブ方式は各ゲームの実装に依存します。ブラウザ内保存を使うゲームは、同じブラウザ・同じサイトでプレイしてください。


## 掲示板（コミュニティ）の初期設定
1. Supabase Dashboard の SQL Editor を開く。
2. `supabase-community-setup.sql` の内容を貼り付けて実行する。
3. `forum.html` を開くと、誰でもニックネームで投稿・返信・通報できる。
4. GitHubへプロジェクトの内容を反映してVercelを再デプロイする。

掲示板は匿名投稿を許可するため、公開前後に投稿を確認してください。現状のSQLは投稿・返信の作成と閲覧、通報送信を許可しますが、公開ユーザーによる編集・削除は許可しません。通報の確認や削除はSupabase管理画面で管理者が行います。匿名公開掲示板にはスパムのリスクがあるため、利用状況に応じてCAPTCHAやサーバー側レート制限を追加してください。

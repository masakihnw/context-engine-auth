# context-engine-auth

`context-engine`（[masakihnw/context-engine](https://github.com/masakihnw/context-engine)、private repo）の
リモート MCP サーバ（`mcp-server` Edge Function）が使う **OAuth 認可フォームの静的表示専用ページ**。

## これは何か

Supabase Edge Functions のデフォルトドメイン（`*.supabase.co`）は、GET リクエストが返す
`text/html` レスポンスを自動的に `text/plain` へ書き換える仕様がある（フィッシング対策目的）。
この制限のため、OAuth の `/authorize`（GET）で認可フォーム（パスワード入力画面）を
直接レンダリングできない。

このリポジトリの `index.html` は GitHub Pages（`text/html` を正しく配信できる）でホストし、
その表示だけを肩代わりする。**シークレットの検証・PKCE・トークン発行などの実処理は
一切ここでは行わず、全て Supabase Edge Function 側（サーバ）で完結する**。このページは
URL クエリパラメータをフォームの hidden input に転記して、Edge Function の `/authorize`
（POST）へ送る。画面には接続先のホスト名、許可する権限、client ID を表示する。
入力欄とボタンを使えるのは、次の条件がすべてそろうときだけ。

- このページを単独で開いている（ほかのページの中に表示していない）
- 必要なパラメータがそろっている
- 接続先が `index.html` の `CLAUDE_REDIRECT_URIS` にある
- client ID がサーバの発行する形（`mcp_` と base64url の22文字）に合う
- 権限の指定が `read` か、指定がない

Claude のコネクタの戻り先が変わったら、この一覧とサーバ側の一覧を一緒に直す。client ID の発行の形を
変えたら `CLIENT_ID_PATTERN` を直す。

`index.html` の Content-Security-Policy は、インラインの `<script>` と `<style>` をハッシュで許可している。
中身を変えたら、タグの内側の文字列の SHA-256 を base64 にした値へ直す。

## セキュリティ上の位置づけ

- 秘密情報は一切含まない・保持しない（本人確認シークレットはブラウザ→Edge Function 間で
  直接やり取りされ、この静的ページを経由してサーバへ送信も記録もされない）。
- public repo で問題ない（中身は誰が見ても実害のない転記フォームのみ）。

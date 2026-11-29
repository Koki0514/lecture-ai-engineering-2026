# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：MCP サーバー（app/mcp_servers.json）
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：エージェント本体のコードを変えず、app/mcp_servers.json に command や url を書き足すだけで自作・公開・外部サーバーのツールをすぐ追加できる手軽さを実感した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル： 発展
- やったこと：VS Code の公式ドキュメントで MCP サーバーの設定方法を調べ、演習の `app/mcp_servers.json` と比較した。
  - 調査日：2026-11-30
  - 参照URL：https://code.visualstudio.com/docs/copilot/customization/mcp-servers
- 結果：
設定を書く場所：演習では `app/mcp_servers.json`（最上位キー `"mcpServers"`）だが、VS Code ではプロジェクト用の `.vscode/mcp.json` またはユーザー用の `mcp.json`（コマンドパレット `MCP: Open User Configuration` 等で開く）を使い、最上位キーは `"servers"` となる。
コマンドで起動する書き方：演習では `"command"` と `"args"` のみだが、VS Code では `"type": "stdio"` に加えて `"command"`・`"args"` を書く。さらに `"env"` や `"inputs"` により環境変数・秘密情報を安全に渡せる。
URLで接続する書き方：演習では `"url"` のみだが、VS Code では `"type": "http"`（または `"sse"`）と `"url"` を指定し、必要に応じて `"headers"` 等も設定できる。
有効になる範囲：演習ではこのリポジトリ内のみだが、VS Code ではワークスペース単位（`.vscode/mcp.json`）とユーザー全体（全プロジェクト共通）のスコープを使い分けられる。
- 気づき・疑問：
MCPという共通プロトコルを使っていても、設定ファイルのキー名（`mcpServers` と `servers`）や `type` 指定の有無はホスト（クライアントアプリ）ごとに少しずつ異なることが分かった。
VS Code のようにプロジェクト共有用（`.vscode/mcp.json`）と個人用でスコープを分けつつ、`"inputs"` で認証情報をファイルに直書きさせない仕組みは、チーム開発でのセキュリティ管理上とても合理的だと感じた。

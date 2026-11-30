# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
1つ目：search_materials
2つ目：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づいたこと・疑問：
  - サーバーごとに接続方法が違うことがわかった。具体的には
  ・`mcp_servers.json` では、`glossary` は `uv` コマンドで起動
  ・`fetch` はバージョンを指定した `uvx` で起動
  ・`aws` は URL で接続する
- 疑問：
  - `fetch` はローカルで起動する一方、`aws` は外部の URL に接続する。それぞれ、質問や取得したページの内容がどこまでサーバー提供者に送られるのか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：「app/mcp_server.py」に `make_quiz` を追加し、用語集から指定した回の用語を1つ選んで問題と答えを返すようにし、指定回に用語がない場合は、利用できる回を返すように設定した。
- 結果：ツール一覧に `glossary_make_quiz` が追加された。第99回で `--trace` を実行すると `[tool call]` に `glossary_make_quiz({'lecture': 99})`、`[tool return]` に「第99回の用語が見つかりません。利用できる回: 1、2、3、4、6」と表示され、モデルも利用可能な回を案内した。`uv run pytest -q` は 23 件すべて通った。
- 気づき・疑問：範囲外の入力でも例外で止まらず、"return"した案内をモデルが読んで利用者向けの回答にできた。

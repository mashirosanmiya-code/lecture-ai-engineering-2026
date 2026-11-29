# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：MCPサーバーを追加することで、エージェントが利用できるツールの数が増えることが分かった。最初は1個だったツールが、最終的には7個になっていて驚いた。AIは複数のツールが使えるとき、どのような基準で使用するツールを選んでいるのだろうか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：
  - `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加した。
  - `--list-tools` を実行し、`glossary_get_lecture_summary` がツール一覧に表示されることを確認した。
  - `--trace` を使って「第2回では何を学びますか？」と質問し、追加したツールが呼び出されることを確認した。
- 結果：
  - 第2回の講義内容として「ファインチューニングとLoRA」が正しく表示された。
  - `uv run pytest -q` を実行し、21個すべてのテストに合格した。
- 気づき・疑問：--list-tools でツールが表示されたことから、コードに追加するだけでなく、AIが使える状態になったか確認することが大切だと分かった。pytest で21個のテストに合格したけれど、テストに合格することと、実際にツールが正しく動くことはどう関係しているのだろう？
  

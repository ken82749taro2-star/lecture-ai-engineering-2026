# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：app.agentではsearch_materials app.mcp_agent ではglossary_search_glossary
- STEP 2 の [tool call]：
    [tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
    [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
    [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：mcp_server.pyに１行書き足してサーバー側にツールを一つ公開し、エージェントを変えなくてもツールが一つ増え、呼ばれることを確認する
- 結果：[tool call]   glossary_get_lecture_summary({'lecture': 2})と表示された
- 気づき・疑問：

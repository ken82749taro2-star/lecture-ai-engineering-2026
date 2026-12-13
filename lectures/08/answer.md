# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：１合格、２不合格、３合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：

pass_rate、citation_rate、expected_lecture_rateが１から０になってる。

search_error_rateは0のまま

requests_per_questionが２から2.33に

searches_per_questionが1から1.33に

latency_sec
2.07から2.16に

latency_sec_medianが1.83から1.78

latency_sec_maxが2.74から2.97

input_tokensが7494から10616

output_tokensが569から565

cost_usdが0.0036707から0.0045973

`search_materials` の span の出力を見ます。検索の結果に、ページ番号（`"page"`）が含まれている.

- 気づき・疑問：
特になし

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：予備のモデル（`gemini-3.1-flash-lite`）で同じゲートを 3 回まわし、ベースラインと比べる。障害のときの切り替え先として使えるかを、記録をもとに判断する。
- 結果：

「ベースラインから変わったもの」に `モデル` と出ている。

[集計]
  退行ケースの合格率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.00（ベースライン 2.33）
  1回の質問の時間: 平均 3.2 秒・中央値 2.8 秒・最大 5.9 秒（ベースライン 平均 2.6 秒）

pass_rate、citation_rate、expected_lecture_rateは１のまま

search_error_rateは0のまま

requests_per_questionは２のまま

searches_per_questionは1のまま

latency_sec
2.07から3.23に

latency_sec_medianが1.83から2,84

latency_sec_maxが2.74から5.94

input_tokensが7494から21847

output_tokensが569から2149

cost_usdが0.0036707から0.00868525

modelがgemini-3.1-flash-liteに変わっている

性能的には切り替え先として使って良さそうだが、コストが2倍以上になっているところがネックだと思う。

- 気づき・疑問：
特になし

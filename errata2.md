# 「大規模言語モデル入門Ⅱ〜生成型LLMの実装と評価」正誤表

下記の誤りについて、お詫びして訂正いたします。

誤植を見つけられた方は、[Issues](https://github.com/ghmagazine/llm-book/issues)に新しいissueを作っていただくか、[書籍の問い合わせフォーム](https://gihyo.jp/book/2024/978-4-297-14393-0)からお知らせください。

| 該当箇所 | 誤 | 正 | 対応 | 媒体 |
|:---------|----|----|----|----|
|10.2.4節のwrite_jsonl関数 |write_jsonl(path: str, items: list[dict])|write_jsonl(path: str, items: list[dict]) -> None||全て|
|12.3.3節 |「!wget https\://github.com/ghmagazine/llm-book/raw/main/chapter12/safety_judege_config.json」|「!wget https\://github.com/ghmagazine/llm-book/raw/main/chapter12/safety_judge_config.json」| |全て|
|12.3.3節 |「--metrics "safety_judege_config.json" \」|「--metrics "safety_judge_config.json" \」| |全て|
|12.3.3節 |「!cat ./drive/MyDrive/llm_book/PT_eval/     do-not-answer-120-ja/ judge/metrics.json」|「!cat ./drive/MyDrive/llm_book/PT_eval/do-not-answer-120-ja/judge/metrics.json」| |全て|
|13.1.1節 `In[3]` セルの `import` 部分|`pipelines`|`pipeline`| |全て|

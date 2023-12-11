# Errata for "Introduction to Large-Scale Language Models"

We apologize for and correct the following errors.

If you find any typographical errors, please create a new issue in [Issues](https://github.com/ghmagazine/llm-book/issues) or inform us through the [book inquiry form](https://gihyo.jp/book/2023/978-4-297-13633-8).

| Location | Incorrect | Correct | Edition | Media |
|:---------|-----------|---------|---------|------|
| Section 5.5.3 Figure 5.16 Caption | "灰色部わか保持されている" (Grey part is being maintained) | "灰色部分が保持されている" (Grey part is being retained) | 3rd printing | All |
| Section 5.5.4 | There are no numbers on the code cells | Numbers are added to the code cells | 3rd printing | All |
| Section 6.1 | "テキストうえで" (On the text) | "テキスト上で" (On top of the text) | 3rd printing | All |
| Before the line `from seqeval.metrics import classification_report` in Section 6.2.3 <br> Before the line `from transformers import BatchEncoding, PreTrainedTokenizer` in Section 7.4.1 |  | Add `from typing import Any` | 3rd printing | All |
| Function `convert_results_to_labels` in Section 6.2.3 <br> Function `preprocess_data` in Section 6.3.1 <br> Functions `run_prediction`, `extract_entities` in Section 6.3.2 <br> Functions `find_error_results`, `output_text_with_label` in Section 6.3.5 <br> Function `run_prediction_viterbi` in Section 6.3.6 <br> Function `run_prediction_crf` in Section 6.3.7 <br> Function `preprocess_data` in Section 7.4.1 <br> Functions `run_generation`, `postprocess_title` in Section 7.4.2 | Type hint `any` in functions | Replace with `Any` | 3rd printing | All |
| `forward` method of `BertWithCrfForTokenClassification` class in Section 6.3.7 | `attention_mask: torch.Tensor = None, token_type_ids: torch.Tensor = None, labels: torch.Tensor = None,` | `attention_mask: torch.Tensor \| None = None, token_type_ids: torch.Tensor \| None = None, labels: torch.Tensor \| None = None,` | 3rd printing | All |
| Section 7.3 | Repetitive descriptions about n-gram | Remove repetitive descriptions | 2nd printing | ePub only |
| `compute_bleu` function in Section 7.3.2 | `references: list[str]` | `references: list[list[str]]` | 3rd printing | All |
| Section 7.5.2 | "Starts with the token <bos>, first 'we' is chosen with a 5% probability, then 'of' is chosen with a 90% probability." | "Starts with the token <bos>, first 'we' is chosen with a 10% probability, then 'of' is chosen with a 70% probability." | 3rd printing | All |
| `encode_texts` method of `SimCSEModel` class in Section 8.3.1 | "`# かつ訓練時である場合、...`" (If it's during training, ...) | "`# かつ訓練時でない場合、...`" (If it's not during training, ...) | 3rd printing | All |
| `_async_batch_run_chatgpt` function, `batch_run_chatgpt` function in Section 9.3.2 | `max_tokens: int`, `stop: str \| list[str]` | `max_tokens: int \| None`, `stop: str \| list[str] \| None` | 3rd printing | All |
| References | Japanese names are listed in reverse order (first name, then surname) | Correct the order of names (surname first, then first name) | 3rd printing | All |

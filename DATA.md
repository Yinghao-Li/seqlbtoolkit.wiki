
This module defines functions for named entity recognition (NER) data processing.
Due to the overlapping, some functions can also be applied to other tasks such as sentence classification.
Frequently-used functions are documented below:

## Functions

```python
from seqlbtoolkit.data import (
    # converting NER labels among different formats
    respan,
    respan_text,
    txt_to_token_span,
    token_to_txt_span,
    span_to_label,
    label_to_span,
    span_dict_to_list,
    span_list_to_dict,
    # converting NER labels for/after model training
    one_hot,
    probs_to_ids,
    ids_to_lbs,
    probs_to_lbs,
    entity_to_bio_labels,
    # miscellaneous data management functions
    merge_list_of_lists,
    split_list_by_lengths,
    sort_tuples_by_element_idx,
    merge_overlapped_spans,
    rand_argmax,
    lengths_to_mask
)
```

---
### `respan`(*src_tokens*: List[str], *tgt_tokens*: List[str], *src_span*: Union[List[tuple], Dict[Tuple[int, int], str]])

Transfer the NER token spans labeled according to the original tokens to target tokens' spans.
For example, given a sequence of tokens with entity span:
```python
tks = ["I", "didn't", "have", "an", "AppleWatch", "."]
span = {(4, 5): "OBJECT"}
```

If for some reason we have to use another tokenization scheme and transfer the original `tks` to
```python
new_tks = ["I", "did", "n't", "have", "an", "Apple", "Watch", "."]
```
then we can use `respan` to transfer `span` to `new_span` with desired output
```python
new_span = {(5, 7): "OBJECT"}
```

**Arguments**
- `src_tokens`: The original list of tokens according to which the input spans are annotated.
- `tgt_tokens`: The target list of tokens according to which we want to convert the input spans.
- `src_span`: The spans annotated according to the `src_tokens`.  
Notice that it can be purely spans in the format of `List[Tuple[int, int]]`, where the first integer in the tuple indicates the start of the entity span and the second the end (end + 1) of the span, or it can be `Dict[Tuple[int, int], str]]`, where the tuple has the same meaning but the str indicates the entity category.

**Returns**
- Converted spans with the same type as `src_span`.

**Note**
- This function depends on [`pytokenizations`](https://github.com/explosion/tokenizations).

---

### `respan_text`(*src_txt*: str, *tgt_txt*: str, *src_span*: List[tuple])

Transfer the NER token spans labeled according to the original text to target text's spans.

This function functions similarly to `respan` except that it transfers text-based (character-based) spans instead of token-based spans.

**Arguments**
- `src_txt`: The original text string according to which the input spans are annotated.
- `tgt_txt`: The target text string according to which we want to convert the input spans.
- `src_span`: The spans annotated according to the `src_txt`.  
Notice that it can be in the format of `List[Tuple[int, int]]`, where the first integer in the tuple indicates the start of the entity span and the second the end (end + 1) of the span, or it can be `Dict[Tuple[int, int], str]]`, where the tuple has the same meaning but the str indicates the entity category.

**Returns**
- Converted spans with the same type as `src_span`.

**Note**
- This function depends on [`textspan`](https://github.com/tamuhey/textspan).

---

### `txt_to_token_span`(*tokens*: List[str], *text*: str, *txt_spans*: Union[List[tuple], Dict[Tuple[int, int], str]]):

This function transfers text-based (character-based) spans to token-based spans.

**Arguments**
- `tokens`: The tokens on which we want to base the spans;
- `text`: The original text string on which we define the original spans;
- `txt_spans`: The text/character-based spans, can be `[(<start of span>, <end of span> + 1)]` or `{(<start of span>, <end of span> + 1): <type of entity>}`.

**Returns**
- Converted spans with the same type as `txt_spans`.

**Note**
- This function depends on [`textspan`](https://github.com/tamuhey/textspan).

---

### `token_to_txt_span`(*tokens*: List[str], *text*: str, *token_spans*: Union[List[tuple], Dict[Tuple[int, int], str]]):

This function transfers token-based spans to text-based (character-based) spans.

**Arguments**
- `tokens`: The tokens on which we define the original spans;
- `text`: The text string to which we want to transfer the spans;
- `token_spans`: The token-based spans, can be `[(<start of span>, <end of span> + 1)]` or `{(<start of span>, <end of span> + 1): <type of entity>}`.

**Returns**
- Converted spans with the same type as `token_spans`.

**Note**
- This function depends on [`textspan`](https://github.com/tamuhey/textspan).

# TODO

## Fuzzer
* [[libfuzzer]]
* [[Infer]]
* heap objectを抽出
* test suiteを収集
* deallocationの挿入位置を決める
## Program repair
* [[taint analysis]]: いらない
* [[dependency of input]]
* [[instrument]]
* [[collect data]]
* [[program synthesis]]
* [[insert location]]
* [[insert patch]]
* component（変数）の収集
* 変数のvalue
* SMT solver （location変数）
* 戦略
  * ML: add, move
  * DF: del
  * UAF: move
# 関連研究
* static memory error repair 
  * [SAVER](https://dl.acm.org/doi/10.1145/3377811.3380323)
  * [MemFix](https://dl.acm.org/doi/10.1145/3236024.3236079)
  * [SAPRHP](https://dl.acm.org/doi/10.1145/3180155.3180250)
* semantic based
  * [CPR](https://dl.acm.org/doi/10.1145/3453483.3454051)
  * [ExtractFix](https://dl.acm.org/doi/10.1145/3418461)
  * [CSAR](https://ieeexplore.ieee.org/document/8449568)
  * [SPRURI](https://dl.acm.org/doi/10.1145/3180155.3180247)
* search based
  * [SketchFix](https://ieeexplore.ieee.org/document/8453056)
  * [VarFix](https://dl.acm.org/doi/10.1145/3468264.3468600)
  * [S3](https://dl.acm.org/doi/10.1145/3106237.3106309)
# command
* delete comment
```
    gcc -fpreprocessed -dD -E *.c | sed "/#/c\ " | sed "1d"
```
# environment
* clang: 12.0.0
* infer: v0.15.0-821a8db (same with SAVER)
* python: 3.6.0

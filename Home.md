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
* ICSE
 * [SAVER](https://dl.acm.org/doi/10.1145/3377811.3380323)
* FSE
 * [MemFix](https://dl.acm.org/doi/10.1145/3236024.3236079)

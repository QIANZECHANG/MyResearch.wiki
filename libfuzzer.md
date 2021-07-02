* [github](https://github.com/google/fuzzing)
* [doc](https://llvm.org/docs/LibFuzzer.html#dictionaries)
## Usage
```
clang-12 -g -fsanitize=fuzzer,address test.c
./a.out -max_len=5 -only_ascii=1 > output 2>&1
cat output | grep "detected memory leaks"
cat output | grep "test.c"
```
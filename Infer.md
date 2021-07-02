## 目的
* deallocationの挿入位置が分かる
## デメリット
* 別の関数でのallocationのエラーが検知できない
## Usage
```
infer run -- gcc -c test.c > output 2>&1
cat output | grep "memory dynamically allocated by call to"
```
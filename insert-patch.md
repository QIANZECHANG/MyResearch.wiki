# add deallocation
* [pycparser](https://github.com/eliben/pycparser)
* [code](https://github.com/QIANZECHANG/MyResearch)
## Usage
```
//delete #include and commit
cat test.c | grep -v "#" | gcc -E - | grep -v "#" > test.txt
```
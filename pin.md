# doc
* [doc](https://software.intel.com/sites/landingpage/pintool/docs/71313/Pin/html/index.html)
# Usage
```
cd MyPinTool
cp *.cpp .
modify makefile.rules
make
path-to-pin/pin -follow_execv -t *.so -- path-to-binary/a.out
```
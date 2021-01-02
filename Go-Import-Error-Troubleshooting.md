Go Import  
整理关于 import 报错的分析及解决方法，希望通过此文可解决97%的import问题，3%可能与IDE有关。

> 1 import 过程理解：

首先明确 GOROOT 和 GOPATH 绝对路径，通过命令行`go env`即可查看。  
包依赖引用的寻找过程：举例*.go文件中 `import "github.com/xiaov"`会按照如下3个路径寻找
1. `<GOPATH>/src/<projectName>/vendor/github.com/xiaov` 表示 vendor tree
1. `<GOROOT>/src/<projectName>/github.com/xiaov` 表示from $GOROOT
1. `<GOPATH>/src/github.com/xiaov` 表示from $GOPATH

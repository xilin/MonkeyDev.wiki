原使用说明 https://github.com/AloneMonkey/MonkeyDev/wiki/非越狱App集成#默认集成的库

如果要使用Reveal 1.x版本，可以参照如下说明：

* 在Build Phases删除原来Link的RevealServer.framework
* Add Other添加Reveal.framework（路径可以这样找：打开Reveal->Help->Show Reveal Library in Finder->iOS Library）
* 添加libz.tbd（否则编译会报找不到符号）
* Other Linker Flags添加-ObjC
* Framework Search Paths添加Reveal.framework所在目录
原使用说明 https://github.com/AloneMonkey/MonkeyDev/wiki/非越狱App集成#默认集成的库

如果要使用Reveal 1.x版本，可以参照如下说明：

* 在`Build Phases`删除原来Link的`RevealServer.framework`
* `Add Other`添加`Reveal.framework`（路径可以这样找：打开`Reveal->Help->Show Reveal Library in Finder->iOS Library`）
* 添加`libz.tbd`（否则编译会报找不到符号）
* `Other Linker Flags`添加`-ObjC`
* `Framework Search Paths`添加`Reveal.framework`所在目录
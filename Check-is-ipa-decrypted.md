原教程在 https://github.com/AloneMonkey/MonkeyDev/wiki/非越狱App集成#拖入编译

注意此处的ipa需要是砸壳过的。手头没有越狱机器自己砸的话只能在一些第三方商店下。需要确认下回来的ipa是砸好的。

可以用如下命令检查（先把ipa解压出来看里面的binary文件）

`otool -l ~/Develop/learn/iOS/MonkeyApp/MonkeyApp/MonkeyApp/TargetApp/daily/Payload/daily.app/daily`

如果输出的`cryptid`是0就说明已经解密了

> ref: [iOS冰与火之歌](http://drops.wooyun.org/papers/13824)
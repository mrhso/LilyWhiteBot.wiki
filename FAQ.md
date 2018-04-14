Q: 为什么需要酷 Q？

A: 与其自己实现 QQ 协议，不如用一个现成的而且有人积极维护的程序。当然，如果不需要 QQ 那部分（例如只是 Telegram-IRC 传话）的话可以无视酷 Q。

Q: 是否支持 UTF-8？

A: 传话那部分支持，但酷 Q 目前还不支持，所以只有 QQ 那部分可能会不正常。

但即使是酷 Q，也支持 GB 18030-2000，因此理论上不必担心字符缺失。

Q: 为什么在 Telegram 收到了「Unsupported characters」？

A: Telegram 收到部分字符，会导致整个消息变成「Unsupported characters」。请检查消息、昵称中 Telegram 所限制的字符。

Q: 为什么 QQ 与 Telegram/IRC 中的「ḿ」和「」互易了？

A: text-encoding 使用的是 GB 18030-2005，而酷 Q 使用 GB 18030-2000。

将 text-encoding 替换成 [GB 18030-2000 版](https://github.com/mrhso/text-encoding/tree/GB18030-2000)可以解决。

Q: 为何无法正常处理酷 Q 接收的图片？

A: 请检查 coolqCache 的设定。Windows 下请特别注意 js 转义，如「C:\CoolQ\data」要写为「C:\\\CoolQ\\\data」（「\」转义为「\\\」）。

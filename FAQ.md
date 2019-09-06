## GoMud 现在能用了吗？

简单的回答是，**能用了**。没错，不论你是 Linux 用户、macOS 用户，还是 Windows 用户，甚至是用安卓手机、电视机、群晖，你都可以用 GoMud 开始挖泥巴了。

## Windows 下也可以用吗？

虽然 GoMud 主要是为了 macOS/Linux 用户设计，但的确可以在 Windows 下使用。但你需要先下载一个 [Windows 下的运行环境](https://github.com/dzpao/go-mud/releases/tag/fake-tag-for-windows-runtime)。

## 哪里可以下载呢？

你可以到 https://github.com/dzpao/go-mud/releases 这里选择你需要的版本下载。推荐使用最新版。

GoMud 同时支持多种不同的平台，包括 32 位和 64 位硬件，请注意选择合适的版本。

## 有使用说明了吗？

目前功能很少，应该不需要什么说明就可以使用。使用中有问题我会记在这里，形成 FAQ。

## 能不能手动配连接哪个 mud？

**可以**。

可以通过命令行选项 `--mud.host` 和 `--mud.port` 来指定，也可以支持配置文件。

## 能兼容 zmud/mush/mudlet/tintin 等等的机器吗？

**不能。**

现阶段（v0.6）的 GoMud 还不支持脚本语言。将来就算是有了，由于客户端种类繁多，版本各异，所以也不打算 100% 兼容别的客户端脚本。
但 GoMud 自身的脚本语言在设计时会参考已有的这写客户端，尽量不会让大家太过讶异。

## 手机上用 termux 玩的时候，为什么会连接不到服务器？

这是因为默认的服务器是 mud.pkuxkx.net，这是一个域名。不知道为什么，termux 下的域名解析有些问题，因此你需要替换成 IP 才可以正常工作。
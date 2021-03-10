Aha和Eureka的系统是Ubuntu，SSH是访问类Unix系统最流行的方式。

因此，需要选择SSH工具访问服务器。

目前使用过的，值的安利的有：

- Windows Terminal
- FinalShell
- XShell

# Windows Terminal + RaiDrive

巨硬作品，信仰保证。

官方文档： https://docs.microsoft.com/zh-cn/windows/terminal

主要功能包括多个选项卡、窗格、Unicode 和 UTF-8 字符支持、GPU 加速文本呈现引擎，你还可用它来创建你自己的主题并自定义文本、颜色、背景和快捷方式。

可以搭配 [RaiDrive](https://www.raidrive.com/)使用，它能将SFTP映射为本地硬盘。我认为这种组合比后续的推荐好用。

此外，RaiDrive有教育版，可以用EDU邮箱注册。教育版比免费版增加了：Multi-user File Lock 和 Fast Copy, Move, Delete


![terminal demo image](https://docs.microsoft.com/zh-cn/windows/terminal/images/overview.png)


![raidrive demo](https://www.raidrive.com/images/screenshot/en_storage_personal.png)

# FinalShell

官方文档： https://www.hostbuf.com/t/988.html

国产瑞士军刀，对刚接触SSH的用户非常友好, 一个工具搞定全部需求。

主要特性：

- 多标签页
- sftp，终端同屏显示，同步切换目录
- 打包传输，自动压缩解压
- 各种指标监控，内存，Cpu，延迟，路由，硬盘，进程监控
- 内置文本编辑器，直接编辑服务器文件
- 多个配色方案，自定义背景图片
- 命令自动提示，智能匹配，快捷命令面板
- 多平台支持

![FinalShell Demo image](https://www.hostbuf.com/upload/image/20210110/1610264529229005910.jpg)

如果购买高级版或专业版，有更高级的特性，参见官方文档。

## 我选用和弃用FinalShell的原因

首先这不意味着它不好用，FinalShell仍然是一个很好的选择。

选择它是因为功能丰富，除了SSH还能当SFTP工具和性能监控工具。

弃用是因为熟悉linux和工具后，它的缺点逐渐暴露。比如性能不足（启动慢、响应慢），功能不够深入（多而不精），高级版总掉登录。


# XShell + XFTP

对家庭和教育免费，申请地址：https://www.netsarang.com/zh/free-for-home-school/

经典强大的工具（虽然有过后门事件）

![xshell-tabbed-interface](https://www.netsarang.com/wp-content/uploads/2020/10/xshell-tabbed-interface-en-1.gif)


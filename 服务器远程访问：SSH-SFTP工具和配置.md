Aha和Eureka需要远程访问使用，需要选择SSH工具辅助访问，选择SFTP工具辅助文件传输。

推荐一些好用的软件组合：

- Windows Terminal + RaiDrive
- FinalShell
- XShell + XFTP

# Windows Terminal + RaiDrive

## Windows Terminal 简介

Terminal 是巨硬作品，信仰保证。 官方文档： https://docs.microsoft.com/zh-cn/windows/terminal

主要功能包括多个选项卡、窗格、Unicode 和 UTF-8 字符支持、GPU 加速文本呈现引擎，你还可用它来创建你自己的主题并自定义文本、颜色、背景和快捷方式。

## RaiDrive

[RaiDrive](https://www.raidrive.com) 能将SFTP映射为本地硬盘。

此外，RaiDrive有教育版，可以用EDU邮箱注册。教育版比免费版增加了：Multi-user File Lock 和 Fast Copy, Move, Delete

## 安装和配置

在按照教程操作时，推荐先读一遍再动手。

### Windows Terminal 的安装和配置

安装：进入windows应用商店搜索“Windows Terminal”即可

配置：打开Terminal，打开设置（标签页下三角>设置; 快捷键Ctrl+逗号）。

设置是一个json文件，在约32行，“list”处，向其添加一组配置：

``` json
	{
		"guid": "{cd7e881f-feb8-469b-9d94-d12346578901}",
		"hidden": false,
		"name": "Aha",
		"commandline": "ssh -i C:/path/your_ssh_key username@aha.ipm.edu.mo",
		"icon": "C:/path/ubuntu_logo.png"
	}
```
请注意：

- guid 是生成的，可以使用[online-guid-generator](https://www.guidgenerator.com/online-guid-generator.aspx),直接点击按钮“Generate some GUIDs!”，就可以在Results中获取一个guid
- hidden 是否隐藏（可以将不需要显示的配置设置为true）
- name 配置名称，用于显示
- commandline ssh命令，需要将其中的“C:/path/your_ssh_key”替换为你的ssh key路径，将username替换为你的用户名
- icon 图标，用于显示，可以删除或替换成你需要的图标

其他的配置选项请参考文档：https://docs.microsoft.com/zh-cn/windows/terminal/customize-settings/profile-general

### RaiDrive的安装和配置

官方网站：https://www.raidrive.com

用EDU邮箱可以申请教育版功能。地址：https://www.raidrive.com/plans/education

可以按下图进行配置。

![RaiDrive Add SFTP](https://raw.githubusercontent.com/Lu-MPI/MPI-Server-Note/main/imgs/RaiDrive_SSH_demo.png)

在其第5步，也可以将路径映射为指定目录，如/home/username/shared (将username替换为你的用户名)，更方便的访问指定目录。

也可以配置多份，将多个SFTP映射到多个硬盘，便于访问多个目录。

至此，可以方便的利用windows提供的用户界面操作服务器上的文件了。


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

如果购买高级版或专业版，有更高级的特性，参见官方文档。

## 我选用和弃用FinalShell的原因

首先这不意味着它不好用，FinalShell仍然是一个很好的选择。

选择它是因为功能丰富，除了SSH还能当SFTP工具和性能监控工具。

弃用是因为熟悉linux和工具后，它的缺点逐渐暴露。比如性能不足（启动慢、响应慢），功能不够深入（多而不精），高级版总掉登录。

![FinalShell Demo image](https://www.hostbuf.com/upload/image/20210110/1610264529229005910.jpg)

# XShell + XFTP

对家庭和教育免费，申请地址：https://www.netsarang.com/zh/free-for-home-school/

经典强大的工具（虽然有过后门事件）

![xshell-tabbed-interface](https://www.netsarang.com/wp-content/uploads/2020/10/xshell-tabbed-interface-en-1.gif)


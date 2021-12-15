![visitors](https://visitor-badge.glitch.me/badge?page_id=Lu-MPI.MPI-Server-Note.配置环境)

# 在MPI-Server上配置环境

跟随本教程，可以配置一个新的Pytorch机器学习环境。

如果下文的命令出现了非预期的结果，请联系我或管理员获得进一步的帮助。

### 1. 登录到Aha服务器

如图：![image](https://user-images.githubusercontent.com/79034835/111958017-b44f1880-8b27-11eb-81ad-c85fdbebe850.png)


### 2. 通过Aha访问GPU服务器

输入命令：`srun --pty bash -i`

如图：![image](https://user-images.githubusercontent.com/79034835/111958212-ef514c00-8b27-11eb-8560-7fa2367846a0.png)

注意到显示的wanglu@aha会变成(base)wanglu@eureka,或者(base)wanglu@tatooine

name@eureka 意味着你正在使用eureka服务器

name@tatooine意味着你正在使用tatooine服务器

如果name之前没有(base)，请输入`source /opt/anaconda3/bin/activate`，启动Conda。

### 3. 创建名为 `cola` 的新环境

输入命令：`conda create -n cola`

会提示Proceed ([y]/n)?，输入 y 确认创建环境

如图：![image](https://user-images.githubusercontent.com/79034835/111958767-96ce7e80-8b28-11eb-95f9-3bd358e58aaa.png)

### 4. 激活环境 `cola`

输入命令：`conda activate cola`

如图：![image](https://user-images.githubusercontent.com/79034835/111958885-bd8cb500-8b28-11eb-9122-cdcfe7fc31e6.png)

### 5. 安装Pytorch

输入命令：`conda install pytorch torchvision torchaudio cudatoolkit -c conda-forge -c pytorch`

这个命令意味着从 conda-forge 安装包，请访问 [conda-forge.org](conda-forge.org) 确认你了解她是什么。

如果不想使用conda-forge，可以使用`conda install pytorch torchvision torchaudio cudatoolkit -c pytorch`，但cudatoolkit版本可能会低一些

稍作等待，在提示Proceed ([y]/n)? 时，请检查安装计划是否符合预期。如Python版本，PyTorch的版本是否支持CUDA等。

确认无误后，输入 `y` 确认安装。

如果安装计划有问题，如Python的版本过高/低，可以手动设置版本号，如`conda install python=3.8 pytorch ...`。

安装很快，但下载慢。服务器支持多用户共享conda cache，如果你安装的包有本地缓存，程序会自动跳过其下载过程。

安装可能需要几分钟到二十分钟。

如图：![image](https://user-images.githubusercontent.com/79034835/111963750-d4cea100-8b2e-11eb-8dea-e1f270aa2547.png)

### 6. 验证安装

首先需要退出eureka，回到aha：

输入命令：`exit`

如图：![image](https://user-images.githubusercontent.com/79034835/111961197-b6b37180-8b2b-11eb-9aa8-85d5655bee9a.png)

**警告：下一行操作将会尝试使用一个GPU**

输入命令：`srun --pty --gres=gpu:1 bash -i`

这一命令会要求slurm给你使用一个GPU，并在对应节点进入bash。

可以输入 `hostname` 检查你进入的节点。

输入命令：`nvidia-smi`

可以查看申请的GPU的状态。

输入命令：`python`

进入python交互式模式，可以直接输入Python代码，回车立即执行

如图：![image](https://user-images.githubusercontent.com/79034835/111964150-41e23680-8b2f-11eb-964f-27b68c7d02aa.png)

输入Python代码：`import torch`

稍等代码运行完毕，继续输入：`torch.cuda.device_count()` 来查看Pytorch检测到的CUDA设备数量（即GPU）。

如图：![image](https://user-images.githubusercontent.com/79034835/111964653-ce8cf480-8b2f-11eb-8486-031f7a971484.png)

如果程序如图运行并输出1，说明已经成功安装了Pytorch环境，并成功使用了1个GPU。

退出python，请输入: `exit()` 或 快捷键 `Ctrl + D`。

### 7. 安装更多Python Package

如果一切顺利，您目前已经拥有了一个装有Pytorch的机器学习环境。

通常，我们还需要安装更多的包，以下步骤不是必须的，但可以安装额外的包。

首先，进入Tatooine的交互Bash，输入命令：`srun --pty --nodelist=tatooine bash -i`

指定Tatooine是因为她有高速互联网连接。

激活环境`cola`，输入命令：`conda activate cola`

安装包`matplotlib`, 输入命令：`conda install matplotlib`

或者从conda-forge频道安装 `matplotlib`, 输入命令：`conda install matplotlib -c conda-forge`

会遇到提示Proceed ([y]/n)?，在确认安装计划符合预期后，输入回车或y确认继续执行。

如图：![image](https://user-images.githubusercontent.com/79034835/111965817-2415d100-8b31-11eb-8366-056fc2fb4074.png)


如需安装其他包，可以输入命令：`conda install 包名`

如：
- `conda install pillow`
- `conda install numpy`
- ...



# 相关背景和解释

配置科研机器学习环境，本质上是安装编程语言、机器学习框架和开发工具，通常还包括用于GPU加速的CUDA Toolkit。

具体方案通常是使用Conda来安装Python + Pytorch/Tensorflow + CUDA。（这种组合最常用。[参考资料](https://zhuanlan.zhihu.com/p/93563377)）

### 1. 为啥是 Python

> 人生苦短，我用Python。

Python容易学习、编码和阅读。关注实现想法，而非编码细节。它有庞大的活跃的开源社区，提供了无数高效、便利的解决方案。

在[Paperswithcode](https://paperswithcode.com/)，几乎看不到其他语言。

> 为什么不是matlab？

- 在与ML紧密联系的数据科学中，Python几乎是首选语言。ML框架通常支持C++/Java/Python。大量论文用Python。
- 早期Matlab对ML支持不好，迭代缓慢。加之软件闭源，商业授权等等通病，面对Tensorflow等强力工具缺乏竞争力。
- 目前Matlab对机器学习的支持越来越好，但蛋糕已经被别人吃完了。

### 2. 为啥是 Pytorch 和/或 Tensorflow

大量的研究使用Pytorch和Tensorflow，这俩已经是ML研究必须掌握的技能了。

相对的，用其他框架的新Paper越来越少了。[参考资料](https://zhuanlan.zhihu.com/p/93563377)

在[Paperswithcode](https://paperswithcode.com/)，也能发现大量的论文使用Pytorch和Tensorflow，而非其他。

### 3. 为啥用 GPU

**快。如果实验需要GPU运行7小时，用CPU可能需要一周。**

GPU可以带来数十倍甚至数百倍的性能提升。

在Aha服务器上，有10块显卡，这意味着充分利用资源可以让你的实验快100倍（减少两个数量级的运行时间）。

极端的例子是 A100 GPU 比 Xeon 6240 CPU 快 249 倍[（数据来源）](https://www.nvidia.com/en-us/data-center/a100/)。

超参数搜索是机器学习实验的常规手段，这意味着需要进行多次训练，提升实验速度会显著提升机器学习算法的迭代速度，提升科研效率。

# Conda

Conda，我们通常指[Anaconda](https://www.anaconda.com/)的[个人版(Individual Edition)](https://www.anaconda.com/products/individual)。

它是强大的数据科学工具包（data science toolkit），主要包括Python分发平台、包管理工具和软件环境管理三个部分（Python distribution platform, Cloud-based packages repository, Software Environments Manage）。

## MiniConda

MiniConda是Conda的免费最小发行包。可以基于此快速配置Python环境。在个人电脑上配置Python环境，使用MiniConda非常方便。

不过在MPI-Server如Eureka上，已经安装好了Conda，可以直接使用Conda管理和配置环境了。






# Slurm 简明指南

下文将逐步运行一个Python作业示例，包括GPU资源的申请。

## 前置要求

- 能登陆到`aha`服务器
- 能操作服务器上的文件
  - 映射到本地目录修改，如使用 RaiDrive 等工具
  - 或 使用vim等编辑器直接查看/修改
- [可选] 使用conda创建一个用户虚拟环境

## 背景信息：

- `aha`: 我们的服务器之一，作为登录节点使用，是用户唯一可以直接访问的节点
。
- `eureka`：计算服务器之一。24核心48线程（两个Xeon 4116），内存128G。带有10块 RTX 2080Ti GPU，每块12G显存。
- `tatooine`: 计算服务器之一。10核心20线程（i9-10900X），内存128G。 带有4块 RTX 3070 GPU，每块8G显存。

- **SLURM**：Simple Linux Utility for Resource Management 是一种可扩展工作负载管理器，被全球超级计算机中心广泛采用。 
- Job/作业：要运行的程序和相关配置。Slurm 会根据这些配置分配资源并运行程序。

## 使用 `sinfo` 查看服务器状态

```
sinfo
```
以上命令将会显示服务器计算节点的状态。

![image](https://user-images.githubusercontent.com/79034835/112718113-e4355c00-8f2b-11eb-8ba2-dab87211aa22.png)

目前有两个分区，`speedy`（默认）和 `normal`。

- `speedy`分区一个任务的最长运行时间为6小时，配有两个计算节点：`eureka` 和 `tatooine`。
- `normal`分区一个任务的最长运行时间为96小时，配有两个计算节点：`eureka` 和 `tatooine`。

超出最长运行时间后程序会被强制停止。要运行更长时间，需要保存中间结果并再次运行任务。

较短的时间限制是因为服务器在公开测试阶段，调整和维护时需要重启。因此不能允许程序运行太久。


## 使用 `squeue` 和 `squeueF` 查看服务器状态

```
squeue
```
以上命令将会显示队列中的任务，包括任务的编号，所在分区，任务名，提交用户，状态，运行时间，节点数量和节点名称等信息。

![image](https://user-images.githubusercontent.com/79034835/112719318-5a898c80-8f33-11eb-8daa-4f8385e90096.png)

```
squeueF
```
在squeue的基础上增加了CPU、GPU的使用数量，这意味着用户可以在运行前计算剩余的GPU数量。

注意，squeueF是aha上的自定义命令（基于alias）

![image](https://user-images.githubusercontent.com/79034835/112719331-69703f00-8f33-11eb-81b2-b72a6297aa97.png)


## 使用 `sbatch` 提交作业

你需要向 sbatch 提交一份包含作业配置的文件 来运行一个任务。

我提供了一个样例作业脚本作为例子，可通过以下命令下载：

**注意**，这一命令将会在你用户文件夹下的shared文件夹中创建一个名为hello_slurm.sh的文件！

```
wget -O ~/shared/hello_slurm.sh https://github.com/Lu-MPI/MPI-Server-Note/raw/main/hello_slurm.sh
```

文件中的注释说明了涉及命令的含义。

（如果你刚刚接触linux，要查看/编辑这个文件可以通过RaiDrive等工具将服务器路径映射为本地硬盘，通过你电脑上的软件查看/编辑这个文件。RaiDrive等工具的配置过程能在本wiki的主页目录中找到）

这个样例将会尝试使用1个CPU和1个GPU，并输出简单的信息到`~/shared/hello_slurm_output.txt` 文件。

样例会在输出信息后等待30秒。因此，你有足够的时间使用`squeue`等命令查看此作业。

通过运行以下命令来提交作业，如果有足够的空闲资源，这个作业会立即运行（否则会排队等待分配足够的资源）。

```
cd ~/shared
sbatch hello_slurm.sh
```
如果成功提交作业，会如图显示 ：Submitted batch job XXXX

![image](https://user-images.githubusercontent.com/79034835/112721423-9b3ad300-8f3e-11eb-85af-6595ff27faa9.png)

之后，可以使用`squeue`或`squeueF`命令查看队列，可以观察到任务正在运行

![image](https://user-images.githubusercontent.com/79034835/112721469-e359f580-8f3e-11eb-9c98-949fce13870c.png)

如图所示，可以看到此任务的名称，和占用的资源。

如果成功运行，可以在~/shared/ 看到输出的文件。

文件内容是刚才运行作业的输出，包括计算节点的服务器名称，和刚刚申请到的显卡使用情况。程序在等待30秒后输出了Hello Slurm!

![image](https://user-images.githubusercontent.com/79034835/112721957-b9560280-8f41-11eb-8d21-2b6bbfa07a3f.png)


## 将作业示例改为运行一个Python程序

首先，在用户目录下的shared目录下，创建一个python文件名为hello_python.py，内容如下所示：

如果你不想自己写文件，我还提供了命令可以直接下载。

``` python
"""
  这是一个python示例文件，用于输出hello world, 并休眠20秒，以供用户从squeue查看任务情况
"""
import time

print("hello python!")
print "Start : %s" % time.ctime()
time.sleep(20)  # 等待20秒
print "End : %s" % time.ctime()
```

不想自己创建要直接下载，请执行命令：

注意：此命令会在~/shared目录下下载文件hello_python.py

``` bash
wget -O ~/shared/hello_python.py https://github.com/Lu-MPI/MPI-Server-Note/raw/main/hello_python.py
```

修改hello_slurm.sh，将其中的bash命令替换为`python hello_python.py`。

修改后的文件如下所示：

``` bash

#!/bin/bash

# sbatch 命令的官方文档：https://slurm.schedmd.com/sbatch.html

# 任务名称，用于显示。
#SBATCH --job-name=myFirstJob

# 在一个节点运行
#SBATCH --nodes=1

# GPU任务需要谦让CPU任务，以防止GPU用满后无法提交CPU任务
#SBATCH --nice

# 指定任务分区为normal
#SBATCH --partition=normal

# 把输出保存到 hello_slurm_output.txt (~代表用户目录)。 如果使用 hello_%j_slurm.txt，其中的%j会被替换为任务编号
#SBATCH --output=hello_slurm_output.txt

# 申请1个GPU。 要申请多个GPU如4个，可以改为--gres=gpu:4
#SBATCH --gres=gpu:1

# 申请1个CPU。要申请多个CPU如10个，可以改为--cpus-per-task=10
#SBATCH --cpus-per-task=1

# 指定最长运行时间，格式为days-hours:minutes:seconds
#SBATCH --time=2:33:33


# 下一行运行了与此脚本相同目录下的python文件 hello_python.py
#  注意，要使用自己环境中的python，可以将下一行改为：
#  /home/shared/{用户名}/.conda/envs/{环境名}/bin/python  hello_python.py
#  需要将 {用户名} {环境名} 替换为你的
#  例如：/home/shared/wanglu/.conda/envs/lu/bin/python
#  建立自己的conda虚拟环境，可以在Lu的wiki主页找到相关笔记

python hello_python.py

```


## 进入任务环境并查看GPU状态

可以使用以下命令进入任务环境`sinteractive --jobid 你的作业id`，如：

```
sinteractive --jobid 233
```
之后，可以使用如nvidia-smi, gpustat等命令查看GPU的使用情况。如下图所示。

注意，sinteractive 是一个自定义命令，相当于执行`srun --pty --jobid {作业ID} bash -i`

![image](https://user-images.githubusercontent.com/79034835/112722832-9ed25800-8f46-11eb-910b-ee5d3cd2fb45.png)



## 注意GPU使用情况

### 注意自己的GPU使用情况

通过上一节，`进入任务环境并查看GPU状态`，你可以查看程序对GPU的占用情况。

核心指标是：GPU利用率，显存使用量。

如果这两个指标较低，说明你对GPU的利用是不充分的，这会严重拖慢程序，也涉嫌浪费公共资源。

- GPU利用低：可检查是否是数据传输/CPU计算浪费了GPU时间，可以查阅相关资料改为异步计算。
- 显存使用少：通常是模型小和batch size较小。可以通过提升batch size简单的增加显存占用（但batch size可能影响模型性能）

![image](https://user-images.githubusercontent.com/79034835/112723032-8adb2600-8f47-11eb-85c4-943d636cd2ef.png)



### 注意使用中的GPU数量

当有多个任务运行时，可以观察到它们使用GPU的数量。以便于确定自己当前可以使用的GPU数量

![image](https://user-images.githubusercontent.com/79034835/112721528-3cc22480-8f3f-11eb-88f6-4ba435f9f311.png)

如图，`tatooine`上的任务已经占用了4块GPU，因此没有空余GPU了。
但是`eureka`上仅有2块GPU被使用，因此还空余8块GPU可供使用。
![visitors](https://visitor-badge.glitch.me/badge?page_id=Lu-MPI.MPI-Server-Note.配置环境(tensorflow gpu))

创建虚拟环境请参考[[怎么配置环境(Pytorch)|配置环境(Pytorch)]]

**建议**：创建不同的虚拟环境装不同的深度学习库(如Pytorch、tensorflow等)

## 1. 安装Tensorflow-gpu

输入命令：`conda install tensorflow-gpu -c conda-forge`

(如果不想使用conda-forge,可以使用`conda install tensorflow-gpu`，但是python的版本会低一点)

稍作等待，在提示Proceed ([y]/n)? 时，输入 y 确认安装

## 2. 验证安装

(1)需要回到aha:

![image](https://user-images.githubusercontent.com/81307559/113413763-f7de3800-93ed-11eb-91c0-af2fd4b396b7.png)

(如果显示环境在eureka或tatooine，用命令`exit`退出到aha即可)

(2)申请GPU

进入带有1个GPU的命令行：`srun --pty --gres=gpu:1 bash -i` (申请1个GPU)

(3)测试tensorflow-gpu是否安装成功

激活环境命令: `conda activate relax` (修改relax为自己的环境名即可)

进入python交互式模式命令: `python`

输入Python代码：
``` python
import tensorflow as tf
tf.test.is_gpu_available()
```

会有许多输出，这些我们看可以暂时忽略，只关注最后一行即可。

![image](https://user-images.githubusercontent.com/81307559/113421244-56f77900-93fd-11eb-8ab5-34699f8081df.png)

最后一行输出为`true`，则表示tensorflow-gpu安装成功！[撒花*★,°*:.☆(￣▽￣)/$:*.°★* 。]




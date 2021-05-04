# **什么是Kears？**

Keras是一个高层神经网络API，基于Tensorflow、Theano和CNTK为后端。

Keras之所以备受欢迎的原因是：新手友好特性，只用几行代码就可以定义和训练神经网络模型。

如果想了解更多最新进展，请移步查找 >>>[Keras官方文档](https://keras.io/)<<<

**在开始之前，先确定你的配置情况：**
1. 安装并配置了Python
2. 安装并配置了keras的后端tensorflow

这里会简单介绍两个示例代码，分类(MNIST Handwritten Digit Dataset)和回归( Boston House Price Dataset)

# **分类：MNIST手写数字分类**
```python

import numpy as np
from tensorflow.keras.datasets import mnist  # 导入数据集
from tensorflow.keras.models import Sequential  # 加载顺序模型
from tensorflow.keras.layers import Conv2D, MaxPool2D, Flatten, Dense  # 加载神经网络
from tensorflow.keras.optimizers import Adam  # 加载优化器

# 设置数据参数
num_classes = 10
input_shape = (28, 28, 1)

# 设置模型参数
batch_size = 128
epochs = 15

# 下载mnist数据集
(x_train, y_train), (x_test, y_test) = mnist.load_data()

# 归一化
x_train = x_train.astype("float32") / 255
x_test = x_test.astype("float32") / 255

# 设置数据输入为(28,28,1)
x_train = np.expand_dims(x_train, -1)
x_test = np.expand_dims(x_test, -1)

# 定义模型
model = Sequential([
    Conv2D(64, (3, 3), activation='relu', input_shape=input_shape),
    MaxPool2D(2, 2),
    Flatten(),
    Dense(num_classes, activation="softmax"),
])

# 打印模型参数
model.summary()

# 编译
model.compile(loss="sparse_categorical_crossentropy", optimizer=Adam(learning_rate=0.001), metrics=["accuracy"])

# 训练
model.fit(x_train, y_train, batch_size=batch_size, epochs=epochs, validation_split=0.1)

# 打印测试损失和准确率
score = model.evaluate(x_test, y_test, verbose=0)
print("Test loss:", score[0])
print("Test accuracy:", score[1])
```

# **回归: 波士顿房价预测**
```python
from tensorflow.keras.datasets import boston_housing  # 导入数据集
from sklearn.preprocessing import StandardScaler  # 数据标准化
from sklearn.metrics import mean_squared_error, r2_score  # 平均绝对误差,用于评估预测结果和真实数据集的接近程度的程度，值越小说明拟合效果越好
from tensorflow.keras.models import Sequential  # 加载顺序模型
from tensorflow.keras.layers import Dense  # 加载神经网络
import matplotlib.pyplot as plt  # 加载画图工具

# 设置数据参数
num_classes = 1
input_shape = 13

# 设置模型参数
batch_size = 16
epochs = 200

# 下载数据并查看
(x_train, y_train), (x_test, y_test) = boston_housing.load_data()

# 数据标准化
sc = StandardScaler()
train_x = sc.fit_transform(x_train)
test_x = sc.fit_transform(x_test)

# 构建模型
model = Sequential([
    Dense(64, activation='relu', input_dim=input_shape),
    Dense(64, activation='relu'),
    Dense(num_classes),
])

# 编译
model.compile(loss='mse', optimizer='RMSprop', metrics=['mae'])

# 训练
history = model.fit(x_train, y_train, batch_size=batch_size, epochs=epochs)

# 模型预测值
pred_y = model.predict(x_test)

#绘图
plt.rcParams['font.sans-serif'] = ['SimHei']
plt.rcParams['axes.unicode_minus'] = False

# 设置图形参数
plt.figure(figsize=(8, 4), dpi=80)
plt.plot(range(len(y_test)), y_test, ls='-.',lw=2,c='r',label='真实值')
plt.plot(range(len(pred_y)), pred_y, ls='-',lw=2,c='b',label='预测值')

# 绘制网格
plt.grid(alpha=0.4, linestyle=':')
plt.legend()
plt.xlabel('number',fontsize=15) #设置x轴的标签文本
plt.ylabel('房价',fontsize=15) #设置y轴的标签文本

# 显示
plt.show()
```


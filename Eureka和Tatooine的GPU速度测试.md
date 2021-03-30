# 目的

可以以此为基线，评估一个实验在哪一台服务器上更快

# demo

## ResNet50 Baseline

设置：ResNet50模型， 1000分类，128每批共16批次，图像128像素

实验：重复16次，统计均值方差

结果： Tatooine 略胜一筹

Eureka: 3.702s avg
Tatooine: 3.562s avg

![image](https://user-images.githubusercontent.com/79034835/112958459-108fe900-9175-11eb-8cf3-28995e3c3303.png)

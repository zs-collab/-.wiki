## 机器学习的任务攻略
训练资料拿来训练Model  
3阶段  
1.写出有未知数的Function，未知数为：θ  
2.定义一个loss function  
3.optimization，让loss最小，得θ*  
用θ*來做test data  
![屏幕截图 2025-06-04 184727](https://github.com/user-attachments/assets/cfe77c10-c384-41d1-80f8-d33aab250c53)

看看训练资料的loss  
发现loss太大→两种可能  
![屏幕截图 2025-06-04 185151](https://github.com/user-attachments/assets/8bbaf0bd-8593-4499-a7fa-1fa9bffbace1)

model太简单，太小了，找不到合适的Function  
解决：设一个更大的model，增加features以及deep Learning增加model的弹性  
![屏幕截图 2025-06-04 185603](https://github.com/user-attachments/assets/f7645417-90e3-42bc-9c33-168766d2f493)

Gradient Descent找不到更小的Loss Function
![屏幕截图 2025-06-04 190114](https://github.com/user-attachments/assets/4c4b4de2-8f0d-4d53-8572-392c343d2c72)

56层 v.s. 20层 的测试资料，20层的loss<56层的loss  
56层 v.s. 20层 的训练资料，20层的loss<56层的loss  
因为在训练的时候，越深/复杂的model应该要越契合训练资料，甚至会overfitting，所以训练资料的loss，深<浅  
先用简单的model来做训练，再做深的model，发现loss，深>浅→optimiaztion Issue  
![屏幕截图 2025-06-04 190552](https://github.com/user-attachments/assets/cb5b54f8-f6d2-416b-9310-46e79d29d50d)

先看训练资料的loss  
发现loss太小→看看测试资料的loss  
loss小→恭喜:  
loss大→两种可能  
![屏幕截图 2025-06-04 191357](https://github.com/user-attachments/assets/4210ba41-9773-4ea6-aafc-69d2eefc890a) 

过拟合是什么？缺乏泛化能力，仅拟合训练数据，因此在测试数据上表现不稳定。例如：像考试高分拿到驾照，实际上路却成了马路杀手。  
![屏幕截图 2025-06-04 191652](https://github.com/user-attachments/assets/53d741ca-4a58-4a90-b8ab-8d313c172bf8)
![屏幕截图 2025-06-04 191834](https://github.com/user-attachments/assets/fdc3f242-56a6-432f-a98b-5a02db31bb35)

解决方案  
1. 增加训练数据  
a. 采集新数据  
b. 数据增强（Data Augmentation） → 通过修改现有数据生成（伪）新样本 
![屏幕截图 2025-06-04 192441](https://github.com/user-attachments/assets/c77d85fe-a6ad-4190-a3a9-c63c27d21f24) 

2. 对模型施加约束  
优先添加与问题需求相关的限制（例如：已知问题符合二次函数特性，则将模型限制为二次形式)  
注意：过度约束可能导致模型偏差（Model Bias）问题  
减少数据量（特殊场景适用）  
![屏幕截图 2025-06-04 192859](https://github.com/user-attachments/assets/7d2ed219-db25-43c6-b754-d92aad110c62)

复杂模型：包含function和参数比较多  
影响：  
复杂度↑ → 训练损失（loss）↓，但容易过拟合 → 测试损失（loss）↑  
核心问题：如何选择恰到好处的模型？  
![屏幕截图 2025-06-04 193115](https://github.com/user-attachments/assets/ed173298-461b-453d-8546-d6ce29678725)

把训练集分成训练集&验证集  
![屏幕截图 2025-06-04 193543](https://github.com/user-attachments/assets/7e1c6998-59ca-4183-aedc-db71681a0879)

分三份，每份都分两份训练&一份验证，model交叉测试
![屏幕截图 2025-06-04 193726](https://github.com/user-attachments/assets/115bc35e-6422-4e6e-8765-809d1cf314d5)



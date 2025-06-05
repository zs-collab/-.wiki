# training的部分  
## Changing Landscape  
X1和X2的差距很大会出现梯度相差较大的情况    
比如说下X1很小W1很大，变化范围也会很小；相反X2很大W2很小，变化的范围就会很大    
期望是将X1和X2输入的值差距不要太大  
![屏幕截图 2025-06-05 153838](https://github.com/user-attachments/assets/76b5c372-41dd-47da-ad30-60f85c14251f)  
  
## Feature Normalization  
Standard Deviation（标准差，简称 SD 或 σ）和variances（方差）    
公式如下：    
![标准差](https://github.com/user-attachments/assets/b911855c-6a40-41c8-9faa-82fa4708171e)    
![方差](https://github.com/user-attachments/assets/aebe0c06-f63d-4e7c-9f80-27e0ecd4bbff)    
经过Feature Normalization计算后，每一个dimension中的feature的值都在0上下，这样就会制造比较好的error surface    
这样的方式对trianing有帮助，在做gradient descent 的时候Loss会收敛的更快一点    
![屏幕截图 2025-06-05 154802](https://github.com/user-attachments/assets/5bed8c56-7558-4ea6-a7fe-8cd945789f11)  

## Batch Normalization  
在神经网络的输入做Feature Normalization之后会乘W，还是会变得很大，还要做Feature Normalization      
然后对Z做相应的Feature Normalization    
因为数据很多神经网络不能一次性处理，所以就要分批次的进行Feature Normalization，也就是Batch Normalization   
![屏幕截图 2025-06-05 160000](https://github.com/user-attachments/assets/0b859e5f-53e5-4424-b4c0-c970ddc6abac)  
![屏幕截图 2025-06-05 160056](https://github.com/user-attachments/assets/a140086d-22c6-4c67-b22e-15fbc2c053cf)  
![屏幕截图 2025-06-05 160523](https://github.com/user-attachments/assets/18c41f67-f75a-4c84-b4f1-32d3f521a2de)  

# testing部分  
## Batch Normalization-testing运作的方式   
由于测试集的部分可能不会组成一个batch，计算机在training数据上的每一组batch中，分别取标准差和方差的平均值   
![屏幕截图 2025-06-05 165134](https://github.com/user-attachments/assets/5ced0957-d284-4bbf-9e22-b45fecb56558)  




​



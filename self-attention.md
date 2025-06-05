## 不同的输出方式
1. 每一个输入都对应着一个输出  
2. 多输入单输出（分析一个句子是正向的还是反向的）  
3. 输出不一定（不同语种的翻译，语音辨识）  
![屏幕截图 2025-06-05 191507](https://github.com/user-attachments/assets/0a8a3cba-f1ae-4333-9e74-a4dc71bff5b7)  
![屏幕截图 2025-06-05 191623](https://github.com/user-attachments/assets/132390fb-d3e9-4e3d-9f99-9ed2a7a40029)  
![image](https://github.com/user-attachments/assets/6c9a53d7-329a-4967-ab59-af5edb079e90)  
   
## Sequence Labeling
如何更好的区分标签     
![屏幕截图 2025-06-05 192812](https://github.com/user-attachments/assets/e24441e5-c287-42f6-aedc-321fb3492b5d)    

## self attention    
将整个序列经过self attention，输出一样个数的序列，在经过FC思考属于哪一个种类，最终得到输出  
self attention的原理：    
分别计算每个向量之间相关程度（α），需要计算自己跟自己的关联性，算出相应的α后，经过激活函数，提取出关联性最大输出 
   
![屏幕截图 2025-06-05 193340](https://github.com/user-attachments/assets/49f4ea93-26ca-45ab-94d4-436f0c0299d1)  
![屏幕截图 2025-06-05 193724](https://github.com/user-attachments/assets/92a28918-4dac-4f8c-8a7d-f74ffef45978)  
![屏幕截图 2025-06-05 193803](https://github.com/user-attachments/assets/cc7ab97b-db10-43e2-9e8f-340eb96f5709)  
![屏幕截图 2025-06-05 194135](https://github.com/user-attachments/assets/353705a1-93a1-43b6-93a2-704f22acac54)  
![屏幕截图 2025-06-05 194504](https://github.com/user-attachments/assets/abe6d5c3-de29-43c7-9a28-5d7013dd71d3) 
![屏幕截图 2025-06-05 194707](https://github.com/user-attachments/assets/bb2e56f6-4f66-45c9-92cd-a9fc82ff895d)  
![屏幕截图 2025-06-05 194912](https://github.com/user-attachments/assets/dea3c59b-871b-476f-9798-f3f29c48f12a)  


